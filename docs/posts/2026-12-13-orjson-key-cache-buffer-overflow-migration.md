---
title: 'orjson 未修复漏洞：键缓存为何能改写字段，序列化为何会越界'
date: 2026-12-13
slug: 'orjson-key-cache-buffer-overflow-migration'
author: 范伟彬
description: 'orjson 最新 3.13.0 仍受键缓存投毒与多项堆越界写入影响。本文解释哈希命中为何不等于字符串相同、Rust 扩展怎样在手工缓冲区管理中越界，并用无攻击载荷的兼容性测试验证标准库 json 与临时分支 meteorjson 的迁移边界。'
source: 'https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/'
categories:
  - 技术
  - 开源
  - 安全
  - Python
tags:
  - orjson
  - meteorjson
  - JSON
  - Python
  - CVE
  - 供应链安全
---

# orjson 未修复漏洞：键缓存为何能改写字段，序列化为何会越界

12 月 8 日，CERT/CC 公开了 orjson 序列化路径中的两项堆越界写入；12 月 10 日，Trail of Bits 与 OpenAI 又联合披露了更完整的一组问题。风险不只在 `loads()` 读取恶意 JSON：如果攻击者能影响交给 `dumps()` 的 Python 列表、元组或 NumPy 数组，序列化本身也可能造成内存破坏。

截至披露时，最新的 orjson 3.13.0 没有上游修复版。Trail of Bits 对整体问题给出的警示范围包括整个 3.11.x、3.12.x、3.13.0，以及至少从 3.10.6 开始的版本，并明确提醒不要把降级当作补救。GitHub Security Advisory 针对键缓存问题把范围追溯到 2.0.10。各漏洞影响的精确版本并不完全相同，但对正在运行最新版本的应用，结论很简单：仅仅确认“已经升级到 3.13.0”并不能解除风险。

这次事件值得 Python 开发者马上检查，因为 orjson 常被放在 API、消息队列、缓存和模型服务的边界上。Trail of Bits 估算约有 3,000 个包直接依赖它、17,000 个包间接依赖它，每日下载约 800 万次；这些是披露方统计，不代表所有下载都对应独立生产部署。针对键缓存问题 CVE-2026-111182 和紧凑序列化器问题 CVE-2026-111186，公告均表示尚未发现其在野利用证据；其他问题的公开材料也未报告实际攻击案例。因此不能把“研究者演示了代码执行”写成“互联网正在大规模攻击”。

## JSON 库为什么会成为权限边界

JSON 看起来只是文本格式，解析后的对象却常常直接进入鉴权和业务判断：

```python
claims = loads(request_body)
if claims["admin"]:
    allow_sensitive_operation()
```

应用通常假设，输入中的键名和值经过解析后只会改变表示形式，不会改变语义。签名系统的假设更强：先对原始字节验证签名，再解析内容；只要签名正确，程序读到的字段也应该与被签名的字段一致。

orjson 的键缓存漏洞打破的正是这层对应关系。攻击者不需要伪造签名算法，而是设法让解析器把一个合法字节串里的键解释成另一个键。它像一间只看寄存柜号码、不再核对姓名的取件处：号码发生碰撞后，工作人员把前一位客人的标签贴到了后一件包裹上。

另一组问题发生在相反方向。`dumps()` 要把 Python 对象写入连续输出缓冲区，如果预留空间比最终文本短，而写入前又没有重新检查容量，程序就可能把字节写到缓冲区之外。此时错误不再局限于“返回了错误 JSON”，还可能破坏同一进程中的其他内存。

## 第一条链：哈希相同，不等于键名相同

短 JSON 键会在同一个进程内反复出现，例如 `id`、`name`、`status`。每次都创建新的 Python 字符串对象会有成本，因此 orjson 为常见键建立了缓存：先计算键的 64 位哈希，再用哈希寻找已经创建的 Python 对象。

使用非密码学哈希做缓存索引本身并不罕见。正确流程应当是：

1. 用哈希快速定位候选槽位；
2. 再比较缓存中的完整字符串与当前键；
3. 两者都相同才复用对象，否则按新键处理。

受影响实现缺少第二步。只要两个不同字符串得到同一哈希，解析器就会复用缓存里的旧键。键缓存又会跨多次 `loads()` 保留，因此污染不必在同一个 JSON 文档内完成：前一个请求放入一个敏感键，后一个请求提供与它碰撞的不同键，也可能读回前一个键名。

下面是对错误思路的简化示意，不是 orjson 源码，也不是可用于真实漏洞的碰撞生成器：

