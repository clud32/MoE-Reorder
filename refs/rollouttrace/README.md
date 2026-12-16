# 历史来源与复现范围

[RolloutTrace](https://github.com/clud32/RolloutTrace/tree/c373c933c4591191e497030635d28bcff9d7288e) 在本地通过 CARD-018 交接 GPU 离线实验。源提交 `c373c933c4591191e497030635d28bcff9d7288e`。只读该提交中的三个目录。

| 路径 | 原文件数 | 用途 |
| --- | ---: | --- |
| [benchmarks/gpumode](https://github.com/clud32/RolloutTrace/tree/c373c933c4591191e497030635d28bcff9d7288e/benchmarks/gpumode) | 8 | 早期的直方图、排序与前缀和练习 |
| [benchmarks/leetgpu](https://github.com/clud32/RolloutTrace/tree/c373c933c4591191e497030635d28bcff9d7288e/benchmarks/leetgpu) | 46 | 直方图内核、计时与测试方法 |
| [refs/CARD-011](https://github.com/clud32/RolloutTrace/tree/c373c933c4591191e497030635d28bcff9d7288e/refs/CARD-011) | 8 | 当时的输入摘要、计时、参数和离线复算 |

两个历史脚本原来引用了未入库的临时目录。独立包只在副本内把两处路径切换到源提交自带的计划，另附复算入口和使用说明。原项目的 62 个受控文件保持原状。私有交接件保存在本机工作区，不构成新项目的构建依赖。

## 本地交接核对

2026-12-16 在 Windows、Python 3.11.9 与 NumPy 2.4.6 环境复核。交接包在本机 `.local/rollouttrace-018/` 保留，未纳入 Git。空目录解压后从包根运行 `python -I -B -X utf8 check_offline.py` 即可离线复算。

| 对象 | SHA-256 |
| --- | --- |
| infra-offline.zip，353,868 字节 | `8bfd8483d8931108c86dab076f72d42e3b52321c38a4b00457b1726f7797096b` |
| transfer-manifest.json | `084525acd857d6c604ec13128fbeb65e31e3d5cfb0a2bc02118d8f07db9216f2` |
| checks.txt | `a99509c12dee08b16c9c65f8d3a321dbceab17a1c56175ff1d2a05453a2b6a6e` |
| independent-check.json | `02c70893bcbb3138986bdcf9429d12ceb1366e7a1db84121ed525ec6c595855e` |

原样导出通过 7/9。交接包共 64 项，原 62 项中 60 项逐字节相同，两项各改一处参数路径，另加说明和统一检查入口。审计方两次从空目录复验均通过 9/9。缺失 B、C 末尾多空格、脚本同目录有错误 B 三项均在运行前退出 2。上述数据仅证明历史实验可以离线复算。

## 可继承与须重做的部分

可以复用的经验包括校验输入、保护输出、固定测量范围、反转比较顺序和保留逐轮计时。历史直方图的固定桶数不等于专家数，浮点前缀和不充当整数偏移，旧排序输出不能还原 token 的来源。旧的 GPU 计时、正确性结论、服务并发、任何榜单记录均不记为本项目的成果。

如需重查旧资料，按上述提交与目录单独导出。以导出根的 `refs/CARD-011/plan-B.json` 和 `plan-C.json` 替代 `bench_5090/summary.py` 与 `cuda_5090/test_offline.py` 各自对旧计划的路径引用。使用原始文件字节验证 SHA-256。新项目日常评测不包含这一步。

[返回新项目登记簿](../../authority/REGISTRY.md)
