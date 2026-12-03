# 训练时间、设备与效果 · 2026-12-03

[English](project-review-2026-12-03.md) · [简体中文](project-review-2026-12-03.zh-CN.md) · [返回清单](../README_zh-CN.md#社区项目)

先列官方实现，再按七个方向列出 46 个公开社区仓库。点项目名查看作者的实验记录，点日期查看核查分支的最新提交。设备、时间、数据和结果在同一行对应。作者只给出迭代数或环境步数时，训练时间栏保留其原始单位。

比较 BONES-SEED 成绩时，先看动作条数、目标回报，以及编译和评测是否计时。比较 LAFAN1 成绩时，还要看是首次达标、连续多个检查点达标，还是只评最终权重。训练动作、留出动作和真机演示各自回答不同问题。

## 官方 SuperMimic

| 项目与来源 | 训练时间 | 设备 | 数据集／任务 | 作者报告的效果 |
| --- | --- | --- | --- | --- |
| [HybridRobotics/supermimic](https://github.com/HybridRobotics/supermimic/blob/5fb92297ab4fe3d86629d9f0c635334791bb0d5f/README.md)<br>[main · 2026-11-21](https://github.com/HybridRobotics/supermimic/commit/5fb92297ab4fe3d86629d9f0c635334791bb0d5f) | 3 小时 / 9.8 小时 | 1 / 2 × H100 | BONES-SEED 的 129,514 条训练动作 | 分别有 25 / 0 条失败。 [官方结果](https://supermimic.github.io/#failures) |

## 复现、方法与训练框架

| 项目与来源 | 训练时间 | 设备 | 数据集／任务 | 作者报告的效果 |
| --- | --- | --- | --- | --- |
| [zita-ch/supermimic_vibed](https://github.com/zita-ch/supermimic_vibed/blob/2a26b2f8c4d616e16361a616fe659c7d4acdf317/README.md)<br>[main · 2026-11-11](https://github.com/zita-ch/supermimic_vibed/commit/2a26b2f8c4d616e16361a616fe659c7d4acdf317) | 训练 0.95 小时，计入评测共 1.05 小时 | 1× RTX PRO 6000 Blackwell | 40 条 LAFAN1 训练动作，共 2.45 小时 | 1 万次迭代时归一化回报 0.842，失败 0/40（单次运行） |
| [HorizonRobotics/HoloMotion](https://arxiv.org/html/2611.41643v1#S4)<br>[master · 2026-12-01](https://github.com/HorizonRobotics/HoloMotion/commit/ecbbf2d3cc1ceac9776416778658489907a73565) | v2.1 报告为 122.4 小时（979 GPU·小时） | 8× RTX 5090 | 10 个来源的 1,313,050 条 G1 动作，共 2,970.80 小时 | HumanTracker 留出集总体成功率 90.04%。作者正在准备公开 v2.1 训练代码。 |
| [CuboiLeo/SuperMimic-Reproduced](https://github.com/CuboiLeo/SuperMimic-Reproduced/blob/3602aed6a397b3202ac052d688d47300f443a3ea/docs/EXPERIMENTS.md)<br>[main · 2026-11-10](https://github.com/CuboiLeo/SuperMimic-Reproduced/commit/3602aed6a397b3202ac052d688d47300f443a3ea) | 7.1 小时 | 4× RTX 5090 | 129,943 条 BONES-SEED 训练动作 | 全库回报 0.930，失败 495 条。按名称排除 452 条后，回报 0.932，失败 145/129,491。 |
| [fuyichen0725/blinkmimic](https://github.com/fuyichen0725/blinkmimic/blob/d264658d6c9ce61fb52f9f0f8985a369f3ccc409/README.md)<br>[main · 2026-11-03](https://github.com/fuyichen0725/blinkmimic/commit/d264658d6c9ce61fb52f9f0f8985a369f3ccc409) | 平均 3.38 分钟达标 | 1× RTX 4090 | 40 条 LAFAN1 训练动作，3 个种子 | 连续 3 个检查点回报 ≥0.82 且失败 0/40。首次达到回报 0.82 用时 2.94 分钟。 |
| [Motphys/Uni-SuperMimic](https://github.com/Motphys/Uni-SuperMimic/blob/18ac412290b6e5e9cb599187fa740c2229ccf1cf/README.md)<br>[main · 2026-12-02](https://github.com/Motphys/Uni-SuperMimic/commit/18ac412290b6e5e9cb599187fa740c2229ccf1cf) | 15.1 / 13.8 分钟（8,000 次迭代，扣除一次性编译） | 1× RTX 4090 / 1× RTX 5090 | 129,487 条 BONES-SEED 训练动作，全库评测 | 每款 GPU 各 3 个种子的均值，回报依次为 0.9313 / 0.9300，失败 230 / 213 条。 |
| [Huy-Quang-Dao/instantTrack](https://github.com/Huy-Quang-Dao/instantTrack/blob/5aab1bca1b31f2b8ba43cab6707210d665a96092/README.md)<br>[main · 2026-11-24](https://github.com/Huy-Quang-Dao/instantTrack/commit/5aab1bca1b31f2b8ba43cab6707210d665a96092) | v1.4 平均 2.74 分钟达标 | 1× RTX 5090 | 40 条 LAFAN1 训练动作，15 个配对种子 | 连续 3 个检查点回报 ≥0.82 且失败 0/40。v1.3 为 3.09 分钟，配对检验 p=0.10。 |
| [lzyang2000/morphmimic](https://github.com/lzyang2000/morphmimic/blob/770394b4a0cad9effbf807a6c03435d1699733d0/README.md)<br>[main · 2026-10-30](https://github.com/lzyang2000/morphmimic/commit/770394b4a0cad9effbf807a6c03435d1699733d0) | 6 万次迭代，未披露耗时 | 3 张 NVIDIA GPU，每种机型一张，型号未披露 | 筛选后的 BONES-SEED 共 129,398 条、262.8 小时，重定向到三种机型 | 同一 ONNX 策略在真实 G1 和仿真 X2 Ultra/T2 上演示，未报告整体跟踪分数。 |
| [nico-bohlinger/xmimic](https://github.com/nico-bohlinger/xmimic/blob/2616fce7b26d49153d042f962a7d80ee3ae11ab1/README.md)<br>[main · 2026-11-18](https://github.com/nico-bohlinger/xmimic/commit/2616fce7b26d49153d042f962a7d80ee3ae11ab1) | 0.86 / 2.47 分钟（不含编译） | 4× / 1× H100 NVL | 40 条 LAFAN1 训练动作 | 连续 3 个检查点回报 ≥0.82 且失败 0/40。四卡取 4 次运行均值，单卡取 8 次。 |
| [MetaCircleAI/supermimic-speedrun](https://github.com/MetaCircleAI/supermimic-speedrun/blob/3a4d1e1ed6bd68962f2797ac9f6c67d93beb1a87/records/2026-11-26_joint_muon/README.md)<br>[main · 2026-11-26](https://github.com/MetaCircleAI/supermimic-speedrun/commit/3a4d1e1ed6bd68962f2797ac9f6c67d93beb1a87) | 16.08 分钟 | 1 × H100 80 GB | BONES-SEED · 129,487 条 G1 训练动作 | 最终检查点平均回报 0.93930，590 条失败，单种子。 |
| [jyl681/blinkmimic2](https://github.com/jyl681/blinkmimic2/blob/c6a3f27a78e8e068a597aa44548e9a5c5d44a16d/README.md)<br>[main · 2026-11-19](https://github.com/jyl681/blinkmimic2/commit/c6a3f27a78e8e068a597aa44548e9a5c5d44a16d) | 15.5 分钟，含启动和编译 | 1× RTX 4090 | G1，129,491 段 BONES-SEED 训练动作 | 仿真整段评测，3 个种子平均回报 0.946、失败 17 段。 |
| [Shimingyi/allmimic](https://github.com/Shimingyi/allmimic/blob/cb334ff674b2f57248f33f8c21b7fb526fbdf8cc/README.md)<br>[main · 2026-10-25](https://github.com/Shimingyi/allmimic/commit/cb334ff674b2f57248f33f8c21b7fb526fbdf8cc) | 从零训练 6.6 小时 | 2× RTX 4090 | BONES-SEED 完整训练划分，评测困难训练动作整段与留出动作 10 秒片段 | 306/306 条困难训练动作全部完成，BONES-SEED 留出内容片段成功率 100.0%，回报 0.884。 |
| [Hxxxz0/ScaleBFM_Plus](https://github.com/Hxxxz0/ScaleBFM_Plus/blob/65e4d524bd31fdc4284ba8c6e624fb0b0127da03/ScaleTrack/README.md)<br>[main · 2026-10-25](https://github.com/Hxxxz0/ScaleBFM_Plus/commit/65e4d524bd31fdc4284ba8c6e624fb0b0127da03) | 8.3 小时 | 16× RTX 5090 | BONES-SEED、any4hdmi、LAFAN1 混合训练，共 13.8 万条、309 小时 | 2,575 条留出动作成功率 99.5%，其中动态测试集完成 376/386 条。 |
| [btx0424/rethinking-supermimic](https://github.com/btx0424/rethinking-supermimic/blob/c7a2c22846ee6010cedec9d3cc14820a4ac84ee5/README.md)<br>[main · 2026-11-13](https://github.com/btx0424/rethinking-supermimic/commit/c7a2c22846ee6010cedec9d3cc14820a4ac84ee5) | 未报告 | CUDA GPU，型号未报告 | G1，40 段 50 Hz LAFAN 动作 | 显式、隐式世界模型共用同一任务，作者尚未公布两者的跟踪分数。 |
| [Renforce-Dynamics/trackerlab-supermimic](https://github.com/Renforce-Dynamics/trackerlab-supermimic/blob/5d1af044f1943b7f6347f14ea1d1f9dd1a58a458/README.md)<br>[main · 2026-11-13](https://github.com/Renforce-Dynamics/trackerlab-supermimic/commit/5d1af044f1943b7f6347f14ea1d1f9dd1a58a458) | 2,000 轮用时 23.71 分钟，32,000 轮用时未报告 | 1× RTX PRO 6000 Blackwell（2,000 轮） | G1，40 段 LAFAN1 训练动作，PhysX | 2,000 轮回报 0.5416，失败 12/40；父项目 32,000 轮权重回报 0.8695，失败 0/40。 |
| [JackMin7/supermimic_whole_body_tracking](https://github.com/JackMin7/supermimic_whole_body_tracking/blob/553a7d32dc5fc00cbe6de5ee46479af2fcceeda8/docs/EXPERIMENTS.md)<br>[main · 2026-10-22](https://github.com/JackMin7/supermimic_whole_body_tracking/commit/553a7d32dc5fc00cbe6de5ee46479af2fcceeda8) | 两种方法各 1 小时 | 共享 1 张 GPU，型号未报告 | G1 固定站姿，1 个训练种子 | 20 秒和 60 秒评测，MBRL 均完成 32/32；PPO 分别完成 12/32 和 16/32。 |
| [Breezewrf/supermimic_mjlab](https://github.com/Breezewrf/supermimic_mjlab/blob/9e65cb0a7db44e95e17ad02daf19de94cdc4d740/README.md#bones-seed-checkpoint-and-evaluation)<br>[main · 2026-11-24](https://github.com/Breezewrf/supermimic_mjlab/commit/9e65cb0a7db44e95e17ad02daf19de94cdc4d740) | 训练 4 小时 18 分钟，另用 1 小时 45 分钟评测 | 1× RTX 6000 Ada | G1，筛选后 128,961 段 BONES-SEED 训练动作 | 10,000 轮后完成 128,728 段（99.82%），归一化回报 0.9212。 |
| [dhmbb2/supermimic_vibe](https://github.com/dhmbb2/supermimic_vibe/blob/d0934d069207ee745be8489d9631a8314c94c1f3/README.md)<br>[main · 2026-10-28](https://github.com/dhmbb2/supermimic_vibe/commit/d0934d069207ee745be8489d9631a8314c94c1f3) | LAFAN1 用时 1.34 / 11.4 小时，BONES 用时 14.4 小时，均不含评测 | 1× RTX A6000 | G1，40 段 LAFAN1／128,904 段 BONES-SEED 训练动作 | LAFAN1 在 1.34 小时回报 0.833，11.4 小时达 0.947、失败 0/40；BONES 用半数环境无噪声采样，回报 0.923、失败 45 段。 |
| [Alchedata/supermimic-locomujoco](https://github.com/Alchedata/supermimic-locomujoco/blob/de9f39191b9e8b87ff1afd2b0129dd93d4795e8c/README.md)<br>[main · 2026-10-26](https://github.com/Alchedata/supermimic-locomujoco/commit/de9f39191b9e8b87ff1afd2b0129dd93d4795e8c) | 5,000 轮；加速版 Euler 每轮 2.35–2.44 秒 | NVIDIA L40S（计时实现） | H1，40 段 LAFAN1，每个种子评测 160 个初始状态 | 3 个种子合计，在 Euler 模型上加入抗饱和正则后，失败从 15/480 降至 1/480。 |
| [OMEGA-i/SuperMimicKit](https://github.com/OMEGA-i/SuperMimicKit/blob/85339ce9c081a49e174ff8fc027a506e505dbd87/pretrained/courses-20261107/README.md)<br>[main · 2026-11-07](https://github.com/OMEGA-i/SuperMimicKit/commit/85339ce9c081a49e174ff8fc027a506e505dbd87) | G1 课程 c 入选权重为 45,000 轮，耗时未报告 | 单 GPU 配置，型号未报告 | G1 先训 LaFAN 再训 BONES-SEED，在三个数据集留出集评测 | BONES 回报 0.87214，失败 27/13,023；LaFAN 失败 6/8，GRAIL 失败 1,437/2,079。 |
| [chu-fa/isaaclab-supermimic](https://github.com/chu-fa/isaaclab-supermimic/blob/d350e4378c6dc08a3f2a1d35d47b45d83db0e081/README.md)<br>[main · 2026-10-25](https://github.com/chu-fa/isaaclab-supermimic/commit/d350e4378c6dc08a3f2a1d35d47b45d83db0e081) | 实测用时未报告 | 单 GPU 示例，型号未报告 | 智元 A3，重定向的 Ubisoft LAFAN1 | Isaac Lab 演示每段从参考状态重新开始，尚未公布完整动作定量评测。 |
| [rzc156/supermimic-rtx5080](https://github.com/rzc156/supermimic-rtx5080/blob/c87455717c626c45fecd7c178d2ebb066429c3b1/README.md)<br>[main · 2026-11-01](https://github.com/rzc156/supermimic-rtx5080/commit/c87455717c626c45fecd7c178d2ebb066429c3b1) | 2.7 小时 | 1× RTX 5080 16 GB | G1，40 段 LAFAN1 训练动作，1 个训练种子 | 40,000 轮权重整段评测平均回报 0.8515，失败 2/40。使用额外的锚点观测。 |

## 感知、地形与四足任务

| 项目与来源 | 训练时间 | 设备 | 数据集／任务 | 作者报告的效果 |
| --- | --- | --- | --- | --- |
| [project-instinct/InstinctMJ](https://github.com/project-instinct/InstinctMJ/blob/03563ee02665f327425106372264070315673748/src/instinct_mj/rl/supermimic/README.md)<br>[supermimic · 2026-10-30](https://github.com/project-instinct/InstinctMJ/commit/03563ee02665f327425106372264070315673748) | Render 约 2.7 小时，8,000 轮 | 1× RTX 3090 | G1，10 段地形跟踪动作，1 个训练种子 | Render 成功率 94.9%（3 × 256 个评测环境），Latent 为 96.9%（128 个评测环境）。 |
| [leggedrobotics/terrain-grounded-imagination](https://github.com/leggedrobotics/terrain-grounded-imagination/blob/ac75a3233f4fcdffb9d677be9d7284fb801a7619/README.md)<br>[main · 2026-12-01](https://github.com/leggedrobotics/terrain-grounded-imagination/commit/ac75a3233f4fcdffb9d677be9d7284fb801a7619) | 2.5D G1 约 7.5 小时，3D G1 12.1 小时，3D ANYmal-D 约 5.6 小时 | 依次为单张 RTX PRO 6000、RTX 5080 16 GB、RTX PRO 6000 | 仿真地形与运动指令；2.5D G1 测 13 类地形，其中 5 类在训练时留出 | 2.5D G1 在 Newton 的 5 种子平均成功率 91.8%；3D G1 无推扰 2,048 回合成功率 99.7%；ANYmal-D 的 5 种子平均成功率 91.0%。 |
| [Zhengtianjin/go2-supermimic](https://github.com/Zhengtianjin/go2-supermimic/blob/d9eee9b3f248e5300e636c433255db2c1c3e086a/README.md)<br>[main · 2026-10-26](https://github.com/Zhengtianjin/go2-supermimic/commit/d9eee9b3f248e5300e636c433255db2c1c3e086a) | 完整训练用时未报告 | CUDA GPU，训练型号未报告 | Go2 仿真追踪与避障，平地和多种地形 | 发布三套策略。最难地形约每分钟摔倒 0.6 次，约每十根低杆撞到一根。 |
| [yhx1203/supermimic_parkour](https://github.com/yhx1203/supermimic_parkour/blob/f398519453a25b3f10722626b7356266d8b7f875/README.md)<br>[main · 2026-10-26](https://github.com/yhx1203/supermimic_parkour/commit/f398519453a25b3f10722626b7356266d8b7f875) | 略多于 4 小时 | 1 张 GPU，型号未报告 | G1，PHP Parkour 的 5 种动作技能 | 已发布策略在仿真演示中越过 130 cm 障碍；作者未给出多回合成功率。 |
| [nico-bohlinger/xsoma](https://github.com/nico-bohlinger/xsoma/blob/411e62971c1f42367fb97b0c083830da476594ef/README.md)<br>[main · 2026-11-18](https://github.com/nico-bohlinger/xsoma/commit/411e62971c1f42367fb97b0c083830da476594ef) | 0.77 / 2.50 分钟，不含启动和编译 | 4× / 1× H100 | G1，Holosoma 粗糙地形上的速度指令 | 连续 3 个检查点线速度跟踪 ≥0.95、偏航跟踪 ≥0.8；四卡 8 次、单卡 5 次训练。 |
| [mode1223345/SuperMimic-perceptive](https://github.com/mode1223345/SuperMimic-perceptive/blob/3d38bacbaf5bee7e782bdada6a6da678264d0bfa/Progress.md)<br>[main · 2026-10-24](https://github.com/mode1223345/SuperMimic-perceptive/commit/3d38bacbaf5bee7e782bdada6a6da678264d0bfa) | 高度图编码器预训练 111.78 秒；策略训练用时未报告 | 本次预训练的 GPU 型号未报告 | 合成高度图、平地与台阶地形、G1 跟踪 | 留出几何的重建均方根误差 12.16 mm，控制效果对照尚未公布最终数据。 |

## 操作与灵巧手

| 项目与来源 | 训练时间 | 设备 | 数据集／任务 | 作者报告的效果 |
| --- | --- | --- | --- | --- |
| [CumulusAlpha/Dex-Supermimic](https://github.com/CumulusAlpha/Dex-Supermimic/blob/2becb7380fed86171056f9bf4338b2a6a0c14b01/README.md)<br>[main · 2026-10-30](https://github.com/CumulusAlpha/Dex-Supermimic/commit/2becb7380fed86171056f9bf4338b2a6a0c14b01) | 各检查点 8,000 次迭代 | 训练卡型号未披露 | 仿真中 Wuji Hand 1/2 转方块，Hand 2 跟踪转笔参考轨迹 | 发布 3 个策略及仿真回放 |
| [emoPointer/supermimic_manipulation](https://github.com/emoPointer/supermimic_manipulation/blob/eda7da480c6d92a68cc41c9628b7efdae08cae23/README.md)<br>[main · 2026-10-30](https://github.com/emoPointer/supermimic_manipulation/commit/eda7da480c6d92a68cc41c9628b7efdae08cae23) | 1.8 / 1.9 / 2.8 / 10.5 / 3.4 小时 | 1 张共享 A100 80 GB | ARX5 柠檬、装箱、挂杯、螺母插入、关抽屉；留出初始状态 | 各起始阶段汇总成功率依次为 100.0%、94.9%、96.9%、95.0%、90.2% |
| [Msornerrrr/in-hand-rotation-mjlab](https://github.com/Msornerrrr/in-hand-rotation-mjlab/blob/0ab03eb2244b4a1a020d94ef38a4823bb9e15ba0/README.md)<br>[main · 2026-10-28](https://github.com/Msornerrrr/in-hand-rotation-mjlab/commit/0ab03eb2244b4a1a020d94ef38a4823bb9e15ba0) | 25 分钟达到 PPO 水平，最终 2.5 小时 | 1 张 RTX 4090 | 仿真 LEAP Hand 掌心向上旋转方块 | 1,800 万环境步达到约 0.26 奖励/秒，最终 0.292；PPO 训练 7.4 小时为 0.261 |
| [shuayyy/humanoid-amp-ppo](https://github.com/shuayyy/humanoid-amp-ppo/blob/681874bab20273ba9211cb92d5ff108900ce3490/docs/supermimic/RESULTS.md)<br>[master · 2026-11-24](https://github.com/shuayyy/humanoid-amp-ppo/commit/ad993cd8ae8c5e33e7a857e67aa7bf4bf40125cb) | 3,100 万环境步达标 | 1 张 L40S 48 GB | G1 抬箱，每次评测 64 个随机化仿真回合，使用干净观测 | 两个 u50 种子在 3,100 万步均达到 100% 抬箱成功率 |
| [Mingrui-Yu/sharpa_rl_unilab](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/1947dba09f13ef0c8cff07599c78e474e492089b/README.md)<br>[main · 2026-11-06](https://github.com/Mingrui-Yu/sharpa_rl_unilab/commit/1947dba09f13ef0c8cff07599c78e474e492089b) | 686 秒（3,000 次迭代） | 1 张 RTX 4090 | Sharpa 转圆柱，240 个固定场景各 20 秒 | 单阶段策略回报 43.59，转速 0.671 rad/s，掉落率 2.08% |

## 肌肉驱动、交互与诊断

| 项目与来源 | 训练时间 | 设备 | 数据集／任务 | 作者报告的效果 |
| --- | --- | --- | --- | --- |
| [kaibohex/muscle-supermimic](https://github.com/kaibohex/muscle-supermimic/blob/d629c12fa18fafaa53cce051408e44c922f56bd7/README.md#fast-training)<br>[master · 2026-11-26](https://github.com/kaibohex/muscle-supermimic/commit/d629c12fa18fafaa53cce051408e44c922f56bd7) | 6.3 ± 0.1 分钟达到回报 0.83（3 个种子，编译缓存已预热） | 1 张 RTX 5090 | MS-Human-700，KIT 训练 972 段、留出 108 段 | 20 分钟策略回报 0.936，平均关节位置误差 18.2 mm；推理时额外优化动作后为 0.965 / 13.5 mm |
| [liudi159/supermimic-backflip-5090](https://github.com/liudi159/supermimic-backflip-5090/blob/5b313d75e804cdd2ff1ce9bdcfa899a98eca856b/README.md)<br>[main · 2026-10-25](https://github.com/liudi159/supermimic-backflip-5090/commit/5b313d75e804cdd2ff1ce9bdcfa899a98eca856b) | 训练约 93.1 分钟 | 1 张 RTX 5090 32 GB | G1 单个后空翻，单个种子 | V14 旋转 360.2° 并站稳。首次评测有 1 帧非脚部穿透，严格验收失败；一次复评通过 |

## 机器人移植与重定向

| 项目与来源 | 训练时间 | 设备 | 数据集／任务 | 作者报告的效果 |
| --- | --- | --- | --- | --- |
| [Houserz/supermimic-quadruped](https://github.com/Houserz/supermimic-quadruped/blob/46a81c248f4eff8eb595e63ac2d3d84d1e30e444/README.md)<br>[main · 2026-10-31](https://github.com/Houserz/supermimic-quadruped/commit/46a81c248f4eff8eb595e63ac2d3d84d1e30e444) | 4.6 小时（5 万次迭代） | 1 张 H200 | 665 段四足动作含镜像，训练 307、困难训练 270、留出 88 | 三组均无失败，平均回报分别为 0.937 / 0.854 / 0.891 |
| [RadiantForever/supermimic_wheelbipe](https://github.com/RadiantForever/supermimic_wheelbipe/blob/0bf3456299a9f754289da58dce6c97c46afd3f03/README.md)<br>[main · 2026-10-28](https://github.com/RadiantForever/supermimic_wheelbipe/commit/0bf3456299a9f754289da58dce6c97c46afd3f03) | 多段续训累计 3.72 小时 | 1 张 RTX 4090 | wheelbipe V14_2 的 16 个仿真速度指令 | 统一策略 0/16 摔倒，回报 0.983；训练早期回放使用 PPO 教师 |
| [panhainan2020/SuperMimic-MuJoCo](https://github.com/panhainan2020/SuperMimic-MuJoCo/blob/ac2a70f65a82db8e06b929614f47924068978d96/README.md)<br>[main · 2026-11-01](https://github.com/panhainan2020/SuperMimic-MuJoCo/commit/ac2a70f65a82db8e06b929614f47924068978d96) | 9.8 万次迭代 | 训练卡型号未披露 | 训练 40 段 G1 LAFAN1，测试 3,573 段未见 100STYLE | 同一策略分别完成 40/40 和 3,569/3,573，回报 0.8713 和 0.8045 |
| [tianshuwu/supermimic-retargeted](https://github.com/tianshuwu/supermimic-retargeted/blob/ff69a0e5305126eb5b80b323bcd815805bc3df4e/docs/EXPERIMENTS.md)<br>[main · 2026-10-23](https://github.com/tianshuwu/supermimic-retargeted/commit/ff69a0e5305126eb5b80b323bcd815805bc3df4e) | 含续训的检查点计数 4.9 万至 5.7 万次 | 每种本体 2 张 RTX 6000D | G1 / X2 / A3 各有 1,965 / 1,976 / 9,951 段 BONES 加 40 段 LAFAN1，验证各 198 段 | 验证失败 1 / 0 / 1；验证集参与选模，X2 结果早于手腕修正 |
| [liuskywalkerjskd/supermimic_oli](https://github.com/liuskywalkerjskd/supermimic_oli/blob/2dc90d90e89fb2e097e985c84c8b99a77708fa5f/README.md)<br>[main · 2026-10-23](https://github.com/liuskywalkerjskd/supermimic_oli/commit/2dc90d90e89fb2e097e985c84c8b99a77708fa5f) | 2.20 小时（1.8 万次迭代） | 1 张 RTX 4090 24 GB | LimX Oli 的 40 段重定向 LAFAN1 训练动作 | 完成 36/40，平均回报 0.6783 |
| [wenconggan/SuperMimic_e1](https://github.com/wenconggan/SuperMimic_e1/blob/d5fbe8f219c438b84633130652c5e6e74beff628/docs/results/train_log_168000.csv)<br>[main · 2026-10-26](https://github.com/wenconggan/SuperMimic_e1/commit/d5fbe8f219c438b84633130652c5e6e74beff628) | 21.17 小时（16.4 万次迭代，训练日志） | 训练卡型号未披露 | 重定向至 DroidUp E1 的 40 段 LAFAN1 训练动作 | Isaac Lab 完成 40/40，回报 0.8559；16.8 万次模型在原生 MuJoCo 完成 10/10 个 8 秒抽样片段 [评测记录](https://github.com/wenconggan/SuperMimic_e1/blob/d5fbe8f219c438b84633130652c5e6e74beff628/README.md) |
| [WXyuany/supermimic-m5](https://github.com/WXyuany/supermimic-m5/blob/42451591718e1a9a5ec601366997f47c0ad180a3/docs/REPRODUCIBILITY.md)<br>[main · 2026-10-25](https://github.com/WXyuany/supermimic-m5/commit/42451591718e1a9a5ec601366997f47c0ad180a3) | 约 5.2 小时（1.7 + 3.5 小时） | Apple M5，24 GB，CPU 仿真 / MPS 学习 | 40 段 LAFAN1 训练动作 | 2.1 万次策略回报 0.7081，完成 25/40（新环境复核为 26/40），单个种子 |
| [xiaohu97/Bumi-imitation-learning-supermimic](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/blob/5b26bc910ef76fdb9422433b9ea6d63fbee08323/README.md)<br>[main · 2026-11-14](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/commit/5b26bc910ef76fdb9422433b9ea6d63fbee08323) | 4 万次迭代 | 训练卡型号未披露 | 40 段 LAFAN1 训练，另有 1 段 74.6 秒留出串舞 | Isaac Lab 训练动作 40/40，回报 0.816；留出样例 0 跌倒，回报 0.7915 |

## 真机部署与 Sim2Real

| 项目与来源 | 训练时间 | 设备 | 数据集／任务 | 作者报告的效果 |
| --- | --- | --- | --- | --- |
| [NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real](https://github.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real/blob/f8f60d7bbdba68468c050ef100af02d752ca238e/docs/REAL_ROBOT_LEAN35KFS.md)<br>[main · 2026-10-27](https://github.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real/commit/f8f60d7bbdba68468c050ef100af02d752ca238e) | 微调后的 35.5 万次检查点 | 真机 G1 评测，训练卡型号未披露 | v1.1 单段自定义舞蹈，87 个真机复位状态 | 同一策略在安全绳松弛时两次完成约 22 秒的舞蹈 |
| [KyrieYoung926/supermimic_deploy](https://github.com/KyrieYoung926/supermimic_deploy/blob/7e63e3bbd5150d55afbdece28278781800f3ed21/README.md)<br>[main · 2026-10-23](https://github.com/KyrieYoung926/supermimic_deploy/commit/7e63e3bbd5150d55afbdece28278781800f3ed21) | 部署项目 | 宇树 G1、MuJoCo | 40 段重定向至 G1 的 LAFAN1 参考动作，预训练 ONNX 策略 | 公开真机与仿真回放 |

## 方法借鉴与探索

| 项目与来源 | 训练时间 | 设备 | 数据集／任务 | 作者报告的效果 |
| --- | --- | --- | --- | --- |
| [swaggyliu/FlatWorld](https://github.com/swaggyliu/FlatWorld/blob/54739553733b832830b40ae02e330d84dcb0be3f/supermimic2d/README.md)<br>[main · 2026-11-23](https://github.com/swaggyliu/FlatWorld/commit/54739553733b832830b40ae02e330d84dcb0be3f) | 未披露 | 未披露 | 8 个程序生成的类 LAFAN 二维动作 | 带根部辅助的八关节角色在仿真中跟踪参考轨迹，提供分技能视频和 33 秒合辑 |
| [azizkhadraoui/g05](https://github.com/azizkhadraoui/g05/blob/e3de0de50db7d90068483e2d30f2eacd781300b4/jobs/120_smsteer.sh)<br>[main · 2026-10-26](https://github.com/azizkhadraoui/g05/commit/e3de0de50db7d90068483e2d30f2eacd781300b4) | 未披露 | 启动脚本申请 1 张 T4 16 GB | LIBERO-Goal 指令切换任务、已记录的状态转移 | 通过冻结的 G0.5 采样器、世界模型和价值网络训练噪声策略，未单列该变体评测分数 |

## 可访问性

原清单有 46 个社区仓库。12 月 3 日，`shangchaohu718/supermimic-pera` 的公开页面与 API 均返回 HTTP 404。[11 月版清单](https://github.com/miao-org/awesome-supermimic/blob/45090ca7033c5a365a245787583f937e54697f91/README_zh-CN.md#supermimic-pera)保留了当时的介绍。此次新增 MetaCircle AI 的 Speedrun 后，当前可访问的社区项目仍为 46 个。