```python
# 示意：错误缓存只保存 hash -> key
key_cache = {}

def intern_key(incoming: str) -> str:
    digest = cheap_hash(incoming)
    if digest in key_cache:
        return key_cache[digest]       # 少了完整字符串比较
    key_cache[digest] = incoming
    return incoming
```

修复不能只是换一个“更难碰撞”的哈希。只要哈希空间有限，碰撞在数学上就一定存在；面向不可信输入时，更强的哈希只能增加构造成本，不能替代完整键比较。GitHub 公告指出，受影响版本在命中哈希后没有比较键字符串，这才是缓存投毒能够改变字段语义的关键。

这类问题对多请求 worker 尤其危险。一个长时间运行的 API 进程会连续解析不同用户的数据，持久缓存让请求之间出现原本不该存在的状态通道。线程池、进程池和容器并不会自动消除它；切换实现后仍应重启所有旧 worker，避免受影响扩展及其进程内缓存继续驻留。

## 第二条链：预留空间与真实输出长度脱节

CERT/CC 记录的 CVE-2026-120505 与 CVE-2026-120506 都发生在 `dumps()`，但触发条件不同。

第一类与深层嵌套数组有关。紧凑序列化器在写入数组结尾的 `]` 时依赖 `debug_assert!` 检查剩余空间。Rust 的 `debug_assert!` 在 release 构建中会被移除，所以开发测试里能阻止越界的检查，到了发布 wheel 中可能根本不存在。足够深的嵌套让连续闭括号超过预留空间，最终写出堆缓冲区边界。

第二类出现在启用 `OPT_SERIALIZE_NUMPY` 的 `float64` 数组路径。一个 `float64` 在内存中固定占 8 字节，它转换成 JSON 十进制文本时却可能需要最多 24 字节。受影响代码按二进制大小为每个元素预留 8 字节，又没有在逐元素写入前重新确认容量。把“内存宽度”当成“文本长度”，就像按身份证卡片的厚度给姓名地址预留纸张，遇到长文本必然不够。

Trail of Bits 还披露了紧凑序列化器在字符串之后写数字时的容量问题：前面的转义字符串可能吃掉为后续数字预留的空间，而 release 构建中的数字写入没有再次检查。GitHub 公告指出，该越界可导致进程崩溃或把较早请求的数据带入返回 JSON；在合适的堆布局下，后续使用受损对象还可能执行任意代码。Trail of Bits 则表示，两支研究团队都在测试中演示了代码执行。具体能否达到远程代码执行，仍取决于应用如何构造对象、内存布局、Python 版本、平台和进程权限。

这也说明“用 Rust 编写”不是自动安全证明。Rust 能阻止大量常规内存错误，但高性能 Python 扩展为了速度可能使用 FFI、裸指针和手工缓冲区；一旦进入 `unsafe` 边界，容量计算与生命周期仍必须由实现者证明正确。

## 哪些应用应该最先处理

不是每个安装了 orjson 的服务都具有相同暴露面。先看数据能否被外部影响，再看调用发生在哪里。

| 使用方式 | 主要风险 | 优先检查什么 |
| --- | --- | --- |
| `loads()` 直接解析 API、WebSocket、队列或 JWT 内容 | 键缓存碰撞可能改变字段语义，并跨请求持续 | 鉴权字段、路由字段、租户 ID、长驻 worker |
| `dumps()` 序列化用户可控制的列表或元组 | 紧凑序列化路径可能越界写入 | 对象深度、字符串与数字混合结构、进程权限 |
| `dumps(..., OPT_SERIALIZE_NUMPY)` 处理上传或模型输出 | NumPy 浮点数组路径可能低估文本空间 | 数组来源、dtype、形状、值域与资源限制 |
| 只处理编译期固定、完全受信的内部对象 | 立即可利用性相对较低 | 是否真能证明所有嵌套值都不受用户或下游系统影响 |
| 仅为间接依赖，业务代码没有主动 import | 风险取决于上游包怎样调用 | 反向依赖树、实际 import 路径与运行时调用点 |

“我们只序列化服务端对象”经常不够准确。ORM 模型可能包含用户提交字段，日志结构会嵌入请求参数，模型推理结果也可能带回由用户提示间接控制的数组或字符串。应沿数据流检查到每一个嵌套值，而不是只看最外层字典由谁创建。

## 先盘点依赖，再决定迁移路线

第一步是找出直接依赖、间接依赖和真实调用点。使用 uv 且已有锁文件时，可以反向查看依赖链：

```bash
uv tree --frozen --invert --package orjson
```

在普通虚拟环境中可以查看安装元数据；如果环境由 uv 创建且没有内置 pip，使用第二条：

```bash
python -m pip show orjson
uv pip show --python .venv/bin/python orjson
```

随后搜索源码、配置与动态导入：

