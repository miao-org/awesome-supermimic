<div align="center">

# Awesome SuperMimic

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome) [![论文](https://img.shields.io/badge/arXiv-2610.28480-b31b1b.svg)](https://arxiv.org/abs/2610.28480) [![License: CC0](https://img.shields.io/badge/License-CC0_1.0-blue.svg)](LICENSE) [![欢迎贡献](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**收集 SuperMimic 的社区实现、方法扩展、演示和学习资源。**

[English](README.md) · 简体中文

[原始论文](https://arxiv.org/abs/2610.28480) · [官方项目](https://supermimic.github.io/) · [官方代码](https://github.com/HybridRobotics/supermimic) · [官方讲解](assets/official/supermimic-official-talk-2026.mp4) · [交互演示](https://supermimic.github.io/demo/) · [社区项目](#社区项目)

</div>

<p align="center">
  <a href="https://supermimic.github.io/media/world-model/wm_on.mp4"><img src="assets/official/world-model.gif" alt="SuperMimic 官方世界模型演示：蓝色预测轨迹叠加在仿真动作上" width="100%"></a><br>
  <b>世界模型预测</b>
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://supermimic.github.io/media/hero/hero_montage_desktop.mp4"><img src="assets/official/simulation-wide.gif" alt="SuperMimic 官方仿真演示：G1 翻转、侧滚与舞蹈" width="100%"></a><br>
      <b>仿真全身动作</b>
    </td>
    <td width="50%" align="center">
      <a href="https://supermimic.github.io/media/real/real_bay-wide.mp4"><img src="assets/official/real-g1-wide.gif" alt="SuperMimic 官方真机演示：G1 在海湾边完成侧滚与翻转" width="100%"></a><br>
      <b>G1 真机演示</b>
    </td>
  </tr>
</table>

<p align="center"><sub>原作影像：<a href="https://supermimic.github.io/">SuperMimic 作者</a> · 点击预览观看原视频 · <a href="assets/official/README.md">素材来源</a></sub></p>

建议先了解原始工作，再按框架和任务选择实现。本仓库由社区维护，各收录项目的贡献归属于其作者。

## 目录

- [原始 SuperMimic](#原始-supermimic)
- [训练时间、设备与效果对照](docs/project-review-2026-12-29.zh-CN.md)
- [社区项目（52）](#社区项目)
  - 🔬 [复现、方法与训练框架（23）](#复现方法与训练框架)
  - 👁️ [感知与地形（7）](#感知地形与四足任务)
  - 🦾 [操作与灵巧手（6）](#操作与灵巧手)
  - 💪 [肌肉与交互（2）](#肌肉驱动交互与诊断)
  - 🤖 [本体移植（10）](#机器人移植与重定向)
  - 🚀 [真机部署（2）](#真机部署与-sim2real)
  - 💡 [直观学习（2）](#方法借鉴与探索)
- [相关方法与基线](#相关方法与基线)
- [数据与学习资源](#数据与学习资源)
- [参与贡献](#参与贡献)
- [论文引用](#论文引用)
- [致谢与许可](#致谢与许可)
- [Star History](#star-history)

## 原始 SuperMimic

**[SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model](https://arxiv.org/abs/2610.28480)**<br>
Qiayuan Liao、Yiyang Shao、Junfeng Long、Kevin Zakka、Roberto Horowitz、Pieter Abbeel、Koushil Sreenath。<br>
**UC Berkeley · CoRL 2026 Oral**

[论文](https://arxiv.org/abs/2610.28480) · [PDF](https://arxiv.org/pdf/2610.28480) · [代码](https://github.com/HybridRobotics/supermimic) · [项目主页](https://supermimic.github.io/) · [官方讲解（MP4）](assets/official/supermimic-official-talk-2026.mp4) · [官方视频](https://supermimic.github.io/media/real/film-1080.mp4) · [浏览器演示](https://supermimic.github.io/demo/)

SuperMimic 从仿真状态转移中学习一个共享的可微世界模型，再通过短时想象轨迹训练动作跟踪策略。世界模型和策略在同一个循环中持续更新，策略梯度经过学习到的模型。[方法介绍](https://supermimic.github.io/#loop)。

<p align="center">
  <a href="https://arxiv.org/pdf/2610.28480v1#page=4">
    <img src="assets/official/training-loop.png" width="100%" alt="SuperMimic 原论文图 2：数据采集、世界模型拟合与策略改进共享回放缓冲区，虚线表示梯度路径">
  </a>
</p>
<p align="center">
  <sub>原论文 Figure 2 · <a href="https://arxiv.org/pdf/2610.28480v1#page=4">算法框架，第 4 页</a> · <a href="https://arxiv.org/pdf/2610.28480v1#page=15">完整伪代码 Algorithm A.1，第 15 页</a></sub>
</p>

世界模型使用 **8 步回放窗口**拟合，策略和 critic 通过 **32 步想象轨迹**学习。更新策略时，世界模型的权重固定，但梯度仍经过模型传回策略。图中蓝色虚线表示梯度，❄️ 表示该阶段权重冻结，🔥 表示该阶段权重参与训练。

SONIC 用 **128 张 NVIDIA L40 训练 7 天**，累计约 **21,000 GPU 小时**。SuperMimic 作者报告，**单张 H100 训练 3 小时**就超过了 SONIC 已发布 checkpoint 的归一化回报（**0.90**）。在这两次训练中，SONIC 的实际耗时是 SuperMimic 的 **50 倍以上**，累计 GPU 小时是 **1,000 倍以上**。两者使用的 GPU 和训练数据不同，SONIC 使用完整数据集，SuperMimic 使用公开子集 BONES-SEED。[SONIC 论文](https://arxiv.org/html/2511.07820v4#S2.SS1) · [官方算力统计](https://supermimic.github.io/#compute)。

在同一批 **129,514 条训练动作**上，SONIC checkpoint 失败 **179 条**，SuperMimic **单张 H100 训练 3 小时**后失败 **25 条**，**两张 H100 训练 9.8 小时**后失败 **0 条**。[官方动作覆盖结果](https://supermimic.github.io/#failures)。

**官方代码 · 2026-11-10 开源，2026-12-29 核查。** Apache-2.0 版本支持 G1 广义坐标和最大坐标两种跟踪任务。11 月起，动力学 MLP 和想象轨迹中的策略网络改用 BF16，想象奖励直接读取环境配置的权重与误差尺度，`rep_state` 策略多读入上一步 29 维动作。12 月 16 日起，`StateRepresentation.compute_goal` 统一按目标原点构建 `[joints, anchor_pos, anchor_ori]` 并直接用于 critic、两种策略及导出模型；**旧版 `rep_state` 和 `proprio` 两种策略权重均无法直接加载**（`goal 640 → 670`）。12 月 25 日起，想象轨迹中 critic 的目标从 GAE 改为普通折扣回报，并以末步 critic 值收尾；移除 `gae_returns` 与 `lam` 选项，两份 policy learner 配置合并为一份，runner 现在只构建 actor-critic learner。上方的算力和动作覆盖数字来自论文实验。[安装与任务](https://github.com/HybridRobotics/supermimic/blob/9de62fb7f905fbe9510e0a18256cd39c945c66d5/README.md#usage) · [奖励实现](https://github.com/HybridRobotics/supermimic/blob/9de62fb7f905fbe9510e0a18256cd39c945c66d5/src/supermimic/utils/tracking_reward.py) · [目标布局与权重兼容性](https://github.com/HybridRobotics/supermimic/commit/d6544542d7fccca325658216f9fc786d1cb52931) · [critic 目标变更](https://github.com/HybridRobotics/supermimic/commit/9de62fb7f905fbe9510e0a18256cd39c945c66d5)

<p align="center">
  <a href="assets/official/supermimic-official-talk-2026.mp4">
    <img src="assets/official/supermimic-official-talk-poster.jpg" width="100%" alt="SuperMimic 官方 CoRL 2026 讲解视频末页：Code open-sourced，链接到 HybridRobotics/supermimic">
  </a><br>
  <b>官方 CoRL 2026 讲解视频 · 8 分 35 秒 MP4</b><br>
  <sub>点击播放或下载。视频涵盖研究动机、可微世界模型、单张 H100 训练结果、G1 真机演示和代码开源。</sub>
</p>

## 社区项目

**[查看训练时间、设备、数据集与效果对照](docs/project-review-2026-12-29.zh-CN.md) · 2026-12-29**

- **全库动作一分钟或十五分钟跟完。** [MimicNow](#mimicnow) 在单张 RTX 5090 上用 15 分钟、10 个种子在全部 129,514 条 BONES-SEED 动作上 0 失败；[XMimic v6](#xmimic) 用 5 个种子在单张 H100 上 58 秒（4 张 35 秒）0 失败，并在 16.7 秒 / 9.7 秒达到 LAFAN1 目标。两者的 v6 与 15 分钟结果均使用 MimicNow 的 Newton 评测器，计时从程序启动开始；XMimic v6 已删除逐次训练日志。
- **5 秒内行走。** [XSoma v5](#xsoma) 用单张 H100 4.2 秒（4 张 6.2 秒）达到 Holosoma 门槛，完整训练 58 秒 / 31 秒，回报 301.3 / 301.2，摔倒率 0.30% / 0.21%。计时从程序启动开始，早先 v4 的数字不能直接比较。
- **灵巧手转笔上真机。** [Unitree Dex5s Pen Spin](#unitree-dex5s-pen-spin) 将 SuperMimic 管线用于 22 自由度手，标称 / 训练扰动条件下仿真成功率 93.4% / 86.3%，并提供预训练权重、真机片段和部署代码。
- **感知跑酷、移植与操作。** [SuperVisualMimic](#supervisualmimic) 用 6.9 小时训练深度跑酷；[Ω-Tracker](#omega-tracker) 是改名后的 SuperMimicKit，浏览器演示支持 G1、H2、A3 与 SIH2300；[supermimic_manipulation](#supermimic-for-robot-manipulation) 保留 12 项 KUKA 任务；[Quadruped Lab](#quadruped-supermimic) 用 25 分 52.7 秒移植 Go2。
- **许可与待复核提交。** [UniSuperMimic](#unisupermimic) 的 `main` 保持 MITNC-1.0，mjwarp 版 SuperVisualMimic 移植仍在 PR #104；[SuperMimic Speedrun](#supermimic-speedrun) PR #5 仍列出未经认证的 A100 候选。

**52 个项目，按用途分为 7 类。** 每个项目只收录一次，跨方向的能力在介绍中说明。下表保留各方向的推荐入口，⭐ 表示有值得阅读的实验、工具或示例。

各分类的条目和精选表均按 2026-12-29 的仓库 Stars 降序排列（本体移植为 2026-12-31），同数按仓库全名排序。徽章实时更新，实验数据和演示来自项目作者。

<a name="精选项目"></a>

### ⭐ 精选项目

<table width="100%">
<thead><tr><th align="left" width="32%">方向</th><th align="left" width="40%">项目 · Stars</th><th align="left" width="28%">技术价值 · 实验证据</th></tr></thead>
<tbody>
<tr>
<td rowspan="12" valign="top"><a href="#复现方法与训练框架">🔬&nbsp;复现与训练（23）</a></td>
<td valign="top" nowrap="nowrap"><strong><a href="#supermimic_vibed">supermimic_vibed</a></strong>&nbsp;<a href="https://github.com/zita-ch/supermimic_vibed/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/zita-ch/supermimic_vibed.svg?style=social"></a><br>作者：Chong Zhang</td>
<td valign="top"><strong>训练 0.95 小时，完成全部 40 条 LAFAN1 动作。</strong> G1 v2 在一张 RTX PRO 6000 Blackwell 上回报 0.842，含评测共 1.05 小时。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#supermimic-reproduced">SuperMimic-Reproduced</a></strong>&nbsp;<a href="https://github.com/CuboiLeo/SuperMimic-Reproduced/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/CuboiLeo/SuperMimic-Reproduced.svg?style=social"></a><br>作者：CuboiLeo</td>
<td valign="top"><strong>四张 RTX 5090 训练 7.1 小时。</strong> 在 129,943 条 BONES-SEED 动作上回报 0.930，495 条失败。作者已结束主动开发，保留公开权重与实验日志。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#blinkmimic">BlinkMimic</a></strong>&nbsp;<a href="https://github.com/fuyichen0725/blinkmimic/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/fuyichen0725/blinkmimic.svg?style=social"></a><br>作者：Fuyi Chen</td>
<td valign="top"><strong>约 3.4 分钟，一套策略跟踪全部 40 条动作！</strong> 单张 RTX 4090，3 个种子平均，回报 ≥ 0.82 且连续三个检查点 0/40 失败；附同机 InstantTrack v1.2 对照，仅仿真训练动作。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#mimicnow">MimicNow</a></strong>&nbsp;<a href="https://github.com/wangyenjen/MimicNow/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/wangyenjen/MimicNow.svg?style=social"></a><br>作者：Yen-Jen Wang 等</td>
<td valign="top"><strong>15 分钟跟完全部 129,514 条 BONES-SEED 动作，0 失败！</strong> 单张 RTX 5090 跑 10 个种子，回报 0.9535 ± 0.0009；训练与评测模拟自碰撞，论文报告可零样本迁移到 G1 真机。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#unisupermimic">UniSuperMimic</a></strong>&nbsp;<a href="https://github.com/Motphys/Uni-SuperMimic/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Motphys/Uni-SuperMimic.svg?style=social"></a><br>团队：Motphys</td>
<td valign="top"><strong>单张 RTX 5090 训练 Joint Attention。</strong> 在 129,487 条 BONES-SEED 动作上，训练到 8.90 分钟时回报 0.9350、失败 237 条，17.46 分钟时回报 0.9455、失败 180 条。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#xmimic">XMimic</a></strong>&nbsp;<a href="https://github.com/nico-bohlinger/xmimic/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/nico-bohlinger/xmimic.svg?style=social"></a><br>作者：Nico Bohlinger、Jan Peters</td>
<td valign="top"><strong>XMimic v6 用单张 H100 58 秒（4 张 35 秒）跟完全部 129,514 条 BONES-SEED 动作，0 失败。</strong> 各 5 个种子；40 条 LAFAN1 目标用时 16.7 秒 / 9.7 秒，计时从程序启动并预热编译。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#supermimic-speedrun">SuperMimic Speedrun</a></strong>&nbsp;<a href="https://github.com/MetaCircleAI/supermimic-speedrun/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/MetaCircleAI/supermimic-speedrun.svg?style=social"></a><br>MetaCircle AI</td>
<td valign="top"><strong>单张 H100 80 GB 用时 9.72 分钟。</strong> CFG07 在 129,487 条 BONES-SEED 动作上回报 0.93827，达标但失败 657 条。上次 16.08 分钟的记录失败 590 条。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#instanttrack">InstantTrack</a></strong>&nbsp;<a href="https://github.com/Huy-Quang-Dao/instantTrack/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Huy-Quang-Dao/instantTrack.svg?style=social"></a><br>作者：Huy Quang Dao、Le Chuong Nguyen</td>
<td valign="top"><strong>同一策略在 G1 真机演示 7 个片段。</strong> 单张 RTX 5090 用 48 条重定向的 LAFAN1 动作训练 15 分钟。跨仿真测试中，252 次有 240 次未跌倒。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#morphmimic">MorphMimic</a></strong>&nbsp;<a href="https://github.com/lzyang2000/morphmimic/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/lzyang2000/morphmimic.svg?style=social"></a><br>作者：Lizhi Yang 等</td>
<td valign="top"><strong>一套策略控制三种机器人！</strong> G1 / X2 Ultra / T2 共享策略，PICO 人体动作可直接输入、无需先重定向；仅 G1 完成真机验证，后期权重出现站立摇晃。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#allmimic">allmimic</a></strong>&nbsp;<a href="https://github.com/Shimingyi/allmimic/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Shimingyi/allmimic.svg?style=social"></a><br>作者：Shimingyi</td>
<td valign="top"><strong>两张 RTX 4090 训练 6.6 小时。</strong> BONES-SEED 策略完整跟完 306 条高难训练动作，留出内容按 10 秒片段评测，回报 0.884。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#scalebfm_plus--supermimic">ScaleBFM_Plus</a></strong>&nbsp;<a href="https://github.com/Hxxxz0/ScaleBFM_Plus/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Hxxxz0/ScaleBFM_Plus.svg?style=social"></a><br>作者：Hxxxz0</td>
<td valign="top"><strong>2,575 条未见动作，成功率 99.5%！</strong> 把 32 步世界模型 BPTT 接入人形 Transformer（ScaleTrack）；16×5090 训练 8.3 小时，不能直接视为同算力加速。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#supermimic-mjlab">SuperMimic Mjlab</a></strong>&nbsp;<a href="https://github.com/Breezewrf/supermimic_mjlab/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Breezewrf/supermimic_mjlab.svg?style=social"></a><br>作者：Breezewrf</td>
<td valign="top"><strong>一张 RTX 6000 Ada 训练 4 小时 18 分钟。</strong> 在筛选后的 128,961 条 BONES-SEED 动作中完成 128,728 条，回报 0.9212。全量评测另用 1 小时 45 分钟。</td>
</tr>
<tr>
<td rowspan="5" valign="top"><a href="#感知地形与四足任务">👁️&nbsp;感知与地形（7）</a></td>
<td valign="top" nowrap="nowrap"><strong><a href="#instinctmj--supermimic">InstinctMJ</a></strong>&nbsp;<a href="https://github.com/project-instinct/InstinctMJ/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/project-instinct/InstinctMJ.svg?style=social"></a><br>团队：Project Instinct</td>
<td valign="top"><strong>G1 通过深度感知跟踪地形动作。</strong> 分支已升级到 mjlab 1.6.1。此前 Render 方案用一张 RTX 3090 训练约 2.7 小时，在 10 条动作上成功率 94.9%。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#terrain-grounded-imagination">Terrain-Grounded Imagination</a></strong>&nbsp;<a href="https://github.com/leggedrobotics/terrain-grounded-imagination/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/leggedrobotics/terrain-grounded-imagination.svg?style=social"></a><br>作者：Matthias Heyrman</td>
<td valign="top"><strong>单张 RTX 5080 训练 12.1 小时，G1 学会穿越三维地形。</strong> 在 2,048 次无推扰仿真中成功率为 99.7%。作者另展示了 2.5D 策略在真机上爬楼梯。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#supervisualmimic">SuperVisualMimic</a></strong>&nbsp;<a href="https://github.com/SuperVisualMimic/SuperVisualMimic/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/SuperVisualMimic/SuperVisualMimic.svg?style=social"></a><br>作者：Yilang Liu、Haoxiang You、Xihang Yu、Eric Yang Yu 等</td>
<td valign="top"><strong>单阶段深度跑酷，6.9 小时（Parkour16）或 1.6 小时（PHP5）。</strong> 单张 RTX PRO 6000 Blackwell；3 种子在 185 条留出障碍动作上完成 162.9 / 163.9 / 154.9 条，附网页与 G1 真机演示。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#go2-supermimic">Go2-SuperMimic</a></strong>&nbsp;<a href="https://github.com/Zhengtianjin/go2-supermimic/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Zhengtianjin/go2-supermimic.svg?style=social"></a><br>作者：Zhengtianjin</td>
<td valign="top"><strong>SuperMimic 也能训练四足追逐与闪避！</strong> Go2 三套公开 actor 覆盖平地、障碍与地形，附评测和录制工具；目前仅仿真。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#xsoma">XSoma</a></strong>&nbsp;<a href="https://github.com/nico-bohlinger/xsoma/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/nico-bohlinger/xsoma.svg?style=social"></a><br>作者：Nico Bohlinger、Jan Peters</td>
<td valign="top"><strong>XSoma v5 用单张 H100 4.2 秒（4 张 6.2 秒）达到 Holosoma 门槛。</strong> 完整训练 58 秒 / 31 秒，回报 301.3 / 301.2、摔倒率 0.30% / 0.21%（5 个种子）。计时改为从程序启动开始。</td>
</tr>
<tr>
<td rowspan="5" valign="top"><a href="#操作与灵巧手">🦾&nbsp;操作与灵巧手（6）</a></td>
<td valign="top" nowrap="nowrap"><strong><a href="#dex-supermimic">Dex SuperMimic</a></strong>&nbsp;<a href="https://github.com/CumulusAlpha/Dex-Supermimic/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/CumulusAlpha/Dex-Supermimic.svg?style=social"></a><br>作者：Xuanye Wu（CumulusAlpha）</td>
<td valign="top"><strong>灵巧手转方块、转笔，直接看训练结果！</strong> Wuji 手操作公开三套 8k checkpoint、物体资产和 Viser 回放，适合观察接触丰富的操作行为。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#supermimic-for-robot-manipulation">supermimic_manipulation</a></strong>&nbsp;<a href="https://github.com/emoPointer/supermimic_manipulation/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/emoPointer/supermimic_manipulation.svg?style=social"></a><br>作者：Zhiqiang Zhou（emoPointer）</td>
<td valign="top"><strong>主分支重构为 12 项 KUKA iiwa 7 + Robotiq 2F-85 任务。</strong> 结合 OmniReset 专家重置与原生 FP64 阻抗评测；未公布 12 项汇总成功率，原 5 项 ARX5 成绩保留在历史记录中。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#in-hand-rotation-mjlab">In-Hand Rotation mjlab</a></strong>&nbsp;<a href="https://github.com/Msornerrrr/in-hand-rotation-mjlab/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Msornerrrr/in-hand-rotation-mjlab.svg?style=social"></a><br>作者：Msornerrrr</td>
<td valign="top"><strong>灵巧手旋转：25 分钟达到 PPO 6.5 小时奖励水平！</strong> 单张 RTX 4090 的 LEAP-hand 方块旋转世界模型训练；仅仿真，每种配置一次运行。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#unitree-dex5s-pen-spin">Unitree Dex5s Pen Spin</a></strong>&nbsp;<a href="https://github.com/unitreerobotics/unitree_dex5s_pen_spin/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/unitreerobotics/unitree_dex5s_pen_spin.svg?style=social"></a><br>团队：Unitree Robotics</td>
<td valign="top"><strong>22 自由度灵巧手转笔！</strong> 公开权重在 10 条训练动作上标称 / 扰动条件仿真成功率 93.4% / 86.3%，附真机片段与 50 Hz 部署代码。</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#sharpa-supermimic">Sharpa SuperMimic</a></strong>&nbsp;<a href="https://github.com/Mingrui-Yu/sharpa_rl_unilab/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Mingrui-Yu/sharpa_rl_unilab.svg?style=social"></a><br>作者：Mingrui Yu</td>
<td valign="top"><strong>Sharpa 已接入 UniSuperMimic 训练器。</strong> 之前的单阶段策略在单张 RTX 4090 上训练 686 秒，240 个固定仿真场景中掉落率为 2.08%。</td>
</tr>
<tr>
<td rowspan="1" valign="top"><a href="#肌肉驱动交互与诊断">💪&nbsp;肌肉与交互（2）</a></td>
<td valign="top" nowrap="nowrap"><strong><a href="#muscle-supermimic">muscle-supermimic</a></strong>&nbsp;<a href="https://github.com/kaibohex/muscle-supermimic/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/kaibohex/muscle-supermimic.svg?style=social"></a><br>作者：Kaibo He（kaibohex）</td>
<td valign="top"><strong>单张 RTX 5090 平均 6.3 分钟达到留出集回报 0.83。</strong> MS-Human-700 用 972 条 KIT 动作训练、108 条留出动作评测，三个种子，编译缓存已预热。</td>
</tr>
<tr>
<td rowspan="1" valign="top"><a href="#机器人移植与重定向">🤖&nbsp;本体移植（10）</a></td>
<td valign="top" nowrap="nowrap"><strong><a href="#supermimic-retargeted">SuperMimic Retargeted</a></strong>&nbsp;<a href="https://github.com/tianshuwu/supermimic-retargeted/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/tianshuwu/supermimic-retargeted.svg?style=social"></a><br>作者：tianshuwu</td>
<td valign="top"><strong>同一套重定向流程支持 G1、X2、A3。</strong> 每种本体用两张 RTX 6000D 训练，按 198 条验证动作选模，分别失败 1、0、1 条。X2 的成绩来自手腕修正前的版本。</td>
</tr>
<tr>
<td rowspan="1" valign="top"><a href="#真机部署与-sim2real">🚀&nbsp;真机部署（2）</a></td>
<td valign="top" nowrap="nowrap"><strong><a href="#supermimic-repro-sim2real">SuperMimic-Repro-Sim2Real</a></strong>&nbsp;<a href="https://github.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real.svg?style=social"></a><br>团队：NJU R&amp;L Group Embodied Lab</td>
<td valign="top"><strong>真的让 G1 跳起约 22 秒舞蹈！</strong> 包含快速转身与单脚落地，真机完成两次；使用针对动作的微调和松弛安全绳。</td>
</tr>
<tr>
<td rowspan="1" valign="top"><a href="#方法借鉴与探索">💡&nbsp;直观学习（2）</a></td>
<td valign="top" nowrap="nowrap"><strong><a href="#flatworld--supermimic-2d">FlatWorld</a></strong>&nbsp;<a href="https://github.com/swaggyliu/FlatWorld/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/swaggyliu/FlatWorld.svg?style=social"></a><br>作者：swaggyliu</td>
<td valign="top"><strong>用二维小人看懂 SuperMimic，不必先搭机器人训练栈！</strong> 八关节人体、程序生成动作和逐技能渲染，附 33.3 秒多技能演示；不是 G1 基准。</td>
</tr>
</tbody>
</table>

## 复现、方法与训练框架

<a name="独立复现"></a>

<a name="方法改动与形态适配"></a>

<a name="框架与训练栈"></a>

原方法复现、训练加速、算法改动、跨本体策略和框架集成。一个项目可以覆盖多个方向；具体区别见各项目亮点与训练配置。

<a name="supermimic_vibed"></a>

<a name="-supermimic_vibed"></a>

### ⭐ supermimic_vibed [![GitHub stars](https://img.shields.io/github/stars/zita-ch/supermimic_vibed.svg?style=social)](https://github.com/zita-ch/supermimic_vibed/stargazers)

[仓库](https://github.com/zita-ch/supermimic_vibed) · [来源](https://github.com/zita-ch/supermimic_vibed/blob/2a26b2f8c4d616e16361a616fe659c7d4acdf317/README.md)

**作者：Chong Zhang。** 2026-12-03 更新。 11 月 11 日的新版本在单张 RTX PRO 6000 Blackwell 上训练 0.95 小时，40 条 LAFAN1 训练动作全部完成，回报 0.842。计入同卡评测共 1.05 小时。新版本改了世界模型和参考动作窗口，输入维度也随之改变，应使用随仓库提供的 1 万次迭代权重或同版本权重。作者每个版本各跑了一次。

<a href="https://github.com/zita-ch/supermimic_vibed/blob/2a26b2f8c4d616e16361a616fe659c7d4acdf317/README.md"><img src="https://raw.githubusercontent.com/zita-ch/supermimic_vibed/2a26b2f8c4d616e16361a616fe659c7d4acdf317/results/supermimic_lafan1_highlight.gif" width="480" alt="Chong Zhang 演示。看 G1 在仿真中跟踪 LAFAN1 参考动作，点击查看 40 条动作的完整评测。"></a><br><sub>Chong Zhang 演示。看 G1 在仿真中跟踪 LAFAN1 参考动作，点击查看 40 条动作的完整评测。</sub>

<details>
<summary>此前的实验记录与演示</summary>

[仓库](https://github.com/zita-ch/supermimic_vibed) · [安装与使用](https://github.com/zita-ch/supermimic_vibed/blob/8bfc1158bd968f729fcc65d5e897a05b05ea3d36/README.md#setup) · [结果](https://github.com/zita-ch/supermimic_vibed/blob/8bfc1158bd968f729fcc65d5e897a05b05ea3d36/README.md#result-lafan1-40-clips-one-rtx-pro-6000-blackwell)

- **作者：Chong Zhang。** 基于 Isaac Lab 3 独立实现 G1 动作跟踪，提供 kit-less 环境、训练、完整动作评估和渲染工具。
- **Update（2026-11-03 核查）：** 新增 Pantelis Manouselis 发布的社区训练权重入口：单独一次训练在 40 条 LAFAN1 训练动作上报告回报 **0.8696、0 / 40 失败**，以 Safetensors 提供推理权重并要求兼容 fork。该结果不属于下方原作者的 1.47 小时实验。 [更新来源](https://github.com/zita-ch/supermimic_vibed/blob/0525a23a2dcfa61f8543f98b84c075fe66d9d286/README.md).
- **上游报告：** 单张 RTX PRO 6000 Blackwell 训练 **1.47 小时**，40 条 LAFAN1 动作的归一化回报为 **0.829**，**0 / 40 失败**。
- **选择时注意：** 作者将其描述为快速开发、未经充分审查的复现；与论文的差异包括关闭自碰撞、MLP 使用 bf16，以及额外输入参考根部相对朝向。 [核查版本](https://github.com/zita-ch/supermimic_vibed/blob/8bfc1158bd968f729fcc65d5e897a05b05ea3d36/README.md)。

<a href="https://github.com/zita-ch/supermimic_vibed"><img src="https://raw.githubusercontent.com/zita-ch/supermimic_vibed/a1508d42c9d1699a52e8233ab16d08c488441ab9/results/supermimic_lafan1_highlight.gif" width="480" alt="仿真 · LAFAN1 动作集锦"></a><br><sub>仿真 · LAFAN1 动作集锦</sub>

</details>

<br>

<a name="holomotion--supermimic"></a>

### HoloMotion · SuperMimic [![GitHub stars](https://img.shields.io/github/stars/HorizonRobotics/HoloMotion.svg?style=social)](https://github.com/HorizonRobotics/HoloMotion/stargazers)

[仓库](https://github.com/HorizonRobotics/HoloMotion) · [来源](https://arxiv.org/html/2611.41643v1#S4)

**团队：Horizon Robotics。** 2026-12-03 更新。 已公开的 HoloMotion-1.5 训练方案用到 7 个动作库，合计超过 1 万小时。作者报告有效计算量 83 GPU·小时，32 张专家训练卡并行时有效训练历时 21 小时，HumanTracker 留出集完成 2,259/2,500 条。[1.5 计算量和结果](https://arxiv.org/html/2611.39976v1#S6)。另一个 v2.1 版本同时接受稀疏指令和全身参考动作，报告使用 8 张 RTX 5090 训练 122.4 小时，训练集 1,313,050 条，HumanTracker 留出集成功率 90.04%。仓库标注 v2.1 训练代码仍在准备公开。[v2.1 结果](https://arxiv.org/html/2611.41643v1#S4)。

<a href="https://horizonrobotics.github.io/robot_lab/holomotion_2/"><img src="https://media.githubusercontent.com/media/HorizonRobotics/HoloMotion/ecbbf2d3cc1ceac9776416778658489907a73565/assets/media/holomotion-2-framework.png" width="480" alt="地平线作者原图。沿完整与稀疏指令两条路径查看跟踪策略的训练过程。"></a><br><sub>地平线作者原图。沿完整与稀疏指令两条路径查看跟踪策略的训练过程。</sub>

<details>
<summary>此前的实验记录与演示</summary>

[仓库](https://github.com/HorizonRobotics/HoloMotion) · [训练指南](https://github.com/HorizonRobotics/HoloMotion/blob/f52dd81ae935a828b0296f5ee0f833beb7378bf0/docs/supermimic.md) · [结果](https://github.com/HorizonRobotics/HoloMotion/blob/f52dd81ae935a828b0296f5ee0f833beb7378bf0/docs/supermimic.md#7-recorded-30-minute-results)

- **团队：Horizon Robotics。** 将 SuperMimic 接入 HoloMotion 的 G1 资产、HDF5 动作数据和 Hydra 流程，在 MuJoCo Warp 与 Isaac PhysX 上共用 PPO 的任务和评测接口。
- **上游报告：** 选定的 MuJoCo Warp 配置在单张 RTX 5090 上训练 **30 分钟**后，完整通过 **32 / 40 条 LAFAN1 训练动作**。
- **选择时注意：** 已验证路线使用紧凑策略；预览来自另一轮运行的短片段，不能替代完整动作评测，也不代表规划中的大策略集成已经验证。 [核查版本](https://github.com/HorizonRobotics/HoloMotion/blob/f52dd81ae935a828b0296f5ee0f833beb7378bf0/docs/supermimic.md)。

<a href="https://github.com/HorizonRobotics/HoloMotion"><img src="https://raw.githubusercontent.com/HorizonRobotics/HoloMotion/adaacd50ada6ba9338f6c3f539093f85453e2554/docs/media/supermimic_training_progress.webp" width="480" alt="仿真 · PPO / SuperMimic，两个仿真后端"></a><br><sub>仿真 · PPO / SuperMimic，两个仿真后端</sub>

</details>

<br>

<a name="supermimic-reproduced"></a>

<a name="-supermimic-reproduced"></a>

### ⭐ SuperMimic-Reproduced [![GitHub stars](https://img.shields.io/github/stars/CuboiLeo/SuperMimic-Reproduced.svg?style=social)](https://github.com/CuboiLeo/SuperMimic-Reproduced/stargazers)

[仓库](https://github.com/CuboiLeo/SuperMimic-Reproduced) · [环境与安装](https://github.com/CuboiLeo/SuperMimic-Reproduced/blob/ba6105349069bf040f1fdad60873d13138d505a2/README.md#setup) · [实验日志](https://github.com/CuboiLeo/SuperMimic-Reproduced/blob/ba6105349069bf040f1fdad60873d13138d505a2/docs/EXPERIMENTS.md) · [检查点](https://github.com/CuboiLeo/SuperMimic-Reproduced/releases/tag/e8-boneseed-100k)

- **作者：CuboiLeo。** 基于 mjlab 从零实现 G1 跟踪，提供中文复现记录、LAFAN1/BONES-SEED 数据处理、多卡训练、交互回放和全量数据检查点。
- **更新 · 2026-12-03** 官方代码发布后，维护者已停止主动开发，仍保留独立复现的实验记录和 10 万次迭代权重。[维护者说明](https://github.com/CuboiLeo/SuperMimic-Reproduced/blob/3602aed6a397b3202ac052d688d47300f443a3ea/README.md)。 [来源](https://github.com/CuboiLeo/SuperMimic-Reproduced/blob/3602aed6a397b3202ac052d688d47300f443a3ea/docs/EXPERIMENTS.md)
- **上游报告：** 按论文观测在 **129,943 条 BONES-SEED 动作**上训练，4 张 RTX 5090 运行 **7.1 小时（约 28 GPU·h）**。实验日志报告该动作库上**回报 0.930、495 / 129,943 失败**；按名称排除 452 条后，过滤评测集上为**回报 0.932、145 / 129,491 失败（0.11%）**。在 LAFAN1 上，锚点相对观测达到 **0.904、3 / 40 失败**；三次论文观测运行则为 **0.56–0.59、3–9 / 40 失败**。
- **选择时注意：** BONES-SEED 片段较短（中位 5.8 秒），而论文观测策略在 100–300 秒的 LAFAN1 整段动作上会漂移；两种观测口径不能直接比较。上游 README 将 0.930 与过滤后的失败数并列；上述分集合数据采用[实验日志](https://github.com/CuboiLeo/SuperMimic-Reproduced/blob/ba6105349069bf040f1fdad60873d13138d505a2/docs/EXPERIMENTS.md)。 [核查版本](https://github.com/CuboiLeo/SuperMimic-Reproduced/blob/ba6105349069bf040f1fdad60873d13138d505a2/README.md)。

<a href="https://github.com/CuboiLeo/SuperMimic-Reproduced/releases/tag/e8-boneseed-100k"><img src="https://raw.githubusercontent.com/CuboiLeo/SuperMimic-Reproduced/ba6105349069bf040f1fdad60873d13138d505a2/media/g1_boneseed_highlights.gif" width="480" alt="仿真 · 同一个 BONES-SEED 全量策略完成跳跃、转体、单脚跳和起身"></a><br><sub>仿真 · 同一个 BONES-SEED 全量策略完成六段高难度动作</sub>

<br>

<a name="blinkmimic"></a>

### ⭐ BlinkMimic [![GitHub stars](https://img.shields.io/github/stars/fuyichen0725/blinkmimic.svg?style=social)](https://github.com/fuyichen0725/blinkmimic/stargazers)

[仓库](https://github.com/fuyichen0725/blinkmimic) · [安装](https://github.com/fuyichen0725/blinkmimic/blob/d264658d6c9ce61fb52f9f0f8985a369f3ccc409/README.md#setup) · [结果](https://github.com/fuyichen0725/blinkmimic/blob/d264658d6c9ce61fb52f9f0f8985a369f3ccc409/README.md#results)

- **作者：Fuyi Chen。** 基于 supermimic_vibed 与 InstantTrack，在 mjlab 上实现 G1 跟踪，加入在当前策略失败处重置、更小的想象批量配合更大的学习率，以及预测速度变化的世界模型。
- **Update（2026-11-03 核查）：** 同一张 RTX 4090、各 3 个种子的对照中，连续三个检查点满足回报 ≥ 0.82 且 0 / 40 失败，BlinkMimic 用 **3.38 分钟**，InstantTrack v1.2 用 **7.36 分钟**。若要求连续六个检查点达标，BlinkMimic 仅 **2 / 3** 个种子满足；这是 40 条训练动作上的仿真结果。 [同机对照](https://github.com/fuyichen0725/blinkmimic/blob/d264658d6c9ce61fb52f9f0f8985a369f3ccc409/README.md#time-to-target)。
- **上游报告：** 40 条 LAFAN1 动作（单张 RTX 4090，3 个种子平均），训练 **2.9 分钟**回报 **≥ 0.82**，**3.4 分钟**连续三个检查点 **≥ 0.82 且 0 / 40 失败**。
- **选择时注意：** 时间为 GPU 无其他任务时的训练耗时，不含进程启动和离线评估；评估在仿真中、针对训练动作。 [核查版本](https://github.com/fuyichen0725/blinkmimic/blob/d264658d6c9ce61fb52f9f0f8985a369f3ccc409/README.md)。

<a href="https://github.com/fuyichen0725/blinkmimic/blob/d264658d6c9ce61fb52f9f0f8985a369f3ccc409/docs/static/hero.gif"><img src="assets/community/blinkmimic-demo.gif" width="480" alt="仿真 · 训练 3.1 分钟后的 BlinkMimic 跟踪倒地起身动作"></a><br><sub>上游仿真演示 · 单张 RTX 4090 训练 3.1 分钟，倒地起身动作，蓝色为参考动作；点击查看三种方法的对比</sub>

<br>

<a name="mimicnow"></a>

### ⭐ MimicNow [![GitHub stars](https://img.shields.io/github/stars/wangyenjen/MimicNow.svg?style=social)](https://github.com/wangyenjen/MimicNow/stargazers)

[仓库](https://github.com/wangyenjen/MimicNow) · [论文](https://arxiv.org/abs/2612.39768) · [安装](https://github.com/wangyenjen/MimicNow/blob/303c03ed3221466244ab07a3e6554f46e61a85db/README.md#setup) · [结果](https://github.com/wangyenjen/MimicNow/blob/303c03ed3221466244ab07a3e6554f46e61a85db/README.md#results) · [项目主页](https://mimicnow.github.io) · [权重](https://github.com/wangyenjen/MimicNow/tree/303c03ed3221466244ab07a3e6554f46e61a85db/checkpoints)

- **作者：Yen-Jen Wang、Shuying Deng、Haozhe Jiang、S. Shankar Sastry、Haozhi Qi、Pieter Abbeel · 2026-12-29 新增。** 独立的人形动作跟踪方法，不是 SuperMimic 复现。它复用 SuperMimic 的 129,514 条 BONES-SEED 子集，并报告达到零失败所需的 GPU 小时数比 SuperMimic 少 78.4 倍。其世界模型引导课程筛查全库的速度比物理仿真快 10 倍以上；Thompson 采样、carried-state resets、反射等变性和由机器人碰撞几何构建的可靠区域屏障，用于处理反复失败的动作，并把想象更新限制在模型准确区域。训练和评测均模拟自碰撞。
- **上游报告：** 单张 RTX 5090 上 10 次 15 分钟训练，每次在 129,514 条动作中均 0 失败，归一化回报 **0.9535 ± 0.0009**（均值 ± 样本标准差）。900 秒预算从程序启动到最终检查点，含编译，需一次性预热约 8 分钟的缓存。每条动作从首帧评测一次；骨盆高度误差超过 0.25 m 或倾斜误差超过 0.8 即失败。论文报告可零样本迁移到 Unitree G1 真机的多个动作。[论文](https://arxiv.org/abs/2612.39768)。
- **选择时注意：** 数字来自作者公开的仿真训练动作评测，模拟自碰撞并使用热编译缓存；墙钟调度和 GPU 非确定性会造成小幅运行差异。与 SuperMimic 19.6 GPU 小时的比较使用不同硬件、训练和评测条件，不是同条件速度测试。Apache-2.0。[核查版本](https://github.com/wangyenjen/MimicNow/blob/303c03ed3221466244ab07a3e6554f46e61a85db/README.md)。

<a href="https://mimicnow.github.io/media/hero_real.mp4"><img src="assets/community/mimicnow.gif" width="480" alt="MimicNow 项目主页中的 Unitree G1 真机动作"></a><br><sub>MimicNow 项目主页中的 Unitree G1 真机动作；本目录截取 12.2 秒真机片段的开头 8 秒。上方 0 失败是仿真结果，不是真机成功率。</sub>

<br>

<a name="unisupermimic"></a>

<a name="-unisupermimic"></a>

### ⭐ UniSuperMimic [![GitHub stars](https://img.shields.io/github/stars/Motphys/Uni-SuperMimic.svg?style=social)](https://github.com/Motphys/Uni-SuperMimic/stargazers)

[仓库](https://github.com/Motphys/Uni-SuperMimic) · [版本说明](https://github.com/Motphys/Uni-SuperMimic/blob/5d88ec57bbb85d3e79ac2f1fb3cbdbbd5e6f6e79/CHANGELOG.md) · [训练入口](https://github.com/Motphys/Uni-SuperMimic/blob/5d88ec57bbb85d3e79ac2f1fb3cbdbbd5e6f6e79/README.md#train-joint-attention-on-bones-seed) · [全库结果](https://github.com/Motphys/Uni-SuperMimic/blob/5d88ec57bbb85d3e79ac2f1fb3cbdbbd5e6f6e79/README.md#results) · [许可证](https://github.com/Motphys/Uni-SuperMimic/blob/5d88ec57bbb85d3e79ac2f1fb3cbdbbd5e6f6e79/LICENSE)

- **Motphys · 2026-12-23 更新。** 12 月 21 日，`main` 分支从 Apache-2.0 变更为 [MITNC-1.0](https://github.com/Motphys/Uni-SuperMimic/commit/5d88ec57bbb85d3e79ac2f1fb3cbdbbd5e6f6e79)（“MIT + NO CLAUDE License”）。另有待合入的 [PR #104](https://github.com/Motphys/Uni-SuperMimic/pull/104) 正在 UniLab / mjwarp 后端复现 SuperVisualMimic。下方 Joint Attention 评测数据仍对应 0.2.0（`868707b`）。
- **0.2.0 更新 · 2026-12-14。** 通用训练器 `unisupermimic` 和 G1 应用 `unisupermimic-g1` 已分包发布。0.2.0 沿用 0.1.5 的代码。G1 应用可选用 MetaCircle AI 的 Joint Attention 策略。
- **单张 RTX 5090，种子 0，129,487 条 BONES-SEED 训练动作。** 同一次训练跑到 4,000 轮（**8.90 分钟**），回报 **0.9350**、失败 237 条。跑到 8,000 轮（**17.46 分钟**），回报 **0.9455**、失败 180 条。计时包含循环内编译，复用了编译缓存。全库评测从首帧开始，另行计时。
- 在单张 RTX 4090 上固定种子和 8,000 轮预算，MLP 换成 Joint Attention 后，训练从 16.96 分钟增至 20.12 分钟，回报从 0.9300 升至 0.9453，失败从 235 条降至 177 条。结果表还列出了 CPU 仿真搭配 AMD MI300X 训练的实测数据。

<a href="https://github.com/Motphys/Uni-SuperMimic/blob/868707b9a9a529a932be5d77972ab414ccbc2a21/README.md#joint-attention-on-bones-seed"><img src="https://raw.githubusercontent.com/Motphys/Uni-SuperMimic/868707b9a9a529a932be5d77972ab414ccbc2a21/docs/assets/time_comparison.png" width="720" alt="Motphys 原图。前两行是 Joint Attention 训练 4,000 轮的结果，紫色条对应 11 月的 Speedrun 记录。"></a><br><sub>Motphys 原图。前两行是 Joint Attention 训练 4,000 轮的结果，紫色条对应 11 月的 Speedrun 记录。</sub>

<details>
<summary>2026-12-03 · MLP 结果与早期实验</summary>

[仓库](https://github.com/Motphys/Uni-SuperMimic) · [来源](https://github.com/Motphys/Uni-SuperMimic/blob/18ac412290b6e5e9cb599187fa740c2229ccf1cf/README.md)

**团队：Motphys。** 2026-12-03 更新。 新版 mjwarp 在 129,487 条 BONES-SEED 动作上训练 8,000 次迭代，单张 RTX 4090 平均用时 15.1 分钟（回报 0.9313，失败 230 条），单张 RTX 5090 为 13.8 分钟（0.9300，失败 213 条）。两组各取 3 个种子的均值，均扣除一次性编译。把物理仿真放到 Ryzen 9 9950X、学习仍用单张 RTX 4090，MuJoCo 用时 24.7 分钟（0.9314），Motrix 用时 23.4 分钟（0.9303），各测一个种子。

<a href="https://github.com/Motphys/Uni-SuperMimic/blob/18ac412290b6e5e9cb599187fa740c2229ccf1cf/README.md#results"><img src="https://raw.githubusercontent.com/Motphys/Uni-SuperMimic/18ac412290b6e5e9cb599187fa740c2229ccf1cf/docs/assets/graph8k_curves.png" width="480" alt="Motphys 原图。对照两种 GPU 跑相同 8,000 次迭代的学习曲线。"></a><br><sub>Motphys 原图。对照两种 GPU 跑相同 8,000 次迭代的学习曲线。</sub>

<details>
<summary>此前的实验记录与演示</summary>

[仓库](https://github.com/Motphys/Uni-SuperMimic) · [安装](https://github.com/Motphys/Uni-SuperMimic/blob/05a9772ca09509c50a4cc3fe96f9d6b3c180f3d2/README.md#installation) · [结果](https://github.com/Motphys/Uni-SuperMimic/blob/05a9772ca09509c50a4cc3fe96f9d6b3c180f3d2/README.md#results)

- **团队：Motphys。** 在 UniLab 中实现 G1 全身跟踪，提供 LAFAN1 / BONES-SEED 下载、过滤、打包、训练与完整动作评测；支持 mjwarp、MuJoCo、Motrix 入口。新版评测会复用已完成环境，减少长短动作批次尾部空闲。
- **Update（2026-11-03 核查）：** 已发布 LAFAN1 12k、BONES-SEED 12k 和 EMA/no-sync 8k 三套检查点；新增 Viser 批量回放，支持网格/单环境、暂停和逐步播放，并从运行配置恢复动作库。本次新增的是权重与回放入口，下方训练成绩不变。 [更新来源](https://github.com/Motphys/Uni-SuperMimic/blob/ac19b73a4f919fb2ea37dbad860b012315497139/README.md).
- **上游报告：** 在 **129,487 条 BONES-SEED** 上，单张 **RTX 4090（上游注明 48 GB）**训练 **12k 迭代 / 1.69 小时**，全库回报 **0.9243、350 / 129,487 失败**。同机加入 EMA、消除同步及学习率调整后，**8k 迭代**达到 **0.9395、193 / 129,487 失败**；原 RTX 5090、10,000 条抽样评测属于另一次运行。
- **选择时注意：** 明确配对的 1.69 小时属于 12k 基线；README 另称约 40 分钟可得到较强检查点，但未为 8k 优化行单列精确耗时。这里保留 mjwarp 实验口径，不把多后端支持当作等价成绩。所有 BONES-SEED 数字是训练动作库评测，不是留出泛化。 [核查版本](https://github.com/Motphys/Uni-SuperMimic/blob/05a9772ca09509c50a4cc3fe96f9d6b3c180f3d2/README.md)。

<a href="https://github.com/Motphys/Uni-SuperMimic/blob/9bdcbde1f191d88b489309182624a9877e7b6c30/docs/assets/supermimic_comparison.mp4"><img src="https://raw.githubusercontent.com/Motphys/Uni-SuperMimic/9bdcbde1f191d88b489309182624a9877e7b6c30/docs/assets/supermimic_comparison.gif" width="480" alt="仿真 · G1 跳跃跟踪"></a><br><sub>仿真 · G1 跳跃跟踪</sub>

</details>

</details>

<br>

<a name="xmimic"></a>

<a name="-xmimic"></a>

### ⭐ XMimic [![GitHub stars](https://img.shields.io/github/stars/nico-bohlinger/xmimic.svg?style=social)](https://github.com/nico-bohlinger/xmimic/stargazers)

[仓库](https://github.com/nico-bohlinger/xmimic) · [运行 v6](https://github.com/nico-bohlinger/xmimic/blob/63858b80f0a8e9a988a6a5afd7a9fd75ddf196bb/README.md#getting-started) · [结果](https://github.com/nico-bohlinger/xmimic/blob/63858b80f0a8e9a988a6a5afd7a9fd75ddf196bb/docs/details.md#results) · [BONES-SEED 配置](https://github.com/nico-bohlinger/xmimic/blob/63858b80f0a8e9a988a6a5afd7a9fd75ddf196bb/BONES.md) · [论文](https://nico-bohlinger.github.io/papers/2026_xmimic_xsoma.pdf)

- **Nico Bohlinger、Jan Peters · v6 更新 · 2026-12-29。** JAX 训练器用自定义 GPU 内核编译完整训练循环，并新增 BONES-SEED 预设。评测改用 MimicNow 未修改的 Newton 评测器，因此策略在与训练不同的仿真器中测试。
- **全部 129,514 条 BONES-SEED 动作零失败。** 单张 H100 SXM 80 GB 用 **58 秒**完成 1,150 轮，4 张用 **35 秒**完成 1,800 轮；各为 5 个种子均值，平均回报 0.966 / 0.965。XMimic 作者用 MimicNow 公开代码复测，单张 H100 用时 892 秒，5 个种子失败数为 0、0、0、1、0。LAFAN1 的 40 条动作目标（回报 ≥0.82，连续 3 个检查点 0/40 失败）单卡 **16.7 秒**、4 卡 **9.7 秒**。
- **计时与证据。** 时间从程序启动到保存检查点，编译函数已缓存。早先版本不含编译，并在 MuJoCo Warp 中评测，因此其 5.9 秒 / 17.3 秒不能直接比较。v6 删除了此前用于复算的逐次日志，以上 v6 数字引自 README 与 details。

<a href="https://github.com/nico-bohlinger/xmimic/blob/63858b80f0a8e9a988a6a5afd7a9fd75ddf196bb/README.md"><img src="https://raw.githubusercontent.com/nico-bohlinger/xmimic/63858b80f0a8e9a988a6a5afd7a9fd75ddf196bb/figures/xmimic.gif" width="480" alt="Bohlinger 与 Peters 原图。XMimic 策略在 MuJoCo 中驱动 Unitree G1 跟踪 LAFAN1 动作。"></a><br><sub>Bohlinger 与 Peters · XMimic 策略仿真演示；上方 v6 训练时间覆盖全部 129,514 条 BONES-SEED 动作。</sub>

<details>
<summary>2026-12-23 · XMimic v4 结果（5.9 秒 / 17.3 秒）与演示</summary>

[仓库](https://github.com/nico-bohlinger/xmimic) · [运行 v4](https://github.com/nico-bohlinger/xmimic/blob/a5e8e37611b29fcda4bfbac5884922ce371a489b/README.md#how-to-run) · [结果](https://github.com/nico-bohlinger/xmimic/blob/a5e8e37611b29fcda4bfbac5884922ce371a489b/README.md#results) · [逐次训练记录](https://github.com/nico-bohlinger/xmimic/tree/a5e8e37611b29fcda4bfbac5884922ce371a489b/results) · [论文（v1）](https://arxiv.org/pdf/2611.20452)

- **Nico Bohlinger、Jan Peters · v4 更新 · 2026-12-23。** JAX 训练器结合 NablaEngine 1.0.5 仿真、SO(3) 捷联世界模型、左右对称 HL-Gauss critic、Polar Express NorMuon、自定义 CUDA XLA FFI 内核与两级 AOT 编译缓存。评测仍用原版未改动的 `v1` MuJoCo Warp 仿真器。
- **4 张 H100 SXM 80 GB 平均 5.9 秒（范围 5.4–7.1 秒），单卡 17.3 秒（15.5–20.4 秒）。** 每种配置各跑 8 次，均不含编译（热缓存 AOT 编译 4 卡需 14.0–14.6 秒，冷编译 82.4 秒；单卡热编译 4.1–4.4 秒）。同机 v1 对照为 61.5 秒 / 174.8 秒，v3 为 6.4 秒 / 16.7 秒。约 2 分钟长训在 4 卡和单卡分别达到 0.899 和 0.883 回报，0/40 失败。
- 每 100 轮评一次，40 条 LAFAN1 训练动作均从首帧开始，各回放 4 次。连续 3 个检查点平均归一化回报 ≥0.82 且零失败，取其中第一个检查点的训练时间。

<a href="https://github.com/nico-bohlinger/xmimic/blob/a5e8e37611b29fcda4bfbac5884922ce371a489b/README.md#results"><img src="https://raw.githubusercontent.com/nico-bohlinger/xmimic/a5e8e37611b29fcda4bfbac5884922ce371a489b/figures/xmimic.gif" width="480" alt="Bohlinger 与 Peters 原图。XMimic v4 策略在 MuJoCo 中驱动 Unitree G1 跟踪 LAFAN1 动作。"></a><br><sub>Bohlinger 与 Peters 原图。XMimic v4 策略在 MuJoCo 中驱动 Unitree G1 跟踪 LAFAN1 动作，5.9 秒为 4 卡 8 次训练均值。</sub>

</details>

<details>
<summary>2026-12-14 · XMimic v2 结果（8.4 秒 / 26.4 秒）与演示</summary>

[仓库](https://github.com/nico-bohlinger/xmimic) · [运行 v2](https://github.com/nico-bohlinger/xmimic/blob/7f99ee2f5bc3be6ccacb0b573639f4e1a5f98df5/README.md#how-to-run) · [结果](https://github.com/nico-bohlinger/xmimic/blob/7f99ee2f5bc3be6ccacb0b573639f4e1a5f98df5/README.md#results) · [逐次训练记录](https://github.com/nico-bohlinger/xmimic/tree/7f99ee2f5bc3be6ccacb0b573639f4e1a5f98df5/results)

- **Nico Bohlinger、Jan Peters · v2 更新 · 2026-12-14。** JAX 训练器改用 NablaEngine 仿真，策略按左右对称关系共享权重，四卡配置用两张卡更新策略。评测仍用 v1 的 MuJoCo Warp 仿真器。
- **4 张 H100 SXM 80 GB 平均 8.4 秒，单卡 26.4 秒。** 每种配置各跑 8 次，均不含编译。同机复测 v1 时，四卡和单卡各跑 4 次，分别用时 61.5 秒和 174.8 秒。

<a href="https://github.com/nico-bohlinger/xmimic/blob/7f99ee2f5bc3be6ccacb0b573639f4e1a5f98df5/README.md#results"><img src="https://raw.githubusercontent.com/nico-bohlinger/xmimic/7f99ee2f5bc3be6ccacb0b573639f4e1a5f98df5/figures/xmimic.gif" width="480" alt="Bohlinger 与 Peters 原图。看训练 8 秒的策略在 MuJoCo 中控制 G1 转身，左侧 8.4 秒是 8 次训练的均值。"></a><br><sub>Bohlinger 与 Peters 原图。看训练 8 秒的策略在 MuJoCo 中控制 G1 转身，左侧 8.4 秒是 8 次训练的均值。</sub>

</details>

<details>
<summary>2026-12-03 · XMimic v1 结果与演示</summary>

[仓库](https://github.com/nico-bohlinger/xmimic) · [安装](https://github.com/nico-bohlinger/xmimic/blob/54860e100251fa80143627565568d5e6b0ff2c2b/README.md#how-to-run) · [结果](https://github.com/nico-bohlinger/xmimic/blob/54860e100251fa80143627565568d5e6b0ff2c2b/README.md#results) · [论文](https://nico-bohlinger.github.io/papers/2026_xmimic_xsoma.pdf)

- **作者：Nico Bohlinger、Jan Peters（TU Darmstadt）。** 用 JAX 重写 BlinkMimic 的 G1 训练器，算法和超参数保持不变。MuJoCo Warp 仿真器（经由 MJX）、回放缓冲区、世界模型、策略和 critic 都编译成 XLA 程序，GPU 不必等待 Python。最多用四张 GPU 时，一张卡采集数据，世界模型学习器和策略学习器同时基于上一轮迭代的结果训练，第四张卡负责 BlinkMimic 在失败处重置所需的全动作评测。
- **上游报告：** 在 H100 NVL 上，达到 BlinkMimic 的目标（回报 ≥ 0.82 且 40 条 LAFAN1 动作 0 失败，连续三个检查点保持），四张 H100 只需 **0.86 分钟**（4 次运行平均，0.77–0.95），BlinkMimic 单卡需 **3.19 分钟**（5 次运行），快 **3.7 倍**。单张 H100 上 XMimic 需 **2.47 分钟**（8 次运行），比 BlinkMimic 和 InstantTrack v1.3（3.31 分钟，2 次运行）快 1.3 倍。各方法最终回报基本相同。
- **选择时注意：** BlinkMimic `d264658` 与 InstantTrack v1.3 未经修改，在同一集群上运行。时间不含启动和编译。XMimic 在计时开始前完成编译（有缓存时约 20 秒，首次 2–3 分钟），基线在训练循环内的编译时间已根据其日志扣除。四张卡合计的 GPU 时间略多于 BlinkMimic（3.4 对 3.2 GPU·分钟），多卡模式采集时用的策略落后一轮迭代，想象时用的世界模型落后一到两轮。训练时每个环境使用 256 行约束（BlinkMimic 为 500），评测仍用 500。结果为 40 条训练动作上的仿真结果，没有真机结果。MIT 许可。 [核查版本](https://github.com/nico-bohlinger/xmimic/blob/54860e100251fa80143627565568d5e6b0ff2c2b/README.md)。

<a href="https://github.com/nico-bohlinger/xmimic/blob/54860e100251fa80143627565568d5e6b0ff2c2b/README.md"><img src="https://raw.githubusercontent.com/nico-bohlinger/xmimic/54860e100251fa80143627565568d5e6b0ff2c2b/figures/xmimic.gif" width="480" alt="仿真 · 在四张 H100 上训练 54 秒后的 XMimic 策略跳一段 LAFAN1 舞蹈，旁边是达到 BlinkMimic 目标的用时"></a><br><sub>上游仿真演示 · 四张 H100 训练 54 秒后的策略（首个发布版本中一次四卡运行达标时的检查点），跳一段 LAFAN1 舞蹈，在 MuJoCo 中回放 · 左侧为报告的用时</sub>

</details>

<br>

<a name="supermimic-speedrun"></a>

### ⭐ SuperMimic Speedrun [![GitHub stars](https://img.shields.io/github/stars/MetaCircleAI/supermimic-speedrun.svg?style=social)](https://github.com/MetaCircleAI/supermimic-speedrun/stargazers)

[仓库](https://github.com/MetaCircleAI/supermimic-speedrun) · [规则](https://github.com/MetaCircleAI/supermimic-speedrun/blob/d5a951904b001d3ab948fd5cb32b318dc69f6336/RULES.md) · [CFG07 记录](https://github.com/MetaCircleAI/supermimic-speedrun/blob/d5a951904b001d3ab948fd5cb32b318dc69f6336/records/2026-12-08_cfg07_muon/README.md) · [全库评测](https://github.com/MetaCircleAI/supermimic-speedrun/blob/d5a951904b001d3ab948fd5cb32b318dc69f6336/records/2026-12-08_cfg07_muon/original/eval/001325.summary.json) · [维护者复核](https://github.com/MetaCircleAI/supermimic-speedrun/blob/d5a951904b001d3ab948fd5cb32b318dc69f6336/records/2026-12-08_cfg07_muon/maintainer/README.md)

- **MetaCircle AI · CFG07 更新 · 2026-12-14。** @guoshaoyang-pku 把 Joint 策略的 29 维动作输出拆为 14 维和 15 维两个输出头。配合 Muon 和新的学习率计划，**一张 H100 80 GB** 训练 G1 策略 1,325 轮用时 **9.72 分钟**。从填充回放缓冲区的第一步计到最终权重写盘，复用了编译缓存。
- 最终权重在 **129,487 条 BONES-SEED 训练动作**上平均回报 **0.93827**，超过 0.9363 的门槛。**失败 657 条**，比上次 16.08 分钟的记录多 67 条。训练种子 1，评测种子 0，全库评测另用 **18.77 分钟**。维护者两次复评回报为 0.938256 和 0.938265，训练用时取自提交者日志。
- **待复核 · 2026-12-23 更新。** [PR #5](https://github.com/MetaCircleAI/supermimic-speedrun/pull/5) 已精简为[三组 A100 40 GB 候选](https://github.com/MetaCircleAI/supermimic-speedrun/blob/1c5f55360b3f7829be659c2e5f50e555675e6f18/results/a100_muon_rsi_w22e_w19f/README.md)，均测全库 129,487 条动作（`seed=1`，`eval_seed=0`），待单卡 H100 认证：`w131a`（**4.202 分钟**、回报 0.936427、失败 276 条）、`w110a`（**4.446 分钟**、回报 0.938274、失败 337 条）以及 25,000 轮峰值候选 `w119b`（605.68 分钟、回报 **0.976543**、失败 **34** 条）。

<details>
<summary>2026-12-03 · Joint + Muon · 16.08 分钟及更早记录</summary>

[仓库](https://github.com/MetaCircleAI/supermimic-speedrun) · [计时与评分规则](https://github.com/MetaCircleAI/supermimic-speedrun/blob/3a4d1e1ed6bd68962f2797ac9f6c67d93beb1a87/RULES.md) · [训练记录](https://github.com/MetaCircleAI/supermimic-speedrun/blob/3a4d1e1ed6bd68962f2797ac9f6c67d93beb1a87/records/2026-11-26_joint_muon/RECORD.json) · [全库评测](https://github.com/MetaCircleAI/supermimic-speedrun/blob/3a4d1e1ed6bd68962f2797ac9f6c67d93beb1a87/records/2026-11-26_joint_muon/original/eval/001600.summary.json) · [数据集](https://huggingface.co/datasets/bones-studio/seed)

- **MetaCircle AI 的 Bangzhe Huang** 在 Uni-SuperMimic 上训练 Unitree G1。策略把过去 10 帧观测和未来 10 帧参考动作一起送入注意力层，参数从原 MLP 的 912 万降到 167 万。
- **16.08 分钟，单张 H100 80 GB。** Joint 策略配合 Muon 从零训练 1,600 次迭代。最终策略在 BONES-SEED 全部 **129,487 条训练动作**上仿真评测一次，逐动作平均归一化回报 **0.93930**，超过赛规门槛 **0.9363**，其中 **590 条失败**。训练种子 1，评测种子 0。
- 计时从采集第一步仿真经验到最终权重写盘，复用了编译缓存。全库评测另用 **18.41 分钟**。同卡历史记录中，Joint + Adam 用 **27.57 分钟**，回报 **0.93646**、失败 **433 条**。原 MLP 在更长训练中首个经评测达标的检查点约为 **65.3 分钟**，按预填充后的学习器时钟计时。[Adam 记录](https://github.com/MetaCircleAI/supermimic-speedrun/blob/3a4d1e1ed6bd68962f2797ac9f6c67d93beb1a87/records/2026-11-09_joint_adam/RECORD.json) · [MLP 基线](https://github.com/MetaCircleAI/supermimic-speedrun/blob/3a4d1e1ed6bd68962f2797ac9f6c67d93beb1a87/records/2026-11-09_mlp_baseline/README.md)

<a href="https://metacircleai.github.io/better-world-models/"><img src="https://raw.githubusercontent.com/MetaCircleAI/supermimic-speedrun/3a4d1e1ed6bd68962f2797ac9f6c67d93beb1a87/img/tracking.jpg" width="620" alt="MetaCircle AI 的 G1 动作对照，上排原 MLP，下排 Joint 策略"></a><br><sub>MetaCircle AI 的策略对照图。看同一段侧闪转身动作的末尾：上排原 MLP 跌倒，下排 Joint 策略完成。点图看作者实验，整库成绩见上方评测。</sub>

</details>

<br>

<a name="instanttrack"></a>

<a name="-instanttrack"></a>

### ⭐ InstantTrack [![GitHub stars](https://img.shields.io/github/stars/Huy-Quang-Dao/instantTrack.svg?style=social)](https://github.com/Huy-Quang-Dao/instantTrack/stargazers)

[仓库](https://github.com/Huy-Quang-Dao/instantTrack) · [G1 真机录像](https://huy-quang-dao.github.io/instantTrack/real/#videos) · [论文](https://arxiv.org/abs/2612.09601) · [技术报告](https://github.com/Huy-Quang-Dao/instantTrack/blob/fcc9bd8bd97f9689a081d246e8ab1f427a2a2fe1/report/real_robot_tracking_report.pdf) · [`instanttrack-blinkreactor` 分支](https://github.com/Huy-Quang-Dao/instantTrack/tree/instanttrack-blinkreactor)

- **Huy Quang Dao、Le Chuong Nguyen · 2026-12-14 更新。** 动作重定向和策略训练都考虑关节摩擦与自碰撞。单张 RTX 5090 用 **48 条 LAFAN1 动作训练 15 分钟**。在训练仿真器中，从第 9 分钟起零失败，最终回报 0.868。
- **G1 真机演示了 7 个片段**，全部使用同一个策略。机载计算机每步推理用时 3.9 毫秒，作者未报告真机成功率。此前 2.74 分钟的结果来自 40 条动作的仿真测试。
- **跨仿真测试。** 7 条动作 × 9 种条件 × 4 个评测种子，每次运行 60 秒。采用真机模型重定向后，**240/252** 次未跌倒，理想化模型重定向为 **229/252** 次。两种配置各训练 1 个种子。[完整对照](https://huy-quang-dao.github.io/instantTrack/real/#numbers)

<a href="https://huy-quang-dao.github.io/instantTrack/real/#lead"><img src="https://raw.githubusercontent.com/Huy-Quang-Dao/instantTrack/6bfd2c00039d875746334710597e193bd8b5a34d/real/media/real4.jpg" width="480" alt="Dao 与 Nguyen 的视频封面。点图看 G1 真机跳舞，页面中 7 段录像共用一套策略。"></a><br><sub>Dao 与 Nguyen 的视频封面。点图看 G1 真机跳舞，页面中 7 段录像共用一套策略。</sub>

<details>
<summary>2026-12-03 · 40 条动作的仿真结果与演示</summary>

[仓库](https://github.com/Huy-Quang-Dao/instantTrack) · [来源](https://github.com/Huy-Quang-Dao/instantTrack/blob/5aab1bca1b31f2b8ba43cab6707210d665a96092/README.md)

**作者：Huy-Quang-Dao。** 2026-12-03 更新。 单张 RTX 5090 上，v1.4 平均训练 2.74 分钟即可连续 3 个检查点回报 ≥0.82 且 40 条 LAFAN1 动作零失败（15 个配对种子，每个检查点评测 4 次）。同口径下 v1.3 为 3.09 分钟，差异 p=0.10。吞吐从每秒 10.28 次迭代升至 11.87 次。v1.4.1 的改动为引用信息。

<a href="https://github.com/Huy-Quang-Dao/instantTrack/blob/5aab1bca1b31f2b8ba43cab6707210d665a96092/README.md"><img src="https://raw.githubusercontent.com/Huy-Quang-Dao/instantTrack/5aab1bca1b31f2b8ba43cab6707210d665a96092/media/equal_time_3min.gif" width="480" alt="InstantTrack 作者演示。看 v1.2 和 v1.3 各训练三分钟后如何完成同一段摔倒起身动作。上方 v1.4 结果按 15 个种子统计。"></a><br><sub>InstantTrack 作者演示。看 v1.2 和 v1.3 各训练三分钟后如何完成同一段摔倒起身动作。上方 v1.4 结果按 15 个种子统计。</sub>

<details>
<summary>此前的实验记录与演示</summary>

[仓库](https://github.com/Huy-Quang-Dao/instantTrack) · [安装](https://github.com/Huy-Quang-Dao/instantTrack/blob/019ae20a83c443a057736789b891a77dcc95505e/README.md#setup) · [结果与消融](https://github.com/Huy-Quang-Dao/instantTrack/blob/019ae20a83c443a057736789b891a77dcc95505e/README.md#results) · [训练预设](https://github.com/Huy-Quang-Dao/instantTrack/blob/019ae20a83c443a057736789b891a77dcc95505e/scripts/presets.sh) · [版本记录](https://github.com/Huy-Quang-Dao/instantTrack/blob/019ae20a83c443a057736789b891a77dcc95505e/CHANGELOG.md)

- **作者：Huy-Quang-Dao。** 基于 supermimic_vibed 的 mjlab 移植版训练 G1，结合 EMA、失败重点采样和接触奖励。v1.2 加入 Muon、世界模型与策略更新的 CUDA Graph、批量目标编码，以及更小的策略网络。
- **Update — v1.2.0（2026-11-01 发布，2026-11-03 核查）：** 单张 RTX 5090、5 个种子平均 **0.12 小时（约 7 分钟）**达到 **40 条 LAFAN1 动作回报 ≥ 0.82、0 / 40 失败，连续三个检查点满足**。四个种子约 0.10 小时，一个约 0.18 小时；作者报告相对同机 SuperMimic + EMA 基线加速 **4.7 倍**。 [当前结果](https://github.com/Huy-Quang-Dao/instantTrack/blob/019ae20a83c443a057736789b891a77dcc95505e/README.md#whats-new-in-v12)。
- **选择时注意：** 训练耗时包含编译和检查点写入，不含离线评测；成绩来自训练动作上的仿真。困难动作仍可能在达标后退化，尚无更大动作库或 SuperMimic 真机结果。原 15 分钟结果保留在下方，属于此前版本。

<a href="https://github.com/Huy-Quang-Dao/instantTrack/blob/019ae20a83c443a057736789b891a77dcc95505e/media/equal_time_6min.gif"><img src="https://raw.githubusercontent.com/Huy-Quang-Dao/instantTrack/019ae20a83c443a057736789b891a77dcc95505e/media/equal_time_6min.gif" width="480" alt="上游仿真 · 相同 6 分钟训练预算，seed 0；左起 SuperMimic + EMA、InstantTrack v1.1、v1.2；该检查点全部 40 条动作分别失败 15、6、0 条"></a><br><sub>上游仿真 · 相同 6 分钟训练预算，seed 0；左起 SuperMimic + EMA、InstantTrack v1.1、v1.2；该检查点全部 40 条动作分别失败 15、6、0 条</sub>

<details>
<summary>历史结果 · 2026-10-29 核查：约 15 分钟、3 个种子及原演示</summary>

[仓库](https://github.com/Huy-Quang-Dao/instantTrack) · [安装](https://github.com/Huy-Quang-Dao/instantTrack/blob/a33691a08bca8802d9d2985f62e2567479735a8e/README.md#setup) · [结果与消融](https://github.com/Huy-Quang-Dao/instantTrack/blob/a33691a08bca8802d9d2985f62e2567479735a8e/results/report.md) · [训练预设](https://github.com/Huy-Quang-Dao/instantTrack/blob/a33691a08bca8802d9d2985f62e2567479735a8e/scripts/presets.sh)

- **作者：Huy-Quang-Dao。** 基于 supermimic_vibed 的 mjlab 移植版实现 G1 跟踪，结合 GPU 训练循环优化、EMA 策略权重平均、更小的世界模型和失败重点采样；主预设还在想象轨迹中加入接触奖励。
- **上游报告：** 单张 RTX 5090 上，三个种子均在约 **15 分钟**达到 **LAFAN1 回报 ≥ 0.82、0 / 40 失败**，该时间点平均回报 **0.831**。报告的 **2.2 倍**加速相对于作者同机运行的 SuperMimic + EMA 基线，**6 倍**则相对于其未加 EMA 的基础复现。
- **选择时注意：** 时间取连续三个达标检查点中的首个，不含离线评估，也不是从环境安装开始的总耗时。评估覆盖仿真中的训练动作，尚无更大动作库或真机结果；模型大小、更新次数和训练奖励均有改动，不能据此作跨项目速度排名。 [核查版本](https://github.com/Huy-Quang-Dao/instantTrack/blob/a33691a08bca8802d9d2985f62e2567479735a8e/README.md)。

<a href="https://github.com/Huy-Quang-Dao/instantTrack/blob/a33691a08bca8802d9d2985f62e2567479735a8e/media/equal_time_15min.gif"><img src="https://raw.githubusercontent.com/Huy-Quang-Dao/instantTrack/a33691a08bca8802d9d2985f62e2567479735a8e/media/equal_time_15min.gif" width="480" alt="仿真 · 训练 15 分钟后的 SuperMimic + EMA 与 InstantTrack 对比"></a><br><sub>上游仿真演示 · 相同的 15 分钟训练预算；左为 SuperMimic + EMA，右为 InstantTrack，展示倒地起身动作</sub>

</details>

</details>

</details>

<br>

<a name="morphmimic"></a>

<a name="-morphmimic"></a>

### ⭐ MorphMimic [![GitHub stars](https://img.shields.io/github/stars/lzyang2000/morphmimic.svg?style=social)](https://github.com/lzyang2000/morphmimic/stargazers)

[仓库](https://github.com/lzyang2000/morphmimic) · [安装](https://github.com/lzyang2000/morphmimic/blob/770394b4a0cad9effbf807a6c03435d1699733d0/README.md#setup) · [方法差异](https://github.com/lzyang2000/morphmimic/blob/770394b4a0cad9effbf807a6c03435d1699733d0/README.md#differences-from-supermimic)

- **作者：Lizhi Yang 等。** 在 mjlab / MuJoCo Warp 中让 G1、X2 Ultra、T2 共享世界模型、策略或两者。v0.1 增加 24 关节 / 五点人体接口，将 PICO 人体跟踪直接输入策略，无需先重定向为机器人动作。
- **上游报告：** 发布 **60,000 次迭代**的统一 ONNX 策略，覆盖 `g1_amber`、X2 Ultra、T2 及动作 / 人体两类接口；作者已在自有 **G1 真机**测试，提供机器人机载遥操作流程。X2 Ultra 和 T2 目前仅在仿真运行，未公布统一成功率或训练耗时。
- **选择时注意：** 发布策略使用针对自有 G1 弱腰电机的 `g1_amber` 配置，不能视作所有 G1 的通用验证。后续 78k 起检查点在真机站立摇晃，训练指标未暴露该问题。默认接口不需机器人世界位姿；可选 robot-anchor 模式仍需位姿估计。 [核查版本](https://github.com/lzyang2000/morphmimic/blob/770394b4a0cad9effbf807a6c03435d1699733d0/README.md)。

<a href="https://lzyang2000.github.io/morphmimic/static/videos/dance_hiphop_shuffle_sequence_v_001_R_003__A306.mp4"><img src="assets/community/morphmimic.gif" width="480" alt="仿真 · G1 / X2 Ultra / T2 共享策略"></a><br><sub>仿真 · G1 / X2 Ultra / T2 共享策略</sub>

[演示视频](https://lzyang2000.github.io/morphmimic/static/videos/morphmimic.mp4) · [交互演示](https://lzyang2000.github.io/morphmimic/demo/)

<br>

<a name="blinkmimic-2"></a>

### BlinkMimic 2 [![GitHub stars](https://img.shields.io/github/stars/jyl681/blinkmimic2.svg?style=social)](https://github.com/jyl681/blinkmimic2/stargazers)

[仓库](https://github.com/jyl681/blinkmimic2) · [安装](https://github.com/jyl681/blinkmimic2/blob/850de91c4c26ed1337b36259391d2a4f21c89198/README.md#setup) · [结果](https://github.com/jyl681/blinkmimic2/blob/850de91c4c26ed1337b36259391d2a4f21c89198/README.md#results) · [权重（v1.0.0）](https://github.com/jyl681/blinkmimic2/releases/tag/v1.0.0)

- **作者：Jiayu Li。** 基于 BlinkMimic，在 mjlab 上实现 G1 跟踪，把 SuperMimic 的世界模型训练扩展到完整的 BONES-SEED。出发点：以往训练练的是 10 秒小段，评测却要从第一帧播到结尾，误差积累会让机器人走到从没练过的状态。为此加入**考试**（一部分机器人像评测一样把整段动作从头播到尾，想象轨迹从考试走到的状态出发）、**补练**（从考试摔倒前 1 秒重新开始练），以及**免费加考**（在学到的世界模型里播放动作，不占用仿真器）。
- **上游报告：** 一个策略跟踪 BONES-SEED 全部 **129,491** 段动作（单张 RTX 4090，3 个种子平均）：训练 **15.5 分钟**，只有 **17** 段失败（99.987% 跟到结尾），跟踪分数 **0.946**。同样时间下，去掉这些改动约 55 段失败。
- **选择时注意：** 时间从程序启动算起，含编译；评估在仿真中、针对训练动作，没有真机结果。公开三个种子的权重和逐段结果（CC BY-NC 4.0）。 [核查版本](https://github.com/jyl681/blinkmimic2/blob/850de91c4c26ed1337b36259391d2a4f21c89198/README.md)。

<a href="https://github.com/jyl681/blinkmimic2/blob/850de91c4c26ed1337b36259391d2a4f21c89198/README.md"><img src="https://raw.githubusercontent.com/jyl681/blinkmimic2/850de91c4c26ed1337b36259391d2a4f21c89198/docs/media/hero.gif" width="480" alt="仿真 · 同一个 BlinkMimic 2 策略完成后空翻、街舞、跳高和摔倒再起身"></a><br><sub>上游仿真演示 · 种子 1 的策略，单张 RTX 4090 训练 15.6 分钟；后空翻、街舞、跳高、摔倒再起身，均从第一帧开始；半透明蓝色为参考动作</sub>

<br>

<a name="allmimic"></a>

### ⭐ allmimic [![GitHub stars](https://img.shields.io/github/stars/Shimingyi/allmimic.svg?style=social)](https://github.com/Shimingyi/allmimic/stargazers)

[仓库](https://github.com/Shimingyi/allmimic) · [安装](https://github.com/Shimingyi/allmimic/blob/cb334ff674b2f57248f33f8c21b7fb526fbdf8cc/README.md#install) · [结果](https://github.com/Shimingyi/allmimic/blob/cb334ff674b2f57248f33f8c21b7fb526fbdf8cc/README.md#results)

- **作者：Shimingyi。** 基于 supermimic_vibe，在 mjlab 中混用上身残差动作与腿部绝对动作，并加入世界模型损失加权和动作均衡采样。
- **更新 · 2026-12-03** 在 BONES-SEED 完整训练划分上，两张 RTX 4090 从零训练 6.6 小时，策略完整走完 306/306 条困难训练动作。在按 10 秒切分的 BONES-SEED 留出内容上，成功率为 100.0%，回报 0.884。下方 LAFAN1 结果来自另一次单卡训练。 [来源](https://github.com/Shimingyi/allmimic/blob/cb334ff674b2f57248f33f8c21b7fb526fbdf8cc/README.md)
- **上游报告：** 单张 RTX 4090 使用推荐配置，训练 **0.83 小时**后，LAFAN1 完整动作评测达到 **0 / 40 失败、回报 0.91**；耗时不含评估。
- **选择时注意：** 推荐配置包含算法和数据采样改动；仅训练 306 条困难动作的实验，与完整 BONES-SEED 训练是不同实验。 [核查版本](https://github.com/Shimingyi/allmimic/blob/cb334ff674b2f57248f33f8c21b7fb526fbdf8cc/README.md)。

<a href="https://github.com/Shimingyi/allmimic"><img src="https://raw.githubusercontent.com/Shimingyi/allmimic/cb334ff674b2f57248f33f8c21b7fb526fbdf8cc/assets/challenge_cases.gif" width="480" alt="仿真 · 高难度动作片段"></a><br><sub>仿真 · 高难度动作片段</sub>

<br>

<a name="scalebfm_plus--supermimic"></a>

<a name="-scalebfm_plus--supermimic"></a>

### ⭐ ScaleBFM_Plus · SuperMimic [![GitHub stars](https://img.shields.io/github/stars/Hxxxz0/ScaleBFM_Plus.svg?style=social)](https://github.com/Hxxxz0/ScaleBFM_Plus/stargazers)

[仓库](https://github.com/Hxxxz0/ScaleBFM_Plus) · [训练与结果](https://github.com/Hxxxz0/ScaleBFM_Plus/blob/65e4d524bd31fdc4284ba8c6e624fb0b0127da03/ScaleTrack/README.md#fast-training-with-a-learned-world-model-supermimic) · [发布权重](https://github.com/Hxxxz0/ScaleBFM_Plus/tree/65e4d524bd31fdc4284ba8c6e624fb0b0127da03/ScaleTrack/checkpoints/supermimic_m)

- **作者：Hxxxz0，基于 ScaleBFM 扩展。** 在 IsaacLab / RSL-RL 的 G1 ScaleTrack 流程中接入 SuperMimic 式世界模型学习与 32 步 BPTT，保留 humanoid transformer 和跟踪模式，支持兼容 PPO 格式的策略导出与回放。
- **上游报告：** 使用 BONES-SEED、any4hdmi、LAFAN1 共 **309 小时 / 13.8 万条动作**，在 **16 张 RTX 5090 上训练 8.3 小时**，对 **2,575 条留出测试动作**报告 **99.5% 跟踪成功率**。在 386 条高动态测试动作中，该策略与官方 ScaleBFM-M 检查点均成功 **376 / 386**，平均全局身体位置误差分别为 **6.35 cm** 和 **6.43 cm**。
- **选择时注意：** 这是 ScaleBFM 的社区扩展。报告的 **26× 单步提速**对比的是 **16 张 RTX 5090 上的 0.65 秒**与 PPO 在 **8 张 RTX 5090 上的 17.0 秒**，并非相同算力或达到同等质量所需时间的对照。 [核查版本](https://github.com/Hxxxz0/ScaleBFM_Plus/blob/65e4d524bd31fdc4284ba8c6e624fb0b0127da03/ScaleTrack/README.md)。

<a href="https://github.com/Hxxxz0/ScaleBFM_Plus/blob/65e4d524bd31fdc4284ba8c6e624fb0b0127da03/ScaleTrack/assets/demos/supermimic_vs_official.gif"><img src="https://media.githubusercontent.com/media/Hxxxz0/ScaleBFM_Plus/65e4d524bd31fdc4284ba8c6e624fb0b0127da03/ScaleTrack/assets/demos/supermimic_vs_official.gif" width="480" alt="仿真 · 官方 ScaleBFM-M（左）与 SuperMimic（右），未见 LAFAN 舞蹈"></a><br><sub>仿真 · 官方 ScaleBFM-M（左）与 SuperMimic（右），未见 LAFAN 舞蹈 · 来源：Hxxxz0 / ScaleBFM_Plus</sub>

<br>

<a name="rethinking-supermimic"></a>

### Rethinking SuperMimic [![GitHub stars](https://img.shields.io/github/stars/btx0424/rethinking-supermimic.svg?style=social)](https://github.com/btx0424/rethinking-supermimic/stargazers)

[仓库](https://github.com/btx0424/rethinking-supermimic) · [来源](https://github.com/btx0424/rethinking-supermimic/blob/c7a2c22846ee6010cedec9d3cc14820a4ac84ee5/README.md)

**作者：btx0424。** 2026-12-03 更新。 默认分支现用同一套策略输入、奖励和仿真器，对照显式与隐式世界模型，数据为 40 段 G1 LAFAN 动作。早期手部与物体任务及旧版模型格式保存在清理前分支。当前版公开了训练和回放方法，尚未公布训练用时及跟踪分数。

<details>
<summary>此前的实验记录与演示</summary>

[仓库](https://github.com/btx0424/rethinking-supermimic) · [安装](https://github.com/btx0424/rethinking-supermimic/blob/2cbbd1278bfb8bd59c31fe48d7413c46ae205e32/README.md#installation) · [实现对照](https://github.com/btx0424/rethinking-supermimic/blob/2cbbd1278bfb8bd59c31fe48d7413c46ae205e32/README.md#ours-the-paper-and-supermimic_vibed)

- **作者：btx0424。** 在 mjlab 的 G1 跟踪任务中研究目标条件化：比较目标与本体观测直接拼接，以及用 FiLM 调制策略各层。最新版本加入 HL-Gauss critic、梯度检查，以及可选朝向坐标系或骨盆坐标系的世界模型坐标。
- **Update（2026-11-03 核查）：** 新增 **Weave / Weave XHand 人形手物交互**数据与任务入口，以及 **∇Mimic/PODS 风格策略更新**：用世界模型对动作的梯度构造目标动作，再回归策略；与 SuperMimic 共用世界模型和 critic。梯度仍来自学习模型，尚未公开相应的新成功率或训练加速基准。 [更新来源](https://github.com/btx0424/rethinking-supermimic/blob/730c57eee9cddd532aa86793cd893a24508deae8/README.md).
- **选择时注意：** 提供可配置观测、锚点选择及 Viser 回放；实现对照表解释了与论文、supermimic_vibed 在自碰撞、观测输入等方面的差异。 [核查版本](https://github.com/btx0424/rethinking-supermimic/blob/2cbbd1278bfb8bd59c31fe48d7413c46ae205e32/README.md)。

<a href="https://github.com/btx0424/rethinking-supermimic/blob/ecdaeb6a916a16cf7eb69b19226c17be31a6bc27/README.md"><img src="assets/community/rethinking-comparison.png" width="720" alt="历史实现对照表节选 · 2026-10-26 快照；当前对照见上方链接"></a><br><sub>历史实现对照表节选 · 2026-10-26 快照；当前对照见上方链接</sub>

</details>

<br>

<a name="trackerlab-supermimic"></a>

### TrackerLab SuperMimic [![GitHub stars](https://img.shields.io/github/stars/Renforce-Dynamics/trackerlab-supermimic.svg?style=social)](https://github.com/Renforce-Dynamics/trackerlab-supermimic/stargazers)

[仓库](https://github.com/Renforce-Dynamics/trackerlab-supermimic) · [安装](https://github.com/Renforce-Dynamics/trackerlab-supermimic/blob/813f37a89d9be0791c9c72695a322307001a5d11/README.md#install) · [结果与限制](https://github.com/Renforce-Dynamics/trackerlab-supermimic/blob/813f37a89d9be0791c9c72695a322307001a5d11/docs/results.md)

- **团队：Renforce Dynamics。** 在 Isaac Lab / PhysX 中提供统一的重定向、训练、完整动作评估与导出流程，覆盖 G1、Go2、A3、T1、Bumi 和 Pi+，另含 Go2 任务策略。
- **更新 · 2026-12-03** 新的指令控制流程用对抗运动先验（AMP）训练，包含 6 项速度任务、18 项地形任务和 5 项人形步态任务。单独的 G1 试验追加 5,000 次策略更新后，在保持指令不变的仿真中通过 90/90 回合。左转时脚底滑动速度仍达 0.107 m/s，未观测到持续抬脚，步态未通过作者的画面验收。 [转身时的测量记录](https://github.com/Renforce-Dynamics/trackerlab-supermimic/blob/5d1af044f1943b7f6347f14ea1d1f9dd1a58a458/docs/g1_stealth_contact_support.md)。 [来源](https://github.com/Renforce-Dynamics/trackerlab-supermimic/blob/5d1af044f1943b7f6347f14ea1d1f9dd1a58a458/README.md)
- **Update（2026-11-03 核查）：** 新增六种机器人 × 楼梯/山地/跑酷的 **18 个速度指令地形任务**，采用 MuJoCo-Warp、187 点理想高度扫描和 SuperMimic 更新流程。当前文档提供任务、训练队列及验证入口，未给出完成训练后的地形成功率；下方 PhysX 动作跟踪成绩不能移用于这些任务。 [更新来源](https://github.com/Renforce-Dynamics/trackerlab-supermimic/blob/b532cab8803b70b35fec4ea489204a5c3cf7cc14/docs/supermimic_terrain.md).
- **上游报告：** 重新评估第 32,000 次迭代的 G1 上游检查点，得到归一化回报 **0.8694663、0 / 40 条 LAFAN1 动作失败**。
- **选择时注意：** 结果使用 PhysX，而 supermimic_vibed 使用 MuJoCo Warp；各本体的动作库与训练过程不同，未见动作泛化仍未测量。 新增独立 G1 MuJoCo-Warp 训练入口及参考动作末帧 / 归一化修正；Warp 集成仅有 CPU 回归覆盖，仍需目标 GPU 验证，不能继承上述历史 PhysX 成绩。 [核查版本](https://github.com/Renforce-Dynamics/trackerlab-supermimic/blob/813f37a89d9be0791c9c72695a322307001a5d11/README.md)。

<a href="https://github.com/Renforce-Dynamics/trackerlab-supermimic/blob/29d24524f2f731bf4df75b319c3e76544165849e/docs/media/g1_dance_032000.mp4"><img src="https://raw.githubusercontent.com/Renforce-Dynamics/trackerlab-supermimic/29d24524f2f731bf4df75b319c3e76544165849e/docs/media/g1_dance_032000.gif" width="480" alt="仿真 · G1 策略与参考舞蹈"></a><br><sub>仿真 · G1 策略与参考舞蹈</sub>

<br>

<a name="standing-mbrl-vs-ppo"></a>

### Standing MBRL vs PPO [![GitHub stars](https://img.shields.io/github/stars/JackMin7/supermimic_whole_body_tracking.svg?style=social)](https://github.com/JackMin7/supermimic_whole_body_tracking/stargazers)

[仓库](https://github.com/JackMin7/supermimic_whole_body_tracking) · [实验说明](https://github.com/JackMin7/supermimic_whole_body_tracking/blob/553a7d32dc5fc00cbe6de5ee46479af2fcceeda8/docs/EXPERIMENTS.md) · [复现说明](https://github.com/JackMin7/supermimic_whole_body_tracking/blob/553a7d32dc5fc00cbe6de5ee46479af2fcceeda8/docs/REPRODUCIBILITY.md)

- **作者：JackMin7。** 将 SuperMimic 的可微世界模型训练回路用于 G1 静态站立任务，并与基于 BeyondMimic 的 RSL-RL PPO 基线比较。
- **上游报告：** 在相同 29 自由度 G1、任务、奖励，以及约 1 小时、256 个环境的训练下，MBRL 在 **20 秒和 60 秒**测试中均 **32 / 32** 成功；PPO 分别为 **12 / 32** 和 **16 / 32**。20 秒平均关节 RMSE 为 **0.144 vs 0.415 rad**。
- **选择时注意：** 只有单个训练 seed，且共用 GPU、没有扰动；32 次 rollout 是同一策略的副本，不是独立 seed。作者未声称训练速度或真机收益。 [核查版本](https://github.com/JackMin7/supermimic_whole_body_tracking/blob/553a7d32dc5fc00cbe6de5ee46479af2fcceeda8/README.md)。

<a href="https://github.com/JackMin7/supermimic_whole_body_tracking/blob/553a7d32dc5fc00cbe6de5ee46479af2fcceeda8/media/ppo_vs_mbrl_60s.mp4"><img src="https://raw.githubusercontent.com/JackMin7/supermimic_whole_body_tracking/553a7d32dc5fc00cbe6de5ee46479af2fcceeda8/media/PPO%E4%B8%8EMBRL%E7%AB%99%E7%AB%8B%E5%AF%B9%E7%85%A7_60%E7%A7%92%E5%8A%A8%E5%9B%BE.gif" width="640" alt="仿真 · PPO 与 MBRL 的 G1 站立任务 60 秒对照"></a><br><sub>仿真 · 60 秒 PPO / MBRL 原速对照；PPO 终止后画面冻结</sub>

<br>

<a name="supermimic-pytorch"></a>

### supermimic-pytorch [![GitHub stars](https://img.shields.io/github/stars/lucidrains/supermimic-pytorch.svg?style=social)](https://github.com/lucidrains/supermimic-pytorch/stargazers)

[仓库](https://github.com/lucidrains/supermimic-pytorch) · [实验](https://github.com/lucidrains/supermimic-pytorch/blob/7d3033169b0cdd4cb69120b55f0a824ace4493d6/README.md#experiments) · [测试](https://github.com/lucidrains/supermimic-pytorch/tree/7d3033169b0cdd4cb69120b55f0a824ace4493d6/tests)

- **作者：Phil Wang（lucidrains）· 2026-12-23 新增 · 2026-12-29 更新。** 非官方、可直接 `pip` 安装的 PyTorch 实现，封装了 `WorldModel`、`WorldModelTrainer` 与 `SuperMimic` 想象轨迹 BPTT 训练循环，附带 HalfCheetah、RUKA-v2 灵巧手（含 WiLoR 视频手部重定向）、Unitree Go2、Pollen MicroDuck（步态、双目崎岖地形、起身、360° 视觉躲避球与 1v1 足球）、Asimov-1 人形及 Wonik Allegro 灵巧手脚本。
- **上游报告：** 在 MuJoCo 仿真中结合前瞻接触预测（`--use_contact_aux`），README 报告 MicroDuck 约 5 分钟（约 8 万环境步）与 Asimov-1 8 分钟内从零涌现步态（8 秒测试 100% 存活、前行 +4.01 m），MicroDuck 双目崎岖地形未见地形存活率 82–88%（真值激光雷达为 97%），Allegro 旋转方块采用 PPO + PCGrad(WM-BPTT) 在 140 万步内平均转 +3.87 圈（纯 PPO 为 +1.20 圈）。
- **更新 · 2026-12-29：** 新增 Asimov-1 滚球平衡任务，使用 PopArt 值归一化、孪生平滑 critic 和对抗投掷。README 报告干净 3 模式 / 14 秒流程 100% 存活；14 秒投掷流程中存活 99.4%（10/10 次直接命中）；7 秒、约 5 m/s 投掷弹幕中存活 59.6%；策略 7 秒内向前滚动 +1.13 m。[来源](https://github.com/lucidrains/supermimic-pytorch/blob/7d3033169b0cdd4cb69120b55f0a824ace4493d6/README.md#asimov-1)。
- **选择时注意：** 未公布 GPU 型号、随机种子数或 G1 LAFAN1 / BONES-SEED 基准，成绩属于作者自建仿真实验，并非原论文复现。MIT 许可。 [核查版本](https://github.com/lucidrains/supermimic-pytorch/blob/7d3033169b0cdd4cb69120b55f0a824ace4493d6/README.md)。

<a href="https://github.com/lucidrains/supermimic-pytorch/blob/f3698d91c72b4faea17fb996f7538ef519715d26/assets/asimov/asimov_gait.mp4"><img src="https://raw.githubusercontent.com/lucidrains/supermimic-pytorch/f3698d91c72b4faea17fb996f7538ef519715d26/assets/asimov/asimov_gait.webp" width="480" alt="仿真 · 使用 SuperMimic WM-BPTT 与前瞻接触预测从零训练的 Asimov-1 步态"></a><br><sub>仿真 · SuperMimic WM-BPTT 与前瞻接触预测从零训练的 Asimov-1 人形步态；点击查看 MP4</sub>

<br>

<a name="supermimic-mjlab"></a>

<a name="-supermimic-mjlab"></a>

### ⭐ SuperMimic Mjlab [![GitHub stars](https://img.shields.io/github/stars/Breezewrf/supermimic_mjlab.svg?style=social)](https://github.com/Breezewrf/supermimic_mjlab/stargazers)

[仓库](https://github.com/Breezewrf/supermimic_mjlab) · [来源](https://github.com/Breezewrf/supermimic_mjlab/blob/890f26fc606db92d62bf196a182e88595c331174/README.md#bones-seed-checkpoint-and-evaluation) · [速度跟踪](https://github.com/Breezewrf/supermimic_mjlab/blob/890f26fc606db92d62bf196a182e88595c331174/README.md#velocity-tracking)

**更新 · 2026-12-29** `main` 现加入由指令驱动的速度跟踪（前后、侧向速度与偏航角速度），与动作跟踪共享解码器和世界模型，并合并了此前 `gait` 分支上的步态相位参考基线。下方 BONES-SEED 结果属于 `main`；本次更新没有报告速度跟踪基准。

**作者：Breezewrf。** 2026-12-29 更新。 单张 RTX 6000 Ada 在筛选后的 128,961 段 BONES-SEED 动作上训练 10,000 轮，采样与优化共 4 小时 18 分钟。另用 1 小时 45 分钟评测整个训练集，完成 128,728 段（99.82%），归一化回报 0.9212。此前 RTX A6000 的 4 小时记录对应 LAFAN。

<a href="https://github.com/Breezewrf/supermimic_mjlab/blob/890f26fc606db92d62bf196a182e88595c331174/README.md#bones-seed-checkpoint-and-evaluation"><img src="https://raw.githubusercontent.com/Breezewrf/supermimic_mjlab/890f26fc606db92d62bf196a182e88595c331174/src/assets/motions/examples/C5_-_walk_to_run_stageii.gif" width="480" alt="Breezewrf 演示。图中是分布外的走路转跑步示例，上述完成数来自 BONES-SEED 训练动作库。"></a><br><sub>Breezewrf 演示。图中是分布外的走路转跑步示例，上述完成数来自 BONES-SEED 训练动作库。</sub>

<details>
<summary>此前的实验记录与演示</summary>

[仓库](https://github.com/Breezewrf/supermimic_mjlab) · [安装](https://github.com/Breezewrf/supermimic_mjlab/blob/a7cee74636a4c596cd8710f8c2e51f82d78bb150/doc/setup_en.md) · [消融实验与检查点](https://github.com/Breezewrf/supermimic_mjlab/blob/a7cee74636a4c596cd8710f8c2e51f82d78bb150/README.md#ablation-results-and-released-checkpoint)

- **作者：Breezewrf。** 基于 mjlab 为 Unitree G1 独立复现 SuperMimic，提供完整的性能提升消融实验、多动作与速度训练、OOD 动作回放、video2motion、完整动作评估，以及已发布的策略与世界模型检查点。
- **上游报告：** 所选检查点在全部 40 条 LAFAN 动作的固定起点、完整片段确定性评估中，达到 **40 / 40 成功、平均完成率 100%、归一化回报 0.8528**。使用 **单张 RTX A6000 48 GB**、4,096 个环境和 FP32 网络，训练 **15,000 次迭代约需 4 小时**。
- **性能提升消融：** 完整记录从 Actor/Critic 输入归一化，依次加入躯干坐标系下的动作朝向锚点、世界模型归一化及修正余弦学习率调度的提升过程：在全部 40 条动作、15,000 次迭代的评估中，归一化回报均值为 **0.6016 → 0.8130 → 0.8504 → 0.8526**。最终重复运行均值与上述所选检查点分数分别报告。 新版文档新增 RoboJuDo-Plus 的 SuperMimic 部署入口；作者报告使用 G1 **23DoF** 真机，速度跟踪仍在开发。 [核查版本](https://github.com/Breezewrf/supermimic_mjlab/blob/a7cee74636a4c596cd8710f8c2e51f82d78bb150/README.md)。

<a href="https://github.com/Breezewrf/supermimic_mjlab/blob/77183062eb92026bfbee2daf276f87cad36fd957/doc/assets/demo_v0.gif"><img src="assets/community/mjlab-demo.gif" width="480" alt="仿真 · SuperMimic Mjlab 动作回放的 12 秒截取"></a><br><sub>仿真 · 60.8 秒动作回放中的 12 秒片段；点击查看上游完整 GIF</sub>

</details>

<br>

<a name="supermimic_vibe"></a>

### supermimic_vibe [![GitHub stars](https://img.shields.io/github/stars/dhmbb2/supermimic_vibe.svg?style=social)](https://github.com/dhmbb2/supermimic_vibe/stargazers)

[仓库](https://github.com/dhmbb2/supermimic_vibe) · [安装](https://github.com/dhmbb2/supermimic_vibe/blob/d0934d069207ee745be8489d9631a8314c94c1f3/README.md#setup) · [结果记录](https://github.com/dhmbb2/supermimic_vibe/blob/d0934d069207ee745be8489d9631a8314c94c1f3/notes/RESULTS.md)

- **作者：dhmbb2。** 在 mjlab / MuJoCo Warp 中独立复现 G1 跟踪，并逐项记录 PPO-Sim/PPO-WM、critic、想象时域、推力恢复、速度控制、BONES-SEED 扩容及 SONIC 对照。
- **上游报告：** 单张 RTX A6000 上，LAFAN1 在 **1.34 小时**达到回报 **0.833**，最佳检查点为 **11.4 小时、0.947、0 / 40 失败**。在 **128,904 条 BONES-SEED** 上，让半数环境无探索噪声采集的改动配置，在 **14.4 小时**达到 **0.923、45 / 128,904 失败**；耗时均不含评测。
- **选择时注意：** 无噪声采集比例是论文之外的改动。贴近论文的 BONES-SEED 运行在约 6 小时后崩溃，双卡“零失败”未复现；这些负结果与消融一并公开。A6000 与论文 H100 耗时不作等价比较，未覆盖真机迁移。 [核查版本](https://github.com/dhmbb2/supermimic_vibe/blob/d0934d069207ee745be8489d9631a8314c94c1f3/README.md)。

<a href="https://github.com/dhmbb2/supermimic_vibe/blob/072f0910dadc9d95c720e625b546120e9ce917c9/README.md"><img src="assets/community/vibe-results.png" width="720" alt="历史报告截图 · 较早的 A6000 实验；最新结果见上文"></a><br><sub>历史报告截图 · 较早的 A6000 实验；最新结果见上文</sub>

<br>

<a name="supermimic-on-locomujoco"></a>

### SuperMimic on LocoMuJoCo [![GitHub stars](https://img.shields.io/github/stars/Alchedata/supermimic-locomujoco.svg?style=social)](https://github.com/Alchedata/supermimic-locomujoco/stargazers)

[仓库](https://github.com/Alchedata/supermimic-locomujoco) · [安装](https://github.com/Alchedata/supermimic-locomujoco/blob/5b1bcfd717dd25699616b7ee1f421a9133570b6b/README.md#setup) · [结果](https://github.com/Alchedata/supermimic-locomujoco/blob/5b1bcfd717dd25699616b7ee1f421a9133570b6b/README.md#results)

- **团队：Alchedata。** 用 JAX 与 LocoMuJoCo 将方法移植到 H1，在 MLP、残差专家、动作敏感度和可信度相关的世界模型变体之外，新增**全状态 ODE 世界模型**和**抗饱和正则化**。
- **上游报告：** 固定 5,000 次迭代检查点、160 个初始状态时，在 Euler ODE 模型上增加抗饱和正则化，在三个 seed 上把总失败数从 **15 / 480 降到 1 / 480**。种子 43 从 **878.71 / 15 次失败**提升到 **935.38 / 0 次**，种子 42 则略有变差，因此并非所有 seed 都提高分数。
- **选择时注意：** 指标是 LocoMuJoCo 回合回报，与 G1 归一化跟踪分数不同；中点 ODE 加速实验仍在进行，未作为已完成结果计入。代码现已采用 Apache-2.0 许可（12 月 28 日加入）。 [核查版本](https://github.com/Alchedata/supermimic-locomujoco/blob/5b1bcfd717dd25699616b7ee1f421a9133570b6b/README.md)。

<a href="https://github.com/Alchedata/supermimic-locomujoco/blob/de9f39191b9e8b87ff1afd2b0129dd93d4795e8c/docs/figures/return_vs_step.png"><img src="assets/community/locomujoco-results.png" width="720" alt="训练曲线 · ODE 与抗饱和变体的回报随训练步数变化"></a><br><sub>上游训练曲线 · ODE 与抗饱和变体，固定 5k 评估检查点</sub>

<br>

<a name="supermimic-lab"></a>

### SuperMimic Lab [![GitHub stars](https://img.shields.io/github/stars/chu-fa/isaaclab-supermimic.svg?style=social)](https://github.com/chu-fa/isaaclab-supermimic/stargazers)

[仓库](https://github.com/chu-fa/isaaclab-supermimic) · [安装](https://github.com/chu-fa/isaaclab-supermimic/blob/d350e4378c6dc08a3f2a1d35d47b45d83db0e081/docs/SETUP.md) · [自定义任务](https://github.com/chu-fa/isaaclab-supermimic/blob/d350e4378c6dc08a3f2a1d35d47b45d83db0e081/docs/CUSTOM_TASKS.md)

- **作者：chu-fa。** 将 SuperMimic learner 和 runner 整理为可复用的 Isaac Lab 自定义任务接口，附可单独安装的 AGIBOT A3 示例。
- **提供内容：** 提供任务接口约定、安装说明和后端验证记录；自定义任务需要提供可微状态、观测、奖励与终止函数。
- **选择时注意：** 面向 Isaac Lab 3 开发版 API；A3 预览中的各片段独立初始化，尚未确立收敛、后端等价性或真机部署结果。 [核查版本](https://github.com/chu-fa/isaaclab-supermimic/blob/d350e4378c6dc08a3f2a1d35d47b45d83db0e081/README.md)。

<a href="https://github.com/chu-fa/isaaclab-supermimic"><img src="https://raw.githubusercontent.com/chu-fa/isaaclab-supermimic/d350e4378c6dc08a3f2a1d35d47b45d83db0e081/docs/media/a3_reference_vs_policy.webp" width="480" alt="A3 参考 / 策略 · 各片段分别初始化"></a><br><sub>A3 参考 / 策略 · 各片段分别初始化</sub>

<br>

<a name="supermimickit"></a>

<a name="omega-tracker"></a>

### Ω-Tracker（原 SuperMimicKit） [![GitHub stars](https://img.shields.io/github/stars/OMEGA-i/OmegaTracker.svg?style=social)](https://github.com/OMEGA-i/OmegaTracker/stargazers)

[仓库](https://github.com/OMEGA-i/OmegaTracker) · [来源](https://github.com/OMEGA-i/OmegaTracker/blob/4365aadaebdc1c871f00afc7023f757e8a342976/pretrained/courses-20261107/README.md) · [浏览器演示](https://omega-i.github.io/OmegaTracker/) · [指南](https://github.com/OMEGA-i/OmegaTracker/blob/4365aadaebdc1c871f00afc7023f757e8a342976/GUIDE.md)

**团队：OMEGA-i · 由 SuperMimicKit 改名 · 2026-12-29 更新。** 面向 G1、H2、A3、SIH2300 的非官方 SuperMimic 复现。浏览器演示为每个本体提供 4 个按验证集选出的 ONNX 策略（LaFAN、BONES-SEED 和两个迁移课程），支持参考回放、拖动连杆和改变摩擦。当前最新公开数字仍为 16 套课程权重及其留出集结果：G1 课程 c 在 BONES-SEED 上回报 0.87214、失败 27/13,023；LaFAN 失败 6/8，GRAIL 失败 1,437/2,079。这些课程的耗时和 GPU 型号未报告。核查版本未找到仓库顶层代码许可证。

<a href="https://omega-i.github.io/OmegaTracker/"><img src="https://raw.githubusercontent.com/OMEGA-i/OmegaTracker/4365aadaebdc1c871f00afc7023f757e8a342976/pages/preview.png" width="480" alt="Ω-Tracker 浏览器演示：可选 G1、H2、A3 与 SIH2300 策略"></a><br><sub>Ω-Tracker 浏览器演示 · 每个本体 4 个按验证集选出的策略，支持参考回放与交互扰动</sub>

<details>
<summary>此前的实验记录与演示</summary>

[仓库](https://github.com/OMEGA-i/SuperMimicKit) · [预览版发布](https://github.com/OMEGA-i/SuperMimicKit/releases/tag/demo-preview-20261024) · [评估与限制](https://github.com/OMEGA-i/SuperMimicKit/blob/6697ff8ca53adc9233ded12a7c8777610ca1154d/docs/preview-release.md)

- **团队：OMEGA-i。** 面向 G1、H2 和 A3 的独立 MuJoCo Warp 实现，提供动作重定向、策略／世界模型 ONNX 导出及 WebGPU 浏览器预览。
- **上游报告：** 分别公开 G1/H2 的 train40 与未见动作 val37 评估。G1 55.5k 预览在 train40 上为 **0.7990、3 / 40 失败**，val37 上为 **0.3103、31 / 37 失败**；A3 100k 完整动作评估仍待完成。
- **选择时注意：** 当前是实验性预览，未见动作跟踪较弱，后期检查点出现过回退；需自行提供获许可的动作数据，核查版本中未找到仓库顶层代码许可证。 [核查版本](https://github.com/OMEGA-i/SuperMimicKit/blob/6697ff8ca53adc9233ded12a7c8777610ca1154d/README.md)。

<a href="https://github.com/OMEGA-i/SuperMimicKit/blob/6697ff8ca53adc9233ded12a7c8777610ca1154d/docs/media/teaser.mp4"><img src="https://raw.githubusercontent.com/OMEGA-i/SuperMimicKit/6697ff8ca53adc9233ded12a7c8777610ca1154d/docs/media/teaser.gif" width="480" alt="浏览器预览 · G1 / H2 / A3"></a><br><sub>浏览器预览 · G1 / H2 / A3</sub>

</details>

<br>

<a name="supermimic-on-rtx-5080"></a>

### SuperMimic on RTX 5080 [![GitHub stars](https://img.shields.io/github/stars/rzc156/supermimic-rtx5080.svg?style=social)](https://github.com/rzc156/supermimic-rtx5080/stargazers)

[仓库](https://github.com/rzc156/supermimic-rtx5080) · [复现分析](https://github.com/rzc156/supermimic-rtx5080/blob/df967c61c29a2ed9ba6b188e1607ba59225fe8a7/REPRODUCTION_ANALYSIS.md) · [评测视频](https://github.com/rzc156/supermimic-rtx5080/blob/df967c61c29a2ed9ba6b188e1607ba59225fe8a7/results/lafan1_anchor/videos/index.html)

- **作者：rzc156。** 基于 CuboiLeo 的独立 mjlab 复现，面向单张 **16 GB RTX 5080**，使用 2,048 个训练环境和额外锚点相对观测。
- **Update（2026-11-03 核查）：** 新增原 **40k 检查点**的六项 GIF 画廊（行走、冲刺、舞蹈、拳击及起身）；演示从长动作中选取片段，评测仍从第 0 帧运行完整动作。此次是展示更新，训练成绩沿用下方原记录。 [更新来源](https://github.com/rzc156/supermimic-rtx5080/blob/c87455717c626c45fecd7c178d2ebb066429c3b1/README.md).
- **上游报告：** **40k** 检查点训练 **2.7 小时**后达到 **0.8515 平均回报 / 0.8608 步加权回报**，**2 / 40 失败**；48k 检查点训练 **3.3 小时**，三次评测均值为 **0.8375**，**4–6 / 40 失败**。
- **选择时注意：** 只有单个训练 seed，且额外锚点观测使其不等价于论文观测口径。作者以 40k 为重点检查点，但 40k/44k/48k 的差异仍需多 seed 验证。 [核查版本](https://github.com/rzc156/supermimic-rtx5080/blob/df967c61c29a2ed9ba6b188e1607ba59225fe8a7/README.md)。

<a href="https://github.com/rzc156/supermimic-rtx5080/blob/df967c61c29a2ed9ba6b188e1607ba59225fe8a7/results/lafan1_anchor/videos/index.html"><img src="https://raw.githubusercontent.com/rzc156/supermimic-rtx5080/df967c61c29a2ed9ba6b188e1607ba59225fe8a7/results/lafan1_anchor/gifs/walk1.gif" width="480" alt="仿真 · RTX 5080 复现策略执行 G1 行走"></a><br><sub>仿真 · 40k 检查点在 15 秒 LAFAN1 行走片段上的回放；点击查看全部七段视频</sub>

<br>

## 感知、地形与四足任务

视觉、高度扫描、地形与四足任务适配。

<a name="instinctmj--supermimic"></a>

<a name="-instinctmj--supermimic"></a>

### ⭐ InstinctMJ · SuperMimic [![GitHub stars](https://img.shields.io/github/stars/project-instinct/InstinctMJ.svg?style=social)](https://github.com/project-instinct/InstinctMJ/stargazers)

[仓库](https://github.com/project-instinct/InstinctMJ/tree/supermimic) · [方法与结果](https://github.com/project-instinct/InstinctMJ/blob/03563ee02665f327425106372264070315673748/src/instinct_mj/rl/supermimic/README.md#results) · [发布资源](https://github.com/project-instinct/InstinctMJ/releases)

- **团队：Project Instinct。** 在 mjlab / instinct_rl 中实现 G1 感知式地形跟踪，提供两条路线：**Render** 从预测状态光线投射深度图，**Latent** 预测深度编码特征。两者传给 actor 的编码特征均使用 stop-gradient；编码器通过重建学习，Render 另加逐渐退火的价值头。
- **更新 · 2026-12-14** [`supermimic` 分支](https://github.com/project-instinct/InstinctMJ/commit/f40bcf0f20123147f7c518ec6da989e511c4ec11)现要求 Python 3.11–3.13、mjlab 1.6.1 和 MuJoCo Warp 4.0.1，调整了光线投射和环境重置。下方成绩来自升级前的版本。
- **上游报告：** 单张 RTX 3090、1,024 个训练环境、**8,000 次迭代**，在 10 条动作上 **Render 成功率 94.9%，Latent 96.9%**。Render 约需 **2.7 小时**，评测采用 3 个种子 × 256 环境；报告只有 **1 个训练种子**，Latent 来自代码合并前的原运行，使用 128 个评测环境。
- **选择时注意：** 使用 **supermimic 分支**。Render 去掉价值头后为 **91.0%**；已移除的纯策略梯度训练编码器方案退化到随机编码器以下。两条路线的评测配置不同；渲染使用已知场景网格，不等于未知真实环境感知。遵循 CC BY-NC 4.0 许可。 [核查版本](https://github.com/project-instinct/InstinctMJ/blob/03563ee02665f327425106372264070315673748/src/instinct_mj/rl/supermimic/README.md)。

<a href="https://github.com/project-instinct/InstinctMJ/blob/03563ee02665f327425106372264070315673748/src/instinct_mj/rl/supermimic/assets/two_methods.png"><img src="https://raw.githubusercontent.com/project-instinct/InstinctMJ/03563ee02665f327425106372264070315673748/src/instinct_mj/rl/supermimic/assets/two_methods.png" width="720" alt="方法对照 · Render 与 Latent 视觉路线"></a><br><sub>方法对照 · Render 与 Latent 视觉路线</sub>

<br>

<a name="terrain-grounded-imagination"></a>

<a name="-terrain-grounded-imagination"></a>

### ⭐ Terrain-Grounded Imagination [![GitHub stars](https://img.shields.io/github/stars/leggedrobotics/terrain-grounded-imagination.svg?style=social)](https://github.com/leggedrobotics/terrain-grounded-imagination/stargazers)

[仓库](https://github.com/leggedrobotics/terrain-grounded-imagination) · [来源](https://github.com/leggedrobotics/terrain-grounded-imagination/blob/7dc5dbe007f109e70dd404fcd83120882ac3813d/README.md)

**作者：Matthias Heyrman。** 2026-12-03 更新。 论文版加入 3D 地形，2.5D G1 测试扩至 13 类地形，其中 5 类训练时留出。单张 RTX PRO 6000 训练 7.5 小时后，2.5D G1 在 Newton 的 5 种子平均成功率为 91.8%，同设置下 PPO 为 84.9%。另一套 3D G1 策略在单张 RTX 5080 上训练 12.1 小时，无推扰的 2,048 回合成功率为 99.7%。3D ANYmal-D 在单张 RTX PRO 6000 上训练 5.6 小时，5 种子平均成功率 91.0%。作者另有 2.5D G1 在楼梯和床垫上的真机录像。

<a href="https://github.com/leggedrobotics/terrain-grounded-imagination/blob/ac75a3233f4fcdffb9d677be9d7284fb801a7619/README.md#3d-tgi-with-unitree-g1"><img src="https://raw.githubusercontent.com/leggedrobotics/terrain-grounded-imagination/ac75a3233f4fcdffb9d677be9d7284fb801a7619/media/g1_3d_lowbar.gif" width="480" alt="TGI 作者演示。看仿真 G1 如何蹲下穿过低杆，青色点是策略观测到的激光雷达点。"></a><br><sub>TGI 作者演示。看仿真 G1 如何蹲下穿过低杆，青色点是策略观测到的激光雷达点。</sub>

<details>
<summary>此前的实验记录与演示</summary>

[仓库](https://github.com/leggedrobotics/terrain-grounded-imagination) · [训练](https://github.com/leggedrobotics/terrain-grounded-imagination/blob/8d71d8fa6734088b8ba4f3c846b09aa909e29816/README.md#training) · [结果](https://github.com/leggedrobotics/terrain-grounded-imagination/blob/8d71d8fa6734088b8ba4f3c846b09aa909e29816/README.md#results)

- **作者：Matthias Heyrman。** 方法扩展：在 Isaac Lab 3 中实现 G1 在楼梯、沟壑和梅花桩上的感知式行走，把 SuperMimic 的训练方式用于 Watch Your Step 的落脚点门控感知。世界模型只学习机器人自身动力学；地形、奖励和感知通过可微查询从仿真器高度图读取。
- **上游报告：** 在单张 RTX 4090 上训练 **4 万次迭代、5.4 小时**后，可在仿真中稳定走过稀疏和崎岖地形。
- **选择时注意：** 任务是速度指令行走，不是动作跟踪。已在真机上测试，README 中有一段真机视频。提供 MuJoCo sim2sim 脚本和 ONNX 导出。MIT 许可。 [核查版本](https://github.com/leggedrobotics/terrain-grounded-imagination/blob/8d71d8fa6734088b8ba4f3c846b09aa909e29816/README.md)。

<a href="https://github.com/leggedrobotics/terrain-grounded-imagination/blob/8d71d8fa6734088b8ba4f3c846b09aa909e29816/media/course.gif"><img src="https://raw.githubusercontent.com/leggedrobotics/terrain-grounded-imagination/8d71d8fa6734088b8ba4f3c846b09aa909e29816/media/course.gif" width="480" alt="仿真 · G1 走过倾斜石板、楼梯和梅花桩"></a><br><sub>仿真 · G1 走过倾斜石板、楼梯和梅花桩</sub>

</details>

<br>

<a name="supervisualmimic"></a>

<a name="-supervisualmimic"></a>

### ⭐ SuperVisualMimic [![GitHub stars](https://img.shields.io/github/stars/SuperVisualMimic/SuperVisualMimic.svg?style=social)](https://github.com/SuperVisualMimic/SuperVisualMimic/stargazers)

[仓库](https://github.com/SuperVisualMimic/SuperVisualMimic) · [论文](https://arxiv.org/abs/2612.23596) · [项目主页](https://supervisualmimic.github.io/) · [网页交互演示](https://supervisualmimic.github.io/#demo) · [基线与结果](https://github.com/SuperVisualMimic/SuperVisualMimic/blob/cf889b3f23abd894812b4dd0877268d08aa7a052/baselines/README.md) · [数据集](https://github.com/SuperVisualMimic/SuperVisualMimic/blob/cf889b3f23abd894812b4dd0877268d08aa7a052/docs/DATA.md) · [G1 真机录像](https://supervisualmimic.github.io/#hardware)

- **作者：Yilang Liu、Haoxiang You、Xihang Yu、Eric Yang Yu 等 · 2026-12-23 新增。** 基于官方 SuperMimic（`HybridRobotics/supermimic`）扩展出面向 Unitree G1 的单阶段深度感知控制：单一策略直接读取机载深度图与方向指令，跨越沟壑、攀爬高墙并落地滚翻，无需额外的教师—学生蒸馏阶段。
- **上游报告：** 单张 NVIDIA RTX PRO 6000 Blackwell（96 GB，4,096 并行环境，3 次运行均值），**Parkour16**（16 类障碍；1,322 条训练 / 296 条留出）训练至 90,000 轮需 **6.9 小时**（基线对比表计入全流程共 7.6 小时），**PHP5**（5 组 PHP 技能包；266 条训练 / 30 条留出）训练至 20,000 轮需 **1.6 小时**。在未见地形的 185 条留出障碍动作上（按 clock 与 commander 及末 4 个检查点平均），`svm train` 三个种子分别完成 **162.9 / 163.9 / 154.9** 条，高于两阶段 `tracker + distill-ppo` 的 `126.8 / 126.1 / 133.5`（4.1 + 8.2 小时），而 `wm-ppo` 与 `ppo` 均不超过 0.5 条。
- **选择时注意：** 附浏览器交互仿真与 4 段 G1 真机机载深度定性演示（50.8 cm 支撑跳、40 cm 跨沟、38.1 cm 登箱、50.8 cm 手撑攀箱）；目前尚未公布真机统计成功率，仓库不分发预训练权重（需运行 `svm train` 从零训练），真机部署代码标注为即将开源。Apache-2.0 许可。 [核查版本](https://github.com/SuperVisualMimic/SuperVisualMimic/blob/cf889b3f23abd894812b4dd0877268d08aa7a052/README.md)。

<a href="https://supervisualmimic.github.io/#vision"><img src="https://raw.githubusercontent.com/SuperVisualMimic/SuperVisualMimic/cf889b3f23abd894812b4dd0877268d08aa7a052/docs/media/parkour.gif" width="480" alt="SuperVisualMimic · 仿真 Unitree G1 根据机载深度射线连续跨沟、攀爬 1.34 m 高墙并滚翻起身"></a><br><sub>SuperVisualMimic · 仿真 G1 凭机载深度（蓝色射线）连续跨沟、爬上 1.34 m 高墙并滚翻起身；点击查看项目视觉与真机视频。</sub>

<br>

<a name="go2-supermimic"></a>

<a name="-go2-supermimic"></a>

### ⭐ Go2-SuperMimic [![GitHub stars](https://img.shields.io/github/stars/Zhengtianjin/go2-supermimic.svg?style=social)](https://github.com/Zhengtianjin/go2-supermimic/stargazers)

[仓库](https://github.com/Zhengtianjin/go2-supermimic) · [快速开始](https://github.com/Zhengtianjin/go2-supermimic/blob/d9eee9b3f248e5300e636c433255db2c1c3e086a/README.md#-quickstart) · [预训练策略](https://github.com/Zhengtianjin/go2-supermimic/blob/d9eee9b3f248e5300e636c433255db2c1c3e086a/README.md#pretrained-policies)

- **作者：Zhengtianjin。** 在 mjlab 中将方法用于 Unitree Go2 追逐与闪避，覆盖平地、障碍和地形场景，接入激光或高度扫描输入。
- **提供内容：** 公开平地、障碍、地形三类 actor，以及评估与录制工具；仅下载 actor 可以回放，恢复训练还需要世界模型与 critic。
- **选择时注意：** 目前只有仿真验证，目标感知来自仿真真值；发布的地形策略在最难设置下仍会摔倒或撞杆。 [核查版本](https://github.com/Zhengtianjin/go2-supermimic/blob/d9eee9b3f248e5300e636c433255db2c1c3e086a/README.md)。

<a href="https://github.com/Zhengtianjin/go2-supermimic"><img src="https://raw.githubusercontent.com/Zhengtianjin/go2-supermimic/054a13c13285a1c94b2e69dc8ac7331f9a8c71cf/resources/terrain.gif" width="480" alt="仿真 · Go2 地形追逐与闪避"></a><br><sub>仿真 · Go2 地形追逐与闪避</sub>

<br>

<a name="xsoma"></a>

<a name="-xsoma"></a>

### ⭐ XSoma [![GitHub stars](https://img.shields.io/github/stars/nico-bohlinger/xsoma.svg?style=social)](https://github.com/nico-bohlinger/xsoma/stargazers)

[仓库](https://github.com/nico-bohlinger/xsoma) · [运行 v5](https://github.com/nico-bohlinger/xsoma/blob/0818f0495b6abbab9bcc98ee485a1b83cbb1ea90/README.md#getting-started) · [结果](https://github.com/nico-bohlinger/xsoma/blob/0818f0495b6abbab9bcc98ee485a1b83cbb1ea90/docs/details.md#results) · [逐种子日志](https://github.com/nico-bohlinger/xsoma/tree/0818f0495b6abbab9bcc98ee485a1b83cbb1ea90/results/xsoma_v5) · [论文](https://nico-bohlinger.github.io/papers/2026_xmimic_xsoma.pdf)

- **Nico Bohlinger、Jan Peters · v5 更新 · 2026-12-29。** G1 在 Holosoma 起伏地面上跟随速度指令。训练仍用 NablaEngine，评测仍用 MuJoCo Warp（2,048 台机器人 × 20 秒确定性回合，半尺寸地形）。单卡和四卡预设现在都可在 1 分钟内完成训练。
- **单张 H100 4.2 秒（4 张 6.2 秒）达标。** 本目录根据 5 份逐种子日志复算为 **4.18 秒 / 6.17 秒**。完整训练 58 秒 / 31 秒，最终回报 **301.3 / 301.2**，摔倒率 0.30% / 0.21%。单卡训练 15 分钟后回报 304.5、摔倒率 0.30%；∇PO 达标需 54 秒，FastSAC 756 秒（12.6 分钟），PPO 15 分钟内未达标。
- **计时变化与硬件限制。** v5 从程序启动开始计时；v1–v4 未计入启动，故其 0.99 秒 / 1.75 秒不能直接比较。最终 v5 策略在加入双腿接触评测后 0 / 1,000 次摔倒，但刚达标的首批策略在这些回合中仍有 15% 摔倒。结果均为仿真。

<a href="https://github.com/nico-bohlinger/xsoma/blob/0818f0495b6abbab9bcc98ee485a1b83cbb1ea90/README.md"><img src="https://raw.githubusercontent.com/nico-bohlinger/xsoma/0818f0495b6abbab9bcc98ee485a1b83cbb1ea90/figures/xsoma.gif" width="480" alt="Bohlinger 与 Peters 原图。XSoma 策略在 MuJoCo 中控制 G1 走过 Holosoma 起伏地面和浅坑。"></a><br><sub>Bohlinger 与 Peters · XSoma 策略仿真演示；上方 v5 训练时间从程序启动开始计算。</sub>

<details>
<summary>2026-12-23 · XSoma v4 结果（0.99 秒 / 1.75 秒）与演示</summary>

[仓库](https://github.com/nico-bohlinger/xsoma) · [运行 v4](https://github.com/nico-bohlinger/xsoma/blob/22f1d3ce2abedfb9a88d1f9490ec2342cd0f1263/README.md#how-to-run) · [结果](https://github.com/nico-bohlinger/xsoma/blob/22f1d3ce2abedfb9a88d1f9490ec2342cd0f1263/README.md#results) · [计时与日志](https://github.com/nico-bohlinger/xsoma/blob/22f1d3ce2abedfb9a88d1f9490ec2342cd0f1263/results/README.md) · [论文（v1）](https://arxiv.org/pdf/2611.20452)

- **Nico Bohlinger、Jan Peters · v4 更新 · 2026-12-23。** G1 在 Holosoma 起伏地面上跟随速度指令。训练采用 NablaEngine 1.0.5、镜像权重共享世界模型、NorMuon、融合 CUDA 内核与两级 AOT 缓存，并新增可选 `fullret*` 与 `sim2real*` 预设。评测仍用原版 MuJoCo Warp（2,048 台机器人各走 20 秒确定性回合，半尺寸地形）。
- **4 张 H100 SXM 80 GB 平均 0.99 秒（0.71–1.08 秒），单卡 1.75 秒（1.32–2.17 秒）。** 每种配置各跑 8 次，线速度与偏航角速度跟踪奖励连续 3 个检查点达到 ≥0.95 / ≥0.8 且后续零回落（同机 v1 对照为 40.79 秒 / 126.82 秒；Holosoma FastSAC 为 566.4 秒）。
- 预热计时扣除启动、编译、cuBLAS 预热和前 20 轮（按[四卡 8 份评测日志](https://github.com/nico-bohlinger/xsoma/tree/22f1d3ce2abedfb9a88d1f9490ec2342cd0f1263/results/xsoma_v4_4gpu)的 `wall_s` 均值，从程序启动到达标点为 **20.84 秒**，单卡为 **15.17 秒**；热缓存 AOT 启动 4 卡 2.9–3.0 秒、单卡 2.6 秒）。在不预热严格计时（`best4r`，4 次运行）下，达标用时为 **1.89 秒**（1.88–1.89 秒）。

<a href="https://github.com/nico-bohlinger/xsoma/blob/22f1d3ce2abedfb9a88d1f9490ec2342cd0f1263/README.md#results"><img src="https://raw.githubusercontent.com/nico-bohlinger/xsoma/22f1d3ce2abedfb9a88d1f9490ec2342cd0f1263/figures/xsoma.gif" width="480" alt="Bohlinger 与 Peters 原图。XSoma v4 策略在 MuJoCo 中控制 G1 走过 Holosoma 起伏地面和浅坑。"></a><br><sub>Bohlinger 与 Peters 原图。XSoma v4 策略在 MuJoCo 中控制 G1 走过 Holosoma 起伏地面和浅坑，0.99 秒为 4 卡预热计时 8 次均值。</sub>

</details>

<details>
<summary>2026-12-14 · XSoma v2 结果（1.24 秒 / 2.66 秒）与演示</summary>

[仓库](https://github.com/nico-bohlinger/xsoma) · [运行 v2](https://github.com/nico-bohlinger/xsoma/blob/f05c91249b1ea7e78cc7684254465701449941df/README.md#how-to-run) · [结果](https://github.com/nico-bohlinger/xsoma/blob/f05c91249b1ea7e78cc7684254465701449941df/README.md#results) · [计时与日志](https://github.com/nico-bohlinger/xsoma/blob/f05c91249b1ea7e78cc7684254465701449941df/results/README.md)

- **Nico Bohlinger、Jan Peters · v2 更新 · 2026-12-14。** 训练改用 NablaEngine，评测仍用 MuJoCo Warp（半尺寸地形 2,048 台机器人各 20 秒）。
- **4 张 H100 SXM 80 GB 平均 1.24 秒，单卡 2.66 秒**（各 4 次，预热计时；4 卡从启动计 `wall_s` 均值为 27.0 秒，单卡计入首次运行时调用但不含编译为 2.86 秒）。

<a href="https://github.com/nico-bohlinger/xsoma/blob/f05c91249b1ea7e78cc7684254465701449941df/README.md#results"><img src="https://raw.githubusercontent.com/nico-bohlinger/xsoma/f05c91249b1ea7e78cc7684254465701449941df/figures/xsoma.gif" width="480" alt="Bohlinger 与 Peters 原图。看训练 1.6 秒的策略在 MuJoCo 中控制 G1 走过起伏地面，左侧 1.24 秒是平均达标用时。"></a><br><sub>Bohlinger 与 Peters 原图。看训练 1.6 秒的策略在 MuJoCo 中控制 G1 走过起伏地面，左侧 1.24 秒是平均达标用时。</sub>

</details>

<details>
<summary>2026-12-03 · XSoma v1 结果与演示</summary>

[仓库](https://github.com/nico-bohlinger/xsoma) · [安装](https://github.com/nico-bohlinger/xsoma/blob/835410a2646c224addd536b3fb857ca84260ff7a/README.md#how-to-run) · [结果](https://github.com/nico-bohlinger/xsoma/blob/835410a2646c224addd536b3fb857ca84260ff7a/README.md#results) · [论文](https://nico-bohlinger.github.io/papers/2026_xmimic_xsoma.pdf)

- **作者：Nico Bohlinger、Jan Peters（TU Darmstadt）。** 把 XMimic 的 JAX 训练用于行走，学习 Holosoma（Amazon FAR）的 G1 崎岖地形速度跟踪任务。Holosoma 的奖励、终止条件、指令、随机化、推扰和地形都用 JAX 重写，并与 Holosoma 自身的环境对照测试。世界模型只预测机器人自身的动力学。想象步用 Holosoma 原有的奖励和终止条件打分，并像 Terrain-Grounded Imagination 一样读取脚下的精确地形高度，想象时域为一秒，不使用 critic。多卡时一张卡采集数据并训练世界模型，其余每张卡各算一个策略梯度，所有卡依次应用这些梯度。
- **上游报告：** 在 H100 上，达到 Holosoma 为 FastSAC 设定的跟踪门槛（线速度跟踪 ≥ 0.95、偏航角速度跟踪 ≥ 0.8，连续三个检查点保持，用 2048 个机器人和确定性动作评测），四张 H100 用 **0.77 分钟**（8 次运行均如此），单卡 **2.50 分钟**（5 次运行），而 Holosoma 的 FastSAC 单卡需 **9.44 分钟**（8 次运行），分别快 **12.3 倍**和 **3.8 倍**，环境步数为 500 万对 4000 万。Holosoma 的 PPO 在 60 分钟内未达到门槛（4 次运行）。训练 15 分钟后，单卡 XSoma 的速度误差为 0.33 m/s，FastSAC 为 0.49 m/s，两者摔倒的回合都不到 1%。
- **选择时注意：** 任务是速度指令行走，不是动作跟踪，策略使用 Holosoma 的盲走观测。两个基线未经修改，运行在 Holosoma 的 MuJoCo Warp 后端和 Holosoma 为该后端推荐的半尺寸地形上，而不是其默认的 Isaac Sim。XSoma 的仿真器为每块地形单独建一个高度场，因为 MuJoCo Warp 与单个大高度场的碰撞在远离中心处会失效。时间不含启动和编译。仅有仿真结果，没有真机结果。MIT 许可，源自 Holosoma 的部分为 Apache-2.0。 [核查版本](https://github.com/nico-bohlinger/xsoma/blob/835410a2646c224addd536b3fb857ca84260ff7a/README.md)。

<a href="https://github.com/nico-bohlinger/xsoma/blob/835410a2646c224addd536b3fb857ca84260ff7a/README.md"><img src="https://raw.githubusercontent.com/nico-bohlinger/xsoma/835410a2646c224addd536b3fb857ca84260ff7a/figures/xsoma.gif" width="480" alt="仿真 · 在四张 H100 上训练 46 秒后的 XSoma 策略走过起伏地面和浅坑，旁边是达到 Holosoma 跟踪门槛的用时"></a><br><sub>上游仿真演示 · 四张 H100 训练 46 秒后的策略，按一串速度指令走过 Holosoma 的起伏地面和浅坑，在 MuJoCo 中回放 · 左侧为报告的用时</sub>

</details>

<br>

<a name="supermimic-parkour"></a>

### SuperMimic Parkour [![GitHub stars](https://img.shields.io/github/stars/yhx1203/supermimic_parkour.svg?style=social)](https://github.com/yhx1203/supermimic_parkour/stargazers)

[仓库](https://github.com/yhx1203/supermimic_parkour) · [数据配置](https://github.com/yhx1203/supermimic_parkour/blob/f398519453a25b3f10722626b7356266d8b7f875/README.md#motion-data) · [检查点](https://github.com/yhx1203/supermimic_parkour/blob/f398519453a25b3f10722626b7356266d8b7f875/logs/php_five_skills/last.pt)

- **作者：yhx1203。** 基于 mjlab 和 PHP Parkour 动作匹配数据，用共享可微世界模型与 BPTT 策略学习实现五项技能的 G1 跑酷适配。
- **上游报告：** 在单张 GPU 上训练 **4 小时出头**，策略可跨越 **130 cm 障碍**；项目发布对应检查点并提供浏览器回放。
- **选择时注意：** PHP 动作包未随仓库分发，需要另行提供。这是上游单项演示与训练耗时报告，不是与 PPO 或 SuperMimic 的独立基准比较。 [核查版本](https://github.com/yhx1203/supermimic_parkour/blob/f398519453a25b3f10722626b7356266d8b7f875/README.md)。

<a href="https://github.com/yhx1203/supermimic_parkour/blob/f398519453a25b3f10722626b7356266d8b7f875/doc/%E5%BD%95%E5%B1%8F%202026%E5%B9%B410%E6%9C%8826%E6%97%A5%2016%E6%97%B641%E5%88%8626%E7%A7%92.gif"><img src="https://raw.githubusercontent.com/yhx1203/supermimic_parkour/f398519453a25b3f10722626b7356266d8b7f875/doc/%E5%BD%95%E5%B1%8F%202026%E5%B9%B410%E6%9C%8826%E6%97%A5%2016%E6%97%B641%E5%88%8626%E7%A7%92.gif" width="720" alt="仿真 · G1 跨越 130 cm 跑酷障碍"></a><br><sub>仿真 · 五项技能 PHP 跑酷策略，11.5 秒上游演示</sub>

<br>

<a name="quadruped-supermimic"></a>

### Quadruped Lab · SuperMimic [![GitHub stars](https://img.shields.io/github/stars/kkmjj0721/quadruped_supermimic.svg?style=social)](https://github.com/kkmjj0721/quadruped_supermimic/stargazers)

[仓库](https://github.com/kkmjj0721/quadruped_supermimic) · [安装](https://github.com/kkmjj0721/quadruped_supermimic/blob/8031b065143e645b5dc4e9218a6e83aec2e3d592/docs/setup.md) · [计时汇总](https://github.com/kkmjj0721/quadruped_supermimic/blob/8031b065143e645b5dc4e9218a6e83aec2e3d592/model/2026-12-09_00-28-07_149407/timing_summary.json) · [公开权重](https://github.com/kkmjj0721/quadruped_supermimic/blob/8031b065143e645b5dc4e9218a6e83aec2e3d592/model/2026-12-09_00-28-07_149407/model_10000.pt)

- **作者：kkmjj0721 · 2026-12-23 新增。** 基于 mjlab 将 SuperMimic 可微世界模型与混合专家历史策略用于 Unitree Go2 平地与粗糙地形盲速度跟踪，支持 TorchScript / ONNX 导出及 MuJoCo / Viser 回放。
- **上游报告：** 在单张 RTX 4090 上运行 `Unitree-Go2-SuperMimic-Rough`（10,000 轮，4,096 并行环境，seed 0，不含预填共 1.024 亿条真实转移），README 实测表报告入口总耗时 **25 分 52.7 秒**（含初始化、预填、编译与 CUDA Graph 捕获）；末段 500 轮（第 9,501–10,000 轮）训练日志报告平均地形等级 **3.43 / 5**、线速度 RMSE **0.354 m/s**、偏航角速度 RMSE **0.248 rad/s**、回合失败率 **0.51%**（36 次失败对 7,015 次超时）。
- **选择时注意：** 上述指标采集自含探索噪声、域随机化和地形课程的训练窗口，未提供独立确定性策略评测；此外仓库当前附带的权重目录（`2026-12-09`，入口总耗时 `1,580.6 秒`）比 README 表引用的 12 月 8 日运行晚一天。仓库暂无可视化演示素材或真机测试。MIT 许可。 [核查版本](https://github.com/kkmjj0721/quadruped_supermimic/blob/8031b065143e645b5dc4e9218a6e83aec2e3d592/README.md)。

<br>

## 操作与灵巧手

机械臂、手部与物体交互任务，灵巧手项目集中在此。

<a name="dex-supermimic"></a>

<a name="-dex-supermimic"></a>

### ⭐ Dex SuperMimic [![GitHub stars](https://img.shields.io/github/stars/CumulusAlpha/Dex-Supermimic.svg?style=social)](https://github.com/CumulusAlpha/Dex-Supermimic/stargazers)

[仓库](https://github.com/CumulusAlpha/Dex-Supermimic) · [安装](https://github.com/CumulusAlpha/Dex-Supermimic/blob/3a7c1a33fd8e5c6cc047e381ea9309da96553c27/README.md#installation) · [演示](https://github.com/CumulusAlpha/Dex-Supermimic/blob/3a7c1a33fd8e5c6cc047e381ea9309da96553c27/README.md#demos) · [检查点](https://github.com/CumulusAlpha/Dex-Supermimic/releases/tag/pretrained-wuji-v2) · [引用与许可](https://github.com/CumulusAlpha/Dex-Supermimic/blob/64284e1c6171bcc4c636adf3fb877184fb3229fe/README.md#citation)

- **作者：Xuanye Wu（CumulusAlpha）。** 将基于世界模型的策略训练用于 Wuji Hand 1/Hand 2 手内方块重定向，以及 Wuji Hand 2 旋转笔，采用 mjlab / MuJoCo Warp 和 InstinctMJ 任务框架。
- **更新 · 2026-12-03** 转笔回放中，笔偏离参考位置 20 cm 后会重新开始该回合。作者公布的训练结果仍是三个 8,000 次迭代检查点。 [来源](https://github.com/CumulusAlpha/Dex-Supermimic/commit/2becb7380fed86171056f9bf4338b2a6a0c14b01)
- **提供内容：** 三套任务配置、随包的手部与方块资产、Viser 回放，以及 `pretrained-wuji-v2` Release 中的三个 8,000 次迭代检查点。
- **选择时注意：** 这是灵巧操作任务的适配，任务和奖励与人形动作跟踪不同。 [核查版本](https://github.com/CumulusAlpha/Dex-Supermimic/blob/3a7c1a33fd8e5c6cc047e381ea9309da96553c27/README.md)。

<table>
  <tr>
    <td width="50%" align="center"><a href="https://github.com/CumulusAlpha/Dex-Supermimic/blob/3a7c1a33fd8e5c6cc047e381ea9309da96553c27/docs/demos/hand1_reorient.gif"><img src="https://raw.githubusercontent.com/CumulusAlpha/Dex-Supermimic/3a7c1a33fd8e5c6cc047e381ea9309da96553c27/docs/demos/hand1_reorient.gif" width="100%" alt="仿真 · Wuji Hand 1 手内方块重定向"></a><br><sub>Wuji Hand 1 · 手内方块重定向</sub></td>
    <td width="50%" align="center"><a href="https://github.com/CumulusAlpha/Dex-Supermimic/blob/3a7c1a33fd8e5c6cc047e381ea9309da96553c27/docs/demos/hand2_pen_spin.gif"><img src="https://raw.githubusercontent.com/CumulusAlpha/Dex-Supermimic/3a7c1a33fd8e5c6cc047e381ea9309da96553c27/docs/demos/hand2_pen_spin.gif" width="100%" alt="仿真 · Wuji Hand 2 旋转笔"></a><br><sub>Wuji Hand 2 · 旋转笔</sub></td>
  </tr>
</table>

<br>

<a name="supermimic-for-robot-manipulation"></a>

<a name="-supermimic-for-robot-manipulation"></a>

### ⭐ SuperMimic for Robot Manipulation [![GitHub stars](https://img.shields.io/github/stars/emoPointer/supermimic_manipulation.svg?style=social)](https://github.com/emoPointer/supermimic_manipulation/stargazers)

[仓库](https://github.com/emoPointer/supermimic_manipulation) · [方法思路](https://github.com/emoPointer/supermimic_manipulation/blob/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/README.zh-CN.md#方法思路) · [局限性分析](https://github.com/emoPointer/supermimic_manipulation/blob/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/README.zh-CN.md#局限性分析) · [快速上手](https://github.com/emoPointer/supermimic_manipulation/blob/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/README.zh-CN.md#快速上手) · [任务几何](https://github.com/emoPointer/supermimic_manipulation/blob/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/docs/kuka_tasks.md)

- **作者：Zhiqiang Zhou（emoPointer）· 2026-12-23 更新。** 将 `main` 分支整体重构为基于 mjlab / MuJoCo Warp 的 **12 项 KUKA iiwa 7 + Robotiq 2F-85** 状态操作任务集（`box_in_bin`、`banana`、`knob_turn`、`shelf_place`、`door_open`、`tee_place`、`hook_pull`、`square`、`mug_hang`、`gear_mesh`、`drawer`、`cup_stack`），取代此前的 5 项 ARX5 任务。
- **方法与评测配置：** 结合 OmniReset 风格脚本专家重置课程、仅预测物理状态的紧凑 MLP 世界模型（4.5–4.8M 参数）、可微正运动学、16 步想象中的解析奖励与几何松手代理、Muon+Adam 混合优化，以及未修改的原生 FP64 关节阻抗控制评测。
- **选择时注意：** 当前 `main` README 展示全部 12 项任务从固定 home 姿态出发的 3 回合确定性 `full_task` 演示（2 倍速、0 次硬停止），并总结了五项结构性局限（逐任务想象工程、900+ 步长多物体任务上的 16 步时域、critic 引导膨胀、均匀多类重置梯度干扰及特权状态/脚本专家依赖），未公布 12 项任务的汇总成功率表或 KUKA 预训练权重。原 5 项 ARX5 成绩保留在下方历史记录中。MIT 许可。 [核查版本](https://github.com/emoPointer/supermimic_manipulation/blob/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/README.zh-CN.md)。

<table>
  <tr>
    <td width="50%" align="center"><a href="https://github.com/emoPointer/supermimic_manipulation/blob/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/docs/media/gear_mesh.gif"><img src="https://raw.githubusercontent.com/emoPointer/supermimic_manipulation/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/docs/media/gear_mesh.gif" width="100%" alt="仿真 · KUKA iiwa 7 gear_mesh 任务，3 个完整回合，2 倍速"></a><br><sub><code>gear_mesh</code> · 3 个完整任务回合，2 倍速</sub></td>
    <td width="50%" align="center"><a href="https://github.com/emoPointer/supermimic_manipulation/blob/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/docs/media/cup_stack.gif"><img src="https://raw.githubusercontent.com/emoPointer/supermimic_manipulation/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/docs/media/cup_stack.gif" width="100%" alt="仿真 · KUKA iiwa 7 cup_stack 任务，3 个完整回合，2 倍速"></a><br><sub><code>cup_stack</code> · 3 个完整任务回合，2 倍速</sub></td>
  </tr>
</table>

<details>
<summary>2026-12-14 及更早 · 已取代的 5 项 ARX5 任务（Square、Drawer、Lemon、BoxInBin、MugHang）</summary>

[仓库](https://github.com/emoPointer/supermimic_manipulation/tree/eda7da480c6d92a68cc41c9628b7efdae08cae23) · [结果](https://github.com/emoPointer/supermimic_manipulation/blob/eda7da480c6d92a68cc41c9628b7efdae08cae23/README.md#results) · [Square / Drawer](https://github.com/emoPointer/supermimic_manipulation/blob/eda7da480c6d92a68cc41c9628b7efdae08cae23/README.md#square-and-drawer)

- **ARX5 五项任务成绩（单张共享 A100 80 GB）：** 4,000 轮时 Lemon、BoxInBin、MugHang 在 256 个完整留出回合上成功率分别为 **100.0% / 94.9% / 96.9%**，训练耗时 **1.8 / 1.9 / 2.8 小时**。Square 螺母插装（**16k / 10.5 小时**）与 Drawer（**4k / 3.4 小时**）跨重置类别总体成功率为 **95.0% / 90.2%**（第 0 类完整任务 **95% / 81%**；第二个种子 **93.8% / 75.9%**，Drawer 存在检查点波动）。
- 旧版 ARX5 的 Lemon、BoxInBin、MugHang 权重与 reset bank 发布在 Hugging Face；Square 与 Drawer 未发布权重。 [更早 ARX5 快照](https://github.com/emoPointer/supermimic_manipulation/blob/810e5768c50117d2fec75f20f9e643a11cd0882b/README.md)。

<a href="https://github.com/emoPointer/supermimic_manipulation/blob/eda7da480c6d92a68cc41c9628b7efdae08cae23/docs/media/square.gif"><img src="https://raw.githubusercontent.com/emoPointer/supermimic_manipulation/eda7da480c6d92a68cc41c9628b7efdae08cae23/docs/media/square.gif" width="480" alt="上游仿真 · ARX5 Square；留出物体/目标、机械臂 home 起点，前两个回合"></a><br><sub>历史 ARX5 仿真 · Square；留出物体/目标、机械臂 home 起点，前两个回合</sub>

<a href="https://github.com/emoPointer/supermimic_manipulation/blob/eda7da480c6d92a68cc41c9628b7efdae08cae23/docs/media/drawer.gif"><img src="https://raw.githubusercontent.com/emoPointer/supermimic_manipulation/eda7da480c6d92a68cc41c9628b7efdae08cae23/docs/media/drawer.gif" width="480" alt="上游仿真 · ARX5 Drawer；相同 home 起点协议，前两个回合，2 倍速"></a><br><sub>历史 ARX5 仿真 · Drawer；相同 home 起点协议，前两个回合，2 倍速</sub>

</details>

<br>

<a name="in-hand-rotation-mjlab"></a>

<a name="-in-hand-rotation-mjlab"></a>

### ⭐ In-Hand Rotation mjlab [![GitHub stars](https://img.shields.io/github/stars/Msornerrrr/in-hand-rotation-mjlab.svg?style=social)](https://github.com/Msornerrrr/in-hand-rotation-mjlab/stargazers)

[仓库](https://github.com/Msornerrrr/in-hand-rotation-mjlab) · [安装](https://github.com/Msornerrrr/in-hand-rotation-mjlab/blob/0ab03eb2244b4a1a020d94ef38a4823bb9e15ba0/README.md#install) · [结果](https://github.com/Msornerrrr/in-hand-rotation-mjlab/blob/0ab03eb2244b4a1a020d94ef38a4823bb9e15ba0/README.md#results) · [检查点](https://github.com/Msornerrrr/in-hand-rotation-mjlab/blob/0ab03eb2244b4a1a020d94ef38a4823bb9e15ba0/README.md#quick-start-the-released-policies)

- **作者：Msornerrrr。** 在 mjlab / MuJoCo Warp 中将 SuperMimic 式世界模型策略学习（在线重拟合的 MLP 世界模型、通过想象轨迹反向传播、TD(λ) 评论家与权重平均）用于 LEAP 灵巧手，并在相同环境上提供 PPO 基线：掌心向上的方块偏航旋转、SO(3) 方块重定向（仅 PPO）和掌心向下用指尖旋转 22 种物体；使用在真实手上辨识的舵机模型。两种方法的检查点均已发布。
- **上游报告：** 方块偏航任务中，世界模型策略在 **25 分钟、1,800 万环境步**时达到 PPO 的水平（每秒奖励约 0.26），PPO 需 6.5 小时、2.62 亿步，最终为 **0.292 对 0.261**。掌心向下指尖旋转任务中（每个物体 64 回合、每回合 60 秒，指垫摩擦随机化 0.25–1.2），仅用关节信息的世界模型策略计分偏航达到 **933°**、掉落 **4.0%**，而由教师蒸馏并已部署的 PPO 学生为 **675° / 10.4%**，特权 PPO 教师为 **944° / 2.1%**。
- **选择时注意：** 世界模型结果均在仿真中；真实机器人视频（偏航与 SO(3)）展示的是 PPO 策略。指尖任务数值采用仓库自带评测（旋转奖励速度上限 0.3 rad/s，物体偏移 30 mm 记为掉落）。每种配置单次运行；训练时间基于单张 RTX 4090。 [核查版本](https://github.com/Msornerrrr/in-hand-rotation-mjlab/blob/0ab03eb2244b4a1a020d94ef38a4823bb9e15ba0/README.md)。

<a href="https://github.com/Msornerrrr/in-hand-rotation-mjlab"><img src="https://raw.githubusercontent.com/Msornerrrr/in-hand-rotation-mjlab/0ab03eb2244b4a1a020d94ef38a4823bb9e15ba0/assets/sim_fingertip.gif" width="480" alt="仿真 · 仅用关节信息的世界模型策略在掌心向下时用指尖旋转球体、方块、圆柱和长方体"></a><br><sub>仿真 · 掌心向下指尖旋转，仅用关节信息的世界模型策略</sub>

<br>

<a name="humanoid-mimic--supermimic"></a>

### Humanoid Mimic · SuperMimic [![GitHub stars](https://img.shields.io/github/stars/shuayyy/humanoid-amp-ppo.svg?style=social)](https://github.com/shuayyy/humanoid-amp-ppo/stargazers)

[仓库](https://github.com/shuayyy/humanoid-amp-ppo) · [快速开始](https://github.com/shuayyy/humanoid-amp-ppo/blob/681874bab20273ba9211cb92d5ff108900ce3490/README.md#quickstart) · [结果与协议](https://github.com/shuayyy/humanoid-amp-ppo/blob/681874bab20273ba9211cb92d5ff108900ce3490/docs/supermimic/RESULTS.md)

- **作者：shuayyy。** 在 mjlab 的同一组 G1 行走、下蹲和搬箱任务上对照 SuperMimic 与 PPO-Sim，仓库另含独立的 AMP-PPO 路线。
- **更新 · 2026-12-03** 默认分支仍提供训练、评测代码与抬箱对比录像。原始抬箱数据保存在下方链接的历史版本报告中。 [来源](https://github.com/shuayyy/humanoid-amp-ppo/blob/681874bab20273ba9211cb92d5ff108900ce3490/docs/supermimic/RESULTS.md)
- **上游报告：** 两个 SuperMimic 种子在 **3,100 万环境步**时，64 回合随机评测的搬箱成功率达到 **100%**；成功条件是结束时箱子高度距参考值不超过 10 cm。
- **选择时注意：** 上述 SuperMimic 分数使用无噪声观测；新版评估已加入观测噪声，公开检查点尚未按这一设置重评。 [核查版本](https://github.com/shuayyy/humanoid-amp-ppo/blob/681874bab20273ba9211cb92d5ff108900ce3490/README.md)。

<a href="https://github.com/shuayyy/humanoid-amp-ppo/blob/4889389118e0c88d3945dff54d2cd3f992ed815e/assets/supermimic_vs_ppo_lift.mp4"><img src="https://raw.githubusercontent.com/shuayyy/humanoid-amp-ppo/4889389118e0c88d3945dff54d2cd3f992ed815e/assets/supermimic_vs_ppo_lift.gif" width="480" alt="搬箱 · SuperMimic 12k / PPO-Sim 6k 次迭代"></a><br><sub>搬箱 · SuperMimic 12k / PPO-Sim 6k 次迭代</sub>

<br>

<a name="unitree-dex5s-pen-spin"></a>

### ⭐ Unitree Dex5s Pen Spin [![GitHub stars](https://img.shields.io/github/stars/unitreerobotics/unitree_dex5s_pen_spin.svg?style=social)](https://github.com/unitreerobotics/unitree_dex5s_pen_spin/stargazers)

[仓库](https://github.com/unitreerobotics/unitree_dex5s_pen_spin) · [安装](https://github.com/unitreerobotics/unitree_dex5s_pen_spin/blob/3f11f6ecd60caf33df4acaa15f22f1a0933143ef/README.md#installation) · [结果](https://github.com/unitreerobotics/unitree_dex5s_pen_spin/blob/3f11f6ecd60caf33df4acaa15f22f1a0933143ef/README.md#reference-checkpoint) · [部署](https://github.com/unitreerobotics/unitree_dex5s_pen_spin/blob/3f11f6ecd60caf33df4acaa15f22f1a0933143ef/docs/DEPLOYMENT.md) · [权重](https://github.com/unitreerobotics/unitree_dex5s_pen_spin/blob/3f11f6ecd60caf33df4acaa15f22f1a0933143ef/checkpoints/ref_model.pt)

- **团队：Unitree Robotics · 2026-12-29 新增。** Unitree Robotics 仓库，基于 SuperMimic 管线适配 22 自由度 Dex5s 手。可微世界模型从 Isaac Lab 3 / Newton 回合中预测动作与手–笔接触；重置课程、接触奖励和笔／扰动随机化用于训练 10 条转笔动作。附带系统辨识手模型、基于 RealSense 相机、SAM 与 FoundationPose 的无标记 RGB-D 位姿跟踪，以及 50 Hz 部署代码。
- **上游报告：** 公开权重在无额外扰动时成功率 **93.4%**（1,195 / 1,280），训练扰动下 **86.3%**（1,105 / 1,280），两种条件均有 10 / 10 条动作成功率超过 50%。评测覆盖全部 10 条训练动作，每条 128 个随机环境，seed 42；峰值关节速度 7.02 rad/s。
- **选择时注意：** 20,000 轮训练使用单张 GPU 约 48 GB 显存、8,192 个环境；未报告耗时与 GPU 型号。定量结果是在训练动作上的仿真，不是留出集或真机成功率。仓库含真机片段与部署代码。BSD-3-Clause。[核查版本](https://github.com/unitreerobotics/unitree_dex5s_pen_spin/blob/3f11f6ecd60caf33df4acaa15f22f1a0933143ef/README.md)。

<a href="https://github.com/unitreerobotics/unitree_dex5s_pen_spin/blob/3f11f6ecd60caf33df4acaa15f22f1a0933143ef/docs/side.webp"><img src="https://raw.githubusercontent.com/unitreerobotics/unitree_dex5s_pen_spin/3f11f6ecd60caf33df4acaa15f22f1a0933143ef/docs/side.webp" width="480" alt="Unitree Dex5s 真机转笔"></a><br><sub>Unitree Dex5s 真机转笔；上游 README 的动画 WebP</sub>

<br>

<a name="sharpa-supermimic"></a>

<a name="-sharpa-supermimic"></a>

### ⭐ Sharpa SuperMimic · UniLab [![GitHub stars](https://img.shields.io/github/stars/Mingrui-Yu/sharpa_rl_unilab.svg?style=social)](https://github.com/Mingrui-Yu/sharpa_rl_unilab/stargazers)

[仓库](https://github.com/Mingrui-Yu/sharpa_rl_unilab) · [当前结果](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/2d6bbe98aaa59216aedd9fba2b57196e830ef722/README.md#supermimic-single-stage-training) · [训练](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/bed89aa8e8a402d79b795a0c29f5482e06ebb6f2/docs/en/training.md)

- **作者：Mingrui Yu。** UniLab 上的 22 自由度 Sharpa Wave 灵巧手圆柱旋转任务，支持 MuJoCo / MJWarp / MotrixSim。SuperMimic、PPO、APPO、FlashSAC 共用任务，并保留 HORA 教师到学生蒸馏路线。
- **更新 · 2026-12-14** UniLab 1.6.4 的[训练流程](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/bed89aa8e8a402d79b795a0c29f5482e06ebb6f2/docs/en/training.md)改用 `unisupermimic` 0.1.0 处理回放、拟合世界模型和训练策略。Sharpa 提供状态、奖励和掉落判定。686 秒是迁移前的测量值。
- **更新 · 2026-12-03** 训练器已加入半隐式世界模型、混合 Muon 优化器和直接关节目标。 [来源](https://github.com/Mingrui-Yu/sharpa_rl_unilab/compare/2d6bbe98aaa59216aedd9fba2b57196e830ef722...1947dba09f13ef0c8cff07599c78e474e492089b)
- **Update（2026-11-03 核查）：** SuperMimic 已进入 **main**，新增直接训练仅观测 actor 的单阶段路线。单张 RTX 4090 / MJWarp，**3,000 迭代、686 秒、3,971,072 条转移**；固定 **240 场景 × 20 秒**仿真评测中，直接 actor 回报 **43.59**、固定窗口角速度 **0.671 rad/s**、掉落率 **2.08%**；特权教师分别为 **45.33、0.784 rad/s、1.25%**。 [结果来源](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/2d6bbe98aaa59216aedd9fba2b57196e830ef722/README.md#supermimic-single-stage-training)。
- **选择时注意：** 直接 actor 使用 147 维观测历史，训练 critic 仍有特权状态；上述是固定场景仿真比较，未给出多种子泛化或该 SuperMimic actor 的真机验证。旧开发分支已不再可用，以下历史记录使用固定提交链接。

<a href="https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/2d6bbe98aaa59216aedd9fba2b57196e830ef722/docs/media/sharpa-supermimic-direct-rollout.gif"><img src="https://raw.githubusercontent.com/Mingrui-Yu/sharpa_rl_unilab/2d6bbe98aaa59216aedd9fba2b57196e830ef722/docs/media/sharpa-supermimic-direct-rollout.gif" width="480" alt="上游仿真 · 单阶段 SuperMimic actor 旋转圆柱；不代表真机部署结果"></a><br><sub>上游仿真 · 单阶段 SuperMimic actor 旋转圆柱；不代表真机部署结果</sub>

<details>
<summary>历史记录 · 2026-10-31：223 项检查及短程训练—评估—蒸馏 smoke</summary>

[仓库](https://github.com/Mingrui-Yu/sharpa_rl_unilab/tree/a74e50bfe903ac7167fbcef39e37fabc737fba95) · [安装与验证](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/a74e50bfe903ac7167fbcef39e37fabc737fba95/README.md#installation-and-validation) · [训练](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/a74e50bfe903ac7167fbcef39e37fabc737fba95/docs/en/training.md) · [验证记录](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/a74e50bfe903ac7167fbcef39e37fabc737fba95/docs/validation/unilab-1.5.4-20261031.json)

- **作者：Mingrui Yu。** 提供独立的 UniLab 任务包，让 22 自由度 Sharpa Wave 手旋转自由圆柱体。SuperMimic 是默认教师：先从真实回放转移拟合世界模型，再通过想象的 rollout 优化共享 HORA 策略。
- **提供内容：** 教师到学生的蒸馏管线、MJWarp 与 MuJoCo 入口、触觉历史、critic 特权观测、八种物体尺度，以及 PPO / APPO / FlashSAC 对照基线。
- **验证与边界：** 2026-10-31 的验证记录显示，在单张 RTX 4090 上 **223 项测试**通过，覆盖 slow/CUDA 测试和一次短程 SuperMimic 训练—评估—蒸馏 smoke；这证明训练管线已接通，不构成完整的策略性能对比。该快照中的 SuperMimic 位于 `feat/supermimic-training`，当时尚未进入 `main`。 [核查版本](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/a74e50bfe903ac7167fbcef39e37fabc737fba95/README.md)。

</details>

<br>

## 肌肉驱动、交互与诊断

肌肉驱动本体、物理交互与接触诊断。

<a name="muscle-supermimic"></a>

<a name="-muscle-supermimic"></a>

### ⭐ Muscle SuperMimic [![GitHub stars](https://img.shields.io/github/stars/kaibohex/muscle-supermimic.svg?style=social)](https://github.com/kaibohex/muscle-supermimic/stargazers)

[仓库](https://github.com/kaibohex/muscle-supermimic) · [来源](https://github.com/kaibohex/muscle-supermimic/blob/d629c12fa18fafaa53cce051408e44c922f56bd7/README.md#fast-training)

**作者：Kaibo He（kaibohex）。** 2026-12-03 更新。 单张 RTX 5090、编译缓存已预热，MS-Human-700 在 KIT 的 972 段上训练，在 108 段留出动作上的平均回报达到 0.83 用时 **6.3 ± 0.1 分钟**（3 个种子）。训练 20 分钟后回报 0.936，平均关节位置误差 18.2 mm；评测时额外优化动作后分别为 0.965、13.5 mm，每控制步耗时约为原策略的 4 倍。

<a href="https://muscle-supermimic.beanpow.top/demo/"><img src="https://raw.githubusercontent.com/kaibohex/muscle-supermimic/d629c12fa18fafaa53cce051408e44c922f56bd7/docs/assets/teaser.gif" width="480" alt="Kaibo He 演示。图中两种肌肉模型跟踪六段 LAFAN1 动作，点图可选动作回放。计时实验使用 KIT。"></a><br><sub>Kaibo He 演示。图中两种肌肉模型跟踪六段 LAFAN1 动作，点图可选动作回放。计时实验使用 KIT。</sub>

<details>
<summary>此前的实验记录与演示</summary>

[仓库](https://github.com/kaibohex/muscle-supermimic) · [安装](https://github.com/kaibohex/muscle-supermimic/blob/932ac22ca720b1c4db40c4323a3b67bf3c1eaa99/README.md#install) · [当前状态](https://github.com/kaibohex/muscle-supermimic/blob/932ac22ca720b1c4db40c4323a3b67bf3c1eaa99/README.md#status)

- **作者：Kaibo He（kaibohex）。** 在 mjlab / MuJoCo Warp 中将 SuperMimic 扩展到肌肉驱动全身动作跟踪，支持 MS-Human-700（700 块肌肉）和 MyoFullBody（354 块肌肉）。
- **Update（2026-11-03 核查）：** 单张 RTX 5090，MyoFullBody 在 **16k 迭代 / 9.6 小时**达到回报 **0.90、108 / 108 条留出 KIT 动作全部完成**；此前 10k / 6.0 小时的 101/108 结果保留在下方。两个本体的 10k 和 16k 检查点均已发布；MS-Human-700 的 16k 成绩仍为 104/108。 [新结果与权重](https://github.com/kaibohex/muscle-supermimic/blob/d73bbcb866da83bef186a730547ab09ecb96bd3d/README.md#status)。
- **上游报告：** 使用 4,096 个环境、单张 RTX 5090，在 MuscleMimic 的 108 条 KIT 保留动作上，MS-Human-700 训练 **10.1 小时**达到归一化回报 **0.91**（第 16k 轮，**104 / 108** 完成）；MyoFullBody 训练 **6.0 小时**达到 **0.83**（第 10k 轮，**101 / 108** 完成）。
- **选择时注意：** 策略以 100 Hz 控制每块肌肉的激励，提供可微 torch 肌肉模型和重定向工具。KIT 数据需接受许可，AMASS 数据与重定向结果不得再分发；MS-Human-700 以 Git 子模块提供。 [核查版本](https://github.com/kaibohex/muscle-supermimic/blob/932ac22ca720b1c4db40c4323a3b67bf3c1eaa99/README.md)。

<a href="https://github.com/kaibohex/muscle-supermimic"><img src="https://raw.githubusercontent.com/kaibohex/muscle-supermimic/b7c7cdd83e82399e057cb9d3f1b76f23ca022c7b/docs/assets/teaser_three.gif" width="480" alt="仿真 · 第 10000 轮 MS-Human-700 与 MyoFullBody 跟踪 KIT 动作"></a><br><sub>仿真 · MS-Human-700 与 MyoFullBody · 第 10000 轮</sub>

</details>

<br>

<a name="supermimic-backflip-diagnostics"></a>

### SuperMimic Backflip Diagnostics [![GitHub stars](https://img.shields.io/github/stars/liudi159/supermimic-backflip-5090.svg?style=social)](https://github.com/liudi159/supermimic-backflip-5090/stargazers)

[仓库](https://github.com/liudi159/supermimic-backflip-5090) · [结果](https://github.com/liudi159/supermimic-backflip-5090/blob/5b313d75e804cdd2ff1ce9bdcfa899a98eca856b/README.md#结果) · [快速入口](https://github.com/liudi159/supermimic-backflip-5090/blob/5b313d75e804cdd2ff1ce9bdcfa899a98eca856b/README.md#快速入口)

- **作者：liudi159。** 使用 Isaac Lab 3 和单张 RTX 5090 专项研究 G1 后空翻，记录双腿对称性、接触力、穿透和落地稳定性。
- **上游报告：** 最终 V14 检查点完成后翻与落地保持，但原始严格评测记录到 1 帧非脚部穿透，**仍未通过验收**。
- **选择时注意：** 独立重评的临界接触结果出现变化，两次记录均保留；演示不能据此表述为稳健成功或论文全部实验复现。 [核查版本](https://github.com/liudi159/supermimic-backflip-5090/blob/5b313d75e804cdd2ff1ce9bdcfa899a98eca856b/README.md)。

<a href="https://github.com/liudi159/supermimic-backflip-5090/blob/5b313d75e804cdd2ff1ce9bdcfa899a98eca856b/media/v14_blue_checker.mp4"><img src="assets/community/backflip.gif" width="480" alt="仿真 · 最终 V14 策略；严格评估未通过"></a><br><sub>仿真 · 最终 V14 策略；严格评估未通过</sub>

<br>

## 机器人移植与重定向

面向机器人本体、仿真器或硬件平台的移植，以及动作重定向工具。

<a name="supermimic-quadruped"></a>

### SuperMimic-Quadruped [![GitHub stars](https://img.shields.io/github/stars/Houserz/supermimic-quadruped.svg?style=social)](https://github.com/Houserz/supermimic-quadruped/stargazers)

[仓库](https://github.com/Houserz/supermimic-quadruped) · [快速开始](https://github.com/Houserz/supermimic-quadruped/blob/46a81c248f4eff8eb595e63ac2d3d84d1e30e444/README.zh-CN.md#快速开始) · [结果](https://github.com/Houserz/supermimic-quadruped/blob/46a81c248f4eff8eb595e63ac2d3d84d1e30e444/README.zh-CN.md#结果) · [摇杆规划器](https://github.com/Houserz/supermimic-quadruped/blob/46a81c248f4eff8eb595e63ac2d3d84d1e30e444/docs/PLANNER.zh-CN.md) · [预训练模型](https://github.com/Houserz/supermimic-quadruped/releases/tag/v0.2.0)

- **作者：Houserz。** 基于 CuboiLeo 复现，在 mjlab / MuJoCo Warp 中把 SuperMimic 动作跟踪移植到 12 自由度的越疆 Rover X1 四足机器人，并加入 SONIC 风格的摇杆行走：运动学规划器把键盘输入实时生成参考动作，由同一个跟踪策略执行。公开狗动捕可重定向到任何用一个 YAML 描述的 12 自由度四足。
- **上游报告：** 一个策略跟踪动作库全部 **665 段**，**0 段失败**（train / `hard` / 留出集平均归一化回报 **0.937 / 0.854 / 0.891**；确定性策略、无噪声；5 万次迭代，单张 H200 约 4.6 小时）。规划器 + 跟踪器在随机摇杆下 125 台 × 60 秒，有无域随机化均 **0 次摔倒**；无随机化时机器人速度达到摇杆的 **0.97 / 0.99 / 0.98**（vx / vy / 偏航角速度）。
- **选择时注意：** 结果均在仿真中取得。跟踪器和规划器权重以及 99 段额外训练片段已发布，仅限非商业研究；其余 566 段由脚本按固定版本下载公开数据源重建。 [核查版本](https://github.com/Houserz/supermimic-quadruped/blob/46a81c248f4eff8eb595e63ac2d3d84d1e30e444/README.zh-CN.md)。

<a href="https://github.com/Houserz/supermimic-quadruped"><img src="https://raw.githubusercontent.com/Houserz/supermimic-quadruped/46a81c248f4eff8eb595e63ac2d3d84d1e30e444/assets/showcase/joystick.gif" width="480" alt="仿真 · 键盘操控 Rover X1，蓝色为机器狗旁边的规划器输出"></a> <a href="https://github.com/Houserz/supermimic-quadruped"><img src="https://raw.githubusercontent.com/Houserz/supermimic-quadruped/46a81c248f4eff8eb595e63ac2d3d84d1e30e444/assets/showcase/zigzag.gif" width="480" alt="仿真 · Rover X1 跟踪狗动捕的之字形急转"></a><br><sub>仿真 · Rover X1：键盘摇杆 → 规划器（蓝色，画在机器狗旁边）→ 跟踪器；跟踪狗动捕的之字形急转（蓝色表示与参考动作的偏差）</sub>

<br>

<a name="supermimic-轮腿版wheelbipe"></a>

### SuperMimic 轮腿版（wheelbipe） [![GitHub stars](https://img.shields.io/github/stars/RadiantForever/supermimic_wheelbipe.svg?style=social)](https://github.com/RadiantForever/supermimic_wheelbipe/stargazers)

[仓库](https://github.com/RadiantForever/supermimic_wheelbipe) · [安装](https://github.com/RadiantForever/supermimic_wheelbipe/blob/0bf3456299a9f754289da58dce6c97c46afd3f03/README.md#setup) · [结果](https://github.com/RadiantForever/supermimic_wheelbipe/blob/0bf3456299a9f754289da58dce6c97c46afd3f03/README.md#results)

- **作者：RadiantForever。** 将 SuperMimic 下游移植到 wheelbipe V14_2 轮腿机器人。人形动作库换成速度指令库；6 维动作（4 个腿目标 + 2 个轮速）在可微世界模型里优化，PhysX / Isaac Lab 只提供数据，训练过程不跑 PPO。
- **上游报告：** 16 条指令网格中统一检查点 **0 / 16 摔倒**、归一化回报 **0.983**；高速专项检查点跟踪 **1.40 m/s、误差 0.01**，偏航到 **10.21 rad/s（1.62 圈/秒）**，变腿行程 **0.20-0.28 m**。单卡 RTX 4090，4096 个并行环境，多段续训累计 3.72 小时；单次运行，未做多随机种子。
- **选择时注意：** 同一台机器人的预训练 PPO 策略只在世界模型前 800 轮混入 buffer，且未做「完全不给老师」的对照，因此这些数字不能全部归因于方法本身。移植需要上游仓库的机器人 USD 资产，没有 URDF。 [核查版本](https://github.com/RadiantForever/supermimic_wheelbipe/blob/0bf3456299a9f754289da58dce6c97c46afd3f03/README.md)。

<a href="https://www.bilibili.com/video/BV1haxM6CEGm/"><img src="assets/community/wheelbipe-grid.gif" width="480" alt="仿真 · 四种指令工况"></a><br><sub>仿真 · 四种指令工况：10 rad/s 偏航（左上）、0.20-0.28 m 变腿（右上）、1.5 m/s 前进并变腿（左下）、偏航并变腿（右下）</sub>

<br>

<a name="macmimic"></a>

### MacMimic [![GitHub stars](https://img.shields.io/github/stars/yusenthebot/macmimic.svg?style=social)](https://github.com/yusenthebot/macmimic/stargazers)

[仓库](https://github.com/yusenthebot/macmimic) · [复现指南](https://github.com/yusenthebot/macmimic/blob/fd697fe7e3718bce596c506fa7a69a37793c9422/docs/REPRODUCE.md) · [评测 JSON](https://github.com/yusenthebot/macmimic/blob/fd697fe7e3718bce596c506fa7a69a37793c9422/docs/results/full_evaluation.json) · [收敛 JSON](https://github.com/yusenthebot/macmimic/blob/fd697fe7e3718bce596c506fa7a69a37793c9422/docs/results/convergence.json)

- **作者：yusenthebot · 2026-12-23 新增。** 面向 Apple Silicon 的 Unitree G1 本机动作跟踪移植，将 8 线程 C++ `mujoco.rollout` 物理仿真（最多 2,048 个环境）与 `torch.compile` Inductor Metal / MPS 内核配对，采用缩小的结构化世界模型（512×3）、32 步想象、Muon、镜像增广与策略 EMA。
- **上游报告：** 单台 **Apple M5 Max（64 GB）**上，分阶段单种子方案在 10,250 / 10,500 / 10,750 连续三个检查点均完成 **40 / 40 条 LAFAN1 动作**，补零归一化回报 **0.832**（首帧开始确定性评测，无重置、噪声或随机化）。所选分支累计训练 **97.59 分钟**，全部主训练试验合计 **152.81 分钟**。
- **选择时注意：** 仅为 40 条训练动作上的仿真结果（单种子，并非 129,514 条 BONES-SEED 复现或真机验证）。原创代码采用 MITNC-1.0，上游部分保留 MIT；仓库不分发权重与数据集。 [核查版本](https://github.com/yusenthebot/macmimic/blob/fd697fe7e3718bce596c506fa7a69a37793c9422/README.md)。

<a href="https://github.com/yusenthebot/macmimic/blob/fd697fe7e3718bce596c506fa7a69a37793c9422/README.md"><img src="https://raw.githubusercontent.com/yusenthebot/macmimic/fd697fe7e3718bce596c506fa7a69a37793c9422/docs/figures/supermimic-figure.png" width="720" alt="MacMimic · CPU MuJoCo 采样与 Apple Metal/MPS 训练运行时框图"></a><br><sub>MacMimic · CPU MuJoCo 采样与 Apple Metal/MPS 运行时框图</sub>

<br>

<a name="supermimic-mujoco"></a>

### SuperMimic-MuJoCo [![GitHub stars](https://img.shields.io/github/stars/panhainan2020/SuperMimic-MuJoCo.svg?style=social)](https://github.com/panhainan2020/SuperMimic-MuJoCo/stargazers)

[仓库](https://github.com/panhainan2020/SuperMimic-MuJoCo) · [安装](https://github.com/panhainan2020/SuperMimic-MuJoCo/blob/db045afa9c52458f213e2c66037387e9c109a03a/README.md#环境安装) · [评测](https://github.com/panhainan2020/SuperMimic-MuJoCo/blob/db045afa9c52458f213e2c66037387e9c109a03a/README.md#评估结果)

- **作者：panhainan2020。** 面向 G1 的独立移植，使用 mjlab / MuJoCo Warp 训练、支持 CPU MuJoCo 评测，基于 supermimic_vibed，提供观测兼容配置、推理权重及未见 100STYLE 动作评测。
- **Update（2026-11-03 核查）：** 新增分别从头训练、开启自碰撞的 LAFAN1 与 BONES-SEED 高难动作实验，后者只用 **514 条动作子集**。初步评测为 LAFAN 舞蹈 **1 条、回报 0.8590、0 失败**，高难动作 **6 条、平均回报 0.8120、3 条失败**；两次运行均未完成原定训练。它们与下方旧 98k 策略的 40/40 和 100STYLE 结果分开。 [新演示与评测](https://github.com/panhainan2020/SuperMimic-MuJoCo/blob/ac2a70f65a82db8e06b929614f47924068978d96/README.md#自碰撞训练演示)。
- **上游报告：** 固定 98k 策略完成 **40 / 40 条 LAFAN 训练动作**，回报 **0.8713**；未经微调完成 **3,569 / 3,573 条未见 100STYLE 片段**，回报 **0.8045**。
- **选择时注意：** 100STYLE 平均每条 18.77 秒，LAFAN 为 220.55 秒，重定向也不同；“完成”只表示未触发终止，不等于精确跟踪。未做跨来源语义重复检测；公开的是推理权重，不能恢复完整训练。 [核查版本](https://github.com/panhainan2020/SuperMimic-MuJoCo/blob/db045afa9c52458f213e2c66037387e9c109a03a/README.md)。

<a href="https://github.com/panhainan2020/SuperMimic-MuJoCo/blob/db045afa9c52458f213e2c66037387e9c109a03a/README.md"><img src="assets/community/mujoco-evaluation.png" width="720" alt="报告截图 · LAFAN 训练动作与未见 100STYLE 动作"></a><br><sub>报告截图 · LAFAN 训练动作与未见 100STYLE 动作</sub>

[完整视频展示](https://supermimic-mujoco-results.zippyaspen7.chatgpt.site)

<br>

<a name="supermimic-retargeted"></a>

<a name="-supermimic-retargeted"></a>

### ⭐ SuperMimic Retargeted [![GitHub stars](https://img.shields.io/github/stars/tianshuwu/supermimic-retargeted.svg?style=social)](https://github.com/tianshuwu/supermimic-retargeted/stargazers)

[仓库](https://github.com/tianshuwu/supermimic-retargeted) · [快速开始](https://github.com/tianshuwu/supermimic-retargeted/blob/ff69a0e5305126eb5b80b323bcd815805bc3df4e/README.md#快速开始) · [数据说明](https://github.com/tianshuwu/supermimic-retargeted/blob/ff69a0e5305126eb5b80b323bcd815805bc3df4e/docs/DATA.md)

- **作者：tianshuwu。** 基于 CuboiLeo 的 mjlab 复现适配 G1、A3 与 X2 Ultra，加入本体运动学、SOMA 重定向、坐标修正及脚底接触检查。
- **提供内容：** 公开 LAFAN1/BONES-SEED 数据准备流程和历史评测记录；训练权重不随仓库发布，动作数据需另行准备。
- **选择时注意：** 已报告策略增加了从仿真真值计算的锚点相对观测，真机需有对应的状态估计；尚未完成实机验证。 [核查版本](https://github.com/tianshuwu/supermimic-retargeted/blob/ff69a0e5305126eb5b80b323bcd815805bc3df4e/README.md)。

<a href="https://github.com/tianshuwu/supermimic-retargeted/blob/ff69a0e5305126eb5b80b323bcd815805bc3df4e/media/demo.mp4"><img src="https://raw.githubusercontent.com/tianshuwu/supermimic-retargeted/ff69a0e5305126eb5b80b323bcd815805bc3df4e/media/demo-preview.gif" width="480" alt="仿真 · G1 / X2 Ultra / A3"></a><br><sub>仿真 · G1 / X2 Ultra / A3</sub>

<br>

<a name="supermimic-on-apple-m5"></a>

### SuperMimic on Apple M5 [![GitHub stars](https://img.shields.io/github/stars/WXyuany/supermimic-m5.svg?style=social)](https://github.com/WXyuany/supermimic-m5/stargazers)

[仓库](https://github.com/WXyuany/supermimic-m5) · [运行已训练模型](https://github.com/WXyuany/supermimic-m5/blob/42451591718e1a9a5ec601366997f47c0ad180a3/README.md#三步运行已训练模型) · [结果](https://github.com/WXyuany/supermimic-m5/blob/42451591718e1a9a5ec601366997f47c0ad180a3/README.md#实验结果)

- **作者：WXyuany。** 将 CuboiLeo 的 G1 复现适配到 Apple Silicon，用 CPU MuJoCo 运行物理仿真、PyTorch MPS 训练，附公开权重与回放工具。
- **上游报告：** 24 GB Apple M5、seed 0 的公开 21k 检查点，原始 40 条动作评测为回报 **0.7081、25 / 40 完成**；独立新环境复核为 **26 / 40 完成**。
- **选择时注意：** 回报按已执行步数归一化，失败后的剩余帧不补零，actor 额外使用 9 维锚点观测；需结合完成率阅读，未测试未见动作泛化。 [核查版本](https://github.com/WXyuany/supermimic-m5/blob/42451591718e1a9a5ec601366997f47c0ad180a3/README.md)。

<a href="https://github.com/WXyuany/supermimic-m5/blob/42451591718e1a9a5ec601366997f47c0ad180a3/assets/videos/walk1_subject1.mp4"><img src="https://raw.githubusercontent.com/WXyuany/supermimic-m5/42451591718e1a9a5ec601366997f47c0ad180a3/assets/images/walk-preview.gif" width="480" alt="仿真 · Apple M5 上的 G1 行走"></a><br><sub>仿真 · Apple M5 上的 G1 行走</sub>

<br>

<a name="supermimic-oli"></a>

### SuperMimic Oli [![GitHub stars](https://img.shields.io/github/stars/liuskywalkerjskd/supermimic_oli.svg?style=social)](https://github.com/liuskywalkerjskd/supermimic_oli/stargazers)

[仓库](https://github.com/liuskywalkerjskd/supermimic_oli) · [安装](https://github.com/liuskywalkerjskd/supermimic_oli/blob/2dc90d90e89fb2e097e985c84c8b99a77708fa5f/README.md#setup) · [结果](https://github.com/liuskywalkerjskd/supermimic_oli/blob/2dc90d90e89fb2e097e985c84c8b99a77708fa5f/README.md#results)

- **作者：liuskywalkerjskd。** 在 Isaac Lab 3 中将 supermimic_vibed 移植到 31 自由度 LimX Oli，加入动作重定向、本体运动学和完整动作视频导出。
- **上游报告：** 单张 RTX 4090 训练约 **2.20 小时**，第 **18,000** 次迭代的原始 40 条 LAFAN1 动作评测为回报 **0.6783、36 / 40 完成**。
- **选择时注意：** 展示的行走动图是选定片段；判断动作覆盖情况时应查看完整动作库评测。 [核查版本](https://github.com/liuskywalkerjskd/supermimic_oli/blob/2dc90d90e89fb2e097e985c84c8b99a77708fa5f/README.md)。

<a href="https://github.com/liuskywalkerjskd/supermimic_oli/blob/2dc90d90e89fb2e097e985c84c8b99a77708fa5f/results/oli_walk1_subject1_full.mp4"><img src="https://raw.githubusercontent.com/liuskywalkerjskd/supermimic_oli/2dc90d90e89fb2e097e985c84c8b99a77708fa5f/results/oli_walk1_subject1_preview.gif" width="480" alt="仿真 · Oli 行走精选片段"></a><br><sub>仿真 · Oli 行走精选片段</sub>

<br>

<a name="supermimic-e1"></a>

### SuperMimic E1 [![GitHub stars](https://img.shields.io/github/stars/wenconggan/SuperMimic_e1.svg?style=social)](https://github.com/wenconggan/SuperMimic_e1/stargazers)

[仓库](https://github.com/wenconggan/SuperMimic_e1) · [安装与资源](https://github.com/wenconggan/SuperMimic_e1/blob/d5fbe8f219c438b84633130652c5e6e74beff628/README.md#安装与资源) · [结果](https://github.com/wenconggan/SuperMimic_e1/blob/d5fbe8f219c438b84633130652c5e6e74beff628/README.md#已测结果)

- **作者：wenconggan。** 将 Isaac Lab 3 实现适配到 21 自由度 DroidUp E1，提供独立的原生 MuJoCo sim-to-sim 回放与评估。
- **上游报告：** 164k 检查点在 Isaac Lab 中完成 **40 / 40 条训练动作**，回报 **0.8559**；另一个 168k 检查点在原生 MuJoCo 中完成 **10 / 10 个抽样的 8 秒片段**。
- **选择时注意：** 完整动作评测与独立初始化短片段采用不同协议，两者都不代表未见动作泛化或真机迁移。 [核查版本](https://github.com/wenconggan/SuperMimic_e1/blob/d5fbe8f219c438b84633130652c5e6e74beff628/README.md)。

<a href="https://github.com/wenconggan/SuperMimic_e1/blob/d5fbe8f219c438b84633130652c5e6e74beff628/docs/assets/e1_random10_80s.mp4"><img src="https://raw.githubusercontent.com/wenconggan/SuperMimic_e1/d5fbe8f219c438b84633130652c5e6e74beff628/docs/assets/e1_preview.gif" width="480" alt="E1 sim2sim · 原生 MuJoCo"></a><br><sub>E1 sim2sim · 原生 MuJoCo</sub>

<br>

<a name="bumi-imitation-learning-supermimic"></a>

### Bumi Imitation Learning · SuperMimic [![GitHub stars](https://img.shields.io/github/stars/xiaohu97/Bumi-imitation-learning-supermimic.svg?style=social)](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/stargazers)

[仓库](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic) · [安装](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/blob/5b26bc910ef76fdb9422433b9ea6d63fbee08323/README.md#环境) · [结果](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/blob/5b26bc910ef76fdb9422433b9ea6d63fbee08323/README.md#结果) · [PICO 遥操与部署](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/blob/5b26bc910ef76fdb9422433b9ea6d63fbee08323/deploy/README.md)

- **作者：xiaohu97。** 基于 supermimic_vibed，将 SuperMimic 适配到 Isaac Lab 中的 **Noetix Bumi 21 自由度机器人**，提供 SMPL-X / LAFAN1 重定向、贴地处理、训练、评估及动作跟踪演示流程。人体姿态估计由外部工具完成，不包含在本仓库中。
- **上游报告（2026-11-16 核查）：** 在 **40 段 LAFAN1 动作上训练 40,000 次迭代**，完成 **40 / 40 条训练动作**，归一化回报 **0.816**。另一个未参与训练、包含 **9 段舞蹈的 74.6 秒视频动作示例**在 Isaac Lab 中 **0 次摔倒**，回报 **0.7915**。评估使用确定性策略、无随机化、摩擦 1、指令延迟 2 个物理步；未报告训练 GPU 型号及耗时。 [演示结果摘要](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/blob/5b26bc910ef76fdb9422433b9ea6d63fbee08323/examples/langzi/traj_040000_summary.json)。
- **选择时注意：** 提供 PICO 全身遥操、MuJoCo sim2sim 和 Jetson Orin 部署工具；全身控制已完成仿真与板上假 SDK 测试，尚未驱动真机电机。预训练权重未发布。该演示是单个示例，并非大规模留出测试；仍有抬脚偏低和位置漂移，且两条在 Isaac Lab 中完成的动作在 MuJoCo 中会摔倒。 [核查版本](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/blob/5b26bc910ef76fdb9422433b9ea6d63fbee08323/README.md) · [部署状态](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/blob/5b26bc910ef76fdb9422433b9ea6d63fbee08323/deploy/README.md)。

<a href="https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/blob/5b26bc910ef76fdb9422433b9ea6d63fbee08323/demo/langzi_bumi_sim.mp4"><img src="assets/community/bumi-simulation.gif" width="480" alt="Bumi 仿真 · 视频动作示例第 10–18 秒，仅保留机器人画面"></a><br><sub>仿真 · 74.6 秒示例中的 8 秒片段，仅保留机器人画面，原速播放；点击查看完整对比视频。</sub>

<br>

<a name="quadmimic"></a>

### QuadMimic [![GitHub stars](https://img.shields.io/github/stars/nipan1986-sketch/QuadMimic.svg?style=social)](https://github.com/nipan1986-sketch/QuadMimic/stargazers)

[仓库](https://github.com/nipan1986-sketch/QuadMimic) · [安装](https://github.com/nipan1986-sketch/QuadMimic/blob/b0180e85d06e3c2127f77ae9f34d0e697f738fc6/BACKENDS.md#supermimic) · [配对评估](https://github.com/nipan1986-sketch/QuadMimic/blob/b0180e85d06e3c2127f77ae9f34d0e697f738fc6/BACKENDS.md#first-paired-run) · [地形实验](https://github.com/nipan1986-sketch/QuadMimic/blob/b0180e85d06e3c2127f77ae9f34d0e697f738fc6/M9.md)

- **作者：nipan1986-sketch。** 基于 [Houserz 的四足移植](#supermimic-quadruped)，在 mjlab / MuJoCo Warp 中为 **Aegis、Go2 和 L2F** 各自微调一个 SuperMimic 跟踪器。也可冻结跟踪器，用 PPO 学习地形修正量。
- **上游报告（仿真，2026-12-31 核查）：** 单张 RTX A6000，单个训练种子，每种本体 22 段训练动作，512 个并行环境，回放预热后联合更新 44 次。监督学习基线和微调后的跟踪器在每种本体上均通过 **28/28 个平地用例**（7 个留出任务 × 4 次重置）。
- **选择时注意：** 三种本体的机身 XY 误差中位数均降低，但 Go2 足端误差略有上升。此次短训练验证的是流程，不能据此推断真机鲁棒性。CPU 快速示例使用监督模仿，并非微调后的跟踪器。[核查版本](https://github.com/nipan1986-sketch/QuadMimic/blob/b0180e85d06e3c2127f77ae9f34d0e697f738fc6/BACKENDS.md)。

<a href="https://github.com/nipan1986-sketch/QuadMimic/blob/b0180e85d06e3c2127f77ae9f34d0e697f738fc6/BACKENDS.md#first-paired-run"><img src="assets/community/quadmimic-m8.png" width="720" alt="QuadMimic 仿真报告：三种四足本体在微调前后的跟踪误差"></a><br><sub>报告节选 · 仿真中监督初始化与 SuperMimic 微调的配对结果。点击查看原表和实验局限。</sub>

<br>

## 真机部署与 Sim2Real

真机运行栈与 Sim2Real 迁移路径。

<a name="supermimic-repro-sim2real"></a>

<a name="-supermimic-repro-sim2real"></a>

### ⭐ SuperMimic-Repro-Sim2Real [![GitHub stars](https://img.shields.io/github/stars/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real.svg?style=social)](https://github.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real/stargazers)

[仓库](https://github.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real) · [快速开始](https://github.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real/blob/f8f60d7bbdba68468c050ef100af02d752ca238e/README.md#快速开始) · [v1.1 真机记录](https://github.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real/blob/f8f60d7bbdba68468c050ef100af02d752ca238e/docs/REAL_ROBOT_LEAN35KFS.md) · [G1 部署](https://github.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real/blob/f8f60d7bbdba68468c050ef100af02d752ca238e/docs/DEPLOY_G1.md)

- **团队：NJU R&amp;L Group Embodied Lab。** 在 CuboiLeo 的 mjlab 复现上增加自定义舞蹈、视频动作工具、单段动作微调、ONNX 导出，以及原生 MuJoCo 和 Unitree SDK 的 G1 部署流程。
- **上游报告：** v1.0 公开一段由四个动作片段组成、约 **46 秒的 G1 真机舞蹈**。v1.1 的单段策略 `e24_0355000` 在真机上**连续两次完成约 22 秒舞蹈**，包含两次快速转体和一次单脚落地的跳跃；此前 9 个模型都未能完成该动作。两次运行均挂着松弛的保护绳，同一模型重复运行不构成消融实验。
- **选择时注意：** v1.1 检查点只针对这一段舞蹈微调，不是通用动作跟踪模型；按论文观测训练与增加锚点观测仍是不同配置。 [核查版本](https://github.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real/blob/f8f60d7bbdba68468c050ef100af02d752ca238e/README.md)。

<a href="https://github.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real/releases/download/v1.1/shanshenbu_pro_real_robot.mp4"><img src="https://raw.githubusercontent.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real/f8f60d7bbdba68468c050ef100af02d752ca238e/docs/assets/shanshenbu_pro_demo.gif" width="480" alt="G1 真机 · v1.1 快速转体与单脚落地跳跃"></a><br><sub>G1 真机 · v1.1 单段舞蹈；左为人类参考，右为机器人</sub>

<br>

<a name="supermimic-g1-deployment"></a>

### SuperMimic G1 Deployment [![GitHub stars](https://img.shields.io/github/stars/KyrieYoung926/supermimic_deploy.svg?style=social)](https://github.com/KyrieYoung926/supermimic_deploy/stargazers)

[仓库](https://github.com/KyrieYoung926/supermimic_deploy) · [MuJoCo 使用](https://github.com/KyrieYoung926/supermimic_deploy/blob/7e63e3bbd5150d55afbdece28278781800f3ed21/README.md#3-run-in-mujoco) · [真机使用](https://github.com/KyrieYoung926/supermimic_deploy/blob/7e63e3bbd5150d55afbdece28278781800f3ed21/README.md#4-run-on-the-real-g1)

- **作者：KyrieYoung926。** 面向 29 自由度 G1 部署 SuperMimic-Reproduced 策略，采用 ONNX Runtime、MuJoCo 和 Unitree SDK2。
- **提供内容：** 提供仿真与 G1 真机演示，并分别说明如何准备部署资产、在仿真和真机上运行策略。
- **选择时注意：** 仓库重点是部署，不是新的训练基准；动作数据、模型权重和机器人资产保留各自条款，不由代码许可证统一覆盖。 [核查版本](https://github.com/KyrieYoung926/supermimic_deploy/blob/7e63e3bbd5150d55afbdece28278781800f3ed21/README.md)。

<a href="https://github.com/KyrieYoung926/supermimic_deploy"><img src="https://raw.githubusercontent.com/KyrieYoung926/supermimic_deploy/7e63e3bbd5150d55afbdece28278781800f3ed21/media/deploy_real.gif" width="480" alt="G1 真机 · 上游部署演示"></a><br><sub>G1 真机 · 上游部署演示</sub>

<br>

## 方法借鉴与探索

将方法思路迁移到其他控制场景；任务和评估协议各不相同。

<a name="flatworld--supermimic-2d"></a>

<a name="-flatworld--supermimic-2d"></a>

### ⭐ FlatWorld · SuperMimic-2D [![GitHub stars](https://img.shields.io/github/stars/swaggyliu/FlatWorld.svg?style=social)](https://github.com/swaggyliu/FlatWorld/stargazers)

[仓库](https://github.com/swaggyliu/FlatWorld) · [快速开始](https://github.com/swaggyliu/FlatWorld/blob/601d96c3aa69b5b226533f767d1c2e6f917c5a5d/supermimic2d/README.md#quick-start) · [参考动作](https://github.com/swaggyliu/FlatWorld/blob/601d96c3aa69b5b226533f767d1c2e6f917c5a5d/supermimic2d/README.md#reference-motions-lafan-like-2d)

- **作者：swaggyliu。** 用八关节二维人形角色，在 FlatWorld 中实现共享世界模型与想象策略学习的动作跟踪流程。
- **提供内容：** 提供训练、参考动作物理处理、逐技能渲染和一段 **33.3 秒多技能宣传片**，覆盖行走、跑步、跳跃、舞蹈、格斗、蹲伏及跌倒后起身。
- **选择时注意：** 参考动作是程序生成的 LAFAN 风格二维动作，并非 LAFAN1 数据集；角色还使用轻度根部辅助，因此适合作为方法示例，不是 G1 基准复现。 [核查版本](https://github.com/swaggyliu/FlatWorld/blob/601d96c3aa69b5b226533f767d1c2e6f917c5a5d/supermimic2d/README.md)。

<a href="https://github.com/swaggyliu/FlatWorld/blob/886dad634c44ed652eea951be62370478f367d8b/docs/media/promo_supermimic.mp4"><img src="assets/community/flatworld.gif" width="480" alt="二维仿真 · 33 秒多技能动作跟踪宣传片"></a><br><sub>二维仿真 · 完整 33.3 秒多技能宣传片</sub>

<br>

<a name="g05--supermimic-style-steering"></a>

### G0.5 · SuperMimic-style Steering [![GitHub stars](https://img.shields.io/github/stars/azizkhadraoui/g05.svg?style=social)](https://github.com/azizkhadraoui/g05/stargazers)

[仓库](https://github.com/azizkhadraoui/g05) · [实验代码](https://github.com/azizkhadraoui/g05/blob/e3de0de50db7d90068483e2d30f2eacd781300b4/jobs/119_smsteer.py)

- **作者：azizkhadraoui。** 将 SuperMimic 式梯度学习借鉴到 LIBERO 上的 G0.5 VLA 引导：通过世界模型、critic 和冻结流匹配采样器训练噪声策略。
- **选择时注意：** 这是更大 VLA 系统中的一个特定任务引导实验；所链接脚本对应相关方法，仓库中其他规划与记忆结果属于不同实验。 [核查版本](https://github.com/azizkhadraoui/g05/blob/e3de0de50db7d90068483e2d30f2eacd781300b4/jobs/119_smsteer.py)。

<a href="https://github.com/azizkhadraoui/g05/blob/e3de0de50db7d90068483e2d30f2eacd781300b4/README.md"><img src="assets/community/g05-steering-entry.png" width="720" alt="代码索引截图 · 世界模型与 critic 引导实验"></a><br><sub>代码索引截图 · 世界模型与 critic 引导实验</sub>

<br>

## 相关方法与基线

以下是帮助理解方法背景和比较对象的独立研究工作。

| 工作 | 与本清单的关系 | 一手资料 |
| --- | --- | --- |
| **SuperTrack**（2021） | 较早通过学习可微世界模型与梯度优化训练物理角色动作跟踪策略的工作。 | [作者讲解](https://www.ubisoft.com/en-us/studio/laforge/news/7fMzaMaDgnd0gqPsCaJZYb/supertrack-motion-tracking-for-physically-simulated-characters-using-supervised-learning) · [论文](https://staticctf.ubisoft.com/J3yJr34U2pZ2Ieem48Dwy9uqj5PNUQTn/OXYoOEqVwwtxSMiPzMIva/302e9a76da0b1f95ab62d6c766179868/SuperTrack.pdf) |
| **BeyondMimic**（2025） | 人形动作跟踪与引导扩散控制；`supermimic_vibed` 参考其执行器和任务设置。 | [项目](https://beyondmimic.github.io/) · [论文](https://arxiv.org/abs/2508.08241) |
| **SONIC**（2025） | 大规模人形动作跟踪；原始 SuperMimic 使用其已发布 checkpoint 作为比较对象。 | [项目](https://nvlabs.github.io/GEAR-SONIC/) · [论文](https://arxiv.org/abs/2511.07820) · [代码](https://github.com/NVlabs/GR00T-WholeBodyControl/blob/1e1ec4f5f27e6c3e03048f693bd7c60cce04afda/README.md) |

## 数据与学习资源

- [LAFAN1 重定向数据集](https://huggingface.co/datasets/lvhaidong/LAFAN1_Retargeting_Dataset)：`supermimic_vibed`、UniSuperMimic 与 SuperMimic-Reproduced 使用的 G1 动作资产；按各项目的准备流程及数据自身条款使用。
- [BONES-SEED](https://huggingface.co/datasets/bones-studio/seed)：原论文大规模 benchmark 使用的动作数据来源。原始数据集与论文过滤后的评估集数量不同；访问文件需要在 Hugging Face 接受数据条款。
- [官方交互演示](https://supermimic.github.io/demo/)：先在浏览器中体验原始策略，再选择训练框架。
- [官方方法讲解](https://supermimic.github.io/#loop)：了解仿真采集、世界模型拟合和策略学习。
- [InstinctMJ 发布页](https://github.com/project-instinct/InstinctMJ/releases)：任务数据与模型资产的上游入口，按发布说明确认适用分支与任务。

## 参与贡献

欢迎通过 PR 添加新实现、扩展、教程或演示。请阅读[贡献指南](CONTRIBUTING.md)，提供原始来源、与 SuperMimic 的关系、所需分支，以及所引用结果的证据。

## 论文引用

使用方法时请引用**原始 SuperMimic 论文**，同时注明所使用的具体实现。以下 BibTeX 来自[官方项目](https://supermimic.github.io/#cite)：

```bibtex
@inproceedings{liao2026supermimic,
  title     = {{SuperMimic}: Scaling Humanoid Whole-Body Control
               with One Differentiable World Model},
  author    = {Liao, Qiayuan and Shao, Yiyang and Long, Junfeng and
               Zakka, Kevin and Horowitz, Roberto and Abbeel, Pieter and
               Sreenath, Koushil},
  booktitle = {Conference on Robot Learning (CoRL)},
  year      = {2026}
}
```

## 致谢与许可

感谢 SuperMimic 原作者和社区维护者。清单的组织和展示参考了 [Awesome Nano Banana Images](https://github.com/PicoTrex/Awesome-Nano-Banana-images) 与 [Awesome World Models](https://github.com/knightnemo/Awesome-World-Models)。

本清单原创整理文字采用 [CC0 1.0](LICENSE)。第三方代码、论文、数据及媒体保留各自的权利与使用条款，包括存放在本仓库中的[原论文框架图、官方视频预览与 CoRL 2026 讲解视频](assets/official/README.md)；这些素材不属于本清单的 CC0 授权范围。[社区媒体预览与来源](assets/community/README.md)同样保留原作者权利。

## Star History

<p align="center"><b>如果这份清单对你有帮助，欢迎<a href="https://github.com/miao-org/awesome-supermimic">点个 Star</a>，让更多人发现它。</b></p>

<p align="center">
  <a href="https://star-history.com/#miao-org/awesome-supermimic&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=miao-org/awesome-supermimic&type=Date&theme=dark">
      <img src="https://api.star-history.com/svg?repos=miao-org/awesome-supermimic&type=Date" alt="Star history chart for miao-org/awesome-supermimic" width="100%">
    </picture>
  </a>
</p>
