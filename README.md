# MoE-Reorder

在单张 GPU 上，把混合专家模型（MoE）的输入按专家分组。专家收到的 token 数量不均时，怎样更快地把数据排好，让后续计算更早完成？

**当前进度**　已在本地独立立项。尚未测出 MoE 加速比，尚无平台排名。

[项目权威](authority/AUTHORITY.md)　·　[登记簿](authority/REGISTRY.md)　·　[同机对照方法](authority/EVALUATION.md)　·　[历史来源](refs/rollouttrace/README.md)

## 第一个对照

给定每个 token 选中的专家和对应权重。比较我们与 [NVIDIA Megatron Core 0.20.1](https://github.com/NVIDIA/Megatron-LM/blob/core_v0.20.1/megatron/core/inference/moe/permute.py#L336-L466) 将这些输入整理成连续分组的耗时。再用相同的专家权重、矩阵运算和结果合并方式，检查从分组到还原的总用时。

第一组采用 [Qwen3-30B-A3B](https://huggingface.co/Qwen/Qwen3-30B-A3B/blob/main/config.json) 的专家层维度。举例来说，128 个 token 各选 8 个专家，就有 1,024 条分配记录。样本由程序生成，不下载模型权重。

## 如何看结果

| 要回答的问题 | 证据 | 当前状态 |
| --- | --- | --- |
| 数据分给了正确的专家吗 | 逐条映射、权重、填充和还原检查 | 待测 |
| 分组优化让实际计算受益了吗 | 同卡同输入，分别报告分组和固定路由专家计算段的耗时 | 待测 |
| 外部评测结果如何 | 平台可复查的同题、同硬件、同规则记录 | 未提交 |

项目起于 RolloutTrace 的独立 GPU 实验。历史直方图数据只用于验证复现流程。新项目不依赖日志、故障调查服务、模型密钥或在线评测账户。