```bash
rg -n '(^|[^A-Za-z0-9_])(import orjson|from orjson import|orjson\.)' .
```

盘点结果至少要回答四个问题：谁把 orjson 带进来、哪些代码调用 `loads`、哪些代码调用 `dumps`、调用时的数据是否可能受外部影响。只在 SBOM 中看到包名，还不能判断哪条漏洞路径可达；反过来，暂时没有直接 import 也不能证明间接依赖没有在运行时使用它。

当前可选路线各有代价：

| 路线 | 优点 | 必须验证的差异 |
| --- | --- | --- |
| Python 标准库 `json` | 随 Python 维护，长期依赖最少 | `dumps()` 返回 `str`；datetime、NumPy 等需适配器；输出空格、转义、异常与性能会变 |
| `jiter` 等其他解析路径 | 可与已有校验模型整合 | API 不是 orjson 的逐项替代，需重新定义输入输出契约 |
| 临时切到 `meteorjson` | 保持 orjson 3.13 API，迁移改动较小 | 它是临时分支，Trail of Bits 的维护承诺截至 2027-05-31；仍需测试 wheel、平台和完整调用面 |

Trail of Bits 建议能迁移时优先考虑标准库 `json` 或符合需求的其他实现；meteorjson 是给暂时依赖 orjson API 的项目争取迁移时间，不是已经确定长期治理归属的“官方继任者”。其 README 还提供 `meteorjson[orjson]` 可选依赖（extra），可把第三方依赖里的 `import orjson` 重定向到 meteorjson，但项目方明确列出了加载顺序、其他 import hook 和 API 兼容性等失败条件。兼容钩子适合短期验证，不能替代依赖方正式发布修正版。

## 我实际跑了一次无攻击载荷的兼容性检查

真实利用样例可能破坏解释器进程，也会把文章变成攻击手册，因此这里不运行碰撞字符串、深层数组或越界 PoC。更有用的第一步，是确认业务真正依赖了 orjson 的哪些行为。

我在 Python 3.12.16 的隔离环境中安装 orjson 3.13.0、meteorjson 3.13.0 和 NumPy 2.3.5，使用 datetime、Unicode 和 NumPy 数组做兼容性测试：

```bash
uv venv .venv
uv pip install --python .venv/bin/python \
  'orjson==3.13.0' 'meteorjson==3.13.0' 'numpy==2.3.5'
.venv/bin/python compat_check.py
```

`compat_check.py` 内容如下：

```python
from __future__ import annotations

import datetime as dt
import json

import meteorjson
import numpy as np
import orjson

payload = {
    "created_at": dt.datetime(2026, 12, 13, 8, 0),
    "labels": ["安全", "JSON"],
    "matrix": np.array([[1, 2], [3, 4]], dtype=np.int64),
    "active": True,
}

option = orjson.OPT_NAIVE_UTC | orjson.OPT_SERIALIZE_NUMPY | orjson.OPT_SORT_KEYS
meteor_option = (
    meteorjson.OPT_NAIVE_UTC
    | meteorjson.OPT_SERIALIZE_NUMPY
    | meteorjson.OPT_SORT_KEYS
)

orjson_bytes = orjson.dumps(payload, option=option)
meteorjson_bytes = meteorjson.dumps(payload, option=meteor_option)

assert isinstance(orjson_bytes, bytes)
assert isinstance(meteorjson_bytes, bytes)
assert orjson_bytes == meteorjson_bytes
assert orjson.loads(orjson_bytes) == meteorjson.loads(meteorjson_bytes)

try:
    json.dumps(payload)
except TypeError as exc:
    stdlib_result = f"TypeError: {exc}"
else:
    raise AssertionError("stdlib json unexpectedly accepted datetime and ndarray")

def stdlib_default(value: object) -> object:
    if isinstance(value, dt.datetime):
        if value.tzinfo is None:
            value = value.replace(tzinfo=dt.timezone.utc)
        return value.isoformat()
    if isinstance(value, np.ndarray):
        return value.tolist()
    raise TypeError(f"unsupported type: {type(value).__name__}")

stdlib_text = json.dumps(
    payload,
    default=stdlib_default,
    ensure_ascii=False,
    separators=(",", ":"),
    sort_keys=True,
)
assert json.loads(stdlib_text) == orjson.loads(orjson_bytes)

print("orjson:", orjson.__version__)
print("meteorjson:", meteorjson.__version__)
print("bytes_equal:", orjson_bytes == meteorjson_bytes)
print("encoded:", orjson_bytes.decode("utf-8"))
print("stdlib_without_adapter:", stdlib_result)
print(
    "stdlib_semantically_equal:",
    json.loads(stdlib_text) == orjson.loads(orjson_bytes),
)
```

