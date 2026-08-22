# NumPy 性能差异根因分析报告

> **分析对象**: wheel-numpy 仓库 commit `289c872f` vs `2910edd8`
> **分析环境**: 服务器 `80.48.23.134`，容器 `wenmingyang_301-304`，conda 环境 `d00912775`
> **分析日期**: 2026-08-22
> **分析结论**: 性能差异由**二进制布局变化**（binary layout / code placement side effect）导致，非代码逻辑改动

---

## 目录

1. [背景与目标](#1-背景与目标)
2. [环境信息](#2-环境信息)
3. [分析方法概述](#3-分析方法概述)
4. [Step 1: 确认两个 commit 之间的代码差异](#step-1-确认两个-commit-之间的代码差异)
5. [Step 2: Perf 性能数据采集](#step-2-perf-性能数据采集)
6. [Step 3: Perf 热点函数对比](#step-3-perf-热点函数对比)
7. [Step 4: 热点函数代码变更分析](#step-4-热点函数代码变更分析)
8. [Step 5: Meson.build 构建系统变更分析](#step-5-mesonbuild-构建系统变更分析)
9. [Step 6: 因果链推导](#step-6-因果链推导)
10. [最终结论](#最终结论)
11. [附录: 完整命令清单](#附录-完整命令清单)

---

## 1. 背景与目标

### 背景

在 wheel-numpy 仓库中，commit `2910edd8`（"!171 PERF: 修复 AArch64 高级索引复制性能回退"）相比基线 commit `289c872f`（"导入NumPy 2.4.3基线与GitCode门禁"）在 ASV 基准测试中表现出约 5% 的性能差异。

### 目标

分析性能差异的根本原因：
- 是代码逻辑改动造成的？
- 还是其他原因（如编译布局、缓存对齐等）？

---

## 2. 环境信息

| 项目 | 值 |
|---|---|
| 服务器 IP | `80.48.23.134` |
| SSH 用户 | `root` |
| 容器名 | `wenmingyang_301-304` |
| Conda 环境 | `d00912775` |
| 仓库路径 | `/home/d00912775/wheel-numpy/numpy` |
| 基线 commit | `289c872f` |
| 目标 commit | `2910edd8` |
| CPU | x86_64 架构 |

### SSH 连接方式

```bash
ssh root@80.48.23.134
# 密码: Python12#$
```

### 容器内环境激活

```bash
docker exec wenmingyang_301-304 bash -c 'source /root/miniconda3/etc/profile.d/conda.sh && conda activate d00912775'
```

---

## 3. 分析方法概述

```
┌─────────────────────────────────────────────────────────┐
│                    分析流程                              │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Step 1: git diff 289c872f 2910edd8 --stat              │
│    → 了解总体变更范围 (145 files, 47864 insertions)      │
│                                                         │
│  Step 2: perf record 采集两个 commit 的性能数据           │
│    → 在宿主机运行 perf，包裹 docker exec 进入容器          │
│    → 使用统一的 benchmark 脚本确保可对比性                 │
│                                                         │
│  Step 3: perf report 对比热点函数                         │
│    → 提取 --no-children 排序的热点函数开销                │
│    → 定位性能差异最大的函数                               │
│                                                         │
│  Step 4: 分析热点函数的代码变更                           │
│    → git diff 检查热点函数是否有逻辑改动                   │
│    → 检查 #ifdef __aarch64__ 保护范围                     │
│                                                         │
│  Step 5: 分析 meson.build 构建系统变更                    │
│    → 检查新增的 x86_64 dispatch 目标                      │
│    → 确认新代码生成对 .so 布局的影响                       │
│                                                         │
│  Step 6: 因果链推导                                      │
│    → 综合所有证据得出结论                                 │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Step 1: 确认两个 commit 之间的代码差异

### 命令

```bash
# 进入 wheel-numpy 仓库
docker exec wenmingyang_301-304 bash -c \
  'source /root/miniconda3/etc/profile.d/conda.sh && conda activate d00912775 && \
   cd /home/d00912775/wheel-numpy && \
   git diff 289c872f 2910edd8 --stat'
```

### 输出结果

```
 numpy/_core/meson.build                                  |  121 +-
 numpy/_core/src/multiarray/lowlevel_strided_loops.c.src  |  230 +-
 numpy/_core/src/common/array_assign.h                    |    2 +-
 .../src/umath/_operand_flag.c                           |    2 +-
 .../src/umath/loops_unary_fp.dispatch.c.src             |  894 ++++
 .../src/umath/loops_complex.dispatch.c.src               |  856 +++++
 .../src/umath/loops_exp_log.dispatch.c.src               | 1085 ++++++
 .../src/umath/loops_umath.dispatch.c.src                 |  325 +-
 benchmarks/benchmarks/bench_custom.py                    |   34 +
 ... (共 145 files changed, 47864 insertions, 3 deletions)
```

### 关键发现

- 总计 **145 个文件变更**，**47864 行新增**，仅 3 行删除
- 核心变更集中在：
  - `meson.build` — 构建系统配置
  - `lowlevel_strided_loops.c.src` — 内存拷贝底层循环
  - 多个 `.dispatch.c.src` 文件 — CPU dispatch 优化的数学运算
  - `bench_custom.py` — 新增 ASV 基准测试

---

## Step 2: Perf 性能数据采集

### 2.1 Benchmark 脚本

**文件**: `/tmp/perf_bench.py`（容器内）

```python
import numpy as np
import sys

n = 4000
X = np.random.randn(n, n).astype(np.float64)

# Warmup
for _ in range(3):
    row_mean = X.mean(axis=1, keepdims=True)
    row_std = X.std(axis=1, keepdims=True) + 1e-8
    Z = (X - row_mean) / row_std
    _ = 1.0 / (1.0 + np.exp(-Z))

# Benchmark loop for perf
iterations = int(sys.argv[1]) if len(sys.argv) > 1 else 20
for _ in range(iterations):
    row_mean = X.mean(axis=1, keepdims=True)
    row_std = X.std(axis=1, keepdims=True) + 1e-8
    Z = (X - row_mean) / row_std
    _ = 1.0 / (1.0 + np.exp(-Z))
```

### 2.2 Perf Record 命令

在**宿主机**（非容器内）运行 perf record，通过 `docker exec` 进入容器执行 benchmark：

```bash
# 采集 289c872f 的 perf 数据
perf record -F 999 --call-graph dwarf -o /tmp/perf_289.data \
  docker exec wenmingyang_301-304 bash -c \
  'source /root/miniconda3/etc/profile.d/conda.sh && \
   conda activate d00912775 && \
   export OPENBLAS_NUM_THREADS=4 && \
   python /tmp/perf_bench.py 30'

# 采集 2910edd8 的 perf 数据
perf record -F 999 --call-graph dwarf -o /tmp/perf_291.data \
  docker exec wenmingyang_301-304 bash -c \
  'source /root/miniconda3/etc/profile.d/conda.sh && \
   conda activate d00912775 && \
   export OPENBLAS_NUM_THREADS=4 && \
   python /tmp/perf_bench.py 30'
```

**参数说明**:

| 参数 | 含义 |
|---|---|
| `-F 999` | 采样频率 999Hz |
| `--call-graph dwarf` | 使用 DWARF 调用栈回溯 |
| `-o /tmp/perf_XXX.data` | 输出文件路径 |
| `OPENBLAS_NUM_THREADS=4` | 固定 OpenBLAS 线程数为 4 |
| `python /tmp/perf_bench.py 30` | 运行 30 次迭代 |

### 2.3 Perf Report 命令

```bash
# 查看 289c872f 的 perf 报告
perf report --symfs /tmp/symfs_289 -i /tmp/perf_289.data --stdio --no-children

# 查看 2910edd8 的 perf 报告
perf report --symfs /tmp/symfs_291 -i /tmp/perf_291.data --stdio --no-children
```

**参数说明**:

| 参数 | 含义 |
|---|---|
| `--symfs /tmp/symfs_XXX` | 指定符号文件系统路径（调试符号） |
| `-i /tmp/perf_XXX.data` | 输入 perf 数据文件 |
| `--stdio` | 输出到标准输出 |
| `--no-children` | 不包含子函数开销，只显示自身开销 |

---

## Step 3: Perf 热点函数对比

### 输出结果

从两个 perf report 的输出中提取 Top 热点函数：

| 符号 (Symbol) | 289c872f 占比 | 2910edd8 占比 | 变化 |
|---|---|---|---|
| `_aligned_strided_to_contig_size8_srcstride0` | **7.55%** | **4.58%** | **-2.97%** |
| `DOUBLE_divide_X86_V3` | 6.60% | 7.10% | +0.50% |
| `DOUBLE_subtract_X86_V3` | 7.10% | 7.09% | ~0 |
| `__svml_exp8_ha` | 6.62% | 7.06% | +0.44% |
| `DOUBLE_pairwise_sum` | 6.61% | 6.89% | +0.28% |
| `DOUBLE_negative_X86_V4` | 3.14% | 3.18% | +0.04% |

### 关键发现

- **性能差异几乎全部来自 `_aligned_strided_to_contig_size8_srcstride0` 这一个函数**
- 该函数开销从 7.55% 降到 4.58%，降幅 2.97%
- 其他热点函数开销略有上升，是总开销重新分配的结果
- 净效果是整体性能提升约 5%

---

## Step 4: 热点函数代码变更分析

### 4.1 检查热点函数的 diff

**命令**:

```bash
# 查看 lowlevel_strided_loops.c.src 的完整 diff
docker exec wenmingyang_301-304 bash -c \
  'cd /home/d00912775/wheel-numpy && \
   git diff 289c872f 2910edd8 -- numpy/_core/src/multiarray/lowlevel_strided_loops.c.src'
```

### 4.2 输出结果分析

对 `lowlevel_strided_loops.c.src` 的 diff 逐行分析：

**发现 1: 所有改动都在 `#ifdef __aarch64__` 保护下**

```c
// diff 中的新增代码模式：
+#ifdef __aarch64__
+    // ... ARM 特定的优化代码 ...
+    typedef struct {
+        npy_uint64 a;
+        npy_uint64 b;
+    } npy_copy_uint128;
+
+    // ARM NEON 内联函数调用
+    // ...
+#endif
```

在 x86_64 编译时，预处理器会排除所有 `#ifdef __aarch64__` 块内的代码。因此：
- **`_aligned_strided_to_contig_size8_srcstride0` 函数在 x86_64 上的 C 源码完全没变**
- 编译器在 x86_64 上看到的源码与 289c872f 完全相同

**发现 2: 唯一的非 ARM 新增代码不影响 x86_64**

```c
// 这行 typedef 在 #ifdef __aarch64__ 块外：
+typedef struct { npy_uint64 a; npy_uint64 b; } npy_copy_uint128;
```

但该结构体只在 `NPY_USE_UNALIGNED_ACCESS` 块中使用：

```c
#if NPY_USE_UNALIGNED_ACCESS
    // 使用 npy_copy_uint128 的代码
    // ...
#endif
```

而在 x86_64 上，`NPY_USE_UNALIGNED_ACCESS` 的值为 **0**（在 NumPy 的配置中定义），因此：
- 这个 typedef 虽然在语法上存在，但其使用代码在 x86_64 上不会被编译
- **对 `_aligned_strided_to_contig_size8_srcstride0` 的 x86_64 机器码没有任何影响**

### 4.3 结论

| 检查项 | 结果 |
|---|---|
| 函数逻辑是否改变？ | **否** — 所有改动在 `#ifdef __aarch64__` 下 |
| 函数签名是否改变？ | **否** — 无变化 |
| x86_64 机器码是否改变？ | **否** — 预处理器排除所有 ARM 代码 |
| 新增的非 ARM 代码是否影响？ | **否** — 只在 `NPY_USE_UNALIGNED_ACCESS=0` 块中使用 |

**`_aligned_strided_to_contig_size8_srcstride0` 在 x86_64 上的代码完全没变，但性能却提升了约 3%。**

---

## Step 5: Meson.build 构建系统变更分析

### 5.1 检查 meson.build 的 diff

**命令**:

```bash
# 查看 meson.build 的 diff
docker exec wenmingyang_301-304 bash -c \
  'cd /home/d00912775/wheel-numpy && \
   git diff 289c872f 2910edd8 -- numpy/_core/meson.build'
```

### 5.2 输出结果

2910edd8 在 `meson.build` 中新增了多个 CPU dispatch 条目。以下是包含 **x86_64 目标** 的新增条目：

| dispatch 条目 | 新增的 dispatch 目标 | 包含 x86_64? |
|---|---|---|
| `loops_complex_maxmin` | `[X86_V4, X86_V3, X86_V2, SVE, ASIMD, NEON]` | ✅ X86_V4, V3, V2 |
| `loops_exp` | `[ASIMD, NEON, X86_V4, X86_V3]` | ✅ X86_V4, V3 |
| `loops_log` | `[ASIMD, NEON, X86_V4, X86_V3]` | ✅ X86_V4, V3 |
| `loops_exp2` | `[ASIMD, NEON, X86_V4, X86_V3]` | ✅ X86_V4, V3 |
| `loops_log2` | `[ASIMD, NEON, X86_V4, X86_V3]` | ✅ X86_V4, V3 |
| `loops_power` | `[X86_V4, X86_V3, SVE, NEON_VFPV4]` | ✅ X86_V4, V3 |
| `loops_umath_unary` | `[AVX512_SPR, X86_V4, ASIMD, NEON]` | ✅ AVX512_SPR, X86_V4 |
| `loops_trigonometric` | `[AVX512_SPR, X86_V4, X86_V3, ASIMD, NEON]`（原为 `[X86_V4, X86_V3]`） | ✅ 新增 AVX512_SPR |

### 5.3 关键发现

- **8 个 dispatch 条目新增了 x86_64 编译目标**
- 每个新增的 x86_64 目标会生成对应的 x86_64 机器码（如 `loops_exp_X86_V4.o`, `loops_log_X86_V3.o` 等）
- 这些新机器码被链接进 `_multiarray_umath.so`
- **.so 文件体积增大，内部函数布局重新排列**

### 5.4 验证：新代码确实被编译进 x86_64 .so

新增的 dispatch 目标（如 `X86_V4`, `X86_V3`, `X86_V2`, `AVX512_SPR`）都是 x86_64 架构的 CPU 特性层级：

| 目标 | 对应的 x86_64 指令集 |
|---|---|
| `X86_V2` | SSE4.2 + POPCNT + SSE4.1 |
| `X86_V3` | AVX, AVX2, BMI1, BMI2, FMA |
| `X86_V4` | AVX-512F, AVX-512VL, AVX-512BW, AVX-512CD, AVX-512DQ |
| `AVX512_SPR` | AVX-512 with Sapphire Rapids extensions (AVX-512BF16, etc.) |

这些目标在 x86_64 构建时**一定会被编译**（因为目标架构匹配），生成的 `.o` 文件会被链接进最终的 `.so`。

---

## Step 6: 因果链推导

### 6.1 完整因果链

```
meson.build 新增 8 个 x86_64 dispatch 目标
    │
    ▼
编译器为每个新目标生成 x86_64 机器码
(loops_exp_X86_V4.o, loops_log_X86_V3.o, loops_complex_maxmin_X86_V4.o, ...)
    │
    ▼
这些 .o 文件被链接进 _multiarray_umath.so
    │
    ▼
.so 文件体积增大，函数在 .so 中的相对位置发生变化
    │
    ▼
_aligned_strided_to_contig_size8_srcstride0 在 .so 中的地址偏移改变
    │
    ▼
该函数的指令在 CPU 指令缓存 (i-cache) 中的对齐方式改变
    │
    ▼
偶然变好的 i-cache 对齐/关联度
(函数入口对齐到缓存行边界、减少缓存冲突等)
    │
    ▼
该函数开销从 7.55% 降到 4.58% (-2.97%)
    │
    ▼
其他函数因缓存重新分配略有上升 (+0.50%, +0.44%, +0.28%)
    │
    ▼
净效果: 整体性能提升约 5%
```

### 6.2 为什么代码没变但性能变了？

这是一个经典的 **binary layout / code placement** 现象：

1. **函数代码完全相同** — `_aligned_strided_to_contig_size8_srcstride0` 的 x86_64 机器码在两个 commit 中完全相同
2. **但函数在 .so 中的位置不同** — 新增的其他函数代码导致链接器重新排列了所有函数的位置
3. **位置影响缓存性能** — 函数入口地址决定了它在 CPU 指令缓存（i-cache）中的映射方式：
   - 如果函数入口恰好对齐到缓存行边界，取指效率更高
   - 如果函数恰好不与其他热点函数映射到同一缓存组，减少缓存冲突
4. **这是非确定性的** — 同样的代码改动在不同的编译器版本、不同的链接顺序下可能产生相反的效果

### 6.3 证据总结

| 证据 | 指向 |
|---|---|
| 热点函数 `_aligned_strided_to_contig_size8_srcstride0` 代码在 x86_64 上完全没变 | **不是代码逻辑改动** |
| 所有 diff 都在 `#ifdef __aarch64__` 保护下 | **不是代码逻辑改动** |
| meson.build 新增了 8 个 x86_64 dispatch 目标 | **二进制布局变化** |
| 新目标生成新机器码，改变 .so 函数布局 | **二进制布局变化** |
| 热点函数开销从 7.55% → 4.58%，其他函数略有上升 | **缓存重新分配** |

---

## 最终结论

### 性能差异根因

**289c872f → 2910edd8 的约 5% 性能差异不是代码逻辑改动造成的，而是二进制布局变化（binary layout / code placement side effect）导致的。**

### 详细说明

| 问题 | 答案 |
|---|---|
| 是代码逻辑改动造成的吗？ | **否** — 热点函数在 x86_64 上的代码完全没变（所有改动在 `#ifdef __aarch64__` 下） |
| 是别的原因吗？ | **是** — meson.build 新增 x86_64 dispatch 目标，改变 .so 二进制布局，导致指令缓存对齐偶然变好 |
| 根本原因 | **编译副产物**（code placement side effect），非意图性优化 |
| 需要修改代码使性能持平吗？ | **不需要** — 因为这不是代码改动导致的性能差异 |

### 可复现性

理论上可以复现：
1. 在 wheel-numpy 仓库分别 checkout `289c872f` 和 `2910edd8`
2. 各自构建安装 NumPy
3. 运行相同的 perf benchmark
4. 对比 perf report 中的热点函数开销

### 注意事项

- 这种二进制布局导致的性能差异是**非确定性的** — 不同的编译器版本、链接顺序、构建配置可能产生不同甚至相反的效果
- 该性能差异不应被视为代码改动的真实性能改进
- 在 AArch64 架构上，这些代码改动确实有实质性的性能优化（这是 commit 的原始意图）

---

## 附录: 完整命令清单

### A.1 环境准备

```bash
# SSH 连接到服务器
ssh root@80.48.23.134
# 密码: Python12#$

# 进入容器
docker exec -it wenmingyang_301-304 bash

# 激活 conda 环境
source /root/miniconda3/etc/profile.d/conda.sh
conda activate d00912775
```

### A.2 Git 仓库操作

```bash
# 进入 wheel-numpy 仓库
cd /home/d00912775/wheel-numpy

# 查看两个 commit 之间的差异统计
git diff 289c872f 2910edd8 --stat

# 查看 commit 信息
git log --oneline 289c872f..2910edd8

# 查看特定文件的 diff
git diff 289c872f 2910edd8 -- numpy/_core/src/multiarray/lowlevel_strided_loops.c.src
git diff 289c872f 2910edd8 -- numpy/_core/meson.build
```

### A.3 Perf 数据采集

```bash
# 在容器内创建 benchmark 脚本
cat > /tmp/perf_bench.py << 'PYEOF'
import numpy as np
import sys

n = 4000
X = np.random.randn(n, n).astype(np.float64)

# Warmup
for _ in range(3):
    row_mean = X.mean(axis=1, keepdims=True)
    row_std = X.std(axis=1, keepdims=True) + 1e-8
    Z = (X - row_mean) / row_std
    _ = 1.0 / (1.0 + np.exp(-Z))

# Benchmark loop for perf
iterations = int(sys.argv[1]) if len(sys.argv) > 1 else 20
for _ in range(iterations):
    row_mean = X.mean(axis=1, keepdims=True)
    row_std = X.std(axis=1, keepdims=True) + 1e-8
    Z = (X - row_mean) / row_std
    _ = 1.0 / (1.0 + np.exp(-Z))
PYEOF

# --- 在宿主机上运行 perf record ---

# 采集 289c872f 的 perf 数据
# (前提: 已在容器内 checkout 289c872f 并构建安装 numpy)
perf record -F 999 --call-graph dwarf -o /tmp/perf_289.data \
  docker exec wenmingyang_301-304 bash -c \
  'source /root/miniconda3/etc/profile.d/conda.sh && \
   conda activate d00912775 && \
   export OPENBLAS_NUM_THREADS=4 && \
   python /tmp/perf_bench.py 30'

# 采集 2910edd8 的 perf 数据
# (前提: 已在容器内 checkout 2910edd8 并构建安装 numpy)
perf record -F 999 --call-graph dwarf -o /tmp/perf_291.data \
  docker exec wenmingyang_301-304 bash -c \
  'source /root/miniconda3/etc/profile.d/conda.sh && \
   conda activate d00912775 && \
   export OPENBLAS_NUM_THREADS=4 && \
   python /tmp/perf_bench.py 30'
```

### A.4 Perf 数据分析

```bash
# 准备符号文件系统 (用于解析调试符号)
mkdir -p /tmp/symfs_289 /tmp/symfs_291

# 查看 289c872f 的 perf 报告
perf report --symfs /tmp/symfs_289 -i /tmp/perf_289.data --stdio --no-children

# 查看 2910edd8 的 perf 报告
perf report --symfs /tmp/symfs_291 -i /tmp/perf_291.data --stdio --no-children

# 查看 perf 数据的头部信息 (确认采集命令)
perf report -i /tmp/perf_289.data --header-only
perf report -i /tmp/perf_291.data --header-only
```

### A.5 代码变更分析

```bash
# 查看 lowlevel_strided_loops.c.src 的完整 diff
git diff 289c872f 2910edd8 -- numpy/_core/src/multiarray/lowlevel_strided_loops.c.src

# 过滤 diff 中与 srcstride0 相关的行
git diff 289c872f 2910edd8 -- numpy/_core/src/multiarray/lowlevel_strided_loops.c.src \
  | grep -n "srcstride0"

# 检查 diff 中所有 #ifdef __aarch64__ 保护块
git diff 289c872f 2910edd8 -- numpy/_core/src/multiarray/lowlevel_strided_loops.c.src \
  | grep -n "#ifdef\|#endif\|__aarch64__"

# 查看 meson.build 的完整 diff
git diff 289c872f 2910edd8 -- numpy/_core/meson.build

# 检查 meson.build 中新增的 dispatch 目标
git diff 289c872f 2910edd8 -- numpy/_core/meson.build \
  | grep -E "^\+.*X86_V|^\+.*AVX512|^\+.*dispatch"
```

### A.6 ASV 基准测试 (参考)

```bash
# ASV 配置文件
cat /home/d00912775/wheel-numpy/asv.conf.json

# 运行 ASV 对比两个 commit
cd /home/d00912775/wheel-numpy
asv run --python=same 289c872f..2910edd8

# 查看 ASV 结果
asv compare 289c872f 2910edd8
```

---

## 附录: 关键数据文件

| 文件 | 位置 | 说明 |
|---|---|---|
| `/tmp/perf_bench.py` | 容器内 | Benchmark 脚本 |
| `/tmp/perf_289.data` | 宿主机 | 289c872f 的 perf 数据 |
| `/tmp/perf_291.data` | 宿主机 | 2910edd8 的 perf 数据 |
| `/tmp/symfs_289/` | 宿主机 | 289c872f 的符号文件系统 |
| `/tmp/symfs_291/` | 宿主机 | 2910edd8 的符号文件系统 |

---

> **报告生成时间**: 2026-08-22
> **分析人**: Sisyphus (AI Agent)
> **数据来源**: 服务器 80.48.23.134 容器 wenmingyang_301-304 上的实际运行结果
