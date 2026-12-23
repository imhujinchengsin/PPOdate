# TRON2A PPO 训练数据

本仓库保存种子 42 的 Stage 2 训练结果。使用 4096 个并行环境，从 Stage 1 的第 5000 代开始，训练至第 15000 代。第 5500 代结束 Critic 预热，此后更新策略。训练代码提交为 `74905c228ad2b0e45d2444f5e7c44f9a5ed282ae`。

## 文件

- [训练目录](logs/rsl_rl/wf_tron_2a_generator_ik_prior_terrain_ppo_baseline_step_ts_v2_supermimic/2026-12-21_16-31-43_ppo_baseline_stage2_s42) 保存 21 个模型、`readouts.json` 和全量 TensorBoard 记录。第 6490 代用于等样本量比较，第 15000 代为最终模型。
- [运行日志](logs/work/ppo_baseline) 包含完整训练日志、启动检查、测试结果、显存和 GPU 占用记录。
- [SHA256SUMS](SHA256SUMS) 包含全部数据文件的 SHA-256 校验值。

![PPO 训练曲线](logs/work/ppo_baseline/ppo42_curves.png)

## 查看和验证

在仓库根目录运行以下命令。TensorBoard 可直接读取全部 9 个分片。

```bash
sha256sum -c SHA256SUMS
tensorboard --logdir logs/rsl_rl
```

原始事件文件共 420,944,892 字节，按迭代边界无损拆分，每个分片小于 48 MiB。保留了 10,000 代的 4,585,918 条标量记录。需要原始单文件时，可在仓库根目录执行以下命令。合并结果放在独立目录，避免 TensorBoard 重复读取。

```bash
mkdir -p restored
event=events.out.tfevents.1797841933.RAISE-SDU.2896611.0
cat logs/rsl_rl/*/*_ppo_baseline_stage2_s42/"$event".part?? > "restored/$event"
echo "6113d29e1bbad86bd26edc36f04bd3b03ef8bbe5e105b42948944e02d6a10730  restored/$event" | sha256sum -c -
```