实际输出为：

```text
orjson: 3.13.0
meteorjson: 3.13.0
bytes_equal: True
encoded: {"active":true,"created_at":"2026-12-13T08:00:00+00:00","labels":["安全","JSON"],"matrix":[[1,2],[3,4]]}
stdlib_without_adapter: TypeError: Object of type datetime is not JSON serializable
stdlib_semantically_equal: True
```

这次检查证明的范围很窄：在这一组类型和选项上，meteorjson 与 orjson 产生了相同字节；标准库加入明确适配器后，解码语义也相同。它没有证明所有 orjson 选项、异常类型、浮点格式、超大整数和边缘 Unicode 都兼容，更没有复现漏洞或验证修复的安全性。真正迁移时，应把项目自己的数据契约变成回归测试，而不是照搬这一组样例。

## 迁移测试不能只比较“能不能解析”

JSON 实现更换后，最容易漏掉的是接口外围行为。上线前至少覆盖这些维度：

- `dumps()` 返回 `bytes` 还是 `str`，HTTP 框架或消息客户端在哪一层编码；
- 无时区 datetime、带时区 datetime、日期和时间对象的格式；
- NumPy dtype、非连续数组、NaN/Infinity 与空数组；
- 非字符串键、排序、缩进、换行、Unicode 转义和大整数范围；
- 自定义 `default` 回调、dataclass、Enum、UUID 与 Fragment；
- 无效 UTF-8、重复键、超深嵌套与错误类型；
- 下游是否依赖字节级完全相同的输出，例如缓存键、签名或快照测试。

如果 JSON 输出进入签名，语义相同也不够：空格、键顺序或浮点表示变化都会改变签名字节。先固定 canonicalization 规则，再更换实现；不要把某个库偶然产生的字节格式当成长期协议，却从未写进测试。

发布时可采用影子比较：同一份受信测试数据同时走旧实现和候选实现，只记录结构化差异，不把两次结果都发送给用户。确认关键契约后再逐步切流。迁移完成还要重建镜像和锁文件、确认 wheel 来源、移除原包，并重启所有旧 worker；仅替换磁盘文件不能清除已经加载到进程中的扩展和键缓存。

## 现在不应该做什么

首先，不要降级到一个“看起来更老、更稳定”的 orjson。披露方明确表示旧版本也可能受影响，键缓存公告更把范围追溯到 2.0.10。没有经审计的安全版本号时，降级只会制造错误安全感。

其次，不要在生产环境运行公开 PoC 来“确认是否可利用”。堆越界可能让进程崩溃或破坏内存；缓存投毒测试也会污染长驻进程状态。验证应放在隔离、一次性的测试环境中，优先通过版本、调用路径和补丁差异判断暴露面。

最后，不要把 meteorjson 的 API 兼容理解成永久零成本替换。它的首个版本修复了输出缓冲区预留、碰撞键保留、分配失败处理和多项引用生命周期问题，也承诺兼容 orjson 3.13 API；但维护窗口明确截至 2027 年 5 月 31 日，之后是否移交尚未确定。短期切换后仍要安排长期路线。

orjson 事件最重要的教训，不是“高性能库都不安全”，也不是“Rust 不能保证安全”。真正的问题是：优化把本来无状态的文本转换变成了跨请求缓存，把长度估算变成了手工内存契约，而应用又把解析结果放在权限与数据边界上。性能优化一旦参与安全语义，就必须用完整相等性检查、容量不变量、模糊测试和明确威胁模型证明它不会改变输入含义。

对使用者而言，今天最实际的动作不是等待争论结束，而是找出依赖链和调用点，按数据可信度排优先级，用自己的契约测试比较替代方案，然后彻底重启旧进程。能长期迁移到更简单实现就迁移；确实依赖 orjson 3.13 API 时，可把 meteorjson 当成有截止日期的过渡桥，而不是终点。

## 原始资料

- [Trail of Bits / OpenAI：Unpatched critical vulnerabilities in orjson](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/)
- [CERT/CC VU#691395：orjson 堆缓冲区越界写入](https://www.kb.cert.org/vuls/id/691395/)
- [GitHub Advisory：CVE-2026-111182 键缓存碰撞](https://github.com/advisories/GHSA-8w9h-qcf8-jg86)
- [GitHub Advisory：CVE-2026-111186 紧凑序列化器越界](https://github.com/advisories/GHSA-gxwc-9pfr-x84p)
- [meteorjson 源码、迁移说明与维护窗口](https://github.com/trailofbits/meteorjson)
- [meteorjson 3.13.0 Changelog](https://github.com/trailofbits/meteorjson/blob/main/CHANGELOG.md#3130---2026-12-09)
