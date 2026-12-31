<div align="center">

# Awesome SuperMimic

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome) [![Paper](https://img.shields.io/badge/arXiv-2610.28480-b31b1b.svg)](https://arxiv.org/abs/2610.28480) [![License: CC0](https://img.shields.io/badge/License-CC0_1.0-blue.svg)](LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**A curated collection of SuperMimic implementations, extensions, demos, and resources.**

English · [简体中文](README_zh-CN.md)

[Original paper](https://arxiv.org/abs/2610.28480) · [Official website](https://supermimic.github.io/) · [Official code](https://github.com/HybridRobotics/supermimic) · [Official talk](assets/official/supermimic-official-talk-2026.mp4) · [Interactive demo](https://supermimic.github.io/demo/) · [Community projects](#community-projects)

</div>

<p align="center">
  <a href="https://supermimic.github.io/media/world-model/wm_on.mp4"><img src="assets/official/world-model.gif" alt="Official SuperMimic world-model predictions in blue overlaid on simulator motion" width="100%"></a><br>
  <b>World-model predictions</b>
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://supermimic.github.io/media/hero/hero_montage_desktop.mp4"><img src="assets/official/simulation-wide.gif" alt="Official SuperMimic simulation: G1 flips, rolls, and dances" width="100%"></a><br>
      <b>Simulation</b>
    </td>
    <td width="50%" align="center">
      <a href="https://supermimic.github.io/media/real/real_bay-wide.mp4"><img src="assets/official/real-g1-wide.gif" alt="Official SuperMimic real G1 performing a side roll and a flip by the bay" width="100%"></a><br>
      <b>Real G1</b>
    </td>
  </tr>
</table>

<p align="center"><sub>Original footage: <a href="https://supermimic.github.io/">SuperMimic authors</a> · Click a preview for the full video · <a href="assets/official/README.md">Media credits</a></sub></p>

Start with the original work below, then choose an implementation by framework and task. This is a community-maintained resource list; the linked implementations are credited to their own authors.

## Contents

- [Original SuperMimic](#original-supermimic)
- [Training time, hardware and results](docs/project-review-2026-12-29.md)
- [Community projects (52)](#community-projects)
  - 🔬 [Reproductions, methods & frameworks (23)](#reproductions-methods-and-training-frameworks)
  - 👁️ [Perception & terrain (7)](#perception-terrain-and-quadrupeds)
  - 🦾 [Manipulation & hands (6)](#manipulation-and-dexterous-hands)
  - 💪 [Muscles & interaction (2)](#muscle-interaction-and-diagnostics)
  - 🤖 [Robot ports (10)](#robot-porting-and-retargeting)
  - 🚀 [Real robots (2)](#real-robot-deployment-and-sim2real)
  - 💡 [Learning examples (2)](#inspired-experiments)
- [Related methods and baselines](#related-methods-and-baselines)
- [Data and learning resources](#data-and-learning-resources)
- [Contributing](#contributing)
- [Citation](#citation)
- [Acknowledgements and license](#acknowledgements-and-license)
- [Star History](#star-history)

## Original SuperMimic

**[SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model](https://arxiv.org/abs/2610.28480)**<br>
Qiayuan Liao, Yiyang Shao, Junfeng Long, Kevin Zakka, Roberto Horowitz, Pieter Abbeel, and Koushil Sreenath.<br>
**UC Berkeley · CoRL 2026 Oral**

[Paper](https://arxiv.org/abs/2610.28480) · [PDF](https://arxiv.org/pdf/2610.28480) · [Code](https://github.com/HybridRobotics/supermimic) · [Project](https://supermimic.github.io/) · [Official talk (MP4)](assets/official/supermimic-official-talk-2026.mp4) · [Video](https://supermimic.github.io/media/real/film-1080.mp4) · [Browser demo](https://supermimic.github.io/demo/)

SuperMimic learns shared humanoid dynamics from simulator transitions and improves a motion-tracking policy through short imagined rollouts. The world model and policy are updated in the same training loop; policy gradients pass through the learned model. [Method overview](https://supermimic.github.io/#loop).

<p align="center">
  <a href="https://arxiv.org/pdf/2610.28480v1#page=4">
    <img src="assets/official/training-loop.png" width="100%" alt="Original SuperMimic Figure 2: data collection, world-model fitting and policy improvement share a replay buffer; dashed arrows show gradients">
  </a>
</p>
<p align="center">
  <sub>Original paper, Figure 2 · <a href="https://arxiv.org/pdf/2610.28480v1#page=4">Framework, p. 4</a> · <a href="https://arxiv.org/pdf/2610.28480v1#page=15">Algorithm A.1, p. 15</a></sub>
</p>

The world model is fit on **8-step replay windows**; the policy and critic learn from **32-step imagined rollouts**. During the policy update, model weights stay fixed while gradients pass through the model to the policy. Blue dashed arrows show gradients; ❄️ marks frozen weights and 🔥 marks weights being trained in that phase.

SONIC trained for **7 days on 128 NVIDIA L40 GPUs** (about **21,000 GPU-hours**). The SuperMimic authors report surpassing the normalized return (**0.90**) of SONIC's released checkpoint after **3 hours on one H100**. Across those runs, SONIC took **over 50× as long** and used **over 1,000× as many GPU-hours**. The runs used different GPUs and training data: SONIC's full dataset and the public BONES-SEED subset for SuperMimic. [SONIC paper](https://arxiv.org/html/2511.07820v4#S2.SS1) · [Official compute accounting](https://supermimic.github.io/#compute).

On the same **129,514 training motions**, the SONIC checkpoint failed **179**, while SuperMimic failed **25** after **3 hours on one H100** and **0** after **9.8 hours on two H100s**. [Official motion coverage results](https://supermimic.github.io/#failures).

**Official code · released November 10, reviewed December 29, 2026.** The Apache-2.0 release supports G1 tracking with generalized or maximal coordinates. Since November, the dynamics MLP and imagined-rollout actor have used BF16, the imagined reward reads the environment’s weights and error scales, and `rep_state` reads the previous 29-DoF action. On December 16, `StateRepresentation.compute_goal` unified motion-goal construction (`[joints, anchor_pos, anchor_ori]`) relative to a goal origin for the critic, both actors and the exporter; **older checkpoints for both `rep_state` and `proprio` actors no longer load** (`goal 640 → 670`). On December 25, the critic target in imagined rollouts changed from GAE to the plain discounted return, closed with the critic’s value at the last step; `gae_returns` and the `lam` option were removed, the two policy-learner configs merged into one, and the runner now builds only the actor-critic learner. The results above come from the paper. [Setup and tasks](https://github.com/HybridRobotics/supermimic/blob/9de62fb7f905fbe9510e0a18256cd39c945c66d5/README.md#usage) · [Reward code](https://github.com/HybridRobotics/supermimic/blob/9de62fb7f905fbe9510e0a18256cd39c945c66d5/src/supermimic/utils/tracking_reward.py) · [Goal layout & checkpoint change](https://github.com/HybridRobotics/supermimic/commit/d6544542d7fccca325658216f9fc786d1cb52931) · [Critic target change](https://github.com/HybridRobotics/supermimic/commit/9de62fb7f905fbe9510e0a18256cd39c945c66d5)

<p align="center">
  <a href="assets/official/supermimic-official-talk-2026.mp4">
    <img src="assets/official/supermimic-official-talk-poster.jpg" width="100%" alt="Final slide from the official SuperMimic CoRL 2026 talk: Code open-sourced, linking to HybridRobotics/supermimic">
  </a><br>
  <b>Official CoRL 2026 talk · 8:35 MP4</b><br>
  <sub>Click to play or download. The talk covers the motivation, differentiable world model, single-H100 training result, real-G1 demonstrations, and code release.</sub>
</p>

## Community projects

**[Compare training time, hardware, datasets and results](docs/project-review-2026-12-29.md) · December 29, 2026**

- **All-clip tracking in under a minute or 15 minutes.** [MimicNow](#mimicnow) reports 0 failures on all 129,514 BONES-SEED clips after 15 min on one RTX 5090 across 10 seeds; [XMimic v6](#xmimic) reports 0 failures across five seeds in 58 s on one H100 (35 s on four), and reaches its LAFAN1 target in 16.7 s / 9.7 s. These v6 and 15-minute results use MimicNow's Newton evaluator and a clock starting at program launch; XMimic's per-run logs were removed.
- **Sub-5 s locomotion.** [XSoma v5](#xsoma) reaches Holosoma's target in 4.2 s on one H100 (6.2 s on four) and completes training in 58 s / 31 s, with 301.3 / 301.2 return and 0.30% / 0.21% falls. Its clock starts at program launch, so the earlier v4 times are not comparable.
- **Dexterous pen spinning on hardware.** [Unitree Dex5s Pen Spin](#unitree-dex5s-pen-spin) adapts the SuperMimic pipeline to a 22-DoF hand and reports 93.4% / 86.3% simulation success under nominal / disturbed conditions, with a pretrained checkpoint, real-hand clips and deployment code.
- **Perceptive parkour, ports and manipulation.** [SuperVisualMimic](#supervisualmimic) trains depth parkour in 6.9 h; [Ω-Tracker](#omega-tracker) is the renamed SuperMimicKit and runs G1, H2, A3 and SIH2300 in its browser demo; [supermimic_manipulation](#supermimic-for-robot-manipulation) keeps its 12-task KUKA suite; [Quadruped Lab](#quadruped-supermimic) ports Go2 at 25 min 52.7 s.
- **Licensing & pending runs.** [UniSuperMimic](#unisupermimic) keeps MITNC-1.0 on `main` with an open mjwarp SuperVisualMimic port (PR #104); [SuperMimic Speedrun](#supermimic-speedrun) PR #5 still lists uncertified A100 candidates.

**52 projects in 7 categories, grouped by purpose.** Each project appears once; overlapping capabilities are described in its entry. The guide retains complementary starting points; ⭐ marks documented experiments, tools or learning examples.

Within each category, projects and featured entries follow descending repository Stars as of December 29, 2026 (December 31 for robot ports). Ties use the owner/repository name. Badges update live. Measurements and demos are credited to the upstream teams.

<a name="featured-projects"></a>

### ⭐ Featured projects

<table width="100%">
<thead><tr><th align="left" width="32%">Explore</th><th align="left" width="40%">Project · Stars</th><th align="left" width="28%">Why it matters · evidence</th></tr></thead>
<tbody>
<tr>
<td rowspan="12" valign="top"><a href="#reproductions-methods-and-training-frameworks">🔬&nbsp;Reproduction&nbsp;&amp;&nbsp;training&nbsp;(23)</a></td>
<td valign="top" nowrap="nowrap"><strong><a href="#supermimic_vibed">supermimic_vibed</a></strong>&nbsp;<a href="https://github.com/zita-ch/supermimic_vibed/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/zita-ch/supermimic_vibed.svg?style=social"></a><br>By Chong Zhang</td>
<td valign="top"><strong>All 40 LAFAN1 clips in 0.95 h of training.</strong> G1 v2 scored 0.842 on one RTX PRO 6000 Blackwell. Including evaluation took 1.05 h.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#supermimic-reproduced">SuperMimic-Reproduced</a></strong>&nbsp;<a href="https://github.com/CuboiLeo/SuperMimic-Reproduced/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/CuboiLeo/SuperMimic-Reproduced.svg?style=social"></a><br>By CuboiLeo</td>
<td valign="top"><strong>7.1 h on four RTX 5090s.</strong> Return 0.930 with 495 failures on 129,943 BONES-SEED clips. The maintainer has concluded active development and kept the weights and experiment logs public.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#blinkmimic">BlinkMimic</a></strong>&nbsp;<a href="https://github.com/fuyichen0725/blinkmimic/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/fuyichen0725/blinkmimic.svg?style=social"></a><br>By Fuyi Chen</td>
<td valign="top"><strong>One policy tracks all 40 motions in ~3.4 minutes!</strong> One RTX 4090, mean of 3 seeds, return ≥ 0.82 and 0/40 failures held for three checkpoints; includes a same-GPU InstantTrack v1.2 comparison, on training motions in simulation.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#mimicnow">MimicNow</a></strong>&nbsp;<a href="https://github.com/wangyenjen/MimicNow/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/wangyenjen/MimicNow.svg?style=social"></a><br>By Yen-Jen Wang et al.</td>
<td valign="top"><strong>0 failures on all 129,514 BONES-SEED clips in 15 min!</strong> Ten runs on one RTX 5090, return 0.9535 ± 0.0009; self-collisions simulated, with zero-shot transfer to a physical G1 reported.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#unisupermimic">UniSuperMimic</a></strong>&nbsp;<a href="https://github.com/Motphys/Uni-SuperMimic/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Motphys/Uni-SuperMimic.svg?style=social"></a><br>By Motphys</td>
<td valign="top"><strong>Joint Attention on one RTX 5090.</strong> On 129,487 BONES-SEED clips, 8.90 min gave 0.9350 return and 237 failures. At 17.46 min the same run reached 0.9455 and 180 failures.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#xmimic">XMimic</a></strong>&nbsp;<a href="https://github.com/nico-bohlinger/xmimic/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/nico-bohlinger/xmimic.svg?style=social"></a><br>By Nico Bohlinger and Jan Peters</td>
<td valign="top"><strong>XMimic v6 tracks all 129,514 BONES-SEED clips with 0 failures in 58 s on one H100 (35 s on four).</strong> Five seeds each; the 40-clip LAFAN1 target takes 16.7 s / 9.7 s. Times start at program launch with cached compilation.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#supermimic-speedrun">SuperMimic Speedrun</a></strong>&nbsp;<a href="https://github.com/MetaCircleAI/supermimic-speedrun/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/MetaCircleAI/supermimic-speedrun.svg?style=social"></a><br>MetaCircle AI</td>
<td valign="top"><strong>9.72 min on one H100 80 GB.</strong> CFG07 cleared the return target on 129,487 BONES-SEED clips with 0.93827 and 657 failures. The 16.08 min run had 590 failures.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#instanttrack">InstantTrack</a></strong>&nbsp;<a href="https://github.com/Huy-Quang-Dao/instantTrack/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Huy-Quang-Dao/instantTrack.svg?style=social"></a><br>By Huy Quang Dao and Le Chuong Nguyen</td>
<td valign="top"><strong>One policy on a real G1.</strong> Trained for 15 min on one RTX 5090 with 48 retargeted LAFAN1 clips. The authors show seven real segments and report 240/252 simulations without a fall.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#morphmimic">MorphMimic</a></strong>&nbsp;<a href="https://github.com/lzyang2000/morphmimic/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/lzyang2000/morphmimic.svg?style=social"></a><br>By Lizhi Yang et al.</td>
<td valign="top"><strong>One policy drives three robot bodies!</strong> Unified G1 / X2 Ultra / T2 control plus direct PICO teleoperation, without motion retargeting; only G1 has hardware tests, and later checkpoints exposed standing sway.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#allmimic">allmimic</a></strong>&nbsp;<a href="https://github.com/Shimingyi/allmimic/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Shimingyi/allmimic.svg?style=social"></a><br>By Shimingyi</td>
<td valign="top"><strong>6.6 h on two RTX 4090s.</strong> A BONES-SEED policy completed all 306 hard training clips in full. On held-out content evaluated in 10 s segments, return was 0.884.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#scalebfm_plus--supermimic">ScaleBFM_Plus</a></strong>&nbsp;<a href="https://github.com/Hxxxz0/ScaleBFM_Plus/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Hxxxz0/ScaleBFM_Plus.svg?style=social"></a><br>By Hxxxz0</td>
<td valign="top"><strong>99.5% success on 2,575 unseen motions!</strong> Injects 32-step world-model BPTT into a humanoid Transformer (ScaleTrack); trained for 8.3 h on 16× 5090, not a matched-compute speed comparison.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#supermimic-mjlab">SuperMimic Mjlab</a></strong>&nbsp;<a href="https://github.com/Breezewrf/supermimic_mjlab/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Breezewrf/supermimic_mjlab.svg?style=social"></a><br>By Breezewrf</td>
<td valign="top"><strong>4 h 18 min on one RTX 6000 Ada.</strong> G1 completed 128,728 of 128,961 filtered BONES-SEED clips, with 0.9212 return. Full evaluation took another 1 h 45 min.</td>
</tr>
<tr>
<td rowspan="5" valign="top"><a href="#perception-terrain-and-quadrupeds">👁️&nbsp;Perception&nbsp;&amp;&nbsp;terrain&nbsp;(7)</a></td>
<td valign="top" nowrap="nowrap"><strong><a href="#instinctmj--supermimic">InstinctMJ</a></strong>&nbsp;<a href="https://github.com/project-instinct/InstinctMJ/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/project-instinct/InstinctMJ.svg?style=social"></a><br>By Project Instinct</td>
<td valign="top"><strong>Depth-based G1 tracking on terrain.</strong> The branch now uses mjlab 1.6.1. The earlier Render run reached 94.9% on ten motions in ~2.7 h on one RTX 3090.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#terrain-grounded-imagination">Terrain-Grounded Imagination</a></strong>&nbsp;<a href="https://github.com/leggedrobotics/terrain-grounded-imagination/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/leggedrobotics/terrain-grounded-imagination.svg?style=social"></a><br>By Matthias Heyrman</td>
<td valign="top"><strong>G1 learns to traverse 3D terrain in 12.1 h on one RTX 5080.</strong> The policy succeeded in 99.7% of 2,048 no-push simulation episodes. The authors also show the 2.5D policy on real stairs.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#supervisualmimic">SuperVisualMimic</a></strong>&nbsp;<a href="https://github.com/SuperVisualMimic/SuperVisualMimic/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/SuperVisualMimic/SuperVisualMimic.svg?style=social"></a><br>By Yilang Liu, Haoxiang You, Xihang Yu, Eric Yang Yu et al.</td>
<td valign="top"><strong>Single-stage depth parkour in 6.9 h (Parkour16) or 1.6 h (PHP5).</strong> One RTX PRO 6000 Blackwell; 162.9 / 163.9 / 154.9 of 185 held-out obstacle clips across three seeds, plus browser and real G1 demos.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#go2-supermimic">Go2-SuperMimic</a></strong>&nbsp;<a href="https://github.com/Zhengtianjin/go2-supermimic/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Zhengtianjin/go2-supermimic.svg?style=social"></a><br>By Zhengtianjin</td>
<td valign="top"><strong>SuperMimic goes quadruped: chase, dodge, navigate terrain.</strong> Three released Go2 actors span flat ground, obstacles and terrain, with evaluation/recording tools; simulation only.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#xsoma">XSoma</a></strong>&nbsp;<a href="https://github.com/nico-bohlinger/xsoma/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/nico-bohlinger/xsoma.svg?style=social"></a><br>By Nico Bohlinger and Jan Peters</td>
<td valign="top"><strong>XSoma v5 reaches Holosoma’s target in 4.2 s on one H100 (6.2 s on four).</strong> Training completes in 58 s / 31 s with 301.3 / 301.2 return and 0.30% / 0.21% falls across five seeds. Its clock now starts at program launch.</td>
</tr>
<tr>
<td rowspan="5" valign="top"><a href="#manipulation-and-dexterous-hands">🦾&nbsp;Manipulation&nbsp;&amp;&nbsp;hands&nbsp;(6)</a></td>
<td valign="top" nowrap="nowrap"><strong><a href="#dex-supermimic">Dex SuperMimic</a></strong>&nbsp;<a href="https://github.com/CumulusAlpha/Dex-Supermimic/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/CumulusAlpha/Dex-Supermimic.svg?style=social"></a><br>By Xuanye Wu (CumulusAlpha)</td>
<td valign="top"><strong>Cube reorientation and pen spinning with a dexterous hand!</strong> Wuji-hand manipulation ships three 8k-iteration checkpoints, assets and Viser playback, making contact-rich behavior easy to inspect.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#supermimic-for-robot-manipulation">supermimic_manipulation</a></strong>&nbsp;<a href="https://github.com/emoPointer/supermimic_manipulation/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/emoPointer/supermimic_manipulation.svg?style=social"></a><br>By Zhiqiang Zhou (emoPointer)</td>
<td valign="top"><strong>12 KUKA iiwa 7 + Robotiq 2F-85 manipulation tasks on main.</strong> Combines SuperMimic with OmniReset expert curricula and native FP64 impedance evaluation; aggregate 12-task rates are unreported, while earlier 5-task ARX5 scores stay in history.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#in-hand-rotation-mjlab">In-Hand Rotation mjlab</a></strong>&nbsp;<a href="https://github.com/Msornerrrr/in-hand-rotation-mjlab/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Msornerrrr/in-hand-rotation-mjlab.svg?style=social"></a><br>By Msornerrrr</td>
<td valign="top"><strong>25 minutes vs PPO's 6.5 hours on LEAP-hand rotation!</strong> World-model-based optimization reaches the same reported reward level on one RTX 4090; simulation-only, one run per configuration.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#unitree-dex5s-pen-spin">Unitree Dex5s Pen Spin</a></strong>&nbsp;<a href="https://github.com/unitreerobotics/unitree_dex5s_pen_spin/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/unitreerobotics/unitree_dex5s_pen_spin.svg?style=social"></a><br>Unitree Robotics</td>
<td valign="top"><strong>Dexterous pen spinning with a 22-DoF hand!</strong> The released checkpoint reaches 93.4% / 86.3% simulation success on ten training clips under nominal / disturbed conditions, with real-hand clips and 50 Hz deployment code.</td>
</tr>
<tr>
<td valign="top" nowrap="nowrap"><strong><a href="#sharpa-supermimic">Sharpa SuperMimic</a></strong>&nbsp;<a href="https://github.com/Mingrui-Yu/sharpa_rl_unilab/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Mingrui-Yu/sharpa_rl_unilab.svg?style=social"></a><br>By Mingrui Yu</td>
<td valign="top"><strong>Sharpa now uses the UniSuperMimic learner.</strong> The earlier single-stage actor trained in 686 s on one RTX 4090, with 2.08% drops across 240 fixed simulation scenes.</td>
</tr>
<tr>
<td rowspan="1" valign="top"><a href="#muscle-interaction-and-diagnostics">💪&nbsp;Muscles&nbsp;&amp;&nbsp;interaction&nbsp;(2)</a></td>
<td valign="top" nowrap="nowrap"><strong><a href="#muscle-supermimic">muscle-supermimic</a></strong>&nbsp;<a href="https://github.com/kaibohex/muscle-supermimic/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/kaibohex/muscle-supermimic.svg?style=social"></a><br>By Kaibo He (kaibohex)</td>
<td valign="top"><strong>6.3 min to 0.83 held-out return on one RTX 5090.</strong> MS-Human-700 trains on 972 KIT clips and is evaluated on 108 others (three seeds, warm caches).</td>
</tr>
<tr>
<td rowspan="1" valign="top"><a href="#robot-porting-and-retargeting">🤖&nbsp;Robot&nbsp;ports&nbsp;(10)</a></td>
<td valign="top" nowrap="nowrap"><strong><a href="#supermimic-retargeted">SuperMimic Retargeted</a></strong>&nbsp;<a href="https://github.com/tianshuwu/supermimic-retargeted/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/tianshuwu/supermimic-retargeted.svg?style=social"></a><br>By tianshuwu</td>
<td valign="top"><strong>One retargeting pipeline for G1, X2 and A3.</strong> Training used two RTX 6000D GPUs per body. On 198 validation clips, the selected policies failed 1, 0 and 1 respectively. X2 was evaluated before a wrist correction.</td>
</tr>
<tr>
<td rowspan="1" valign="top"><a href="#real-robot-deployment-and-sim2real">🚀&nbsp;Real&nbsp;robots&nbsp;(2)</a></td>
<td valign="top" nowrap="nowrap"><strong><a href="#supermimic-repro-sim2real">SuperMimic-Repro-Sim2Real</a></strong>&nbsp;<a href="https://github.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real.svg?style=social"></a><br>By NJU R&amp;L Group Embodied Lab</td>
<td valign="top"><strong>From simulation to a real G1 dance!</strong> A ~22-second sequence with rapid turns and a one-foot landing was completed twice on hardware; clip-specific fine-tuning and a slack safety tether were used.</td>
</tr>
<tr>
<td rowspan="1" valign="top"><a href="#inspired-experiments">💡&nbsp;Learning&nbsp;examples&nbsp;(2)</a></td>
<td valign="top" nowrap="nowrap"><strong><a href="#flatworld--supermimic-2d">FlatWorld</a></strong>&nbsp;<a href="https://github.com/swaggyliu/FlatWorld/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/swaggyliu/FlatWorld.svg?style=social"></a><br>By swaggyliu</td>
<td valign="top"><strong>Understand SuperMimic in 2D, without a giant robotics stack!</strong> Eight-joint humanoid, procedural motions and skill-by-skill rendering, plus a 33.3 s multi-skill demo; not a G1 benchmark.</td>
</tr>
</tbody>
</table>

## Reproductions, methods and training frameworks

<a name="independent-reproductions"></a>

<a name="method-and-morphology-variants"></a>

<a name="frameworks-and-training-stacks"></a>

Original-method reproductions, training acceleration, algorithm variants, shared policies across bodies and framework integrations. Projects may span several directions; their strengths and training setups describe the differences.

<a name="supermimic_vibed"></a>

<a name="-supermimic_vibed"></a>

### ⭐ supermimic_vibed [![GitHub stars](https://img.shields.io/github/stars/zita-ch/supermimic_vibed.svg?style=social)](https://github.com/zita-ch/supermimic_vibed/stargazers)

[Repository](https://github.com/zita-ch/supermimic_vibed) · [Source](https://github.com/zita-ch/supermimic_vibed/blob/2a26b2f8c4d616e16361a616fe659c7d4acdf317/README.md)

**By Chong Zhang.** Reviewed December 3, 2026. The November 11 checkpoint tracks all 40 LAFAN1 training clips with 0.842 return after 0.95 h on one RTX PRO 6000 Blackwell (1.05 h including shared-GPU evaluation). V2 changes the world model and reference window. Its new input dimensions require the bundled 10k checkpoint or weights trained with this version. The author tested one run per version.

<a href="https://github.com/zita-ch/supermimic_vibed/blob/2a26b2f8c4d616e16361a616fe659c7d4acdf317/README.md"><img src="https://raw.githubusercontent.com/zita-ch/supermimic_vibed/2a26b2f8c4d616e16361a616fe659c7d4acdf317/results/supermimic_lafan1_highlight.gif" width="480" alt="Chong Zhang · G1 tracks the LAFAN1 reference in simulation. Open the report for all 40 clips."></a><br><sub>Chong Zhang · G1 tracks the LAFAN1 reference in simulation. Open the report for all 40 clips.</sub>

<details>
<summary>Earlier results and media</summary>

[Repository](https://github.com/zita-ch/supermimic_vibed) · [Setup and usage](https://github.com/zita-ch/supermimic_vibed/blob/8bfc1158bd968f729fcc65d5e897a05b05ea3d36/README.md#setup) · [Results](https://github.com/zita-ch/supermimic_vibed/blob/8bfc1158bd968f729fcc65d5e897a05b05ea3d36/README.md#result-lafan1-40-clips-one-rtx-pro-6000-blackwell)

- **By Chong Zhang.** An independent G1 implementation on Isaac Lab 3, with a kit-less setup, training, full-clip evaluation and rendering tools.
- **Update (checked 2026-11-03):** Links a community-trained checkpoint by Pantelis Manouselis: a separate run reports **0.8696 return and 0 / 40 failed LAFAN1 training clips**, with inference-only Safetensors weights requiring the compatible fork. This is separate from the original 1.47-hour experiment below. [Update source](https://github.com/zita-ch/supermimic_vibed/blob/0525a23a2dcfa61f8543f98b84c075fe66d9d286/README.md).
- **Upstream report:** On 40 LAFAN1 clips, normalized return **0.829** and **0 / 40 failures** after **1.47 hours on one RTX PRO 6000 Blackwell**.
- **Useful context:** The author describes it as a rapid, unreviewed reproduction. Documented deviations include disabled self-collisions, bf16 MLP computation and an extra reference-root orientation input. [Source snapshot](https://github.com/zita-ch/supermimic_vibed/blob/8bfc1158bd968f729fcc65d5e897a05b05ea3d36/README.md).

<a href="https://github.com/zita-ch/supermimic_vibed"><img src="https://raw.githubusercontent.com/zita-ch/supermimic_vibed/a1508d42c9d1699a52e8233ab16d08c488441ab9/results/supermimic_lafan1_highlight.gif" width="480" alt="Simulation · LAFAN1 highlights"></a><br><sub>Simulation · LAFAN1 highlights</sub>

</details>

<br>

<a name="holomotion--supermimic"></a>

### HoloMotion · SuperMimic [![GitHub stars](https://img.shields.io/github/stars/HorizonRobotics/HoloMotion.svg?style=social)](https://github.com/HorizonRobotics/HoloMotion/stargazers)

[Repository](https://github.com/HorizonRobotics/HoloMotion) · [Source](https://arxiv.org/html/2611.41643v1#S4)

**By Horizon Robotics.** Reviewed December 3, 2026. The released HoloMotion-1.5 recipe draws on seven libraries totaling over 10,000 h. The authors report 83 active GPU-hours, a 21 h active critical path with 32 specialist GPUs in parallel, and 2,259/2,500 held-out HumanTracker motions completed. [1.5 compute and results](https://arxiv.org/html/2611.39976v1#S6). The separate v2.1 report covers sparse and full-body commands: 122.4 h on eight RTX 5090s, 1,313,050 training clips and 90.04% held-out HumanTracker success. The repository lists v2.1 training code as in preparation. [v2.1 results](https://arxiv.org/html/2611.41643v1#S4).

<a href="https://horizonrobotics.github.io/robot_lab/holomotion_2/"><img src="https://media.githubusercontent.com/media/HorizonRobotics/HoloMotion/ecbbf2d3cc1ceac9776416778658489907a73565/assets/media/holomotion-2-framework.png" width="480" alt="Horizon Robotics · Follow the dense and sparse command paths into the tracking policy."></a><br><sub>Horizon Robotics · Follow the dense and sparse command paths into the tracking policy.</sub>

<details>
<summary>Earlier results and media</summary>

[Repository](https://github.com/HorizonRobotics/HoloMotion) · [Training guide](https://github.com/HorizonRobotics/HoloMotion/blob/f52dd81ae935a828b0296f5ee0f833beb7378bf0/docs/supermimic.md) · [Results](https://github.com/HorizonRobotics/HoloMotion/blob/f52dd81ae935a828b0296f5ee0f833beb7378bf0/docs/supermimic.md#7-recorded-30-minute-results)

- **By Horizon Robotics.** Integrates SuperMimic into HoloMotion’s G1 assets, HDF5 motion data and Hydra workflow, sharing tasks and evaluation with PPO on MuJoCo Warp and Isaac PhysX.
- **Upstream report:** The selected MuJoCo Warp recipe completes **32 / 40 LAFAN1 training clips after 30 minutes on one RTX 5090**.
- **Useful context:** The validated route uses a compact policy. The preview shows short excerpts from a separate run; it does not replace complete-clip evaluation or establish the planned large-policy integration. [Source snapshot](https://github.com/HorizonRobotics/HoloMotion/blob/f52dd81ae935a828b0296f5ee0f833beb7378bf0/docs/supermimic.md).

<a href="https://github.com/HorizonRobotics/HoloMotion"><img src="https://raw.githubusercontent.com/HorizonRobotics/HoloMotion/adaacd50ada6ba9338f6c3f539093f85453e2554/docs/media/supermimic_training_progress.webp" width="480" alt="Simulation · PPO / SuperMimic, two backends"></a><br><sub>Simulation · PPO / SuperMimic, two backends</sub>

</details>

<br>

<a name="supermimic-reproduced"></a>

<a name="-supermimic-reproduced"></a>

### ⭐ SuperMimic-Reproduced [![GitHub stars](https://img.shields.io/github/stars/CuboiLeo/SuperMimic-Reproduced.svg?style=social)](https://github.com/CuboiLeo/SuperMimic-Reproduced/stargazers)

[Repository](https://github.com/CuboiLeo/SuperMimic-Reproduced) · [Setup](https://github.com/CuboiLeo/SuperMimic-Reproduced/blob/ba6105349069bf040f1fdad60873d13138d505a2/README.md#setup) · [Experiment log](https://github.com/CuboiLeo/SuperMimic-Reproduced/blob/ba6105349069bf040f1fdad60873d13138d505a2/docs/EXPERIMENTS.md) · [Checkpoint](https://github.com/CuboiLeo/SuperMimic-Reproduced/releases/tag/e8-boneseed-100k)

- **By CuboiLeo.** A from-scratch mjlab implementation for G1, with Chinese reproduction notes, LAFAN1/BONES-SEED processing, multi-GPU training, an interactive replay viewer and a released full-data checkpoint.
- **Update · 2026-12-03** The maintainer has ended active development following the official code release. The independent experiment log and the 100k-iteration checkpoint remain available. [Maintainer note](https://github.com/CuboiLeo/SuperMimic-Reproduced/blob/3602aed6a397b3202ac052d688d47300f443a3ea/README.md). [Source](https://github.com/CuboiLeo/SuperMimic-Reproduced/blob/3602aed6a397b3202ac052d688d47300f443a3ea/docs/EXPERIMENTS.md)
- **Upstream report:** With paper observations, four RTX 5090s train on **129,943 BONES-SEED clips** for **7.1 hours (about 28 GPU·h)**. The experiment log reports **0.930 return, 495 / 129,943 failures** on that library; after excluding 452 clips by name, it reports **0.932 return, 145 / 129,491 failures (0.11%)** on the filtered evaluation set. On LAFAN1, anchor-relative observations reach **0.904, 3 / 40 failures**, while paper observations reach **0.56–0.59, 3–9 / 40** across three runs.
- **Useful context:** BONES-SEED clips are short (median 5.8 seconds), whereas paper-observation policies drift on 100–300-second LAFAN1 clips. The two observation settings are not directly comparable. The upstream README pairs 0.930 with the filtered failure count; the set-specific figures above follow the [experiment log](https://github.com/CuboiLeo/SuperMimic-Reproduced/blob/ba6105349069bf040f1fdad60873d13138d505a2/docs/EXPERIMENTS.md). [Source snapshot](https://github.com/CuboiLeo/SuperMimic-Reproduced/blob/ba6105349069bf040f1fdad60873d13138d505a2/README.md).

<a href="https://github.com/CuboiLeo/SuperMimic-Reproduced/releases/tag/e8-boneseed-100k"><img src="https://raw.githubusercontent.com/CuboiLeo/SuperMimic-Reproduced/ba6105349069bf040f1fdad60873d13138d505a2/media/g1_boneseed_highlights.gif" width="480" alt="Simulation · one full BONES-SEED policy across jumps, spins, hops and get-ups"></a><br><sub>Simulation · one full-BONES-SEED policy across six challenging motion clips</sub>

<br>

<a name="blinkmimic"></a>

### ⭐ BlinkMimic [![GitHub stars](https://img.shields.io/github/stars/fuyichen0725/blinkmimic.svg?style=social)](https://github.com/fuyichen0725/blinkmimic/stargazers)

[Repository](https://github.com/fuyichen0725/blinkmimic) · [Setup](https://github.com/fuyichen0725/blinkmimic/blob/d264658d6c9ce61fb52f9f0f8985a369f3ccc409/README.md#setup) · [Results](https://github.com/fuyichen0725/blinkmimic/blob/d264658d6c9ce61fb52f9f0f8985a369f3ccc409/README.md#results)

- **By Fuyi Chen.** Builds on supermimic_vibed and InstantTrack for G1 in mjlab, adding resets at the points where the current policy fails, a smaller imagined batch with a larger learning rate, and a world model that predicts velocity changes.
- **Update (checked 2026-11-03):** On the same RTX 4090, with 3 seeds each, return ≥ 0.82 and 0 / 40 failures held for three checkpoints takes **3.38 min** for BlinkMimic versus **7.36 min** for InstantTrack v1.2. Requiring six consecutive qualifying checkpoints leaves only **2 / 3** BlinkMimic seeds successful; these are simulation results on 40 training clips. [Same-GPU comparison](https://github.com/fuyichen0725/blinkmimic/blob/d264658d6c9ce61fb52f9f0f8985a369f3ccc409/README.md#time-to-target).
- **Upstream report:** On 40 LAFAN1 clips (one RTX 4090, mean of 3 seeds), return **≥ 0.82** after **2.9 minutes**, and **≥ 0.82 with 0 / 40 failures** at three consecutive checkpoints after **3.4 minutes**.
- **Useful context:** Training wall-clock on an otherwise idle GPU, excluding start-up and offline evaluation; evaluated in simulation on the training clips. [Source snapshot](https://github.com/fuyichen0725/blinkmimic/blob/d264658d6c9ce61fb52f9f0f8985a369f3ccc409/README.md).

<a href="https://github.com/fuyichen0725/blinkmimic/blob/d264658d6c9ce61fb52f9f0f8985a369f3ccc409/docs/static/hero.gif"><img src="assets/community/blinkmimic-demo.gif" width="480" alt="Simulation · BlinkMimic tracking a fall-and-get-up motion after 3.1 minutes of training"></a><br><sub>Upstream simulation · after 3.1 minutes of training on one RTX 4090, fall-and-get-up motion; blue: reference. Click for the three-method comparison</sub>

<br>

<a name="mimicnow"></a>

### ⭐ MimicNow [![GitHub stars](https://img.shields.io/github/stars/wangyenjen/MimicNow.svg?style=social)](https://github.com/wangyenjen/MimicNow/stargazers)

[Repository](https://github.com/wangyenjen/MimicNow) · [Paper](https://arxiv.org/abs/2612.39768) · [Setup](https://github.com/wangyenjen/MimicNow/blob/303c03ed3221466244ab07a3e6554f46e61a85db/README.md#setup) · [Results](https://github.com/wangyenjen/MimicNow/blob/303c03ed3221466244ab07a3e6554f46e61a85db/README.md#results) · [Project](https://mimicnow.github.io) · [Checkpoints](https://github.com/wangyenjen/MimicNow/tree/303c03ed3221466244ab07a3e6554f46e61a85db/checkpoints)

- **By Yen-Jen Wang, Shuying Deng, Haozhe Jiang, S. Shankar Sastry, Haozhi Qi and Pieter Abbeel · Added 2026-12-29.** An independent humanoid motion tracker, not a SuperMimic reproduction. It reuses SuperMimic’s 129,514-clip BONES-SEED subset and reports 78.4× fewer GPU-hours than SuperMimic to reach zero failures. Its world-model-guided curriculum screens the full library over 10× faster than physics simulation; Thompson sampling, carried-state resets, reflection equivariance and a reliable-region barrier built from robot collision geometry target recurring failures and keep imagined updates near the model’s accurate region. Training and evaluation simulate self-collisions.
- **Upstream report:** Ten 15-minute runs on one RTX 5090 each failed 0 of 129,514 clips, with normalized return **0.9535 ± 0.0009** (mean ± sample SD). The 900 s budget runs from process start to the final checkpoint with compilation included, after a one-time ~8 min cache warm-up. Each clip is evaluated once from its first frame; a clip fails above 0.25 m pelvis-height error or 0.8 tilt error. The paper reports zero-shot transfer to a physical Unitree G1 across several motions. [Paper](https://arxiv.org/abs/2612.39768).
- **Useful context:** Results use the authors’ released evaluation on simulation training clips, with self-collisions and a warm compile cache; wall-clock schedules and GPU nondeterminism cause small run-to-run differences. The comparison with SuperMimic’s 19.6 GPU-hours uses different hardware, training and evaluation conditions and is not a matched speed test. Apache-2.0. [Source snapshot](https://github.com/wangyenjen/MimicNow/blob/303c03ed3221466244ab07a3e6554f46e61a85db/README.md).

<a href="https://mimicnow.github.io/media/hero_real.mp4"><img src="assets/community/mimicnow.gif" width="480" alt="Real Unitree G1 performing motions shown on the MimicNow project page"></a><br><sub>Real Unitree G1 motions from the project page; catalog excerpt from the first 8 s of the 12.2 s hardware clip. The simulated 0-failure result above is not a hardware success rate.</sub>

<br>

<a name="unisupermimic"></a>

<a name="-unisupermimic"></a>

### ⭐ UniSuperMimic [![GitHub stars](https://img.shields.io/github/stars/Motphys/Uni-SuperMimic.svg?style=social)](https://github.com/Motphys/Uni-SuperMimic/stargazers)

[Repository](https://github.com/Motphys/Uni-SuperMimic) · [Packages](https://github.com/Motphys/Uni-SuperMimic/blob/5d88ec57bbb85d3e79ac2f1fb3cbdbbd5e6f6e79/CHANGELOG.md) · [Training](https://github.com/Motphys/Uni-SuperMimic/blob/5d88ec57bbb85d3e79ac2f1fb3cbdbbd5e6f6e79/README.md#train-joint-attention-on-bones-seed) · [Full results](https://github.com/Motphys/Uni-SuperMimic/blob/5d88ec57bbb85d3e79ac2f1fb3cbdbbd5e6f6e79/README.md#results) · [License](https://github.com/Motphys/Uni-SuperMimic/blob/5d88ec57bbb85d3e79ac2f1fb3cbdbbd5e6f6e79/LICENSE)

- **Motphys · Update · 2026-12-23.** On December 21, `main` relicensed from Apache-2.0 to [MITNC-1.0](https://github.com/Motphys/Uni-SuperMimic/commit/5d88ec57bbb85d3e79ac2f1fb3cbdbbd5e6f6e79) (“MIT + NO CLAUDE License”). Open [PR #104](https://github.com/Motphys/Uni-SuperMimic/pull/104) is also porting SuperVisualMimic to UniLab / mjwarp (unmerged). The Joint Attention measurements below remain from 0.2.0 (`868707b`).
- **Update 0.2.0 · 2026-12-14.** The reusable `unisupermimic` learner and the `unisupermimic-g1` application ship separately. Version 0.2.0 republishes the 0.1.5 code. The G1 application supports MetaCircle AI’s Joint Attention policy.
- **One RTX 5090, seed 0, 129,487 BONES-SEED training clips.** Joint Attention reached **0.9350** with 237 failures at 4,000 iterations (**8.90 min**) and **0.9455** with 180 failures at 8,000 (**17.46 min**). Timing includes in-loop compilation with a warm cache. Full-library evaluation ran separately from frame zero.
- On one RTX 4090 at 8,000 iterations with the same seed, Joint Attention took 20.12 min versus 16.96 min for the MLP. Return rose from 0.9300 to 0.9453 and failures fell from 235 to 177. The authors also report CPU simulation with an AMD MI300X learner in the results table.

<a href="https://github.com/Motphys/Uni-SuperMimic/blob/868707b9a9a529a932be5d77972ab414ccbc2a21/README.md#joint-attention-on-bones-seed"><img src="https://raw.githubusercontent.com/Motphys/Uni-SuperMimic/868707b9a9a529a932be5d77972ab414ccbc2a21/docs/assets/time_comparison.png" width="720" alt="Motphys · Read the first two rows for Joint Attention at 4,000 iterations. The purple bar is the November Speedrun result."></a><br><sub>Motphys · Read the first two rows for Joint Attention at 4,000 iterations. The purple bar is the November Speedrun result.</sub>

<details>
<summary>2026-12-03 · MLP results and earlier experiments</summary>

[Repository](https://github.com/Motphys/Uni-SuperMimic) · [Source](https://github.com/Motphys/Uni-SuperMimic/blob/18ac412290b6e5e9cb599187fa740c2229ccf1cf/README.md)

**By Motphys.** Reviewed December 3, 2026. On all 129,487 BONES-SEED clips, the new 8k-iteration mjwarp recipe averages 15.1 min on one RTX 4090 (0.9313 return, 230 failed clips) and 13.8 min on one RTX 5090 (0.9300, 213). Each figure averages three seeds and excludes one-off compilation. CPU physics on a Ryzen 9 9950X with one RTX 4090 for learning took 24.7 min with MuJoCo (0.9314) and 23.4 min with Motrix (0.9303), one seed each.

<a href="https://github.com/Motphys/Uni-SuperMimic/blob/18ac412290b6e5e9cb599187fa740c2229ccf1cf/README.md#results"><img src="https://raw.githubusercontent.com/Motphys/Uni-SuperMimic/18ac412290b6e5e9cb599187fa740c2229ccf1cf/docs/assets/graph8k_curves.png" width="480" alt="Motphys · Compare the learning curves for the same 8k-iteration recipe on the two GPUs."></a><br><sub>Motphys · Compare the learning curves for the same 8k-iteration recipe on the two GPUs.</sub>

<details>
<summary>Earlier results and media</summary>

[Repository](https://github.com/Motphys/Uni-SuperMimic) · [Installation](https://github.com/Motphys/Uni-SuperMimic/blob/05a9772ca09509c50a4cc3fe96f9d6b3c180f3d2/README.md#installation) · [Results](https://github.com/Motphys/Uni-SuperMimic/blob/05a9772ca09509c50a4cc3fe96f9d6b3c180f3d2/README.md#results)

- **By Motphys.** Implements G1 tracking in UniLab with LAFAN1/BONES-SEED download, filtering, packing, training and full-clip evaluation, plus mjwarp, MuJoCo and Motrix entrypoints. The updated evaluator recycles finished environments to reduce long-clip batch tails.
- **Update (checked 2026-11-03):** Releases the LAFAN1 12k, BONES-SEED 12k and EMA/no-sync 8k checkpoints, plus Viser batch playback with grid/single-environment views, pause and stepping, and motion-library selection from the run configuration. These are new weights and playback entrypoints; the training results below are unchanged. [Update source](https://github.com/Motphys/Uni-SuperMimic/blob/ac19b73a4f919fb2ea37dbad860b012315497139/README.md).
- **Upstream report:** On **129,487 BONES-SEED clips**, one **RTX 4090 (48 GB as reported upstream)** trains the **12k baseline in 1.69 h**, with full-library return **0.9243 and 350 / 129,487 failures**. Adding EMA, no-sync training and a learning-rate change on the same GPU reaches **0.9395 and 193 / 129,487 failures at 8k iterations**. The older RTX 5090 / 10,000-clip sample is a separate run.
- **Useful context:** The explicitly paired 1.69 h belongs to the 12k baseline. The README also advertises a strong checkpoint in about 40 minutes, but does not give a precise elapsed time for the optimized 8k row. These are the reported mjwarp experiments, not equivalent validation across backends. BONES-SEED evaluation covers training motions, not held-out generalization. [Source snapshot](https://github.com/Motphys/Uni-SuperMimic/blob/05a9772ca09509c50a4cc3fe96f9d6b3c180f3d2/README.md).

<a href="https://github.com/Motphys/Uni-SuperMimic/blob/9bdcbde1f191d88b489309182624a9877e7b6c30/docs/assets/supermimic_comparison.mp4"><img src="https://raw.githubusercontent.com/Motphys/Uni-SuperMimic/9bdcbde1f191d88b489309182624a9877e7b6c30/docs/assets/supermimic_comparison.gif" width="480" alt="Simulation · G1 jump tracking"></a><br><sub>Simulation · G1 jump tracking</sub>

</details>

</details>

<br>

<a name="xmimic"></a>

<a name="-xmimic"></a>

### ⭐ XMimic [![GitHub stars](https://img.shields.io/github/stars/nico-bohlinger/xmimic.svg?style=social)](https://github.com/nico-bohlinger/xmimic/stargazers)

[Repository](https://github.com/nico-bohlinger/xmimic) · [Run v6](https://github.com/nico-bohlinger/xmimic/blob/63858b80f0a8e9a988a6a5afd7a9fd75ddf196bb/README.md#getting-started) · [Results](https://github.com/nico-bohlinger/xmimic/blob/63858b80f0a8e9a988a6a5afd7a9fd75ddf196bb/docs/details.md#results) · [BONES-SEED setup](https://github.com/nico-bohlinger/xmimic/blob/63858b80f0a8e9a988a6a5afd7a9fd75ddf196bb/BONES.md) · [Paper](https://nico-bohlinger.github.io/papers/2026_xmimic_xsoma.pdf)

- **Nico Bohlinger and Jan Peters · Update v6 · 2026-12-29.** Their JAX trainer compiles the complete training loop with custom GPU kernels and adds BONES-SEED presets. Evaluation moved to MimicNow’s unmodified Newton evaluator, so the policies are tested in a simulator they did not train in.
- **All 129,514 BONES-SEED clips with zero failures.** One H100 SXM 80 GB completes 1,150 iterations in **58 s**; four complete 1,800 iterations in **35 s**. Each mean covers five seeds, with mean returns 0.966 / 0.965. The XMimic authors ran MimicNow’s released code: 892 s on one H100, failures 0, 0, 0, 1 and 0 across five seeds. On LAFAN1, the 40-clip target (return ≥0.82, 0/40 failures for three consecutive checks) takes **16.7 s on one GPU and 9.7 s on four**.
- **Clock and evidence.** Times run from program launch to the saved checkpoint with compiled functions cached. Earlier versions excluded compilation and evaluated in MuJoCo Warp, so their 5.9 s / 17.3 s figures are not directly comparable. v6 removed the per-run logs used for earlier recomputations, so its v6 figures are quoted from the README and details rather than recomputed.

<a href="https://github.com/nico-bohlinger/xmimic/blob/63858b80f0a8e9a988a6a5afd7a9fd75ddf196bb/README.md"><img src="https://raw.githubusercontent.com/nico-bohlinger/xmimic/63858b80f0a8e9a988a6a5afd7a9fd75ddf196bb/figures/xmimic.gif" width="480" alt="Bohlinger & Peters · Unitree G1 tracking a LAFAN1 clip with an XMimic policy in MuJoCo."></a><br><sub>Bohlinger &amp; Peters · simulation demo of an XMimic policy; the v6 training-time results above cover all 129,514 BONES-SEED clips.</sub>

<details>
<summary>2026-12-23 · XMimic v4 results (5.9 s / 17.3 s) and demo</summary>

[Repository](https://github.com/nico-bohlinger/xmimic) · [Run v4](https://github.com/nico-bohlinger/xmimic/blob/a5e8e37611b29fcda4bfbac5884922ce371a489b/README.md#how-to-run) · [Results](https://github.com/nico-bohlinger/xmimic/blob/a5e8e37611b29fcda4bfbac5884922ce371a489b/README.md#results) · [Per-run logs](https://github.com/nico-bohlinger/xmimic/tree/a5e8e37611b29fcda4bfbac5884922ce371a489b/results) · [Paper (v1)](https://arxiv.org/pdf/2611.20452)

- **Nico Bohlinger and Jan Peters · Update v4 · 2026-12-23.** Their JAX trainer combines NablaEngine 1.0.5 simulation, an SO(3) strapdown world model, mirror-symmetric HL-Gauss critics, Polar Express NorMuon, custom CUDA XLA FFI kernels and two-tier AOT compilation caching. Evaluation still runs in the exact untouched `v1` MuJoCo Warp simulator.
- **5.9 s on four H100 SXM 80 GB GPUs (range 5.4–7.1 s), 17.3 s on one (15.5–20.4 s).** Each mean covers eight runs, excluding compilation (warm AOT compile takes 14.0–14.6 s on four GPUs vs 82.4 s cold, and 4.1–4.4 s on one). Same-node v1 controls averaged 61.5 s (four GPUs) and 174.8 s (one); v3 was 6.4 s / 16.7 s. Longer ~2 min runs reach 0.899 (four GPUs) and 0.883 (one GPU) with 0/40 failures.
- Every 100 iterations the evaluator replays all 40 LAFAN1 training clips from frame zero, four times each. Once three consecutive checkpoints score ≥0.82 mean normalized return with zero failures, the first checkpoint gives the time to target.

<a href="https://github.com/nico-bohlinger/xmimic/blob/a5e8e37611b29fcda4bfbac5884922ce371a489b/README.md#results"><img src="https://raw.githubusercontent.com/nico-bohlinger/xmimic/a5e8e37611b29fcda4bfbac5884922ce371a489b/figures/xmimic.gif" width="480" alt="Bohlinger & Peters · Unitree G1 tracking LAFAN1 clips in MuJoCo with an XMimic v4 policy."></a><br><sub>Bohlinger & Peters · Unitree G1 tracking LAFAN1 clips in MuJoCo with an XMimic v4 policy. The 5.9 s figure averages eight 4-GPU runs.</sub>

</details>

<details>
<summary>2026-12-14 · XMimic v2 results (8.4 s / 26.4 s) and demo</summary>

[Repository](https://github.com/nico-bohlinger/xmimic) · [Run v2](https://github.com/nico-bohlinger/xmimic/blob/7f99ee2f5bc3be6ccacb0b573639f4e1a5f98df5/README.md#how-to-run) · [Results](https://github.com/nico-bohlinger/xmimic/blob/7f99ee2f5bc3be6ccacb0b573639f4e1a5f98df5/README.md#results) · [Per-run logs](https://github.com/nico-bohlinger/xmimic/tree/7f99ee2f5bc3be6ccacb0b573639f4e1a5f98df5/results)

- **Nico Bohlinger and Jan Peters · Update v2 · 2026-12-14.** Their JAX trainer switched to NablaEngine for simulation, tied left and right policy weights by symmetry and ran two policy learners in the four-GPU configuration. Evaluation still used the v1 MuJoCo Warp simulator.
- **8.4 s on four H100 SXM 80 GB GPUs, 26.4 s on one.** Each mean covers eight runs, excluding compilation. On the same node, four v1 runs averaged 61.5 s on four GPUs and 174.8 s on one.

<a href="https://github.com/nico-bohlinger/xmimic/blob/7f99ee2f5bc3be6ccacb0b573639f4e1a5f98df5/README.md#results"><img src="https://raw.githubusercontent.com/nico-bohlinger/xmimic/7f99ee2f5bc3be6ccacb0b573639f4e1a5f98df5/figures/xmimic.gif" width="480" alt="Bohlinger & Peters · Watch the G1 turn in MuJoCo with the 8 s policy. The 8.4 s figure averages eight runs."></a><br><sub>Bohlinger & Peters · Watch the G1 turn in MuJoCo with the 8 s policy. The 8.4 s figure averages eight runs.</sub>

</details>

<details>
<summary>2026-12-03 · XMimic v1 results and demo</summary>

[Repository](https://github.com/nico-bohlinger/xmimic) · [Setup](https://github.com/nico-bohlinger/xmimic/blob/54860e100251fa80143627565568d5e6b0ff2c2b/README.md#how-to-run) · [Results](https://github.com/nico-bohlinger/xmimic/blob/54860e100251fa80143627565568d5e6b0ff2c2b/README.md#results) · [Paper](https://nico-bohlinger.github.io/papers/2026_xmimic_xsoma.pdf)

- **By Nico Bohlinger and Jan Peters (TU Darmstadt).** Rebuilds BlinkMimic's G1 trainer in JAX with the same algorithm and hyperparameters. The MuJoCo Warp simulator (through MJX), the replay buffer, the world model, the policy and the critic compile into XLA programs, so the GPU never waits for Python. On up to four GPUs, an actor collects data while a world-model learner and a policy learner train on the previous iteration's results, and a fourth GPU runs the clip evaluations behind BlinkMimic's resets at failure points.
- **Upstream report:** On H100 NVL GPUs, BlinkMimic's target (return ≥ 0.82 with 0 / 40 failed LAFAN1 clips, held for three checkpoints) takes **0.86 minutes on four H100s** (mean of 4 runs, 0.77–0.95), against **3.19 minutes for BlinkMimic on one** (5 runs), **3.7× faster**. On one H100, XMimic takes **2.47 minutes** (8 runs), 1.3× faster than BlinkMimic and InstantTrack v1.3 (3.31 minutes, 2 runs). All methods end at about the same return.
- **Useful context:** BlinkMimic `d264658` and InstantTrack v1.3 ran unmodified on the same cluster. Times exclude start-up and compilation. XMimic compiles before its clock starts (about 20 seconds from a warm cache, 2–3 minutes cold), and the baselines' in-loop compilation is subtracted from their logs. The four GPUs use slightly more GPU time in total than BlinkMimic (3.4 vs 3.2 GPU-minutes), and the multi-GPU layouts collect with a policy one iteration old and imagine with a world model one or two iterations old. Training simulates with 256 instead of 500 constraint rows per world, evaluation with 500. Simulation on the 40 training clips, no hardware results. MIT license. [Source snapshot](https://github.com/nico-bohlinger/xmimic/blob/54860e100251fa80143627565568d5e6b0ff2c2b/README.md).

<a href="https://github.com/nico-bohlinger/xmimic/blob/54860e100251fa80143627565568d5e6b0ff2c2b/README.md"><img src="https://raw.githubusercontent.com/nico-bohlinger/xmimic/54860e100251fa80143627565568d5e6b0ff2c2b/figures/xmimic.gif" width="480" alt="Simulation · an XMimic policy after 54 seconds of training on four H100s dancing a LAFAN1 clip, next to its time to BlinkMimic's target"></a><br><sub>Upstream simulation · policy after 54 seconds of training on four H100s (the target checkpoint of a four-GPU run of the first release), dancing a LAFAN1 clip, replayed in MuJoCo · left panel: the reported times</sub>

</details>

<br>

<a name="supermimic-speedrun"></a>

### ⭐ SuperMimic Speedrun [![GitHub stars](https://img.shields.io/github/stars/MetaCircleAI/supermimic-speedrun.svg?style=social)](https://github.com/MetaCircleAI/supermimic-speedrun/stargazers)

[Repository](https://github.com/MetaCircleAI/supermimic-speedrun) · [Rules](https://github.com/MetaCircleAI/supermimic-speedrun/blob/d5a951904b001d3ab948fd5cb32b318dc69f6336/RULES.md) · [CFG07 record](https://github.com/MetaCircleAI/supermimic-speedrun/blob/d5a951904b001d3ab948fd5cb32b318dc69f6336/records/2026-12-08_cfg07_muon/README.md) · [Evaluation](https://github.com/MetaCircleAI/supermimic-speedrun/blob/d5a951904b001d3ab948fd5cb32b318dc69f6336/records/2026-12-08_cfg07_muon/original/eval/001325.summary.json) · [Maintainer audit](https://github.com/MetaCircleAI/supermimic-speedrun/blob/d5a951904b001d3ab948fd5cb32b318dc69f6336/records/2026-12-08_cfg07_muon/maintainer/README.md)

- **MetaCircle AI · Update CFG07 · 2026-12-14.** @guoshaoyang-pku split the Joint policy’s 29 action outputs into two heads of 14 and 15. With Muon and a revised schedule, the G1 run took **9.72 min** on **one H100 80 GB** for 1,325 iterations. The clock ran from the first replay prefill step to checkpoint write, with a warm compiler cache.
- The final checkpoint scored **0.93827** on all **129,487 BONES-SEED training clips**, above the 0.9363 target. **657 clips failed**, up from 590 in the 16.08 min run. Training used seed 1. Evaluation used seed 0 and took another **18.77 min**. Two maintainer evaluations scored 0.938256 and 0.938265. Training time comes from the submitted log.
- **Pending review · updated 2026-12-23.** [PR #5](https://github.com/MetaCircleAI/supermimic-speedrun/pull/5) now lists [three A100 40 GB candidates](https://github.com/MetaCircleAI/supermimic-speedrun/blob/1c5f55360b3f7829be659c2e5f50e555675e6f18/results/a100_muon_rsi_w22e_w19f/README.md) awaiting 1× H100 certification on all 129,487 clips (`seed=1`, `eval_seed=0`): `w131a` (**4.202 min**, 0.936427 return, 276 failures), `w110a` (**4.446 min**, 0.938274 return, 337 failures) and 25k-iteration peak candidate `w119b` (605.68 min, **0.976543** return, **34** failures).

<details>
<summary>2026-12-03 · Joint + Muon · 16.08 min and earlier records</summary>

[Repository](https://github.com/MetaCircleAI/supermimic-speedrun) · [Timing and scoring rules](https://github.com/MetaCircleAI/supermimic-speedrun/blob/3a4d1e1ed6bd68962f2797ac9f6c67d93beb1a87/RULES.md) · [Training record](https://github.com/MetaCircleAI/supermimic-speedrun/blob/3a4d1e1ed6bd68962f2797ac9f6c67d93beb1a87/records/2026-11-26_joint_muon/RECORD.json) · [Full-library evaluation](https://github.com/MetaCircleAI/supermimic-speedrun/blob/3a4d1e1ed6bd68962f2797ac9f6c67d93beb1a87/records/2026-11-26_joint_muon/original/eval/001600.summary.json) · [Dataset](https://huggingface.co/datasets/bones-studio/seed)

- **Bangzhe Huang (MetaCircle AI)** trains a Unitree G1 tracker on Uni-SuperMimic. Joint attention lets ten frames of observation history interact with ten future reference frames. The policy has 1.67M parameters, down from 9.12M in the original MLP.
- **16.08 minutes on one H100 80 GB.** The Joint policy with Muon trained from scratch for 1,600 iterations. Its final checkpoint scored **0.93930** mean normalized return in one simulation evaluation on all **129,487 BONES-SEED training clips**, clearing the **0.9363** target with **590 failed clips**. Training seed 1, evaluation seed 0.
- The timer ran from the first simulator step of replay prefill through the final checkpoint write, with a warm compiler cache. Full-library evaluation took **18.41 additional minutes**. On the same GPU, Joint + Adam took **27.57 minutes**, with **0.93646** return and **433 failures**. In a longer MLP baseline run, the first evaluated checkpoint above target took **65.3 minutes** on the learner clock, which starts after prefill. [Adam record](https://github.com/MetaCircleAI/supermimic-speedrun/blob/3a4d1e1ed6bd68962f2797ac9f6c67d93beb1a87/records/2026-11-09_joint_adam/RECORD.json) · [MLP baseline](https://github.com/MetaCircleAI/supermimic-speedrun/blob/3a4d1e1ed6bd68962f2797ac9f6c67d93beb1a87/records/2026-11-09_mlp_baseline/README.md)

<a href="https://metacircleai.github.io/better-world-models/"><img src="https://raw.githubusercontent.com/MetaCircleAI/supermimic-speedrun/3a4d1e1ed6bd68962f2797ac9f6c67d93beb1a87/img/tracking.jpg" width="620" alt="MetaCircle AI G1 comparison with the original MLP above and the Joint policy below"></a><br><sub>MetaCircle AI’s policy comparison. Follow the same dodge and turn to its last frame: the original MLP falls (top) and the Joint policy finishes (bottom). Click for the authors’ experiment.</sub>

</details>

<br>

<a name="instanttrack"></a>

<a name="-instanttrack"></a>

### ⭐ InstantTrack [![GitHub stars](https://img.shields.io/github/stars/Huy-Quang-Dao/instantTrack.svg?style=social)](https://github.com/Huy-Quang-Dao/instantTrack/stargazers)

[Repository](https://github.com/Huy-Quang-Dao/instantTrack) · [Real G1 videos](https://huy-quang-dao.github.io/instantTrack/real/#videos) · [Paper](https://arxiv.org/abs/2612.09601) · [Report](https://github.com/Huy-Quang-Dao/instantTrack/blob/fcc9bd8bd97f9689a081d246e8ab1f427a2a2fe1/report/real_robot_tracking_report.pdf) · [`instanttrack-blinkreactor` branch](https://github.com/Huy-Quang-Dao/instantTrack/tree/instanttrack-blinkreactor)

- **Huy Quang Dao and Le Chuong Nguyen · Update · 2026-12-14.** They modeled joint friction and self-collisions in both retargeting and training. One RTX 5090 trained one G1 policy for **15 min** on **48 LAFAN1 clips**. The training evaluator reported zero failures from minute 9 and a final return of 0.868.
- **Seven real G1 demonstrations** show the same policy performing selected segments. The authors report 3.9 ms per policy step on the onboard computer and give no real-robot success rate. The earlier 2.74 min benchmark used 40 clips in simulation.
- **Sim-to-sim.** With seven clips, nine conditions and four evaluation seeds, the policy stayed upright in **240/252** runs of 60 s versus **229/252** with idealized retargeting. Each policy used one training seed. [Full comparison](https://huy-quang-dao.github.io/instantTrack/real/#numbers)

<a href="https://huy-quang-dao.github.io/instantTrack/real/#lead"><img src="https://raw.githubusercontent.com/Huy-Quang-Dao/instantTrack/6bfd2c00039d875746334710597e193bd8b5a34d/real/media/real4.jpg" width="480" alt="Dao & Nguyen · Click the authors’ poster to watch the real G1 dance. The seven videos use the same policy."></a><br><sub>Dao & Nguyen · Click the authors’ poster to watch the real G1 dance. The seven videos use the same policy.</sub>

<details>
<summary>2026-12-03 · 40-clip simulation results and demos</summary>

[Repository](https://github.com/Huy-Quang-Dao/instantTrack) · [Source](https://github.com/Huy-Quang-Dao/instantTrack/blob/5aab1bca1b31f2b8ba43cab6707210d665a96092/README.md)

**By Huy-Quang-Dao.** Reviewed December 3, 2026. V1.4 reaches ≥0.82 return and 0/40 LAFAN1 failures for three consecutive checkpoints in 2.74 min on one RTX 5090 (mean of 15 paired seeds, four evaluation replicas per checkpoint). V1.3 took 3.09 min under this protocol (p=0.10). Throughput rose from 10.28 to 11.87 iterations/s. The v1.4.1 release adds citation metadata.

<a href="https://github.com/Huy-Quang-Dao/instantTrack/blob/5aab1bca1b31f2b8ba43cab6707210d665a96092/README.md"><img src="https://raw.githubusercontent.com/Huy-Quang-Dao/instantTrack/5aab1bca1b31f2b8ba43cab6707210d665a96092/media/equal_time_3min.gif" width="480" alt="InstantTrack · At three minutes of training, compare v1.2 and v1.3 on the same fall-and-get-up motion. The v1.4 result above uses 15 seeds."></a><br><sub>InstantTrack · At three minutes of training, compare v1.2 and v1.3 on the same fall-and-get-up motion. The v1.4 result above uses 15 seeds.</sub>

<details>
<summary>Earlier results and media</summary>

[Repository](https://github.com/Huy-Quang-Dao/instantTrack) · [Setup](https://github.com/Huy-Quang-Dao/instantTrack/blob/019ae20a83c443a057736789b891a77dcc95505e/README.md#setup) · [Results and ablations](https://github.com/Huy-Quang-Dao/instantTrack/blob/019ae20a83c443a057736789b891a77dcc95505e/README.md#results) · [Training presets](https://github.com/Huy-Quang-Dao/instantTrack/blob/019ae20a83c443a057736789b891a77dcc95505e/scripts/presets.sh) · [Changelog](https://github.com/Huy-Quang-Dao/instantTrack/blob/019ae20a83c443a057736789b891a77dcc95505e/CHANGELOG.md)

- **By Huy-Quang-Dao.** Trains G1 on the mjlab port of supermimic_vibed with EMA, failure-focused resets and a contact reward. v1.2 adds Muon, CUDA-graph world-model and policy updates, batched goal encoding and a smaller policy.
- **Update — v1.2.0 (released 2026-11-01; checked 2026-11-03):** On one RTX 5090, **0.12 h (~7 minutes)** on average across **5 seeds** to **return ≥ 0.82 and 0 / 40 failed LAFAN1 clips, held for three checkpoints**. Four seeds take about 0.10 h and one 0.18 h; the author reports **4.7×** over their same-machine SuperMimic + EMA baseline. [Current results](https://github.com/Huy-Quang-Dao/instantTrack/blob/019ae20a83c443a057736789b891a77dcc95505e/README.md#whats-new-in-v12).
- **Useful context:** Training time includes compilation and checkpoint writing, excluding offline evaluation. These are simulation results on training motions; difficult clips can regress after first meeting the target. No larger-library or SuperMimic hardware results are reported. The earlier 15-minute result is retained below as a previous version.

<a href="https://github.com/Huy-Quang-Dao/instantTrack/blob/019ae20a83c443a057736789b891a77dcc95505e/media/equal_time_6min.gif"><img src="https://raw.githubusercontent.com/Huy-Quang-Dao/instantTrack/019ae20a83c443a057736789b891a77dcc95505e/media/equal_time_6min.gif" width="480" alt="Upstream simulation · same 6-minute budget, seed 0; left to right: SuperMimic + EMA, InstantTrack v1.1, v1.2; this checkpoint fails 15, 6 and 0 of all 40 clips, respectively"></a><br><sub>Upstream simulation · same 6-minute budget, seed 0; left to right: SuperMimic + EMA, InstantTrack v1.1, v1.2; this checkpoint fails 15, 6 and 0 of all 40 clips, respectively</sub>

<details>
<summary>Earlier results · reviewed 2026-10-29: ~15 minutes, three seeds and the original demo</summary>

[Repository](https://github.com/Huy-Quang-Dao/instantTrack) · [Setup](https://github.com/Huy-Quang-Dao/instantTrack/blob/a33691a08bca8802d9d2985f62e2567479735a8e/README.md#setup) · [Results and ablations](https://github.com/Huy-Quang-Dao/instantTrack/blob/a33691a08bca8802d9d2985f62e2567479735a8e/results/report.md) · [Training presets](https://github.com/Huy-Quang-Dao/instantTrack/blob/a33691a08bca8802d9d2985f62e2567479735a8e/scripts/presets.sh)

- **By Huy-Quang-Dao.** Builds on the mjlab port of supermimic_vibed for G1, combining GPU training-loop optimizations, EMA policy weights, a smaller world model and failure-focused resets; the main preset also adds a contact reward during imagined rollouts.
- **Upstream report:** On one RTX 5090, all three seeds reach **return ≥ 0.82 and 0 / 40 failed LAFAN1 clips in about 15 minutes**, with mean return **0.831** at that point. The reported **2.2×** speed-up is against the author's SuperMimic + EMA baseline on the same machine; the **6×** figure uses their plain reimplementation.
- **Useful context:** Time marks the first of three consecutive qualifying checkpoints, excludes offline evaluation and is not an end-to-end setup time. Evaluation covers the training clips in simulation; no larger motion library or real-robot results are reported. Model size, update count and training reward differ from the baseline; this is not a cross-project speed ranking. [Source snapshot](https://github.com/Huy-Quang-Dao/instantTrack/blob/a33691a08bca8802d9d2985f62e2567479735a8e/README.md).

<a href="https://github.com/Huy-Quang-Dao/instantTrack/blob/a33691a08bca8802d9d2985f62e2567479735a8e/media/equal_time_15min.gif"><img src="https://raw.githubusercontent.com/Huy-Quang-Dao/instantTrack/a33691a08bca8802d9d2985f62e2567479735a8e/media/equal_time_15min.gif" width="480" alt="Simulation · SuperMimic + EMA versus InstantTrack after 15 minutes of training"></a><br><sub>Upstream simulation · same 15-minute training budget; SuperMimic + EMA (left), InstantTrack (right), fall-and-get-up motion</sub>

</details>

</details>

</details>

<br>

<a name="morphmimic"></a>

<a name="-morphmimic"></a>

### ⭐ MorphMimic [![GitHub stars](https://img.shields.io/github/stars/lzyang2000/morphmimic.svg?style=social)](https://github.com/lzyang2000/morphmimic/stargazers)

[Repository](https://github.com/lzyang2000/morphmimic) · [Setup](https://github.com/lzyang2000/morphmimic/blob/770394b4a0cad9effbf807a6c03435d1699733d0/README.md#setup) · [Method differences](https://github.com/lzyang2000/morphmimic/blob/770394b4a0cad9effbf807a6c03435d1699733d0/README.md#differences-from-supermimic)

- **By Lizhi Yang et al.** Shares a world model, policy, or both across G1, X2 Ultra and T2 in mjlab / MuJoCo Warp. v0.1 adds a 24-joint / five-point human interface that consumes PICO body tracking directly, without first retargeting it to robot motion.
- **Upstream report:** Releases a unified **60,000-iteration ONNX policy** for `g1_amber`, X2 Ultra and T2 with motion and human interfaces. The authors tested it on their **real G1** and provide onboard teleoperation. X2 Ultra and T2 have only run in simulation; aggregate success rates and training duration are not reported.
- **Useful context:** The released `g1_amber` configuration adapts to the authors’ weak G1 waist motors; it is not validation on every G1. Later checkpoints from 78k onward swayed while standing on hardware despite apparently normal training metrics. Default interfaces do not need robot world pose; optional robot-anchor mode still needs pose estimation. [Source snapshot](https://github.com/lzyang2000/morphmimic/blob/770394b4a0cad9effbf807a6c03435d1699733d0/README.md).

<a href="https://lzyang2000.github.io/morphmimic/static/videos/dance_hiphop_shuffle_sequence_v_001_R_003__A306.mp4"><img src="assets/community/morphmimic.gif" width="480" alt="Simulation · one shared policy for G1 / X2 Ultra / T2"></a><br><sub>Simulation · one shared policy for G1 / X2 Ultra / T2</sub>

[Video](https://lzyang2000.github.io/morphmimic/static/videos/morphmimic.mp4) · [Interactive demo](https://lzyang2000.github.io/morphmimic/demo/)

<br>

<a name="blinkmimic-2"></a>

### BlinkMimic 2 [![GitHub stars](https://img.shields.io/github/stars/jyl681/blinkmimic2.svg?style=social)](https://github.com/jyl681/blinkmimic2/stargazers)

[Repository](https://github.com/jyl681/blinkmimic2) · [Setup](https://github.com/jyl681/blinkmimic2/blob/850de91c4c26ed1337b36259391d2a4f21c89198/README.md#setup) · [Results](https://github.com/jyl681/blinkmimic2/blob/850de91c4c26ed1337b36259391d2a4f21c89198/README.md#results) · [Weights (v1.0.0)](https://github.com/jyl681/blinkmimic2/releases/tag/v1.0.0)

- **By Jiayu Li.** Builds on BlinkMimic for G1 in mjlab and takes SuperMimic-style world-model training to the full BONES-SEED library. Its starting point: training usually practises 10-second pieces, but evaluation plays each clip from its first frame to its end, so small errors carry the robot into states it never practised. It adds **exams** (some robots play whole clips from the first frame, as the evaluation does, and imagined rollouts start from the states they reach), **practice at failures** (restarting 1 s before each exam failure) and **free exams** (clips played inside the learned world model, at no simulator cost).
- **Upstream report:** One policy tracks all **129,491** BONES-SEED clips (one RTX 4090, mean of 3 seeds): after **15.5 minutes** of training, only **17** clips fail (99.987% tracked to the end), with tracking score **0.946**. In the same time, the learner without these changes fails about 55 clips.
- **Useful context:** Time from program start, including compilation; evaluated in simulation on the training clips, with no hardware results. Weights and per-clip results of all three seeds are released (CC BY-NC 4.0). [Source snapshot](https://github.com/jyl681/blinkmimic2/blob/850de91c4c26ed1337b36259391d2a4f21c89198/README.md).

<a href="https://github.com/jyl681/blinkmimic2/blob/850de91c4c26ed1337b36259391d2a4f21c89198/README.md"><img src="https://raw.githubusercontent.com/jyl681/blinkmimic2/850de91c4c26ed1337b36259391d2a4f21c89198/docs/media/hero.gif" width="480" alt="Simulation · one BlinkMimic 2 policy performing a backflip, hip-hop dance, high jump, and fall and get up"></a><br><sub>Upstream simulation · seed-1 policy after 15.6 minutes of training on one RTX 4090; backflip, hip-hop dance, high jump, fall and get up, each from its first frame; translucent blue: reference</sub>

<br>

<a name="allmimic"></a>

### ⭐ allmimic [![GitHub stars](https://img.shields.io/github/stars/Shimingyi/allmimic.svg?style=social)](https://github.com/Shimingyi/allmimic/stargazers)

[Repository](https://github.com/Shimingyi/allmimic) · [Install](https://github.com/Shimingyi/allmimic/blob/cb334ff674b2f57248f33f8c21b7fb526fbdf8cc/README.md#install) · [Results](https://github.com/Shimingyi/allmimic/blob/cb334ff674b2f57248f33f8c21b7fb526fbdf8cc/README.md#results)

- **By Shimingyi.** Builds on supermimic_vibe for G1 in mjlab, mixing residual upper-body actions with absolute leg actions, weighting world-model losses and balancing motion sampling.
- **Update · 2026-12-03** On the full BONES-SEED training split, two RTX 4090s ran for 6.6 h. The policy completed all 306 hard training clips in full and scored 100.0% success (return 0.884) on held-out BONES-SEED content cut into 10 s segments. The LAFAN1 training result below comes from a separate single-GPU run. [Source](https://github.com/Shimingyi/allmimic/blob/cb334ff674b2f57248f33f8c21b7fb526fbdf8cc/README.md)
- **Upstream report:** With the recommended preset on one RTX 4090, full-length LAFAN1 evaluation reports **0 / 40 failures and return 0.91 after 0.83 hours**; training time excludes evaluation.
- **Useful context:** The recommended preset changes the method and data sampling. The 306-hard-motion-only run and full BONES-SEED training are separate experiments. [Source snapshot](https://github.com/Shimingyi/allmimic/blob/cb334ff674b2f57248f33f8c21b7fb526fbdf8cc/README.md).

<a href="https://github.com/Shimingyi/allmimic"><img src="https://raw.githubusercontent.com/Shimingyi/allmimic/cb334ff674b2f57248f33f8c21b7fb526fbdf8cc/assets/challenge_cases.gif" width="480" alt="Simulation · challenging motion clips"></a><br><sub>Simulation · challenging motion clips</sub>

<br>

<a name="scalebfm_plus--supermimic"></a>

<a name="-scalebfm_plus--supermimic"></a>

### ⭐ ScaleBFM_Plus · SuperMimic [![GitHub stars](https://img.shields.io/github/stars/Hxxxz0/ScaleBFM_Plus.svg?style=social)](https://github.com/Hxxxz0/ScaleBFM_Plus/stargazers)

[Repository](https://github.com/Hxxxz0/ScaleBFM_Plus) · [Training and results](https://github.com/Hxxxz0/ScaleBFM_Plus/blob/65e4d524bd31fdc4284ba8c6e624fb0b0127da03/ScaleTrack/README.md#fast-training-with-a-learned-world-model-supermimic) · [Released checkpoint](https://github.com/Hxxxz0/ScaleBFM_Plus/tree/65e4d524bd31fdc4284ba8c6e624fb0b0127da03/ScaleTrack/checkpoints/supermimic_m)

- **By Hxxxz0, building on ScaleBFM.** Integrates SuperMimic-style world-model learning and 32-step BPTT into ScaleTrack for G1 in IsaacLab / RSL-RL, retaining the humanoid transformer and tracking modes, with PPO-compatible policy export and playback.
- **Upstream report:** Training on **309 h / 138k clips** from BONES-SEED, any4hdmi and LAFAN1 for **8.3 h on 16 RTX 5090s** yields **99.5% tracking success on 2,575 held-out motions**. On 386 dynamic test motions, both this policy and the official ScaleBFM-M checkpoint succeed on **376 / 386**, with mean global body-position errors of **6.35 cm** and **6.43 cm**, respectively.
- **Useful context:** This is a community extension of ScaleBFM. The reported **26× per-step speedup** compares **0.65 s on 16 RTX 5090s** with PPO's **17.0 s on 8 RTX 5090s**; it is not a matched-compute or time-to-quality comparison. [Source snapshot](https://github.com/Hxxxz0/ScaleBFM_Plus/blob/65e4d524bd31fdc4284ba8c6e624fb0b0127da03/ScaleTrack/README.md).

<a href="https://github.com/Hxxxz0/ScaleBFM_Plus/blob/65e4d524bd31fdc4284ba8c6e624fb0b0127da03/ScaleTrack/assets/demos/supermimic_vs_official.gif"><img src="https://media.githubusercontent.com/media/Hxxxz0/ScaleBFM_Plus/65e4d524bd31fdc4284ba8c6e624fb0b0127da03/ScaleTrack/assets/demos/supermimic_vs_official.gif" width="480" alt="Simulation · official ScaleBFM-M (left) and SuperMimic (right), unseen LAFAN dance"></a><br><sub>Simulation · official ScaleBFM-M (left) and SuperMimic (right), unseen LAFAN dance · Source: Hxxxz0 / ScaleBFM_Plus</sub>

<br>

<a name="rethinking-supermimic"></a>

### Rethinking SuperMimic [![GitHub stars](https://img.shields.io/github/stars/btx0424/rethinking-supermimic.svg?style=social)](https://github.com/btx0424/rethinking-supermimic/stargazers)

[Repository](https://github.com/btx0424/rethinking-supermimic) · [Source](https://github.com/btx0424/rethinking-supermimic/blob/c7a2c22846ee6010cedec9d3cc14820a4ac84ee5/README.md)

**By btx0424.** Reviewed December 3, 2026. The default branch now compares explicit and latent world models on the same 40 G1 LAFAN clips. Both use the same actor inputs, rewards and simulator. The earlier hand/object tasks and checkpoint format are preserved on the pre-cleanup branch. The current README gives training and playback instructions but no measured time or tracking score.

<details>
<summary>Earlier results and media</summary>

[Repository](https://github.com/btx0424/rethinking-supermimic) · [Installation](https://github.com/btx0424/rethinking-supermimic/blob/2cbbd1278bfb8bd59c31fe48d7413c46ae205e32/README.md#installation) · [Implementation comparison](https://github.com/btx0424/rethinking-supermimic/blob/2cbbd1278bfb8bd59c31fe48d7413c46ae205e32/README.md#ours-the-paper-and-supermimic_vibed)

- **By btx0424.** Studies goal conditioning for G1 in mjlab: concatenating the goal with proprioception versus using FiLM to modulate the policy layers. The latest revision adds an HL-Gauss critic, gradient checks and selectable heading- or pelvis-frame world-model coordinates.
- **Update (checked 2026-11-03):** Adds **Weave / Weave XHand hand–object tasks** and a **∇Mimic/PODS-style policy update** that turns world-model action gradients into target actions, then regresses the policy onto them, sharing the world model and critic with SuperMimic. Gradients still come from the learned model; no new success-rate or training-speed benchmark is reported for these additions. [Update source](https://github.com/btx0424/rethinking-supermimic/blob/730c57eee9cddd532aa86793cd893a24508deae8/README.md).
- **Useful context:** Provides configurable observations, anchor choices and Viser playback. Its implementation table explains differences from the paper and supermimic_vibed, including self-collisions and observation inputs. [Source snapshot](https://github.com/btx0424/rethinking-supermimic/blob/2cbbd1278bfb8bd59c31fe48d7413c46ae205e32/README.md).

<a href="https://github.com/btx0424/rethinking-supermimic/blob/ecdaeb6a916a16cf7eb69b19226c17be31a6bc27/README.md"><img src="assets/community/rethinking-comparison.png" width="720" alt="Historical implementation table excerpt · 2026-10-26 snapshot; current comparison linked above"></a><br><sub>Historical implementation table excerpt · 2026-10-26 snapshot; current comparison linked above</sub>

</details>

<br>

<a name="trackerlab-supermimic"></a>

### TrackerLab SuperMimic [![GitHub stars](https://img.shields.io/github/stars/Renforce-Dynamics/trackerlab-supermimic.svg?style=social)](https://github.com/Renforce-Dynamics/trackerlab-supermimic/stargazers)

[Repository](https://github.com/Renforce-Dynamics/trackerlab-supermimic) · [Install](https://github.com/Renforce-Dynamics/trackerlab-supermimic/blob/813f37a89d9be0791c9c72695a322307001a5d11/README.md#install) · [Results and limits](https://github.com/Renforce-Dynamics/trackerlab-supermimic/blob/813f37a89d9be0791c9c72695a322307001a5d11/docs/results.md)

- **By Renforce Dynamics.** Provides a shared Isaac Lab / PhysX workflow for retargeting, training, full-clip evaluation and export across G1, Go2, A3, T1, Bumi and Pi+, plus Go2 task policies.
- **Update · 2026-12-03** The command-conditioned AMP workflow covers six velocity tasks, eighteen terrain tasks and five humanoid gait tasks. In a separate G1 trial the checkpoint after 5,000 additional actor updates passed 90/90 held-command simulation episodes. During left pivots the sole slipped at 0.107 m/s without a sustained foot lift, and the gait did not pass the authors’ visual review. [Pivot measurements](https://github.com/Renforce-Dynamics/trackerlab-supermimic/blob/5d1af044f1943b7f6347f14ea1d1f9dd1a58a458/docs/g1_stealth_contact_support.md). [Source](https://github.com/Renforce-Dynamics/trackerlab-supermimic/blob/5d1af044f1943b7f6347f14ea1d1f9dd1a58a458/README.md)
- **Update (checked 2026-11-03):** Adds **18 velocity-commanded terrain tasks**: stairs, mountain and parkour for six robots, using MuJoCo-Warp, 187 idealized height samples and the SuperMimic update path. Documentation provides task, training-queue and validation entrypoints, but no completed terrain-policy success rates; the PhysX tracking results below do not validate these new tasks. [Update source](https://github.com/Renforce-Dynamics/trackerlab-supermimic/blob/b532cab8803b70b35fec4ea489204a5c3cf7cc14/docs/supermimic_terrain.md).
- **Upstream report:** Re-evaluation of the 32,000-iteration G1 parent checkpoint reports normalized return **0.8694663** and **0 / 40 LAFAN1 failures**.
- **Useful context:** Results use PhysX, while supermimic_vibed uses MuJoCo Warp. Robot-specific motion libraries and training histories differ; held-out motion generalization remains unmeasured. A separate G1 MuJoCo-Warp entrypoint and motion-tail/normalizer fixes are now available. The Warp integration has CPU regression coverage but still needs target-GPU qualification; it does not inherit the historical PhysX score above. [Source snapshot](https://github.com/Renforce-Dynamics/trackerlab-supermimic/blob/813f37a89d9be0791c9c72695a322307001a5d11/README.md).

<a href="https://github.com/Renforce-Dynamics/trackerlab-supermimic/blob/29d24524f2f731bf4df75b319c3e76544165849e/docs/media/g1_dance_032000.mp4"><img src="https://raw.githubusercontent.com/Renforce-Dynamics/trackerlab-supermimic/29d24524f2f731bf4df75b319c3e76544165849e/docs/media/g1_dance_032000.gif" width="480" alt="Simulation · G1 policy / reference dance"></a><br><sub>Simulation · G1 policy / reference dance</sub>

<br>

<a name="standing-mbrl-vs-ppo"></a>

### Standing MBRL vs PPO [![GitHub stars](https://img.shields.io/github/stars/JackMin7/supermimic_whole_body_tracking.svg?style=social)](https://github.com/JackMin7/supermimic_whole_body_tracking/stargazers)

[Repository](https://github.com/JackMin7/supermimic_whole_body_tracking) · [Experiment details](https://github.com/JackMin7/supermimic_whole_body_tracking/blob/553a7d32dc5fc00cbe6de5ee46479af2fcceeda8/docs/EXPERIMENTS.md) · [Reproduction notes](https://github.com/JackMin7/supermimic_whole_body_tracking/blob/553a7d32dc5fc00cbe6de5ee46479af2fcceeda8/docs/REPRODUCIBILITY.md)

- **By JackMin7.** Adapts SuperMimic's differentiable world-model loop to a static G1 standing task and compares it with an RSL-RL PPO baseline derived from BeyondMimic.
- **Upstream report:** With the same 29-DoF G1, task, reward and about one hour of training on 256 environments, MBRL succeeds **32 / 32** times in both the **20-second and 60-second** tests; PPO succeeds **12 / 32** and **16 / 32**. Mean 20-second joint RMSE is **0.144 versus 0.415 rad**.
- **Useful context:** Single training seed, shared GPU, no disturbances, and the 32 rollouts are copies rather than independent seeds. The project does not claim training-speed or real-robot gains. [Source snapshot](https://github.com/JackMin7/supermimic_whole_body_tracking/blob/553a7d32dc5fc00cbe6de5ee46479af2fcceeda8/README.md).

<a href="https://github.com/JackMin7/supermimic_whole_body_tracking/blob/553a7d32dc5fc00cbe6de5ee46479af2fcceeda8/media/ppo_vs_mbrl_60s.mp4"><img src="https://raw.githubusercontent.com/JackMin7/supermimic_whole_body_tracking/553a7d32dc5fc00cbe6de5ee46479af2fcceeda8/media/PPO%E4%B8%8EMBRL%E7%AB%99%E7%AB%8B%E5%AF%B9%E7%85%A7_60%E7%A7%92%E5%8A%A8%E5%9B%BE.gif" width="640" alt="Simulation · PPO and MBRL G1 standing comparison over 60 seconds"></a><br><sub>Simulation · 60-second PPO / MBRL comparison at normal speed; PPO freezes after termination</sub>

<br>

<a name="supermimic-pytorch"></a>

### supermimic-pytorch [![GitHub stars](https://img.shields.io/github/stars/lucidrains/supermimic-pytorch.svg?style=social)](https://github.com/lucidrains/supermimic-pytorch/stargazers)

[Repository](https://github.com/lucidrains/supermimic-pytorch) · [Experiments](https://github.com/lucidrains/supermimic-pytorch/blob/7d3033169b0cdd4cb69120b55f0a824ace4493d6/README.md#experiments) · [Tests](https://github.com/lucidrains/supermimic-pytorch/tree/7d3033169b0cdd4cb69120b55f0a824ace4493d6/tests)

- **By Phil Wang (lucidrains) · Added 2026-12-23 · Update 2026-12-29.** An unofficial, `pip`-installable PyTorch implementation of `WorldModel`, `WorldModelTrainer` and the `SuperMimic` imagined-rollout BPTT loop, accompanied by training scripts across HalfCheetah, RUKA-v2 hand (plus WiLoR video-to-hand retargeting), Unitree Go2, Pollen MicroDuck (gait, rugged stereo terrain, stand-up, 360° vision dodgeball, 1v1 soccer), Asimov-1 humanoid and Wonik Allegro hand.
- **Upstream report:** In MuJoCo simulations with anticipatory contact prediction (`--use_contact_aux`), the README reports preliminary from-scratch gaits for MicroDuck (~5 min, ~80k env steps) and Asimov-1 (within 8 min, 100% survival, +4.01 m over 8 s), MicroDuck stereo rugged terrain (82–88% unseen survival vs 97% with ground-truth LiDAR), and Allegro cube rotation with PPO + PCGrad(WM-BPTT) (+3.87 mean revs vs +1.20 for pure PPO in 1.4M steps).
- **Update · 2026-12-29:** Adds an Asimov-1 rolling-sphere balance task with PopArt value normalization, twin-smooth critics and adversarial projectiles. The README reports 100% clean 3-mode / 14 s routine survival, 99.4% survival under a 14 s projectile routine (10 / 10 direct hits) and 59.6% under a 7 s ~5 m/s barrage; the policy also rolls +1.13 m forward over 7 s. [Source](https://github.com/lucidrains/supermimic-pytorch/blob/7d3033169b0cdd4cb69120b55f0a824ace4493d6/README.md#asimov-1).
- **Useful context:** GPU model, seed counts and formal G1 LAFAN1/BONES-SEED benchmarks are not reported; results are author-run simulation experiments across custom tasks rather than paper reproductions. MIT license. [Source snapshot](https://github.com/lucidrains/supermimic-pytorch/blob/7d3033169b0cdd4cb69120b55f0a824ace4493d6/README.md).

<a href="https://github.com/lucidrains/supermimic-pytorch/blob/f3698d91c72b4faea17fb996f7538ef519715d26/assets/asimov/asimov_gait.mp4"><img src="https://raw.githubusercontent.com/lucidrains/supermimic-pytorch/f3698d91c72b4faea17fb996f7538ef519715d26/assets/asimov/asimov_gait.webp" width="480" alt="Simulation · Asimov-1 humanoid gait trained from scratch with SuperMimic WM-BPTT and anticipatory contact prediction"></a><br><sub>Simulation · Asimov-1 humanoid gait trained from scratch with SuperMimic WM-BPTT and anticipatory contact prediction; click for MP4</sub>

<br>

<a name="supermimic-mjlab"></a>

<a name="-supermimic-mjlab"></a>

### ⭐ SuperMimic Mjlab [![GitHub stars](https://img.shields.io/github/stars/Breezewrf/supermimic_mjlab.svg?style=social)](https://github.com/Breezewrf/supermimic_mjlab/stargazers)

[Repository](https://github.com/Breezewrf/supermimic_mjlab) · [Source](https://github.com/Breezewrf/supermimic_mjlab/blob/890f26fc606db92d62bf196a182e88595c331174/README.md#bones-seed-checkpoint-and-evaluation) · [Velocity tracking](https://github.com/Breezewrf/supermimic_mjlab/blob/890f26fc606db92d62bf196a182e88595c331174/README.md#velocity-tracking)

**Update · 2026-12-29** `main` now includes command-driven velocity tracking (forward and lateral velocity, yaw rate) that shares a decoder and world model with motion tracking, and merged the gait-phase reference baseline previewed on the `gait` branch. The BONES-SEED results below belong to `main`; this update reports no velocity-tracking benchmark.

**By Breezewrf.** Reviewed December 29, 2026. On one RTX 6000 Ada, 10,000 iterations on the 128,961-clip filtered BONES-SEED training library took 4 h 18 min in collection and optimization. A separate 1 h 45 min full evaluation completed 128,728 clips (99.82%) with 0.9212 normalized return. The earlier 4-hour RTX A6000 measurement was for LAFAN.

<a href="https://github.com/Breezewrf/supermimic_mjlab/blob/890f26fc606db92d62bf196a182e88595c331174/README.md#bones-seed-checkpoint-and-evaluation"><img src="https://raw.githubusercontent.com/Breezewrf/supermimic_mjlab/890f26fc606db92d62bf196a182e88595c331174/src/assets/motions/examples/C5_-_walk_to_run_stageii.gif" width="480" alt="Breezewrf · Walk-to-run playback on an out-of-distribution example. The completion count above covers the BONES-SEED training library."></a><br><sub>Breezewrf · Walk-to-run playback on an out-of-distribution example. The completion count above covers the BONES-SEED training library.</sub>

<details>
<summary>Earlier results and media</summary>

[Repository](https://github.com/Breezewrf/supermimic_mjlab) · [Setup](https://github.com/Breezewrf/supermimic_mjlab/blob/a7cee74636a4c596cd8710f8c2e51f82d78bb150/doc/setup_en.md) · [Ablations and checkpoint](https://github.com/Breezewrf/supermimic_mjlab/blob/a7cee74636a4c596cd8710f8c2e51f82d78bb150/README.md#ablation-results-and-released-checkpoint)

- **By Breezewrf.** An independent SuperMimic reproduction for Unitree G1 in mjlab, with a complete performance-improvement ablation study, multi-motion and velocity training, OOD playback, video-to-motion export, full-clip evaluation and released policy/world-model checkpoints.
- **Upstream report:** On all 40 LAFAN motions, the selected checkpoint achieves **40 / 40 successful motions**, **100% mean completion** and **0.8528 normalized return** in fixed-start, full-clip deterministic evaluation. Training for **15,000 iterations takes approximately 4 hours on one RTX A6000 48 GB**, with 4,096 environments and FP32 networks.
- **Useful context:** Documents the full progression from Actor/Critic input normalization through a torso-frame motion orientation anchor, world-model normalization and a corrected cosine learning-rate schedule: mean normalized return **0.6016 → 0.8130 → 0.8504 → 0.8526** at 15,000 iterations over all 40 motions. The final rerun mean is distinct from the selected checkpoint score above. Updated documentation adds the RoboJuDo-Plus SuperMimic deployment route; the authors report **23DoF G1** hardware use, with velocity tracking still in development. [Source snapshot](https://github.com/Breezewrf/supermimic_mjlab/blob/a7cee74636a4c596cd8710f8c2e51f82d78bb150/README.md).

<a href="https://github.com/Breezewrf/supermimic_mjlab/blob/77183062eb92026bfbee2daf276f87cad36fd957/doc/assets/demo_v0.gif"><img src="assets/community/mjlab-demo.gif" width="480" alt="Simulation · 12-second excerpt from the SuperMimic Mjlab motion playback demo"></a><br><sub>Simulation · 12-second excerpt from the 60.8-second playback demo; click for the full upstream GIF</sub>

</details>

<br>

<a name="supermimic_vibe"></a>

### supermimic_vibe [![GitHub stars](https://img.shields.io/github/stars/dhmbb2/supermimic_vibe.svg?style=social)](https://github.com/dhmbb2/supermimic_vibe/stargazers)

[Repository](https://github.com/dhmbb2/supermimic_vibe) · [Setup](https://github.com/dhmbb2/supermimic_vibe/blob/d0934d069207ee745be8489d9631a8314c94c1f3/README.md#setup) · [Results log](https://github.com/dhmbb2/supermimic_vibe/blob/d0934d069207ee745be8489d9631a8314c94c1f3/notes/RESULTS.md)

- **By dhmbb2.** An independent G1 reproduction in mjlab / MuJoCo Warp, with claim-by-claim PPO-Sim/PPO-WM, critic, horizon, push-recovery, velocity-control, BONES-SEED scaling and SONIC comparisons.
- **Upstream report:** One RTX A6000 reaches LAFAN1 return **0.833 at 1.34 h**; its best checkpoint scores **0.947 with 0 / 40 failures at 11.4 h**. On **128,904 BONES-SEED clips**, a modified configuration collecting without exploration noise in half the environments reaches **0.923 and 45 / 128,904 failures at 14.4 h**. Times exclude evaluation.
- **Useful context:** The noise-free collection fraction is an addition to the paper. The paper-faithful BONES-SEED run collapses after roughly six hours, and the two-GPU zero-failure result was not reproduced; these negative results are documented alongside ablations. A6000 and paper H100 timings are not equivalent; hardware transfer is out of scope. [Source snapshot](https://github.com/dhmbb2/supermimic_vibe/blob/d0934d069207ee745be8489d9631a8314c94c1f3/README.md).

<a href="https://github.com/dhmbb2/supermimic_vibe/blob/072f0910dadc9d95c720e625b546120e9ce917c9/README.md"><img src="assets/community/vibe-results.png" width="720" alt="Historical report screenshot · earlier A6000 experiments; updated results above"></a><br><sub>Historical report screenshot · earlier A6000 experiments; updated results above</sub>

<br>

<a name="supermimic-on-locomujoco"></a>

### SuperMimic on LocoMuJoCo [![GitHub stars](https://img.shields.io/github/stars/Alchedata/supermimic-locomujoco.svg?style=social)](https://github.com/Alchedata/supermimic-locomujoco/stargazers)

[Repository](https://github.com/Alchedata/supermimic-locomujoco) · [Setup](https://github.com/Alchedata/supermimic-locomujoco/blob/5b1bcfd717dd25699616b7ee1f421a9133570b6b/README.md#setup) · [Results](https://github.com/Alchedata/supermimic-locomujoco/blob/5b1bcfd717dd25699616b7ee1f421a9133570b6b/README.md#results)

- **By Alchedata.** Ports the method to H1 with JAX and LocoMuJoCo, adding a **full-state ODE world model** and **anti-saturation regularization** alongside the MLP, residual-expert, action-sensitivity and trust-aware variants.
- **Upstream report:** With fixed 5,000-iteration checkpoints and 160 initial states, adding anti-saturation to the Euler ODE model reduces aggregate failures from **15 / 480 to 1 / 480** over three seeds. Seed 43 improves from **878.71 / 15 failures to 935.38 / 0 failures**, while seed 42 becomes slightly worse, so this is not a uniform score increase.
- **Useful context:** The reward is LocoMuJoCo episode return, not the G1 normalized tracking score. Midpoint ODE acceleration runs are still in progress and are not included as completed results. The code is now licensed under Apache-2.0 (added December 28). [Source snapshot](https://github.com/Alchedata/supermimic-locomujoco/blob/5b1bcfd717dd25699616b7ee1f421a9133570b6b/README.md).

<a href="https://github.com/Alchedata/supermimic-locomujoco/blob/de9f39191b9e8b87ff1afd2b0129dd93d4795e8c/docs/figures/return_vs_step.png"><img src="assets/community/locomujoco-results.png" width="720" alt="Training curves · return versus training step for ODE and anti-saturation variants"></a><br><sub>Upstream training curves · ODE and anti-saturation variants at fixed 5k evaluation checkpoints</sub>

<br>

<a name="supermimic-lab"></a>

### SuperMimic Lab [![GitHub stars](https://img.shields.io/github/stars/chu-fa/isaaclab-supermimic.svg?style=social)](https://github.com/chu-fa/isaaclab-supermimic/stargazers)

[Repository](https://github.com/chu-fa/isaaclab-supermimic) · [Setup](https://github.com/chu-fa/isaaclab-supermimic/blob/d350e4378c6dc08a3f2a1d35d47b45d83db0e081/docs/SETUP.md) · [Custom-task guide](https://github.com/chu-fa/isaaclab-supermimic/blob/d350e4378c6dc08a3f2a1d35d47b45d83db0e081/docs/CUSTOM_TASKS.md)

- **By chu-fa.** Packages a reusable SuperMimic learner and runner for Isaac Lab custom tasks, with a separately installable AGIBOT A3 example.
- **What it provides:** Provides task contracts, setup instructions and backend validation records. A custom task must supply differentiable state, observation, reward and termination functions.
- **Useful context:** Targets the Isaac Lab 3 development API. The A3 preview uses separately initialized segments; convergence, backend equivalence and hardware deployment are not established. [Source snapshot](https://github.com/chu-fa/isaaclab-supermimic/blob/d350e4378c6dc08a3f2a1d35d47b45d83db0e081/README.md).

<a href="https://github.com/chu-fa/isaaclab-supermimic"><img src="https://raw.githubusercontent.com/chu-fa/isaaclab-supermimic/d350e4378c6dc08a3f2a1d35d47b45d83db0e081/docs/media/a3_reference_vs_policy.webp" width="480" alt="A3 reference / policy · separately initialized segments"></a><br><sub>A3 reference / policy · separately initialized segments</sub>

<br>

<a name="supermimickit"></a>

<a name="omega-tracker"></a>

### Ω-Tracker (formerly SuperMimicKit) [![GitHub stars](https://img.shields.io/github/stars/OMEGA-i/OmegaTracker.svg?style=social)](https://github.com/OMEGA-i/OmegaTracker/stargazers)

[Repository](https://github.com/OMEGA-i/OmegaTracker) · [Source](https://github.com/OMEGA-i/OmegaTracker/blob/4365aadaebdc1c871f00afc7023f757e8a342976/pretrained/courses-20261107/README.md) · [Browser demo](https://omega-i.github.io/OmegaTracker/) · [Guide](https://github.com/OMEGA-i/OmegaTracker/blob/4365aadaebdc1c871f00afc7023f757e8a342976/GUIDE.md)

**By OMEGA-i · Renamed from SuperMimicKit · Update 2026-12-29.** An unofficial SuperMimic reproduction for G1, H2, A3 and SIH2300. The browser demo exposes four validation-selected ONNX policies per robot (LaFAN, BONES-SEED and two transfer courses), with reference playback, link dragging and friction changes. The 16 course weight bundles and their held-out results remain the latest published numbers: on BONES-SEED, G1 course c scores 0.87214 with 27 / 13,023 failures; on LaFAN it fails 6 / 8 clips, and on GRAIL 1,437 / 2,079. Wall time and GPU model for these courses are unreported. No top-level code license was found at the reviewed revision.

<a href="https://omega-i.github.io/OmegaTracker/"><img src="https://raw.githubusercontent.com/OMEGA-i/OmegaTracker/4365aadaebdc1c871f00afc7023f757e8a342976/pages/preview.png" width="480" alt="Ω-Tracker browser demo with selectable G1, H2, A3 and SIH2300 policies"></a><br><sub>Ω-Tracker browser demo · four validation-selected policies per robot, with reference playback and interactive disturbances</sub>

<details>
<summary>Earlier results and media</summary>

[Repository](https://github.com/OMEGA-i/SuperMimicKit) · [Preview release](https://github.com/OMEGA-i/SuperMimicKit/releases/tag/demo-preview-20261024) · [Evaluation and limits](https://github.com/OMEGA-i/SuperMimicKit/blob/6697ff8ca53adc9233ded12a7c8777610ca1154d/docs/preview-release.md)

- **By OMEGA-i.** An independent MuJoCo Warp implementation for G1, H2 and A3, with motion retargeting, policy/world-model ONNX export and WebGPU browser previews.
- **Upstream report:** Publishes separate train40 and held-out val37 evaluations for G1/H2. The G1 55.5k preview reports **0.7990, 3 / 40 failures** on train40 and **0.3103, 31 / 37 failures** on val37; A3 100k full-clip evaluation is pending.
- **Useful context:** An experimental preview with limited held-out tracking and documented later-checkpoint regressions. Supply licensed motion data; no top-level code license was found at the reviewed revision. [Source snapshot](https://github.com/OMEGA-i/SuperMimicKit/blob/6697ff8ca53adc9233ded12a7c8777610ca1154d/README.md).

<a href="https://github.com/OMEGA-i/SuperMimicKit/blob/6697ff8ca53adc9233ded12a7c8777610ca1154d/docs/media/teaser.mp4"><img src="https://raw.githubusercontent.com/OMEGA-i/SuperMimicKit/6697ff8ca53adc9233ded12a7c8777610ca1154d/docs/media/teaser.gif" width="480" alt="Browser preview · G1 / H2 / A3"></a><br><sub>Browser preview · G1 / H2 / A3</sub>

</details>

<br>

<a name="supermimic-on-rtx-5080"></a>

### SuperMimic on RTX 5080 [![GitHub stars](https://img.shields.io/github/stars/rzc156/supermimic-rtx5080.svg?style=social)](https://github.com/rzc156/supermimic-rtx5080/stargazers)

[Repository](https://github.com/rzc156/supermimic-rtx5080) · [Reproduction analysis](https://github.com/rzc156/supermimic-rtx5080/blob/df967c61c29a2ed9ba6b188e1607ba59225fe8a7/REPRODUCTION_ANALYSIS.md) · [Evaluation videos](https://github.com/rzc156/supermimic-rtx5080/blob/df967c61c29a2ed9ba6b188e1607ba59225fe8a7/results/lafan1_anchor/videos/index.html)

- **By rzc156.** An independent mjlab reproduction derived from CuboiLeo, configured for one **16 GB RTX 5080** with 2,048 training environments and additional anchor-relative observations.
- **Update (checked 2026-11-03):** Adds a six-motion GIF gallery for the existing **40k checkpoint**, covering walking, sprinting, dancing, boxing and getting up. Demos excerpt long clips; benchmark evaluation still starts at frame zero and runs the complete clip. This is a presentation update, with the original training results retained below. [Update source](https://github.com/rzc156/supermimic-rtx5080/blob/c87455717c626c45fecd7c178d2ebb066429c3b1/README.md).
- **Upstream report:** The **40k** checkpoint reaches **0.8515 mean / 0.8608 step-weighted return** with **2 / 40 failures** after **2.7 hours**. The 48k checkpoint averages **0.8375**, **4–6 / 40 failures**, after **3.3 hours** over three evaluations.
- **Useful context:** This is a single training seed, and the extra anchor observations make it non-equivalent to the paper-observation protocol. The author highlights 40k as the preferred checkpoint but notes that 40k/44k/48k differences still require multiple seeds. [Source snapshot](https://github.com/rzc156/supermimic-rtx5080/blob/df967c61c29a2ed9ba6b188e1607ba59225fe8a7/README.md).

<a href="https://github.com/rzc156/supermimic-rtx5080/blob/df967c61c29a2ed9ba6b188e1607ba59225fe8a7/results/lafan1_anchor/videos/index.html"><img src="https://raw.githubusercontent.com/rzc156/supermimic-rtx5080/df967c61c29a2ed9ba6b188e1607ba59225fe8a7/results/lafan1_anchor/gifs/walk1.gif" width="480" alt="Simulation · G1 walking with the RTX 5080 reproduction policy"></a><br><sub>Simulation · 40k checkpoint on a 15-second LAFAN1 walk clip; click for all seven videos</sub>

<br>

## Perception, terrain and quadrupeds

Vision, height-scan, terrain and quadruped task adaptations.

<a name="instinctmj--supermimic"></a>

<a name="-instinctmj--supermimic"></a>

### ⭐ InstinctMJ · SuperMimic [![GitHub stars](https://img.shields.io/github/stars/project-instinct/InstinctMJ.svg?style=social)](https://github.com/project-instinct/InstinctMJ/stargazers)

[Repository](https://github.com/project-instinct/InstinctMJ/tree/supermimic) · [Method and results](https://github.com/project-instinct/InstinctMJ/blob/03563ee02665f327425106372264070315673748/src/instinct_mj/rl/supermimic/README.md#results) · [Releases](https://github.com/project-instinct/InstinctMJ/releases)

- **By Project Instinct.** Implements perceptive G1 terrain tracking in mjlab / instinct_rl with two routes: **Render** ray-casts depth from predicted robot state; **Latent** predicts the depth encoder's features. Both feed stop-gradient encoder features to the actor; the encoder learns from reconstruction, with an annealed value head in Render.
- **Update · 2026-12-14** The [`supermimic` branch](https://github.com/project-instinct/InstinctMJ/commit/f40bcf0f20123147f7c518ec6da989e511c4ec11) now requires Python 3.11–3.13, mjlab 1.6.1 and MuJoCo Warp 4.0.1. It updates ray casting and environment resets. The scores below predate the upgrade.
- **Upstream report:** One RTX 3090, 1,024 training environments and **8,000 iterations**, on 10 motions: **Render 94.9% success, Latent 96.9%**. Render takes about **2.7 h**, evaluated with 3 seeds × 256 environments; the report has **one training seed**, and Latent uses 128 evaluation environments from the original pre-merge run.
- **Useful context:** Use the **supermimic branch**. Render without the value head reaches **91.0%**; the removed policy-gradient-only encoder variant degraded below a random encoder. The two results have different evaluation setups. Rendering uses known scene meshes, not unknown real environments. Licensed CC BY-NC 4.0. [Source snapshot](https://github.com/project-instinct/InstinctMJ/blob/03563ee02665f327425106372264070315673748/src/instinct_mj/rl/supermimic/README.md).

<a href="https://github.com/project-instinct/InstinctMJ/blob/03563ee02665f327425106372264070315673748/src/instinct_mj/rl/supermimic/assets/two_methods.png"><img src="https://raw.githubusercontent.com/project-instinct/InstinctMJ/03563ee02665f327425106372264070315673748/src/instinct_mj/rl/supermimic/assets/two_methods.png" width="720" alt="Method comparison · Render and Latent vision routes"></a><br><sub>Method comparison · Render and Latent vision routes</sub>

<br>

<a name="terrain-grounded-imagination"></a>

<a name="-terrain-grounded-imagination"></a>

### ⭐ Terrain-Grounded Imagination [![GitHub stars](https://img.shields.io/github/stars/leggedrobotics/terrain-grounded-imagination.svg?style=social)](https://github.com/leggedrobotics/terrain-grounded-imagination/stargazers)

[Repository](https://github.com/leggedrobotics/terrain-grounded-imagination) · [Source](https://github.com/leggedrobotics/terrain-grounded-imagination/blob/7dc5dbe007f109e70dd404fcd83120882ac3813d/README.md)

**By Matthias Heyrman.** Reviewed December 3, 2026. The paper release adds 3D terrain and expands the 2.5D G1 tests to 13 terrain types, five held out. After 7.5 h on one RTX PRO 6000, 2.5D G1 achieved 91.8% mean Newton success vs 84.9% for PPO (five seeds). The separate 3D G1 policy trained 12.1 h on one RTX 5080 and succeeded in 99.7% of 2,048 no-push episodes. 3D ANYmal-D trained 5.6 h on one RTX PRO 6000 and reached 91.0% mean success across five seeds. Hardware videos show the 2.5D G1 on stairs and mattresses.

<a href="https://github.com/leggedrobotics/terrain-grounded-imagination/blob/ac75a3233f4fcdffb9d677be9d7284fb801a7619/README.md#3d-tgi-with-unitree-g1"><img src="https://raw.githubusercontent.com/leggedrobotics/terrain-grounded-imagination/ac75a3233f4fcdffb9d677be9d7284fb801a7619/media/g1_3d_lowbar.gif" width="480" alt="TGI authors · Watch the simulated G1 crouch under the bar. Teal dots show its LiDAR observations."></a><br><sub>TGI authors · Watch the simulated G1 crouch under the bar. Teal dots show its LiDAR observations.</sub>

<details>
<summary>Earlier results and media</summary>

[Repository](https://github.com/leggedrobotics/terrain-grounded-imagination) · [Training](https://github.com/leggedrobotics/terrain-grounded-imagination/blob/8d71d8fa6734088b8ba4f3c846b09aa909e29816/README.md#training) · [Results](https://github.com/leggedrobotics/terrain-grounded-imagination/blob/8d71d8fa6734088b8ba4f3c846b09aa909e29816/README.md#results)

- **By Matthias Heyrman.** Method extension for perceptive G1 locomotion over stairs, gaps and stepping stones in Isaac Lab 3, applying the SuperMimic training style to the foothold-gated perception of Watch Your Step. The world model learns only the robot's dynamics; terrain, rewards and perception are read from the simulator heightmap through differentiable lookups.
- **Upstream report:** Successful locomotion over sparse and rough terrain in simulation after **40k iterations in 5.4 h on one RTX 4090**.
- **Useful context:** Velocity-commanded locomotion, not motion tracking. Tested on hardware, with a first hardware clip in the README. Includes a MuJoCo sim2sim script and ONNX export. MIT license. [Source snapshot](https://github.com/leggedrobotics/terrain-grounded-imagination/blob/8d71d8fa6734088b8ba4f3c846b09aa909e29816/README.md).

<a href="https://github.com/leggedrobotics/terrain-grounded-imagination/blob/8d71d8fa6734088b8ba4f3c846b09aa909e29816/media/course.gif"><img src="https://raw.githubusercontent.com/leggedrobotics/terrain-grounded-imagination/8d71d8fa6734088b8ba4f3c846b09aa909e29816/media/course.gif" width="480" alt="Simulation · G1 on tilted slabs, stairs and stepping stones"></a><br><sub>Simulation · G1 on tilted slabs, stairs and stepping stones</sub>

</details>

<br>

<a name="supervisualmimic"></a>

<a name="-supervisualmimic"></a>

### ⭐ SuperVisualMimic [![GitHub stars](https://img.shields.io/github/stars/SuperVisualMimic/SuperVisualMimic.svg?style=social)](https://github.com/SuperVisualMimic/SuperVisualMimic/stargazers)

[Repository](https://github.com/SuperVisualMimic/SuperVisualMimic) · [Paper](https://arxiv.org/abs/2612.23596) · [Project](https://supervisualmimic.github.io/) · [Browser demo](https://supervisualmimic.github.io/#demo) · [Baselines & results](https://github.com/SuperVisualMimic/SuperVisualMimic/blob/cf889b3f23abd894812b4dd0877268d08aa7a052/baselines/README.md) · [Data](https://github.com/SuperVisualMimic/SuperVisualMimic/blob/cf889b3f23abd894812b4dd0877268d08aa7a052/docs/DATA.md) · [Real G1 clips](https://supervisualmimic.github.io/#hardware)

- **By Yilang Liu, Haoxiang You, Xihang Yu, Eric Yang Yu et al. · Added 2026-12-23.** Extends official SuperMimic (`HybridRobotics/supermimic`) to single-stage depth-based perceptive humanoid control for the Unitree G1: one policy uses onboard depth and direction commands to choose skills across gaps, vaults, climbs and rolls without a separate teacher–student distillation stage.
- **Upstream report:** On one NVIDIA RTX PRO 6000 Blackwell (96 GB, 4,096 environments, three runs), training reaches checkpoint 90,000 in **6.9 h** on **Parkour16** (16 obstacle types; 1,322 train / 296 held-out clips; 7.6 h total in the baseline comparison) and checkpoint 20,000 in **1.6 h** on **PHP5** (5 PHP skill bundles; 266 train / 30 held-out clips). On 185 held-out obstacle clips over unseen terrain (averaged over clock & commander across the last four checkpoints), `svm train` completes **162.9 / 163.9 / 154.9** across three seeds, versus `126.8 / 126.1 / 133.5` for two-stage `tracker + distill-ppo` (4.1 + 8.2 h) and `≤ 0.5` for `wm-ppo` and `ppo`.
- **Useful context:** Includes a browser simulator and four qualitative real Unitree G1 hardware demonstrations (50.8 cm dash vault, 40 cm gap jump, 38.1 cm box step, 50.8 cm box climb) using onboard depth and proprioception; no aggregate real-robot success rate is published yet, trained weights are not distributed (train from scratch via `svm train`), and hardware deployment code is listed as upcoming. Apache-2.0 license. [Source snapshot](https://github.com/SuperVisualMimic/SuperVisualMimic/blob/cf889b3f23abd894812b4dd0877268d08aa7a052/README.md).

<a href="https://supervisualmimic.github.io/#vision"><img src="https://raw.githubusercontent.com/SuperVisualMimic/SuperVisualMimic/cf889b3f23abd894812b4dd0877268d08aa7a052/docs/media/parkour.gif" width="480" alt="SuperVisualMimic · Simulated Unitree G1 jumping two gaps, climbing a 1.34 m wall and rolling to its feet using onboard depth rays"></a><br><sub>SuperVisualMimic · Simulated Unitree G1 jumping gaps, climbing a 1.34 m wall and rolling to its feet from onboard depth (blue rays). Click for the project vision & hardware videos.</sub>

<br>

<a name="go2-supermimic"></a>

<a name="-go2-supermimic"></a>

### ⭐ Go2-SuperMimic [![GitHub stars](https://img.shields.io/github/stars/Zhengtianjin/go2-supermimic.svg?style=social)](https://github.com/Zhengtianjin/go2-supermimic/stargazers)

[Repository](https://github.com/Zhengtianjin/go2-supermimic) · [Quickstart](https://github.com/Zhengtianjin/go2-supermimic/blob/d9eee9b3f248e5300e636c433255db2c1c3e086a/README.md#-quickstart) · [Pretrained policies](https://github.com/Zhengtianjin/go2-supermimic/blob/d9eee9b3f248e5300e636c433255db2c1c3e086a/README.md#pretrained-policies)

- **By Zhengtianjin.** Adapts SuperMimic to Unitree Go2 chase-and-dodge tasks in mjlab, covering flat ground, obstacles and terrain with LiDAR or height-scan inputs.
- **What it provides:** Publishes separate flat, obstacle and terrain actors, plus evaluation and recording tools. Actor-only downloads support playback; resuming training also needs the world model and critic.
- **Useful context:** Simulation only, with ground-truth target perception. The released terrain policy still has falls and bar collisions under the hardest settings. [Source snapshot](https://github.com/Zhengtianjin/go2-supermimic/blob/d9eee9b3f248e5300e636c433255db2c1c3e086a/README.md).

<a href="https://github.com/Zhengtianjin/go2-supermimic"><img src="https://raw.githubusercontent.com/Zhengtianjin/go2-supermimic/054a13c13285a1c94b2e69dc8ac7331f9a8c71cf/resources/terrain.gif" width="480" alt="Simulation · Go2 terrain chase and dodge"></a><br><sub>Simulation · Go2 terrain chase and dodge</sub>

<br>

<a name="xsoma"></a>

<a name="-xsoma"></a>

### ⭐ XSoma [![GitHub stars](https://img.shields.io/github/stars/nico-bohlinger/xsoma.svg?style=social)](https://github.com/nico-bohlinger/xsoma/stargazers)

[Repository](https://github.com/nico-bohlinger/xsoma) · [Run v5](https://github.com/nico-bohlinger/xsoma/blob/0818f0495b6abbab9bcc98ee485a1b83cbb1ea90/README.md#getting-started) · [Results](https://github.com/nico-bohlinger/xsoma/blob/0818f0495b6abbab9bcc98ee485a1b83cbb1ea90/docs/details.md#results) · [Per-seed logs](https://github.com/nico-bohlinger/xsoma/tree/0818f0495b6abbab9bcc98ee485a1b83cbb1ea90/results/xsoma_v5) · [Paper](https://nico-bohlinger.github.io/papers/2026_xmimic_xsoma.pdf)

- **Nico Bohlinger and Jan Peters · Update v5 · 2026-12-29.** G1 follows Holosoma velocity commands on rough terrain. Training stays in NablaEngine; evaluation remains in MuJoCo Warp (2,048 robots × 20 s deterministic episodes, terrain scale 0.5). One- and four-GPU presets now train to completion in under a minute.
- **Target reached in 4.2 s on one H100 (6.2 s on four).** The catalog recomputed **4.18 s / 6.17 s** from the five per-seed logs. Full training finishes in 58 s / 31 s at return **301.3 / 301.2** with 0.30% / 0.21% falls. After 15 min on one GPU the return is 304.5 with 0.30% falls; ∇PO takes 54 s to the target, FastSAC 756 s (12.6 min), and PPO does not reach it within 15 min.
- **Clock change and hardware limits.** v5 measures from program launch; v1–v4 did not count startup, so their 0.99 s / 1.75 s times are not comparable. Final v5 policies had 0 / 1,000 falls when leg contacts were evaluated, but the first policies to reach the target still fell in 15% of those episodes. Results are simulation only.

<a href="https://github.com/nico-bohlinger/xsoma/blob/0818f0495b6abbab9bcc98ee485a1b83cbb1ea90/README.md"><img src="https://raw.githubusercontent.com/nico-bohlinger/xsoma/0818f0495b6abbab9bcc98ee485a1b83cbb1ea90/figures/xsoma.gif" width="480" alt="Bohlinger & Peters · Unitree G1 walking over Holosoma rough ground and pits in MuJoCo with an XSoma policy."></a><br><sub>Bohlinger &amp; Peters · simulation demo of an XSoma policy; the v5 training-time results above use a clock that starts at program launch.</sub>

<details>
<summary>2026-12-23 · XSoma v4 results (0.99 s / 1.75 s) and demo</summary>

[Repository](https://github.com/nico-bohlinger/xsoma) · [Run v4](https://github.com/nico-bohlinger/xsoma/blob/22f1d3ce2abedfb9a88d1f9490ec2342cd0f1263/README.md#how-to-run) · [Results](https://github.com/nico-bohlinger/xsoma/blob/22f1d3ce2abedfb9a88d1f9490ec2342cd0f1263/README.md#results) · [Clocks and logs](https://github.com/nico-bohlinger/xsoma/blob/22f1d3ce2abedfb9a88d1f9490ec2342cd0f1263/results/README.md) · [Paper (v1)](https://arxiv.org/pdf/2611.20452)

- **Nico Bohlinger and Jan Peters · Update v4 · 2026-12-23.** G1 follows Holosoma velocity commands on rough terrain. Training uses NablaEngine 1.0.5 with a mirror-tied world model, NorMuon, fused CUDA kernels and two-tier AOT caching, plus opt-in `fullret*` and `sim2real*` presets. Evaluation remains in the untouched MuJoCo Warp evaluator (2,048 robots × 20 s deterministic episodes, terrain scale 0.5).
- **0.99 s on four H100 SXM 80 GB GPUs (0.71–1.08 s), 1.75 s on one (1.32–2.17 s).** Each mean covers eight runs, reaching linear/yaw tracking rewards ≥0.95 / ≥0.8 for three consecutive checkpoints with zero subsequent dips (matched same-node v1 controls: 40.79 s / 126.82 s; Holosoma FastSAC: 566.4 s).
- The primed clock excludes startup, compilation, cuBLAS warm-up and 20 initial iterations (`wall_s` from launch averaged **20.84 s** across the [eight four-GPU logs](https://github.com/nico-bohlinger/xsoma/tree/22f1d3ce2abedfb9a88d1f9490ec2342cd0f1263/results/xsoma_v4_4gpu) and **15.17 s** on one GPU; warm AOT startup is 2.9–3.0 s on four GPUs and 2.6 s on one). Under the strict unprimed clock (`best4r`, four runs), time to target is **1.89 s** (1.88–1.89 s).

<a href="https://github.com/nico-bohlinger/xsoma/blob/22f1d3ce2abedfb9a88d1f9490ec2342cd0f1263/README.md#results"><img src="https://raw.githubusercontent.com/nico-bohlinger/xsoma/22f1d3ce2abedfb9a88d1f9490ec2342cd0f1263/figures/xsoma.gif" width="480" alt="Bohlinger & Peters · Unitree G1 walking over Holosoma rough ground and pits in MuJoCo with an XSoma v4 policy."></a><br><sub>Bohlinger & Peters · Unitree G1 walking over Holosoma rough ground and pits in MuJoCo with an XSoma v4 policy. The 0.99 s average measures primed 4-GPU time to target across eight runs.</sub>

</details>

<details>
<summary>2026-12-14 · XSoma v2 results (1.24 s / 2.66 s) and demo</summary>

[Repository](https://github.com/nico-bohlinger/xsoma) · [Run v2](https://github.com/nico-bohlinger/xsoma/blob/f05c91249b1ea7e78cc7684254465701449941df/README.md#how-to-run) · [Results](https://github.com/nico-bohlinger/xsoma/blob/f05c91249b1ea7e78cc7684254465701449941df/README.md#results) · [Clocks and logs](https://github.com/nico-bohlinger/xsoma/blob/f05c91249b1ea7e78cc7684254465701449941df/results/README.md)

- **Nico Bohlinger and Jan Peters · Update v2 · 2026-12-14.** Trained with NablaEngine and evaluated in MuJoCo Warp (2,048 robots × 20 s on half-scale terrain).
- **1.24 s on four H100 SXM 80 GB GPUs, 2.66 s on one** (four runs each, primed clock; `wall_s` from launch averaged 27.0 s on four GPUs; strict one-GPU clock excluding compilation was 2.86 s).

<a href="https://github.com/nico-bohlinger/xsoma/blob/f05c91249b1ea7e78cc7684254465701449941df/README.md#results"><img src="https://raw.githubusercontent.com/nico-bohlinger/xsoma/f05c91249b1ea7e78cc7684254465701449941df/figures/xsoma.gif" width="480" alt="Bohlinger & Peters · Watch the G1 step across uneven ground in MuJoCo after 1.6 s of training. The 1.24 s average measures time to target."></a><br><sub>Bohlinger & Peters · Watch the G1 step across uneven ground in MuJoCo after 1.6 s of training. The 1.24 s average measures time to target.</sub>

</details>

<details>
<summary>2026-12-03 · XSoma v1 results and demo</summary>

[Repository](https://github.com/nico-bohlinger/xsoma) · [Setup](https://github.com/nico-bohlinger/xsoma/blob/835410a2646c224addd536b3fb857ca84260ff7a/README.md#how-to-run) · [Results](https://github.com/nico-bohlinger/xsoma/blob/835410a2646c224addd536b3fb857ca84260ff7a/README.md#results) · [Paper](https://nico-bohlinger.github.io/papers/2026_xmimic_xsoma.pdf)

- **By Nico Bohlinger and Jan Peters (TU Darmstadt).** Brings XMimic's JAX training to locomotion and learns the G1 velocity-tracking task of Holosoma (Amazon FAR) on rough terrain. Holosoma's rewards, terminations, commands, randomization, pushes and terrain are rewritten in JAX and tested against Holosoma's own environment. The world model predicts only the robot's dynamics. Imagined steps are scored with Holosoma's reward and terminations, using the exact terrain height under the feet as in Terrain-Grounded Imagination, over a one-second horizon and without a critic. On several GPUs, one collects data and fits the world model while each of the others computes a policy gradient, and all of them apply these gradients one after another.
- **Upstream report:** On H100s, Holosoma's own tracking bar for FastSAC (linear-velocity tracking ≥ 0.95 and yaw-rate tracking ≥ 0.8, held for three checkpoints, evaluated on 2048 robots with mean actions) takes **0.77 minutes on four H100s** (each of 8 runs) and **2.50 minutes on one** (5 runs), against **9.44 minutes for Holosoma's FastSAC on one** (8 runs), **12.3×** and **3.8× faster**, with 5 M instead of 40 M environment steps. Holosoma's PPO does not reach the bar within 60 minutes (4 runs). After 15 minutes, the velocity error is 0.33 m/s on one GPU against 0.49 m/s for FastSAC, and both fall in under 1% of episodes.
- **Useful context:** Velocity-commanded locomotion with Holosoma's blind observations, not motion tracking. Both baselines ran unmodified on Holosoma's MuJoCo Warp backend, on the half-size terrain that Holosoma recommends for it, not on its default Isaac Sim. XSoma's simulator builds one heightfield per terrain tile, as MuJoCo Warp's collision with one large heightfield breaks down far from its center. Times exclude start-up and compilation. Simulation only, no hardware results. MIT license, with the Holosoma-derived parts under Apache-2.0. [Source snapshot](https://github.com/nico-bohlinger/xsoma/blob/835410a2646c224addd536b3fb857ca84260ff7a/README.md).

<a href="https://github.com/nico-bohlinger/xsoma/blob/835410a2646c224addd536b3fb857ca84260ff7a/README.md"><img src="https://raw.githubusercontent.com/nico-bohlinger/xsoma/835410a2646c224addd536b3fb857ca84260ff7a/figures/xsoma.gif" width="480" alt="Simulation · an XSoma policy after 46 seconds of training on four H100s walking over rough ground and pits, next to its time to Holosoma's tracking bar"></a><br><sub>Upstream simulation · policy after 46 seconds of training on four H100s, following a sequence of velocity commands over Holosoma's rough ground and pits, replayed in MuJoCo · left panel: the reported times</sub>

</details>

<br>

<a name="supermimic-parkour"></a>

### SuperMimic Parkour [![GitHub stars](https://img.shields.io/github/stars/yhx1203/supermimic_parkour.svg?style=social)](https://github.com/yhx1203/supermimic_parkour/stargazers)

[Repository](https://github.com/yhx1203/supermimic_parkour) · [Data setup](https://github.com/yhx1203/supermimic_parkour/blob/f398519453a25b3f10722626b7356266d8b7f875/README.md#motion-data) · [Checkpoint](https://github.com/yhx1203/supermimic_parkour/blob/f398519453a25b3f10722626b7356266d8b7f875/logs/php_five_skills/last.pt)

- **By yhx1203.** A five-skill G1 parkour adaptation built on mjlab and PHP Parkour motion-matching data, using a shared differentiable world model and BPTT policy learning.
- **Upstream report:** Trains a policy to clear a **130 cm obstacle in just over 4 hours on one GPU**, ships the resulting checkpoint and provides browser-based playback.
- **Useful context:** The PHP motion bundles are not distributed with the repository and must be supplied separately. This is one upstream demonstration and training-time claim, not an independent benchmark against PPO or SuperMimic. [Source snapshot](https://github.com/yhx1203/supermimic_parkour/blob/f398519453a25b3f10722626b7356266d8b7f875/README.md).

<a href="https://github.com/yhx1203/supermimic_parkour/blob/f398519453a25b3f10722626b7356266d8b7f875/doc/%E5%BD%95%E5%B1%8F%202026%E5%B9%B410%E6%9C%8826%E6%97%A5%2016%E6%97%B641%E5%88%8626%E7%A7%92.gif"><img src="https://raw.githubusercontent.com/yhx1203/supermimic_parkour/f398519453a25b3f10722626b7356266d8b7f875/doc/%E5%BD%95%E5%B1%8F%202026%E5%B9%B410%E6%9C%8826%E6%97%A5%2016%E6%97%B641%E5%88%8626%E7%A7%92.gif" width="720" alt="Simulation · G1 clearing a 130 cm parkour obstacle"></a><br><sub>Simulation · five-skill PHP parkour policy; 11.5-second upstream demo</sub>

<br>

<a name="quadruped-supermimic"></a>

### Quadruped Lab · SuperMimic [![GitHub stars](https://img.shields.io/github/stars/kkmjj0721/quadruped_supermimic.svg?style=social)](https://github.com/kkmjj0721/quadruped_supermimic/stargazers)

[Repository](https://github.com/kkmjj0721/quadruped_supermimic) · [Setup](https://github.com/kkmjj0721/quadruped_supermimic/blob/8031b065143e645b5dc4e9218a6e83aec2e3d592/docs/setup.md) · [Timing log](https://github.com/kkmjj0721/quadruped_supermimic/blob/8031b065143e645b5dc4e9218a6e83aec2e3d592/model/2026-12-09_00-28-07_149407/timing_summary.json) · [Released checkpoint](https://github.com/kkmjj0721/quadruped_supermimic/blob/8031b065143e645b5dc4e9218a6e83aec2e3d592/model/2026-12-09_00-28-07_149407/model_10000.pt)

- **By kkmjj0721 · Added 2026-12-23.** Applies SuperMimic’s differentiable world model with a mixture-of-experts history policy to Unitree Go2 blind velocity tracking on flat and rough terrain in mjlab, with TorchScript/ONNX export and MuJoCo/Viser playback.
- **Upstream report:** On `Unitree-Go2-SuperMimic-Rough` (10,000 iterations, 4,096 environments, seed 0, 102.4M real transitions excluding prefill on one RTX 4090), the README table reports **25 min 52.7 s** total entry time (including init, prefill, compilation and CUDA Graph capture), with final 500-iteration training-window metrics of terrain level **3.43 / 5**, linear velocity RMSE **0.354 m/s**, yaw RMSE **0.248 rad/s** and **0.51%** episode failure rate (36 failures vs 7,015 timeouts).
- **Useful context:** Reported metrics come from training windows with exploration noise, domain randomization and terrain curriculum rather than a separate deterministic evaluation, and the currently bundled checkpoint directory (`2026-12-09`, `1,580.6 s` entry time) is one day newer than the Dec 8 run cited in the README table. No visual demo media or hardware test is included. MIT license. [Source snapshot](https://github.com/kkmjj0721/quadruped_supermimic/blob/8031b065143e645b5dc4e9218a6e83aec2e3d592/README.md).

<br>

## Manipulation and dexterous hands

Arm, hand and object-interaction tasks, with dexterous manipulation grouped here.

<a name="dex-supermimic"></a>

<a name="-dex-supermimic"></a>

### ⭐ Dex SuperMimic [![GitHub stars](https://img.shields.io/github/stars/CumulusAlpha/Dex-Supermimic.svg?style=social)](https://github.com/CumulusAlpha/Dex-Supermimic/stargazers)

[Repository](https://github.com/CumulusAlpha/Dex-Supermimic) · [Installation](https://github.com/CumulusAlpha/Dex-Supermimic/blob/3a7c1a33fd8e5c6cc047e381ea9309da96553c27/README.md#installation) · [Demos](https://github.com/CumulusAlpha/Dex-Supermimic/blob/3a7c1a33fd8e5c6cc047e381ea9309da96553c27/README.md#demos) · [Checkpoints](https://github.com/CumulusAlpha/Dex-Supermimic/releases/tag/pretrained-wuji-v2) · [Citation and license](https://github.com/CumulusAlpha/Dex-Supermimic/blob/64284e1c6171bcc4c636adf3fb877184fb3229fe/README.md#citation)

- **By Xuanye Wu (CumulusAlpha).** Adapts world-model-based policy training to Wuji Hand 1/Hand 2 cube reorientation and Wuji Hand 2 pen spinning, using mjlab / MuJoCo Warp and the InstinctMJ task framework.
- **Update · 2026-12-03** Pen-spin playback now restarts after the pen deviates 20 cm from its reference. The three 8k checkpoints remain the reported training results. [Source](https://github.com/CumulusAlpha/Dex-Supermimic/commit/2becb7380fed86171056f9bf4338b2a6a0c14b01)
- **What it provides:** Three task configurations, bundled hand and cube assets, Viser playback, and three 8,000-iteration checkpoints in the `pretrained-wuji-v2` release.
- **Useful context:** This is a dexterous-manipulation adaptation with a different task and reward from humanoid motion tracking. [Source snapshot](https://github.com/CumulusAlpha/Dex-Supermimic/blob/3a7c1a33fd8e5c6cc047e381ea9309da96553c27/README.md).

<table>
  <tr>
    <td width="50%" align="center"><a href="https://github.com/CumulusAlpha/Dex-Supermimic/blob/3a7c1a33fd8e5c6cc047e381ea9309da96553c27/docs/demos/hand1_reorient.gif"><img src="https://raw.githubusercontent.com/CumulusAlpha/Dex-Supermimic/3a7c1a33fd8e5c6cc047e381ea9309da96553c27/docs/demos/hand1_reorient.gif" width="100%" alt="Simulation · Wuji Hand 1 cube reorientation"></a><br><sub>Wuji Hand 1 · cube reorientation</sub></td>
    <td width="50%" align="center"><a href="https://github.com/CumulusAlpha/Dex-Supermimic/blob/3a7c1a33fd8e5c6cc047e381ea9309da96553c27/docs/demos/hand2_pen_spin.gif"><img src="https://raw.githubusercontent.com/CumulusAlpha/Dex-Supermimic/3a7c1a33fd8e5c6cc047e381ea9309da96553c27/docs/demos/hand2_pen_spin.gif" width="100%" alt="Simulation · Wuji Hand 2 pen spinning"></a><br><sub>Wuji Hand 2 · pen spinning</sub></td>
  </tr>
</table>

<br>

<a name="supermimic-for-robot-manipulation"></a>

<a name="-supermimic-for-robot-manipulation"></a>

### ⭐ SuperMimic for Robot Manipulation [![GitHub stars](https://img.shields.io/github/stars/emoPointer/supermimic_manipulation.svg?style=social)](https://github.com/emoPointer/supermimic_manipulation/stargazers)

[Repository](https://github.com/emoPointer/supermimic_manipulation) · [Approach](https://github.com/emoPointer/supermimic_manipulation/blob/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/README.md#approach) · [Limitations](https://github.com/emoPointer/supermimic_manipulation/blob/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/README.md#limitations) · [Quick start](https://github.com/emoPointer/supermimic_manipulation/blob/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/README.md#quick-start) · [Task geometry](https://github.com/emoPointer/supermimic_manipulation/blob/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/docs/kuka_tasks.md)

- **By Zhiqiang Zhou (emoPointer) · Update · 2026-12-23.** Overhauled `main` around a **12-task KUKA iiwa 7 + Robotiq 2F-85** state-based manipulation suite (`box_in_bin`, `banana`, `knob_turn`, `shelf_place`, `door_open`, `tee_place`, `hook_pull`, `square`, `mug_hang`, `gear_mesh`, `drawer`, `cup_stack`) in mjlab / MuJoCo Warp, replacing the earlier 5-task ARX5 suite.
- **Method & evaluation setup:** Pairs OmniReset-style scripted expert reset curricula with a compact physical-state MLP world model (4.5–4.8M params), differentiable forward kinematics, 16-step imagination with analytic rewards and geometric release proxies, hybrid Muon+Adam updates, and unmodified native FP64 joint-impedance evaluation.
- **Useful context:** The `main` README publishes 12 deterministic three-episode `full_task` rollout clips from the fixed home pose (2× speed, 0 hard stops) and documents five structural limitations (per-task imagination engineering, 16-step horizon on 900+ step multi-object tasks, critic bootstrap inflation, multi-category reset gradient interference, and privileged state / scripted experts), without an aggregate 12-task success table or released KUKA checkpoints. The earlier ARX5 success rates belong to the superseded 5-task suite below. MIT license. [Source snapshot](https://github.com/emoPointer/supermimic_manipulation/blob/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/README.md).

<table>
  <tr>
    <td width="50%" align="center"><a href="https://github.com/emoPointer/supermimic_manipulation/blob/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/docs/media/gear_mesh.gif"><img src="https://raw.githubusercontent.com/emoPointer/supermimic_manipulation/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/docs/media/gear_mesh.gif" width="100%" alt="Simulation · KUKA iiwa 7 gear_mesh task, three full-task episodes at 2x speed"></a><br><sub><code>gear_mesh</code> · 3 full-task episodes, 2× speed</sub></td>
    <td width="50%" align="center"><a href="https://github.com/emoPointer/supermimic_manipulation/blob/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/docs/media/cup_stack.gif"><img src="https://raw.githubusercontent.com/emoPointer/supermimic_manipulation/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/docs/media/cup_stack.gif" width="100%" alt="Simulation · KUKA iiwa 7 cup_stack task, three full-task episodes at 2x speed"></a><br><sub><code>cup_stack</code> · 3 full-task episodes, 2× speed</sub></td>
  </tr>
</table>

<details>
<summary>2026-12-14 &amp; earlier · Superseded 5-task ARX5 suite (Square, Drawer, Lemon, BoxInBin, MugHang)</summary>

[Repository](https://github.com/emoPointer/supermimic_manipulation/tree/eda7da480c6d92a68cc41c9628b7efdae08cae23) · [Results](https://github.com/emoPointer/supermimic_manipulation/blob/eda7da480c6d92a68cc41c9628b7efdae08cae23/README.md#results) · [Square / Drawer](https://github.com/emoPointer/supermimic_manipulation/blob/eda7da480c6d92a68cc41c9628b7efdae08cae23/README.md#square-and-drawer)

- **ARX5 five-task results (one shared A100 80 GB):** At 4,000 iterations, Lemon, BoxInBin and MugHang reached **100.0% / 94.9% / 96.9%** held-out success in **1.8 / 1.9 / 2.8 h** (256 complete episodes per task). Square nut insertion (**16k / 10.5 h**) and Drawer (**4k / 3.4 h**) reached **95.0% / 90.2%** overall across reset categories (**95% / 81%** category-0 full-task; second seeds **93.8% / 75.9%** with checkpoint instability on Drawer).
- Lemon, BoxInBin and MugHang checkpoints and reset banks were released on Hugging Face at the older ARX5 revision; Square and Drawer weights were not released. [Earlier ARX5 snapshot](https://github.com/emoPointer/supermimic_manipulation/blob/810e5768c50117d2fec75f20f9e643a11cd0882b/README.md).

<a href="https://github.com/emoPointer/supermimic_manipulation/blob/eda7da480c6d92a68cc41c9628b7efdae08cae23/docs/media/square.gif"><img src="https://raw.githubusercontent.com/emoPointer/supermimic_manipulation/eda7da480c6d92a68cc41c9628b7efdae08cae23/docs/media/square.gif" width="480" alt="Upstream simulation · ARX5 Square; held-out objects/targets from the home pose, first two episodes"></a><br><sub>Historical ARX5 simulation · Square; held-out objects/targets from the home pose, first two episodes</sub>

<a href="https://github.com/emoPointer/supermimic_manipulation/blob/eda7da480c6d92a68cc41c9628b7efdae08cae23/docs/media/drawer.gif"><img src="https://raw.githubusercontent.com/emoPointer/supermimic_manipulation/eda7da480c6d92a68cc41c9628b7efdae08cae23/docs/media/drawer.gif" width="480" alt="Upstream simulation · ARX5 Drawer; same home-pose protocol, first two episodes, 2x speed"></a><br><sub>Historical ARX5 simulation · Drawer; same home-pose protocol, first two episodes, 2× speed</sub>

</details>

<br>

<a name="in-hand-rotation-mjlab"></a>

<a name="-in-hand-rotation-mjlab"></a>

### ⭐ In-Hand Rotation mjlab [![GitHub stars](https://img.shields.io/github/stars/Msornerrrr/in-hand-rotation-mjlab.svg?style=social)](https://github.com/Msornerrrr/in-hand-rotation-mjlab/stargazers)

[Repository](https://github.com/Msornerrrr/in-hand-rotation-mjlab) · [Install](https://github.com/Msornerrrr/in-hand-rotation-mjlab/blob/0ab03eb2244b4a1a020d94ef38a4823bb9e15ba0/README.md#install) · [Results](https://github.com/Msornerrrr/in-hand-rotation-mjlab/blob/0ab03eb2244b4a1a020d94ef38a4823bb9e15ba0/README.md#results) · [Checkpoints](https://github.com/Msornerrrr/in-hand-rotation-mjlab/blob/0ab03eb2244b4a1a020d94ef38a4823bb9e15ba0/README.md#quick-start-the-released-policies)

- **By Msornerrrr.** Applies SuperMimic-style world-model policy learning (an MLP world model refit online, backpropagation through imagined rollouts, a TD(λ) critic and weight averaging) to the LEAP Hand in mjlab / MuJoCo Warp, next to PPO baselines on the same environments: palm-up cube yaw, SO(3) cube reorientation (PPO only) and palm-down fingertip rotation of 22 objects, on a servo model identified on the real hand. Checkpoints for both methods are released.
- **Upstream report:** On cube yaw, the world-model policy reaches PPO's level (≈0.26 reward/s) after **25 minutes and 18M env steps**, where PPO needs 6.5 hours and 262M, and ends at **0.292 vs 0.261**. On palm-down fingertip rotation (64 rollouts per object, 60 s, randomized pad friction 0.25–1.2), a joints-only world-model policy reaches **933°** rewarded yaw with **4.0%** drops, against **675° / 10.4%** for the deployed PPO student distilled from a teacher, and **944° / 2.1%** for the privileged PPO teacher.
- **Useful context:** World-model results are in simulation; the real-robot videos (yaw and SO(3)) show PPO policies. Fingertip numbers use the repository's own evaluation (rotation reward capped at 0.3 rad/s; a drop is 30 mm of drift). Single runs per configuration; wall-clock times are on one RTX 4090. [Source snapshot](https://github.com/Msornerrrr/in-hand-rotation-mjlab/blob/0ab03eb2244b4a1a020d94ef38a4823bb9e15ba0/README.md).

<a href="https://github.com/Msornerrrr/in-hand-rotation-mjlab"><img src="https://raw.githubusercontent.com/Msornerrrr/in-hand-rotation-mjlab/0ab03eb2244b4a1a020d94ef38a4823bb9e15ba0/assets/sim_fingertip.gif" width="480" alt="Simulation · palm-down fingertip rotation of a sphere, cube, cylinder and cuboid by a joints-only world-model policy"></a><br><sub>Simulation · palm-down fingertip rotation, joints-only world-model policy</sub>

<br>

<a name="humanoid-mimic--supermimic"></a>

### Humanoid Mimic · SuperMimic [![GitHub stars](https://img.shields.io/github/stars/shuayyy/humanoid-amp-ppo.svg?style=social)](https://github.com/shuayyy/humanoid-amp-ppo/stargazers)

[Repository](https://github.com/shuayyy/humanoid-amp-ppo) · [Quickstart](https://github.com/shuayyy/humanoid-amp-ppo/blob/681874bab20273ba9211cb92d5ff108900ce3490/README.md#quickstart) · [Results and protocol](https://github.com/shuayyy/humanoid-amp-ppo/blob/681874bab20273ba9211cb92d5ff108900ce3490/docs/supermimic/RESULTS.md)

- **By shuayyy.** Compares SuperMimic and PPO-Sim on shared G1 walking, squatting and box-lifting tasks in mjlab; the repository also contains a separate AMP-PPO stack.
- **Update · 2026-12-03** The default branch still ships the trainer, evaluator and comparison video. Read the box-lift measurements in the archived results report at the linked revision. [Source](https://github.com/shuayyy/humanoid-amp-ppo/blob/681874bab20273ba9211cb92d5ff108900ce3490/docs/supermimic/RESULTS.md)
- **Upstream report:** Box-lift success reaches **100% at 31 million environment steps**, reported for two SuperMimic seeds with 64 randomized evaluation episodes; success means finishing within 10 cm of the reference box height.
- **Useful context:** Those SuperMimic scores used clean observations. The newer evaluation adds observation noise, and the published checkpoints have not been re-evaluated under that setting. [Source snapshot](https://github.com/shuayyy/humanoid-amp-ppo/blob/681874bab20273ba9211cb92d5ff108900ce3490/README.md).

<a href="https://github.com/shuayyy/humanoid-amp-ppo/blob/4889389118e0c88d3945dff54d2cd3f992ed815e/assets/supermimic_vs_ppo_lift.mp4"><img src="https://raw.githubusercontent.com/shuayyy/humanoid-amp-ppo/4889389118e0c88d3945dff54d2cd3f992ed815e/assets/supermimic_vs_ppo_lift.gif" width="480" alt="Box lift · SuperMimic 12k / PPO-Sim 6k iterations"></a><br><sub>Box lift · SuperMimic 12k / PPO-Sim 6k iterations</sub>

<br>

<a name="unitree-dex5s-pen-spin"></a>

### ⭐ Unitree Dex5s Pen Spin [![GitHub stars](https://img.shields.io/github/stars/unitreerobotics/unitree_dex5s_pen_spin.svg?style=social)](https://github.com/unitreerobotics/unitree_dex5s_pen_spin/stargazers)

[Repository](https://github.com/unitreerobotics/unitree_dex5s_pen_spin) · [Setup](https://github.com/unitreerobotics/unitree_dex5s_pen_spin/blob/3f11f6ecd60caf33df4acaa15f22f1a0933143ef/README.md#installation) · [Results](https://github.com/unitreerobotics/unitree_dex5s_pen_spin/blob/3f11f6ecd60caf33df4acaa15f22f1a0933143ef/README.md#reference-checkpoint) · [Deployment](https://github.com/unitreerobotics/unitree_dex5s_pen_spin/blob/3f11f6ecd60caf33df4acaa15f22f1a0933143ef/docs/DEPLOYMENT.md) · [Checkpoint](https://github.com/unitreerobotics/unitree_dex5s_pen_spin/blob/3f11f6ecd60caf33df4acaa15f22f1a0933143ef/checkpoints/ref_model.pt)

- **By Unitree Robotics · Added 2026-12-29.** A Unitree Robotics repository built on the SuperMimic pipeline for the 22-DoF Dex5s hand. A differentiable world model predicts both motion and hand–pen contacts from Isaac Lab 3 / Newton rollouts; reset curricula, contact rewards and pen/disturbance randomization train ten pen-spin motions. A system-identified hand model, marker-free RGB-D pose tracking with a RealSense camera, SAM and FoundationPose, and 50 Hz deployment code accompany the policy.
- **Upstream report:** The released checkpoint scored **93.4%** (1,195 / 1,280) without extra disturbances and **86.3%** (1,105 / 1,280) under training disturbances, with 10 / 10 clips above 50% success in both conditions. Evaluation covers all ten training clips, 128 randomized environments per clip, seed 42; the policy peaks at 7.02 rad/s joint speed.
- **Useful context:** The 20,000-iteration training run uses 8,192 environments on one GPU (~48 GB VRAM); wall time and GPU model are unreported. The quantitative results are simulation on training clips, not a held-out or real-robot success rate. The repository includes real-hand clips and deployment code. BSD-3-Clause. [Source snapshot](https://github.com/unitreerobotics/unitree_dex5s_pen_spin/blob/3f11f6ecd60caf33df4acaa15f22f1a0933143ef/README.md).

<a href="https://github.com/unitreerobotics/unitree_dex5s_pen_spin/blob/3f11f6ecd60caf33df4acaa15f22f1a0933143ef/docs/side.webp"><img src="https://raw.githubusercontent.com/unitreerobotics/unitree_dex5s_pen_spin/3f11f6ecd60caf33df4acaa15f22f1a0933143ef/docs/side.webp" width="480" alt="Real Unitree Dex5s hand spinning a pen"></a><br><sub>Real Unitree Dex5s hand spinning a pen; animated WebP from the upstream README</sub>

<br>

<a name="sharpa-supermimic"></a>

<a name="-sharpa-supermimic"></a>

### ⭐ Sharpa SuperMimic · UniLab [![GitHub stars](https://img.shields.io/github/stars/Mingrui-Yu/sharpa_rl_unilab.svg?style=social)](https://github.com/Mingrui-Yu/sharpa_rl_unilab/stargazers)

[Repository](https://github.com/Mingrui-Yu/sharpa_rl_unilab) · [Current results](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/2d6bbe98aaa59216aedd9fba2b57196e830ef722/README.md#supermimic-single-stage-training) · [Training](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/bed89aa8e8a402d79b795a0c29f5482e06ebb6f2/docs/en/training.md)

- **By Mingrui Yu.** A 22-DoF Sharpa Wave cylinder-rotation task in UniLab on MuJoCo / MJWarp / MotrixSim, shared by SuperMimic, PPO, APPO and FlashSAC, retaining the HORA teacher-to-student pipeline.
- **Update · 2026-12-14** With UniLab 1.6.4, the [training loop](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/bed89aa8e8a402d79b795a0c29f5482e06ebb6f2/docs/en/training.md) now uses `unisupermimic` 0.1.0 for replay, world-model fitting and policy learning. Sharpa supplies the state, reward and drop conditions. The 686 s timing predates this migration.
- **Update · 2026-12-03** The trainer now supports a semi-implicit world model, mixed Muon optimization and direct joint targets. [Source](https://github.com/Mingrui-Yu/sharpa_rl_unilab/compare/2d6bbe98aaa59216aedd9fba2b57196e830ef722...1947dba09f13ef0c8cff07599c78e474e492089b)
- **Update (checked 2026-11-03):** SuperMimic is now on **main**, with a single-stage observation-only actor. On one RTX 4090 / MJWarp: **3,000 iterations, 686 s, 3,971,072 transitions**. In fixed **240-scene × 20 s** simulation evaluation, the direct actor reaches **43.59 return, 0.671 rad/s fixed-window rotation and 2.08% drops**, versus **45.33, 0.784 rad/s and 1.25%** for the privileged teacher. [Result source](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/2d6bbe98aaa59216aedd9fba2b57196e830ef722/README.md#supermimic-single-stage-training).
- **Useful context:** The actor uses 147-dimensional observation history while its training critic retains privileged state. This fixed-scene comparison does not establish multi-seed generalization or hardware validation of the SuperMimic actor. The old feature branch is unavailable; the historical record below uses a pinned commit.

<a href="https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/2d6bbe98aaa59216aedd9fba2b57196e830ef722/docs/media/sharpa-supermimic-direct-rollout.gif"><img src="https://raw.githubusercontent.com/Mingrui-Yu/sharpa_rl_unilab/2d6bbe98aaa59216aedd9fba2b57196e830ef722/docs/media/sharpa-supermimic-direct-rollout.gif" width="480" alt="Upstream simulation · single-stage SuperMimic cylinder rotation; not evidence of hardware deployment"></a><br><sub>Upstream simulation · single-stage SuperMimic cylinder rotation; not evidence of hardware deployment</sub>

<details>
<summary>Historical record · 2026-10-31: 223 checks and a short train–evaluate–distill smoke run</summary>

[Repository](https://github.com/Mingrui-Yu/sharpa_rl_unilab/tree/a74e50bfe903ac7167fbcef39e37fabc737fba95) · [Installation](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/a74e50bfe903ac7167fbcef39e37fabc737fba95/README.md#installation-and-validation) · [Training](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/a74e50bfe903ac7167fbcef39e37fabc737fba95/docs/en/training.md) · [Validation](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/a74e50bfe903ac7167fbcef39e37fabc737fba95/docs/validation/unilab-1.5.4-20261031.json)

- **By Mingrui Yu.** Builds an independent UniLab task package for a 22-DoF Sharpa Wave hand rotating a free cylinder. SuperMimic is the default teacher: a learned world model is fitted on replay transitions, then the shared HORA policy is optimized through imagined rollouts.
- **What it provides:** A teacher-to-student distillation pipeline, MJWarp and MuJoCo entrypoints, tactile history, privileged critic observations, eight object scales, and PPO / APPO / FlashSAC comparison baselines.
- **Validation and limits:** The October 31 validation record reports **223 tests** passing on one RTX 4090, including slow/CUDA tests and a short SuperMimic train–evaluate–distill smoke run. This establishes pipeline integration, not a full policy-quality comparison. At that snapshot, the SuperMimic work was on `feat/supermimic-training` and was not yet on `main`. [Source snapshot](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/a74e50bfe903ac7167fbcef39e37fabc737fba95/README.md).

</details>

<br>

## Muscle, interaction and diagnostics

Muscle-actuated bodies, physical interaction and contact-focused diagnostics.

<a name="muscle-supermimic"></a>

<a name="-muscle-supermimic"></a>

### ⭐ Muscle SuperMimic [![GitHub stars](https://img.shields.io/github/stars/kaibohex/muscle-supermimic.svg?style=social)](https://github.com/kaibohex/muscle-supermimic/stargazers)

[Repository](https://github.com/kaibohex/muscle-supermimic) · [Source](https://github.com/kaibohex/muscle-supermimic/blob/d629c12fa18fafaa53cce051408e44c922f56bd7/README.md#fast-training)

**By Kaibo He (kaibohex).** Reviewed December 3, 2026. On one RTX 5090 with a warm compiler cache, MS-Human-700 takes **6.3 ± 0.1 min** to reach mean return 0.83 on **108 held-out KIT clips** (972 train, three seeds). After 20 min it scores 0.936 with 18.2 mm mean joint-position error. Refining actions at evaluation raises this to 0.965 and lowers the error to 13.5 mm at about four times the policy time per step.

<a href="https://muscle-supermimic.beanpow.top/demo/"><img src="https://raw.githubusercontent.com/kaibohex/muscle-supermimic/d629c12fa18fafaa53cce051408e44c922f56bd7/docs/assets/teaser.gif" width="480" alt="Kaibo He · Six LAFAN1 examples on two muscle-driven bodies. Open the demo to choose a clip. The timed benchmark uses KIT."></a><br><sub>Kaibo He · Six LAFAN1 examples on two muscle-driven bodies. Open the demo to choose a clip. The timed benchmark uses KIT.</sub>

<details>
<summary>Earlier results and media</summary>

[Repository](https://github.com/kaibohex/muscle-supermimic) · [Setup](https://github.com/kaibohex/muscle-supermimic/blob/932ac22ca720b1c4db40c4323a3b67bf3c1eaa99/README.md#install) · [Status](https://github.com/kaibohex/muscle-supermimic/blob/932ac22ca720b1c4db40c4323a3b67bf3c1eaa99/README.md#status)

- **By Kaibo He (kaibohex).** Extends SuperMimic to muscle-driven whole-body tracking on MS-Human-700 (700 muscles) and MyoFullBody (354 muscles) in mjlab / MuJoCo Warp.
- **Update (checked 2026-11-03):** On one RTX 5090, MyoFullBody reaches **0.90 return and 108 / 108 held-out KIT clips completed at 16k iterations / 9.6 h**. Its earlier 10k / 6.0 h, 101/108 result remains below. Both bodies now have released 10k and 16k checkpoints; MS-Human-700 still completes 104/108 at 16k. [Results and weights](https://github.com/kaibohex/muscle-supermimic/blob/d73bbcb866da83bef186a730547ab09ecb96bd3d/README.md#status).
- **Upstream report:** On MuscleMimic's 108 held-out KIT clips with 4,096 environments on one RTX 5090, MS-Human-700 reaches **0.91 normalized return after 10.1 hours** (iteration 16k, **104 / 108 tracked**); MyoFullBody reaches **0.83 after 6.0 hours** (iteration 10k, **101 / 108 tracked**).
- **Useful context:** The policy controls muscle excitation at 100 Hz, and the project provides a differentiable torch muscle model plus retargeting tools. The retargeted KIT data is gated and subject to AMASS terms; MS-Human-700 is provided as a Git submodule. [Source snapshot](https://github.com/kaibohex/muscle-supermimic/blob/932ac22ca720b1c4db40c4323a3b67bf3c1eaa99/README.md).

<a href="https://github.com/kaibohex/muscle-supermimic"><img src="https://raw.githubusercontent.com/kaibohex/muscle-supermimic/b7c7cdd83e82399e057cb9d3f1b76f23ca022c7b/docs/assets/teaser_three.gif" width="480" alt="Simulation · MS-Human-700 and MyoFullBody tracking KIT clips at iteration 10000"></a><br><sub>Simulation · MS-Human-700 and MyoFullBody · iteration 10000</sub>

</details>

<br>

<a name="supermimic-backflip-diagnostics"></a>

### SuperMimic Backflip Diagnostics [![GitHub stars](https://img.shields.io/github/stars/liudi159/supermimic-backflip-5090.svg?style=social)](https://github.com/liudi159/supermimic-backflip-5090/stargazers)

[Repository](https://github.com/liudi159/supermimic-backflip-5090) · [Results](https://github.com/liudi159/supermimic-backflip-5090/blob/5b313d75e804cdd2ff1ce9bdcfa899a98eca856b/README.md#结果) · [Quickstart](https://github.com/liudi159/supermimic-backflip-5090/blob/5b313d75e804cdd2ff1ce9bdcfa899a98eca856b/README.md#快速入口)

- **By liudi159.** A focused G1 backflip study on Isaac Lab 3 and one RTX 5090, tracking leg symmetry, contact forces, penetration and landing stability.
- **Upstream report:** The final V14 checkpoint completes the rotation and landing hold, but the original strict evaluation records one frame of non-foot penetration and **fails acceptance**.
- **Useful context:** An independent rerun changes the borderline contact outcome. Both records are retained, so the clip should not be read as robust success or reproduction of all paper experiments. [Source snapshot](https://github.com/liudi159/supermimic-backflip-5090/blob/5b313d75e804cdd2ff1ce9bdcfa899a98eca856b/README.md).

<a href="https://github.com/liudi159/supermimic-backflip-5090/blob/5b313d75e804cdd2ff1ce9bdcfa899a98eca856b/media/v14_blue_checker.mp4"><img src="assets/community/backflip.gif" width="480" alt="Simulation · final V14 policy; strict evaluation failed"></a><br><sub>Simulation · final V14 policy; strict evaluation failed</sub>

<br>

## Robot porting and retargeting

Robot-, simulator- and hardware-specific ports, together with motion-retargeting tools.

<a name="supermimic-quadruped"></a>

### SuperMimic-Quadruped [![GitHub stars](https://img.shields.io/github/stars/Houserz/supermimic-quadruped.svg?style=social)](https://github.com/Houserz/supermimic-quadruped/stargazers)

[Repository](https://github.com/Houserz/supermimic-quadruped) · [Quick start](https://github.com/Houserz/supermimic-quadruped/blob/46a81c248f4eff8eb595e63ac2d3d84d1e30e444/README.md#quick-start) · [Results](https://github.com/Houserz/supermimic-quadruped/blob/46a81c248f4eff8eb595e63ac2d3d84d1e30e444/README.md#results) · [Joystick planner](https://github.com/Houserz/supermimic-quadruped/blob/46a81c248f4eff8eb595e63ac2d3d84d1e30e444/docs/PLANNER.md) · [Pretrained models](https://github.com/Houserz/supermimic-quadruped/releases/tag/v0.2.0)

- **By Houserz.** Ports SuperMimic motion tracking to the Dobot Rover X1 quadruped (12 DoF) in mjlab / MuJoCo Warp, building on the CuboiLeo baseline, and adds SONIC-style joystick walking: a kinematic planner turns keyboard input into reference motion that the same tracker follows. Public dog motion capture is retargeted for any 12-DoF quadruped described by one YAML file.
- **Upstream report:** One policy tracks all **665 library clips** with **0 failed clips** (mean normalized return **0.937 / 0.854 / 0.891** for train / `hard` / held-out; deterministic, no noise; 50k iterations, about 4.6 h on one H200). Planner + tracker under a random joystick, 125 robots × 60 s: **0 falls** with and without domain randomization; without it, robot velocity is **0.97 / 0.99 / 0.98** of the stick (vx / vy / yaw rate).
- **Useful context:** Results are in simulation. Tracker and planner weights and 99 extra training clips are released for non-commercial research use; the other 566 clips are rebuilt from public sources at pinned revisions. [Source snapshot](https://github.com/Houserz/supermimic-quadruped/blob/46a81c248f4eff8eb595e63ac2d3d84d1e30e444/README.md).

<a href="https://github.com/Houserz/supermimic-quadruped"><img src="https://raw.githubusercontent.com/Houserz/supermimic-quadruped/46a81c248f4eff8eb595e63ac2d3d84d1e30e444/assets/showcase/joystick.gif" width="480" alt="Simulation · Rover X1 driven from the keyboard, planner output in blue beside the robot"></a> <a href="https://github.com/Houserz/supermimic-quadruped"><img src="https://raw.githubusercontent.com/Houserz/supermimic-quadruped/46a81c248f4eff8eb595e63ac2d3d84d1e30e444/assets/showcase/zigzag.gif" width="480" alt="Simulation · Rover X1 zig-zag turns tracked from dog motion capture"></a><br><sub>Simulation · Rover X1: keyboard joystick → planner (blue, beside the robot) → tracker; zig-zag turns from dog motion capture (blue marks deviations from the reference)</sub>

<br>

<a name="supermimic-wheel-legged-wheelbipe"></a>

### SuperMimic Wheel-Legged (wheelbipe) [![GitHub stars](https://img.shields.io/github/stars/RadiantForever/supermimic_wheelbipe.svg?style=social)](https://github.com/RadiantForever/supermimic_wheelbipe/stargazers)

[Repository](https://github.com/RadiantForever/supermimic_wheelbipe) · [Setup](https://github.com/RadiantForever/supermimic_wheelbipe/blob/0bf3456299a9f754289da58dce6c97c46afd3f03/README.md#setup) · [Results](https://github.com/RadiantForever/supermimic_wheelbipe/blob/0bf3456299a9f754289da58dce6c97c46afd3f03/README.md#results)

- **By RadiantForever.** Downstream port of SuperMimic to the wheeled-legged wheelbipe V14_2. The humanoid motion library is replaced by a velocity-command library; a 6-DoF action policy (four leg targets plus two wheel speeds) is optimised inside the differentiable world model, with PhysX / Isaac Lab as the data source and no PPO in the loop.
- **Upstream report:** On a 16-command grid the unified checkpoint reaches **0 / 16 falls** and normalized return **0.983**; a speed-focused checkpoint tracks **1.40 m/s at 0.01 error**, and yaw reaches **10.21 rad/s (1.62 rev/s)** with a **0.20-0.28 m** leg cycle. Single RTX 4090, 4096 environments, 3.72 h cumulative over resumed runs; one run, no seed sweep.
- **Useful context:** A pretrained PPO policy for the same robot is mixed into the world-model buffer for the first 800 iterations only, and no teacher-free ablation was run, so these numbers are not attributable to the method alone. The port requires the robot USD asset from the upstream repository; there is no URDF. [Source snapshot](https://github.com/RadiantForever/supermimic_wheelbipe/blob/0bf3456299a9f754289da58dce6c97c46afd3f03/README.md).

<a href="https://www.bilibili.com/video/BV1haxM6CEGm/"><img src="assets/community/wheelbipe-grid.gif" width="480" alt="Simulation · four commanded conditions"></a><br><sub>Simulation · four commanded conditions: 10 rad/s yaw (top-left), 0.20-0.28 m leg cycle (top-right), 1.5 m/s forward with leg cycle (bottom-left), yaw with leg cycle (bottom-right)</sub>

<br>

<a name="macmimic"></a>

### MacMimic [![GitHub stars](https://img.shields.io/github/stars/yusenthebot/macmimic.svg?style=social)](https://github.com/yusenthebot/macmimic/stargazers)

[Repository](https://github.com/yusenthebot/macmimic) · [Reproduce](https://github.com/yusenthebot/macmimic/blob/fd697fe7e3718bce596c506fa7a69a37793c9422/docs/REPRODUCE.md) · [Evaluation JSON](https://github.com/yusenthebot/macmimic/blob/fd697fe7e3718bce596c506fa7a69a37793c9422/docs/results/full_evaluation.json) · [Convergence JSON](https://github.com/yusenthebot/macmimic/blob/fd697fe7e3718bce596c506fa7a69a37793c9422/docs/results/convergence.json)

- **By yusenthebot · Added 2026-12-23.** Native Apple Silicon Unitree G1 motion-tracking port pairing an 8-thread C++ `mujoco.rollout` simulator (up to 2,048 worlds) with `torch.compile` Inductor Metal/MPS kernels for a scaled-down structured world model (512×3), 32-step imagination, Muon, mirror augmentation and policy EMA.
- **Upstream report:** On one **Apple M5 Max (64 GB)**, the staged single-seed recipe completes **40 / 40 LAFAN1 clips** at three consecutive checkpoints (10,250 / 10,500 / 10,750) with **0.832 zero-padded normalized return** (frame-zero deterministic evaluation, no resets/noise/randomization). Cumulative training time is **97.59 min** along the selected branch and **152.81 min** across all main training trials.
- **Useful context:** Simulation only on the 40 training clips (single seed; not a 129,514-clip BONES-SEED reproduction or hardware test). Original code uses MITNC-1.0 while upstream portions retain MIT; checkpoints and datasets are not bundled. [Source snapshot](https://github.com/yusenthebot/macmimic/blob/fd697fe7e3718bce596c506fa7a69a37793c9422/README.md).

<a href="https://github.com/yusenthebot/macmimic/blob/fd697fe7e3718bce596c506fa7a69a37793c9422/README.md"><img src="https://raw.githubusercontent.com/yusenthebot/macmimic/fd697fe7e3718bce596c506fa7a69a37793c9422/docs/figures/supermimic-figure.png" width="720" alt="MacMimic · CPU MuJoCo rollout and Apple Metal/MPS training runtime diagram"></a><br><sub>MacMimic · CPU MuJoCo rollout and Apple Metal/MPS runtime diagram</sub>

<br>

<a name="supermimic-mujoco"></a>

### SuperMimic-MuJoCo [![GitHub stars](https://img.shields.io/github/stars/panhainan2020/SuperMimic-MuJoCo.svg?style=social)](https://github.com/panhainan2020/SuperMimic-MuJoCo/stargazers)

[Repository](https://github.com/panhainan2020/SuperMimic-MuJoCo) · [Setup](https://github.com/panhainan2020/SuperMimic-MuJoCo/blob/db045afa9c52458f213e2c66037387e9c109a03a/README.md#环境安装) · [Evaluation](https://github.com/panhainan2020/SuperMimic-MuJoCo/blob/db045afa9c52458f213e2c66037387e9c109a03a/README.md#评估结果)

- **By panhainan2020.** A standalone mjlab / CPU MuJoCo port of supermimic_vibed for G1, with observation-compatibility profiles, inference weights and held-out 100STYLE evaluation.
- **Update (checked 2026-11-03):** Adds separate from-scratch, self-collision-enabled LAFAN1 and hard-motion runs; the latter uses only a **514-clip BONES-SEED subset**. Preliminary evaluation: **one LAFAN dance, 0.8590 return, no failure**; **six hard clips, 0.8120 mean return, three failures**. Both runs stopped short of their planned training budget. These differ from the older 98k policy and its 40/40 and 100STYLE results below. [New demos and evaluation](https://github.com/panhainan2020/SuperMimic-MuJoCo/blob/ac2a70f65a82db8e06b929614f47924068978d96/README.md#自碰撞训练演示).
- **Upstream report:** The fixed 98k policy completes **40 / 40 LAFAN training motions** at return **0.8713**, and **3,569 / 3,573 unseen 100STYLE clips** at **0.8045**, without fine-tuning.
- **Useful context:** Mean clip duration is 18.77 s for 100STYLE versus 220.55 s for LAFAN; retargeting also differs. Completion only means no termination, not accurate tracking. Cross-source semantic duplicates were not checked. The inference checkpoint does not resume full training. [Source snapshot](https://github.com/panhainan2020/SuperMimic-MuJoCo/blob/db045afa9c52458f213e2c66037387e9c109a03a/README.md).

<a href="https://github.com/panhainan2020/SuperMimic-MuJoCo/blob/db045afa9c52458f213e2c66037387e9c109a03a/README.md"><img src="assets/community/mujoco-evaluation.png" width="720" alt="Report screenshot · LAFAN training motions and unseen 100STYLE clips"></a><br><sub>Report screenshot · LAFAN training motions and unseen 100STYLE clips</sub>

[Full video gallery](https://supermimic-mujoco-results.zippyaspen7.chatgpt.site)

<br>

<a name="supermimic-retargeted"></a>

<a name="-supermimic-retargeted"></a>

### ⭐ SuperMimic Retargeted [![GitHub stars](https://img.shields.io/github/stars/tianshuwu/supermimic-retargeted.svg?style=social)](https://github.com/tianshuwu/supermimic-retargeted/stargazers)

[Repository](https://github.com/tianshuwu/supermimic-retargeted) · [Quickstart](https://github.com/tianshuwu/supermimic-retargeted/blob/ff69a0e5305126eb5b80b323bcd815805bc3df4e/README.md#快速开始) · [Data guide](https://github.com/tianshuwu/supermimic-retargeted/blob/ff69a0e5305126eb5b80b323bcd815805bc3df4e/docs/DATA.md)

- **By tianshuwu.** Extends the CuboiLeo mjlab baseline to G1, A3 and X2 Ultra, adding robot-specific kinematics, SOMA retargeting, coordinate corrections and foot-contact checks.
- **What it provides:** Publishes LAFAN1/BONES-SEED preparation workflows and historical evaluation records. Training weights are not distributed, and motion data must be prepared separately.
- **Useful context:** The reported policies use extra anchor-relative observations computed from simulator truth. These require corresponding state estimation on hardware; real-robot transfer is not validated. [Source snapshot](https://github.com/tianshuwu/supermimic-retargeted/blob/ff69a0e5305126eb5b80b323bcd815805bc3df4e/README.md).

<a href="https://github.com/tianshuwu/supermimic-retargeted/blob/ff69a0e5305126eb5b80b323bcd815805bc3df4e/media/demo.mp4"><img src="https://raw.githubusercontent.com/tianshuwu/supermimic-retargeted/ff69a0e5305126eb5b80b323bcd815805bc3df4e/media/demo-preview.gif" width="480" alt="Simulation · G1 / X2 Ultra / A3"></a><br><sub>Simulation · G1 / X2 Ultra / A3</sub>

<br>

<a name="supermimic-on-apple-m5"></a>

### SuperMimic on Apple M5 [![GitHub stars](https://img.shields.io/github/stars/WXyuany/supermimic-m5.svg?style=social)](https://github.com/WXyuany/supermimic-m5/stargazers)

[Repository](https://github.com/WXyuany/supermimic-m5) · [Run the released model](https://github.com/WXyuany/supermimic-m5/blob/42451591718e1a9a5ec601366997f47c0ad180a3/README.md#三步运行已训练模型) · [Results](https://github.com/WXyuany/supermimic-m5/blob/42451591718e1a9a5ec601366997f47c0ad180a3/README.md#实验结果)

- **By WXyuany.** Adapts the CuboiLeo G1 baseline to Apple Silicon, using CPU MuJoCo for physics and PyTorch MPS for learning, with released weights and playback tools.
- **Upstream report:** For the released 21k checkpoint on a 24 GB Apple M5, seed 0, the original 40-motion evaluation reports return **0.7081** and **25 / 40 completed clips**; a fresh-environment check completes **26 / 40**.
- **Useful context:** Return is normalized by executed steps without zero-padding after failure, and the actor uses nine extra anchor-observation dimensions. Read return together with completion; held-out generalization is untested. [Source snapshot](https://github.com/WXyuany/supermimic-m5/blob/42451591718e1a9a5ec601366997f47c0ad180a3/README.md).

<a href="https://github.com/WXyuany/supermimic-m5/blob/42451591718e1a9a5ec601366997f47c0ad180a3/assets/videos/walk1_subject1.mp4"><img src="https://raw.githubusercontent.com/WXyuany/supermimic-m5/42451591718e1a9a5ec601366997f47c0ad180a3/assets/images/walk-preview.gif" width="480" alt="Simulation · G1 walking on Apple M5"></a><br><sub>Simulation · G1 walking on Apple M5</sub>

<br>

<a name="supermimic-oli"></a>

### SuperMimic Oli [![GitHub stars](https://img.shields.io/github/stars/liuskywalkerjskd/supermimic_oli.svg?style=social)](https://github.com/liuskywalkerjskd/supermimic_oli/stargazers)

[Repository](https://github.com/liuskywalkerjskd/supermimic_oli) · [Setup](https://github.com/liuskywalkerjskd/supermimic_oli/blob/2dc90d90e89fb2e097e985c84c8b99a77708fa5f/README.md#setup) · [Results](https://github.com/liuskywalkerjskd/supermimic_oli/blob/2dc90d90e89fb2e097e985c84c8b99a77708fa5f/README.md#results)

- **By liuskywalkerjskd.** Ports supermimic_vibed to the 31-DoF LimX Oli in Isaac Lab 3, adding motion retargeting, robot kinematics and full-motion video export.
- **Upstream report:** At iteration **18,000**, the original 40-motion LAFAN1 evaluation reports return **0.6783** and **36 / 40 completed clips**, after about **2.20 hours on one RTX 4090**.
- **Useful context:** The displayed walking clip is a selected excerpt. Use the full-library evaluation when judging tracking coverage. [Source snapshot](https://github.com/liuskywalkerjskd/supermimic_oli/blob/2dc90d90e89fb2e097e985c84c8b99a77708fa5f/README.md).

<a href="https://github.com/liuskywalkerjskd/supermimic_oli/blob/2dc90d90e89fb2e097e985c84c8b99a77708fa5f/results/oli_walk1_subject1_full.mp4"><img src="https://raw.githubusercontent.com/liuskywalkerjskd/supermimic_oli/2dc90d90e89fb2e097e985c84c8b99a77708fa5f/results/oli_walk1_subject1_preview.gif" width="480" alt="Simulation · selected Oli walking excerpt"></a><br><sub>Simulation · selected Oli walking excerpt</sub>

<br>

<a name="supermimic-e1"></a>

### SuperMimic E1 [![GitHub stars](https://img.shields.io/github/stars/wenconggan/SuperMimic_e1.svg?style=social)](https://github.com/wenconggan/SuperMimic_e1/stargazers)

[Repository](https://github.com/wenconggan/SuperMimic_e1) · [Setup](https://github.com/wenconggan/SuperMimic_e1/blob/d5fbe8f219c438b84633130652c5e6e74beff628/README.md#安装与资源) · [Results](https://github.com/wenconggan/SuperMimic_e1/blob/d5fbe8f219c438b84633130652c5e6e74beff628/README.md#已测结果)

- **By wenconggan.** Adapts the Isaac Lab 3 implementation to the 21-DoF DroidUp E1, with standalone native-MuJoCo sim-to-sim playback and evaluation.
- **Upstream report:** The 164k checkpoint completes **40 / 40 training motions**, return **0.8559**, in Isaac Lab. A separate 168k checkpoint completes **10 / 10 sampled eight-second segments** in native MuJoCo.
- **Useful context:** Complete-clip evaluation and independently initialized short segments use different protocols. Neither result measures unseen-motion generalization or hardware transfer. [Source snapshot](https://github.com/wenconggan/SuperMimic_e1/blob/d5fbe8f219c438b84633130652c5e6e74beff628/README.md).

<a href="https://github.com/wenconggan/SuperMimic_e1/blob/d5fbe8f219c438b84633130652c5e6e74beff628/docs/assets/e1_random10_80s.mp4"><img src="https://raw.githubusercontent.com/wenconggan/SuperMimic_e1/d5fbe8f219c438b84633130652c5e6e74beff628/docs/assets/e1_preview.gif" width="480" alt="E1 sim-to-sim · native MuJoCo"></a><br><sub>E1 sim-to-sim · native MuJoCo</sub>

<br>

<a name="bumi-imitation-learning-supermimic"></a>

### Bumi Imitation Learning · SuperMimic [![GitHub stars](https://img.shields.io/github/stars/xiaohu97/Bumi-imitation-learning-supermimic.svg?style=social)](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/stargazers)

[Repository](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic) · [Setup](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/blob/5b26bc910ef76fdb9422433b9ea6d63fbee08323/README.md#环境) · [Results](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/blob/5b26bc910ef76fdb9422433b9ea6d63fbee08323/README.md#结果) · [PICO teleoperation / deployment](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/blob/5b26bc910ef76fdb9422433b9ea6d63fbee08323/deploy/README.md)

- **By xiaohu97.** Ports supermimic_vibed to the **21-DoF Noetix Bumi** in Isaac Lab, with SMPL-X / LAFAN1 retargeting, ground-height correction, training, evaluation and motion-tracking demos. Human pose estimation is an external input, not included in this repository.
- **Upstream report (checked 2026-11-16):** After **40,000 iterations on 40 LAFAN1 motions**, completes **40 / 40 training clips** at normalized return **0.816**. A separate **74.6-second, nine-dance video-derived example**, excluded from training, has **0 falls** and return **0.7915** in Isaac Lab. Evaluation uses a deterministic policy, no randomization, friction 1 and a two-physics-step command delay; training GPU model and elapsed time are not reported. [Demo summary](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/blob/5b26bc910ef76fdb9422433b9ea6d63fbee08323/examples/langzi/traj_040000_summary.json).
- **Useful context:** Includes PICO whole-body teleoperation, MuJoCo sim2sim and Jetson Orin deployment tools; whole-body control has passed simulation and on-board fake-SDK tests but has not actuated the real robot. Pretrained weights are not released. The demo is one example, not a broad held-out benchmark; low foot lift and position drift remain, and two motions that succeed in Isaac Lab fall in MuJoCo. [Source snapshot](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/blob/5b26bc910ef76fdb9422433b9ea6d63fbee08323/README.md) · [Deployment status](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/blob/5b26bc910ef76fdb9422433b9ea6d63fbee08323/deploy/README.md).

<a href="https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/blob/5b26bc910ef76fdb9422433b9ea6d63fbee08323/demo/langzi_bumi_sim.mp4"><img src="assets/community/bumi-simulation.gif" width="480" alt="Bumi simulation · seconds 10–18 of the video-derived dance example, robot panel only"></a><br><sub>Simulation · 8-second excerpt from the 74.6-second example; robot panel only, original playback speed. Click for the full comparison video.</sub>

<br>

<a name="quadmimic"></a>

### QuadMimic [![GitHub stars](https://img.shields.io/github/stars/nipan1986-sketch/QuadMimic.svg?style=social)](https://github.com/nipan1986-sketch/QuadMimic/stargazers)

[Repository](https://github.com/nipan1986-sketch/QuadMimic) · [Setup](https://github.com/nipan1986-sketch/QuadMimic/blob/b0180e85d06e3c2127f77ae9f34d0e697f738fc6/BACKENDS.md#supermimic) · [Paired evaluation](https://github.com/nipan1986-sketch/QuadMimic/blob/b0180e85d06e3c2127f77ae9f34d0e697f738fc6/BACKENDS.md#first-paired-run) · [Terrain study](https://github.com/nipan1986-sketch/QuadMimic/blob/b0180e85d06e3c2127f77ae9f34d0e697f738fc6/M9.md)

- **By nipan1986-sketch.** Builds on [Houserz’s quadruped port](#supermimic-quadruped) to fine-tune a separate SuperMimic tracker for each of **Aegis, Go2 and L2F** in mjlab / MuJoCo Warp. An optional PPO controller learns terrain corrections with the tracker frozen.
- **Upstream report (simulation, checked 2026-12-31):** One RTX A6000, one seed, 22 training motions per robot, 512 parallel environments and 44 training updates after replay warmup. Both the supervised baseline and the fine-tuned tracker passed **28/28 flat-ground cases per robot** (seven held-out tasks × four resets).
- **Useful context:** Median base XY error fell for all three robots, but Go2 foot error rose slightly. This short run tests integration, not real-world robustness. The CPU quickstart uses supervised imitation, not the fine-tuned tracker. [Source snapshot](https://github.com/nipan1986-sketch/QuadMimic/blob/b0180e85d06e3c2127f77ae9f34d0e697f738fc6/BACKENDS.md).

<a href="https://github.com/nipan1986-sketch/QuadMimic/blob/b0180e85d06e3c2127f77ae9f34d0e697f738fc6/BACKENDS.md#first-paired-run"><img src="assets/community/quadmimic-m8.png" width="720" alt="QuadMimic simulation report: baseline and fine-tuned tracking errors for three quadrupeds"></a><br><sub>Report excerpt · Supervised initialization / SuperMimic fine-tuning in simulation. Click for the selectable results and limitations.</sub>

<br>

## Real-robot deployment and Sim2Real

Real-robot runtimes and sim-to-real transfer paths.

<a name="supermimic-repro-sim2real"></a>

<a name="-supermimic-repro-sim2real"></a>

### ⭐ SuperMimic-Repro-Sim2Real [![GitHub stars](https://img.shields.io/github/stars/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real.svg?style=social)](https://github.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real/stargazers)

[Repository](https://github.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real) · [Quickstart](https://github.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real/blob/f8f60d7bbdba68468c050ef100af02d752ca238e/README.md#快速开始) · [v1.1 field notes](https://github.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real/blob/f8f60d7bbdba68468c050ef100af02d752ca238e/docs/REAL_ROBOT_LEAN35KFS.md) · [G1 deployment](https://github.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real/blob/f8f60d7bbdba68468c050ef100af02d752ca238e/docs/DEPLOY_G1.md)

- **By NJU R&amp;L Group Embodied Lab.** Extends the CuboiLeo mjlab baseline with custom dance/video-motion tools, clip-specific fine-tuning, ONNX export and G1 deployment through native MuJoCo and the Unitree SDK.
- **Upstream report:** v1.0 publishes a roughly **46-second real-G1 dance** assembled from four motion segments. In v1.1, the clip-specific `e24_0355000` policy completed a roughly **22-second dance twice on the real G1**, including two rapid turns and a one-foot landing jump; nine earlier models had failed this clip. Both v1.1 runs used a slack safety tether, and repeating one model is not an ablation.
- **Useful context:** The v1.1 checkpoint is specialized to that single dance, not general motion tracking. Paper-style observations and anchor-augmented training remain separate configurations. [Source snapshot](https://github.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real/blob/f8f60d7bbdba68468c050ef100af02d752ca238e/README.md).

<a href="https://github.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real/releases/download/v1.1/shanshenbu_pro_real_robot.mp4"><img src="https://raw.githubusercontent.com/NJU-R-L-Group-Embodied-Lab/SuperMimic-Repro-Sim2Real/f8f60d7bbdba68468c050ef100af02d752ca238e/docs/assets/shanshenbu_pro_demo.gif" width="480" alt="Real G1 · v1.1 dance with fast turns and a one-foot landing jump"></a><br><sub>Real G1 · v1.1 clip-specific dance; human reference on the left, robot on the right</sub>

<br>

<a name="supermimic-g1-deployment"></a>

### SuperMimic G1 Deployment [![GitHub stars](https://img.shields.io/github/stars/KyrieYoung926/supermimic_deploy.svg?style=social)](https://github.com/KyrieYoung926/supermimic_deploy/stargazers)

[Repository](https://github.com/KyrieYoung926/supermimic_deploy) · [MuJoCo guide](https://github.com/KyrieYoung926/supermimic_deploy/blob/7e63e3bbd5150d55afbdece28278781800f3ed21/README.md#3-run-in-mujoco) · [Real-G1 guide](https://github.com/KyrieYoung926/supermimic_deploy/blob/7e63e3bbd5150d55afbdece28278781800f3ed21/README.md#4-run-on-the-real-g1)

- **By KyrieYoung926.** A deployment runtime for a SuperMimic-Reproduced policy on the 29-DoF G1, using ONNX Runtime, MuJoCo and Unitree SDK2.
- **What it provides:** Provides both simulation and real-G1 demos, with separate guides for fetching deployment assets and running the policy on each target.
- **Useful context:** This repository covers deployment, not a new training benchmark. Motion data, model weights and robot assets retain their own terms beyond the code license. [Source snapshot](https://github.com/KyrieYoung926/supermimic_deploy/blob/7e63e3bbd5150d55afbdece28278781800f3ed21/README.md).

<a href="https://github.com/KyrieYoung926/supermimic_deploy"><img src="https://raw.githubusercontent.com/KyrieYoung926/supermimic_deploy/7e63e3bbd5150d55afbdece28278781800f3ed21/media/deploy_real.gif" width="480" alt="Real G1 · upstream deployment demo"></a><br><sub>Real G1 · upstream deployment demo</sub>

<br>

## Inspired experiments

Ideas transferred to other control settings, with different tasks and evaluation protocols.

<a name="flatworld--supermimic-2d"></a>

<a name="-flatworld--supermimic-2d"></a>

### ⭐ FlatWorld · SuperMimic-2D [![GitHub stars](https://img.shields.io/github/stars/swaggyliu/FlatWorld.svg?style=social)](https://github.com/swaggyliu/FlatWorld/stargazers)

[Repository](https://github.com/swaggyliu/FlatWorld) · [Quickstart](https://github.com/swaggyliu/FlatWorld/blob/601d96c3aa69b5b226533f767d1c2e6f917c5a5d/supermimic2d/README.md#quick-start) · [Reference motions](https://github.com/swaggyliu/FlatWorld/blob/601d96c3aa69b5b226533f767d1c2e6f917c5a5d/supermimic2d/README.md#reference-motions-lafan-like-2d)

- **By swaggyliu.** Recreates the shared-world-model and imagined-policy-learning loop in FlatWorld with an eight-joint 2D humanoid and motion-tracking tasks.
- **What it provides:** Provides training, reference baking, per-skill rendering and a **33.3-second multi-skill promo** covering walking, running, jumping, dancing, fighting, crouching and fall/get-up.
- **Useful context:** References are procedural, LAFAN-like 2D motions, not the LAFAN1 dataset. The character also uses a mild root assist, so this is an illustrative adaptation rather than a G1 benchmark. [Source snapshot](https://github.com/swaggyliu/FlatWorld/blob/601d96c3aa69b5b226533f767d1c2e6f917c5a5d/supermimic2d/README.md).

<a href="https://github.com/swaggyliu/FlatWorld/blob/886dad634c44ed652eea951be62370478f367d8b/docs/media/promo_supermimic.mp4"><img src="assets/community/flatworld.gif" width="480" alt="2D simulation · 33-second multi-skill motion-tracking promo"></a><br><sub>2D simulation · full 33.3-second multi-skill promo</sub>

<br>

<a name="g05--supermimic-style-steering"></a>

### G0.5 · SuperMimic-style Steering [![GitHub stars](https://img.shields.io/github/stars/azizkhadraoui/g05.svg?style=social)](https://github.com/azizkhadraoui/g05/stargazers)

[Repository](https://github.com/azizkhadraoui/g05) · [Experiment code](https://github.com/azizkhadraoui/g05/blob/e3de0de50db7d90068483e2d30f2eacd781300b4/jobs/119_smsteer.py)

- **By azizkhadraoui.** Transfers SuperMimic-style gradient-based learning to G0.5 VLA steering on LIBERO: a noise policy is trained through a frozen flow sampler using world-model and critic gradients.
- **Useful context:** This is one task-specific steering experiment within a broader VLA stack. The linked script identifies the relevant method; the repository’s other planning and memory results are separate experiments. [Source snapshot](https://github.com/azizkhadraoui/g05/blob/e3de0de50db7d90068483e2d30f2eacd781300b4/jobs/119_smsteer.py).

<a href="https://github.com/azizkhadraoui/g05/blob/e3de0de50db7d90068483e2d30f2eacd781300b4/README.md"><img src="assets/community/g05-steering-entry.png" width="720" alt="Code index screenshot · world-model / critic steering experiment"></a><br><sub>Code index screenshot · world-model / critic steering experiment</sub>

<br>

## Related methods and baselines

These works provide methodological background or comparison points; they are separate research projects.

| Work | Connection | Primary resources |
| --- | --- | --- |
| **SuperTrack** (2021) | Earlier character motion tracking through a learned differentiable world model and gradient-based control learning. | [Author explanation](https://www.ubisoft.com/en-us/studio/laforge/news/7fMzaMaDgnd0gqPsCaJZYb/supertrack-motion-tracking-for-physically-simulated-characters-using-supervised-learning) · [Paper](https://staticctf.ubisoft.com/J3yJr34U2pZ2Ieem48Dwy9uqj5PNUQTn/OXYoOEqVwwtxSMiPzMIva/302e9a76da0b1f95ab62d6c766179868/SuperTrack.pdf) |
| **BeyondMimic** (2025) | Humanoid motion tracking and guided diffusion control; `supermimic_vibed` references its actuator and task conventions. | [Project](https://beyondmimic.github.io/) · [Paper](https://arxiv.org/abs/2508.08241) |
| **SONIC** (2025) | Large-scale humanoid motion tracking; the original SuperMimic work compares against a released SONIC checkpoint. | [Project](https://nvlabs.github.io/GEAR-SONIC/) · [Paper](https://arxiv.org/abs/2511.07820) · [Code](https://github.com/NVlabs/GR00T-WholeBodyControl/blob/1e1ec4f5f27e6c3e03048f693bd7c60cce04afda/README.md) |

## Data and learning resources

- [LAFAN1 retargeting dataset](https://huggingface.co/datasets/lvhaidong/LAFAN1_Retargeting_Dataset) — G1 motion assets used by `supermimic_vibed`, UniSuperMimic, and SuperMimic-Reproduced. Follow each repository's preparation instructions and the dataset's own terms.
- [BONES-SEED](https://huggingface.co/datasets/bones-studio/seed) — the motion-data source used for the original paper's large-scale benchmark. The raw dataset and paper-filtered evaluation set have different counts. Access requires accepting the dataset's terms on Hugging Face.
- [Official interactive demo](https://supermimic.github.io/demo/) — explore the original policy in the browser before choosing a training stack.
- [Official method explanation](https://supermimic.github.io/#loop) — simulator collection, model fitting, and policy learning.
- [InstinctMJ releases](https://github.com/project-instinct/InstinctMJ/releases) — upstream distribution of task data and model assets; check the release description for the relevant branch and task.

## Contributing

Have a new implementation, extension, tutorial, or demo? Open a pull request using the [contribution guide](CONTRIBUTING.md). Include the original source, the relationship to SuperMimic, the relevant branch, and evidence for any result you quote.

## Citation

When building on the method, cite the **original SuperMimic paper** and credit the implementation you use. BibTeX below follows the [official project](https://supermimic.github.io/#cite):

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

## Acknowledgements and license

Thanks to the original SuperMimic authors and all community maintainers. The presentation of this list is inspired by [Awesome Nano Banana Images](https://github.com/PicoTrex/Awesome-Nano-Banana-images) and [Awesome World Models](https://github.com/knightnemo/Awesome-World-Models).

The original curation text in this collection is released under [CC0 1.0](LICENSE). Third-party code, papers, datasets, and media retain their respective rights and terms. This includes the [original paper figure, official video previews, and CoRL 2026 talk](assets/official/README.md) stored in this repository; they are not covered by this collection's CC0 dedication. [Community media previews and credits](assets/community/README.md) follow the same attribution rule.

## Star History

<p align="center"><b>If this list helps you, consider <a href="https://github.com/miao-org/awesome-supermimic">starring the repository</a> so more people can discover it.</b></p>

<p align="center">
  <a href="https://star-history.com/#miao-org/awesome-supermimic&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=miao-org/awesome-supermimic&type=Date&theme=dark">
      <img src="https://api.star-history.com/svg?repos=miao-org/awesome-supermimic&type=Date" alt="Star history chart for miao-org/awesome-supermimic" width="100%">
    </picture>
  </a>
</p>
