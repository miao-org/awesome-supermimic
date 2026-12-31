# Community media credits

## December 31, 2026 preview

- **nipan1986-sketch (QuadMimic).** [QuadMimic M8 table](quadmimic-m8.png) is a locally rendered screenshot of the [first paired run](https://github.com/nipan1986-sketch/QuadMimic/blob/b0180e85d06e3c2127f77ae9f34d0e697f738fc6/BACKENDS.md#first-paired-run) at `b0180e85d06e3c2127f77ae9f34d0e697f738fc6`. The excerpt preserves the heading, protocol, units and full table through the L2F row. Rendered from Markdown in Chromium at 2× and displayed at 720 px. It reports a single-seed simulation comparison, not an independent measurement or hardware footage. The source excerpt retains its original terms and is excluded from the collection’s CC0 dedication.

## December 29, 2026 previews

- **Nico Bohlinger and Jan Peters.** The refreshed [XMimic v6 GIF](https://github.com/nico-bohlinger/xmimic/blob/63858b80f0a8e9a988a6a5afd7a9fd75ddf196bb/figures/xmimic.gif) (`63858b80f0a8e9a988a6a5afd7a9fd75ddf196bb`) and [XSoma v5 GIF](https://github.com/nico-bohlinger/xsoma/blob/0818f0495b6abbab9bcc98ee485a1b83cbb1ea90/figures/xsoma.gif) (`0818f0495b6abbab9bcc98ee485a1b83cbb1ea90`) show MuJoCo replays of policies from the v6 and v5 releases. Both are embedded unchanged at 480 px. The training times reported in the catalog now start at program launch; these demonstrations are not the full-library evaluations. See the authors’ [XMimic terms](https://github.com/nico-bohlinger/xmimic/blob/63858b80f0a8e9a988a6a5afd7a9fd75ddf196bb/README.md#license) (LAFAN1-derived media under CC BY-NC-ND 4.0) and [XSoma notices](https://github.com/nico-bohlinger/xsoma/blob/0818f0495b6abbab9bcc98ee485a1b83cbb1ea90/THIRD_PARTY_NOTICES.md).
- **Yen-Jen Wang et al. (MimicNow).** The local [MimicNow GIF](mimicnow.gif) is an 8-second excerpt from the first 8 seconds of the project page’s [12.2-second real-G1 clip](https://mimicnow.github.io/media/hero_real.mp4), retrieved December 29, 2026. It is scaled to 480 × 270, sampled at 10 fps, limited to 128 colors, and has no audio; frame order and playback speed are preserved. It shows the hardware motions presented on the project page, not the 129,514-clip simulation evaluation. The repository is Apache-2.0; BONES-SEED motion data retains its own terms. Rights in the footage remain with its authors, and this excerpt is excluded from the catalog’s CC0 dedication.
- **Unitree Robotics.** The upstream [side.webp](https://github.com/unitreerobotics/unitree_dex5s_pen_spin/blob/3f11f6ecd60caf33df4acaa15f22f1a0933143ef/docs/side.webp) (`3f11f6ecd60caf33df4acaa15f22f1a0933143ef`) is an animated WebP of the physical Dex5s hand spinning a pen. It is embedded unchanged from the pinned revision at 480 px and linked to the upstream file. The quantitative 93.4% / 86.3% results are simulation success rates; the repository is BSD-3-Clause. Rights in the footage remain with Unitree, and the preview is excluded from the catalog’s CC0 dedication.
MimicNow GIF conversion (FFmpeg 4.4.2):

```sh
ffmpeg -ss 0 -t 8 -i hero_real.mp4 -filter_complex \
  "[0:v]fps=10,scale=480:-2:flags=lanczos,setsar=1,split[a][b];[a]palettegen=max_colors=128[p];[b][p]paletteuse=dither=bayer:bayer_scale=4" \
  -an -loop 0 mimicnow.gif
```

- **OMEGA-i (Ω-Tracker).** The [browser-demo preview](https://github.com/OMEGA-i/OmegaTracker/blob/4365aadaebdc1c871f00afc7023f757e8a342976/pages/preview.png) (`4365aadaebdc1c871f00afc7023f757e8a342976`) shows the Ω-Tracker demo with selectable G1, H2, A3 and SIH2300 policies. It is embedded unchanged at 480 px and linked to the interactive demo. No top-level code license was found at the reviewed revision; rights remain with OMEGA-i, and the preview is excluded from the catalog’s CC0 dedication.

## December 23, 2026 previews

- **Yilang Liu, Haoxiang You, Xihang Yu, Eric Yang Yu et al. (SuperVisualMimic).** The unmodified [parkour animation](https://github.com/SuperVisualMimic/SuperVisualMimic/blob/cf889b3f23abd894812b4dd0877268d08aa7a052/docs/media/parkour.gif) (`cf889b3f23abd894812b4dd0877268d08aa7a052`) shows a simulated Unitree G1 using onboard depth rays to jump gaps, climb a 1.34 m wall and roll to its feet. Embedded unchanged at 480 px and linked to the project page. See [Apache-2.0](https://github.com/SuperVisualMimic/SuperVisualMimic/blob/cf889b3f23abd894812b4dd0877268d08aa7a052/LICENSE) and [NOTICE](https://github.com/SuperVisualMimic/SuperVisualMimic/blob/cf889b3f23abd894812b4dd0877268d08aa7a052/NOTICE).
- **Nico Bohlinger and Jan Peters.** The refreshed [XMimic v4 GIF](https://github.com/nico-bohlinger/xmimic/blob/a5e8e37611b29fcda4bfbac5884922ce371a489b/figures/xmimic.gif) (`a5e8e37611b29fcda4bfbac5884922ce371a489b`) and [XSoma v4 GIF](https://github.com/nico-bohlinger/xsoma/blob/22f1d3ce2abedfb9a88d1f9490ec2342cd0f1263/figures/xsoma.gif) (`22f1d3ce2abedfb9a88d1f9490ec2342cd0f1263`) show MuJoCo replays of v4 policies. Both are embedded unchanged at 480 px; see the authors’ [XMimic terms](https://github.com/nico-bohlinger/xmimic/blob/a5e8e37611b29fcda4bfbac5884922ce371a489b/README.md#license) (LAFAN1-derived media under CC BY-NC-ND 4.0) and [XSoma notices](https://github.com/nico-bohlinger/xsoma/blob/22f1d3ce2abedfb9a88d1f9490ec2342cd0f1263/THIRD_PARTY_NOTICES.md).
- **Zhiqiang Zhou (emoPointer).** The KUKA iiwa 7 + Robotiq 2F-85 [gear_mesh.gif](https://github.com/emoPointer/supermimic_manipulation/blob/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/docs/media/gear_mesh.gif) and [cup_stack.gif](https://github.com/emoPointer/supermimic_manipulation/blob/89eb1c9e8bc32dcdb37861caf65ab7fe893fda17/docs/media/cup_stack.gif) (`89eb1c9e8bc32dcdb37861caf65ab7fe893fda17`) each show three deterministic `full_task` episodes from home pose at 2× speed as published upstream. Embedded unchanged side by side.
- **Phil Wang (lucidrains).** [asimov_gait.webp](https://github.com/lucidrains/supermimic-pytorch/blob/f3698d91c72b4faea17fb996f7538ef519715d26/assets/asimov/asimov_gait.webp) (`f3698d91c72b4faea17fb996f7538ef519715d26`) shows a simulated Asimov-1 gait trained from scratch with WM-BPTT and anticipatory contact prediction. Embedded unchanged at 480 px and linked to the upstream MP4.
- **yusenthebot (MacMimic).** [supermimic-figure.png](https://github.com/yusenthebot/macmimic/blob/fd697fe7e3718bce596c506fa7a69a37793c9422/docs/figures/supermimic-figure.png) (`fd697fe7e3718bce596c506fa7a69a37793c9422`) diagrams the CPU MuJoCo rollout and Apple Metal/MPS training runtime. Embedded unchanged at 720 px; see [MITNC-1.0](https://github.com/yusenthebot/macmimic/blob/fd697fe7e3718bce596c506fa7a69a37793c9422/LICENSE) and [THIRD_PARTY_NOTICES.md](https://github.com/yusenthebot/macmimic/blob/fd697fe7e3718bce596c506fa7a69a37793c9422/THIRD_PARTY_NOTICES.md).

These upstream images retain their original terms and are excluded from the catalog’s CC0 dedication.

## December 14, 2026 previews

- **Nico Bohlinger and Jan Peters.** The original [XMimic v2 GIF](https://github.com/nico-bohlinger/xmimic/blob/7f99ee2f5bc3be6ccacb0b573639f4e1a5f98df5/figures/xmimic.gif) and [XSoma v2 GIF](https://github.com/nico-bohlinger/xsoma/blob/f05c91249b1ea7e78cc7684254465701449941df/figures/xsoma.gif) show MuJoCo replays after 8 s and 1.6 s of four-GPU training, respectively. Both animations are embedded unchanged at 480 px. See the authors’ [XMimic terms](https://github.com/nico-bohlinger/xmimic/blob/7f99ee2f5bc3be6ccacb0b573639f4e1a5f98df5/README.md#license) for LAFAN1-derived media (CC BY-NC-ND 4.0) and [XSoma notices](https://github.com/nico-bohlinger/xsoma/blob/f05c91249b1ea7e78cc7684254465701449941df/THIRD_PARTY_NOTICES.md).
- **Huy Quang Dao and Le Chuong Nguyen.** The [real G1 poster](https://github.com/Huy-Quang-Dao/instantTrack/blob/6bfd2c00039d875746334710597e193bd8b5a34d/real/media/real4.jpg) links to the [original 32 s dance video](https://huy-quang-dao.github.io/instantTrack/real/#lead). The authors [exclude motion-derived videos from the code license](https://github.com/Huy-Quang-Dao/instantTrack/blob/fcc9bd8bd97f9689a081d246e8ab1f427a2a2fe1/README.md#attribution-and-licenses). The catalog embeds the unmodified upstream poster and leaves the footage on their site.
- **Motphys.** [Training time and tracking score](https://github.com/Motphys/Uni-SuperMimic/blob/868707b9a9a529a932be5d77972ab414ccbc2a21/docs/assets/time_comparison.png) is the authors’ unmodified chart. The first two bars show 4,000-iteration Joint Attention runs. Its purple bar predates the December CFG07 result.

These upstream images retain their original terms and are excluded from the catalog’s CC0 dedication.

## December 2026 project previews

- **MetaCircle AI / Bangzhe Huang.** The [original policy comparison](https://github.com/MetaCircleAI/supermimic-speedrun/blob/3a4d1e1ed6bd68962f2797ac9f6c67d93beb1a87/img/tracking.jpg) accompanies the [authors’ architecture study](https://metacircleai.github.io/better-world-models/). Both rows show the same reference clip. The speedrun results come from a separate full-library evaluation.
- **Motphys/Uni-SuperMimic.** [Original figure or animation](https://github.com/Motphys/Uni-SuperMimic/blob/18ac412290b6e5e9cb599187fa740c2229ccf1cf/docs/assets/graph8k_curves.png) · [Experiment](https://github.com/Motphys/Uni-SuperMimic/blob/18ac412290b6e5e9cb599187fa740c2229ccf1cf/README.md#results).
- **leggedrobotics/terrain-grounded-imagination.** [Original figure or animation](https://github.com/leggedrobotics/terrain-grounded-imagination/blob/ac75a3233f4fcdffb9d677be9d7284fb801a7619/media/g1_3d_lowbar.gif) · [Experiment](https://github.com/leggedrobotics/terrain-grounded-imagination/blob/ac75a3233f4fcdffb9d677be9d7284fb801a7619/README.md#3d-tgi-with-unitree-g1).
- **kaibohex/muscle-supermimic.** [Original figure or animation](https://github.com/kaibohex/muscle-supermimic/blob/d629c12fa18fafaa53cce051408e44c922f56bd7/docs/assets/teaser.gif) · [Experiment](https://muscle-supermimic.beanpow.top/demo/).
- **zita-ch/supermimic_vibed.** [Original figure or animation](https://github.com/zita-ch/supermimic_vibed/blob/2a26b2f8c4d616e16361a616fe659c7d4acdf317/results/supermimic_lafan1_highlight.gif) · [Experiment](https://github.com/zita-ch/supermimic_vibed/blob/2a26b2f8c4d616e16361a616fe659c7d4acdf317/README.md).
- **Huy-Quang-Dao/instantTrack.** [Original figure or animation](https://github.com/Huy-Quang-Dao/instantTrack/blob/5aab1bca1b31f2b8ba43cab6707210d665a96092/media/equal_time_3min.gif) · [Experiment](https://github.com/Huy-Quang-Dao/instantTrack/blob/5aab1bca1b31f2b8ba43cab6707210d665a96092/README.md).
- **HorizonRobotics/HoloMotion.** [Original figure or animation](https://github.com/HorizonRobotics/HoloMotion/blob/ecbbf2d3cc1ceac9776416778658489907a73565/assets/media/holomotion-2-framework.png) · [Experiment](https://horizonrobotics.github.io/robot_lab/holomotion_2/).
- **Breezewrf/supermimic_mjlab.** [Original figure or animation](https://github.com/Breezewrf/supermimic_mjlab/blob/9e65cb0a7db44e95e17ad02daf19de94cdc4d740/src/assets/motions/examples/C5_-_walk_to_run_stageii.gif) · [Experiment](https://github.com/Breezewrf/supermimic_mjlab/blob/9e65cb0a7db44e95e17ad02daf19de94cdc4d740/README.md#bones-seed-checkpoint-and-evaluation).

The READMEs embed these files from the cited upstream revisions. Each preview links to the authors’ experiment.

## Bumi simulation preview — 2026-11-16

- **Source / author:** [xiaohu97, `demo/langzi_bumi_sim.mp4`](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/blob/5b26bc910ef76fdb9422433b9ea6d63fbee08323/demo/langzi_bumi_sim.mp4), revision `5b26bc910ef76fdb9422433b9ea6d63fbee08323`.
- **Local excerpt:** [bumi-simulation.gif](bumi-simulation.gif) shows seconds 10–18 of the 74.6-second video. The right-hand simulation panel is cropped from the 1920 × 1080 source (`crop=960:1080:960:0`), scaled to 480 × 540, sampled at 10 fps and quantized to at most 96 colors. The 80 frames preserve their order and original playback speed; no interpolation or generated content. The original-video / human-overlay panels and audio are not included. The README links to the full upstream comparison video.
- **Context:** The author's Isaac Lab rollout of the 40k-iteration Bumi policy on a video-derived nine-dance example excluded from LAFAN1 training, rendered in MuJoCo. This is a selected simulation excerpt, not real-robot control, a MuJoCo closed-loop test, a broad held-out benchmark or an independent rerun. The complete example's [result summary](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/blob/5b26bc910ef76fdb9422433b9ea6d63fbee08323/examples/langzi/traj_040000_summary.json) reports 74.64 seconds, normalized return 0.7915 and no terminations.
- **Rights:** Contributed by the project owner for this listing. The upstream repository excludes `demo/` and `examples/langzi/` from its MIT code license; source footage, derived motion and robot assets retain their respective rights. This preview is excluded from the collection's CC0 dedication. See the [upstream license notes](https://github.com/xiaohu97/Bumi-imitation-learning-supermimic/blob/5b26bc910ef76fdb9422433b9ea6d63fbee08323/README.md#许可证).

Conversion (FFmpeg 8.1.2):

```sh
ffmpeg -ss 10 -t 8 -i langzi_bumi_sim.mp4 -filter_complex \
  "crop=960:1080:960:0,fps=10,scale=480:540:flags=lanczos,setsar=1,split[a][b];[a]palettegen=max_colors=96[p];[b][p]paletteuse=dither=bayer:bayer_scale=4" \
  -an -loop 0 bumi-simulation.gif
```

## XMimic preview — 2026-11-12

- **Source / author:** [Nico Bohlinger, `figures/xmimic.gif`](https://github.com/nico-bohlinger/xmimic/blob/54860e100251fa80143627565568d5e6b0ff2c2b/figures/xmimic.gif), revision `54860e100251fa80143627565568d5e6b0ff2c2b`. Embedded directly from the pinned upstream revision at 480 pixels wide, preserving aspect ratio, frame order and timing, with no local copy or re-encoding.
- **Context:** An XMimic policy after 54 seconds of training on four H100s (the target checkpoint of a four-GPU run of the first release) on a LAFAN1 dance clip, replayed in MuJoCo on a CPU. The left panel repeats the reported times to BlinkMimic's target. This is one demonstration, not the 40-clip evaluation or an experiment rerun by this collection.
- **Rights:** Derived from LAFAN1 (Ubisoft La Forge, CC BY-NC-ND 4.0), so it is excluded from the upstream MIT License and for non-commercial use only. Rights remain with the source owners, and this preview is excluded from this collection's CC0 dedication. See the [upstream terms](https://github.com/nico-bohlinger/xmimic/blob/54860e100251fa80143627565568d5e6b0ff2c2b/README.md#license).

## XSoma preview — 2026-11-12

- **Source / author:** [Nico Bohlinger, `figures/xsoma.gif`](https://github.com/nico-bohlinger/xsoma/blob/835410a2646c224addd536b3fb857ca84260ff7a/figures/xsoma.gif), revision `835410a2646c224addd536b3fb857ca84260ff7a`. Embedded directly from the pinned upstream revision at 480 pixels wide, preserving aspect ratio, frame order and timing, with no local copy or re-encoding.
- **Context:** An XSoma policy after 46 seconds of training on four H100s, following a sequence of velocity commands over Holosoma's rough ground and pits, replayed in MuJoCo. The left panel repeats the reported times to Holosoma's tracking bar. This is one demonstration, not the 2048-episode evaluation or an experiment rerun by this collection.
- **Rights:** Rendered by the author from the MIT-licensed repository, whose G1 model derives from Holosoma (Apache-2.0) and Unitree's description (BSD-3-Clause). Rights remain with the source owners, and this preview is excluded from this collection's CC0 dedication. See the [upstream license](https://github.com/nico-bohlinger/xsoma/blob/835410a2646c224addd536b3fb857ca84260ff7a/README.md#license).

## BlinkMimic 2 preview — 2026-11-12

- **Source / author:** [Jiayu Li, `docs/media/hero.gif`](https://github.com/jyl681/blinkmimic2/blob/850de91c4c26ed1337b36259391d2a4f21c89198/docs/media/hero.gif), revision `850de91c4c26ed1337b36259391d2a4f21c89198`. Embedded directly from the pinned upstream revision at 480 pixels wide, preserving aspect ratio, frame order and timing; no local copy or re-encoding.
- **Context:** The released seed-1 policy after 15.6 minutes of training on one RTX 4090, on four BONES-SEED clips (backflip, hip-hop dance, high jump, fall and get up), each played from its first frame; the translucent blue robot is the reference motion. Upstream states that every clip shown was tracked to its end in the full evaluation. This is one demonstration, not the 129,491-clip evaluation or an experiment rerun by this collection.
- **Rights:** Derived from BONES-SEED (Motion Data by Bones Studio) and excluded from the upstream MIT License; subject to the BONES Motion Capture Dataset License Agreement. Rights remain with the source owners; this preview is excluded from this collection's CC0 dedication. See the [upstream terms](https://github.com/jyl681/blinkmimic2/blob/850de91c4c26ed1337b36259391d2a4f21c89198/README.md#acknowledgements).

## Terrain-Grounded Imagination preview — 2026-11-11

- **Source / author:** [Matthias Heyrman, `media/course.gif`](https://github.com/leggedrobotics/terrain-grounded-imagination/blob/8d71d8fa6734088b8ba4f3c846b09aa909e29816/media/course.gif), revision `8d71d8fa6734088b8ba4f3c846b09aa909e29816`. Embedded directly from the pinned upstream revision at 480 pixels wide, preserving aspect ratio, frame order and timing; no local copy or re-encoding.
- **Context:** The author's simulation demonstration of a G1 walking a course of tilted slabs, stairs and stepping stones. This is one demonstration, not the evaluation behind the reported results or an experiment rerun by this collection.

## Updated upstream previews — 2026-11-03

These previews are embedded directly from immutable upstream revisions, without local copying, cropping, re-encoding or changes to frame timing. They are author demonstrations, not independent reruns by this collection. Earlier previews and their provenance remain below.

- **InstantTrack v1.2:** [Huy-Quang-Dao, `media/equal_time_6min.gif`](https://github.com/Huy-Quang-Dao/instantTrack/blob/019ae20a83c443a057736789b891a77dcc95505e/media/equal_time_6min.gif), revision `019ae20a83c443a057736789b891a77dcc95505e`. One RTX 5090, seed 0, six minutes of training; SuperMimic + EMA, v1.1 and v1.2 on `fallAndGetUp2_subject3`. The corresponding 40-clip checkpoint evaluations fail 15, 6 and 0 clips. Embedded at 480 px; LAFAN1-derived media remain subject to the [upstream non-commercial terms](https://github.com/Huy-Quang-Dao/instantTrack/blob/019ae20a83c443a057736789b891a77dcc95505e/README.md#attribution-and-licenses).
- **ARX5 Square / Drawer:** Zhiqiang Zhou / emoPointer, revision `eda7da480c6d92a68cc41c9628b7efdae08cae23`; [Square](https://github.com/emoPointer/supermimic_manipulation/blob/eda7da480c6d92a68cc41c9628b7efdae08cae23/docs/media/square.gif) and [Drawer](https://github.com/emoPointer/supermimic_manipulation/blob/eda7da480c6d92a68cc41c9628b7efdae08cae23/docs/media/drawer.gif). The first two episodes from the home pose, with held-out objects and targets. Drawer is **2× speed as published upstream**; Square preserves upstream playback. Embedded at 480 px; [source context](https://github.com/emoPointer/supermimic_manipulation/blob/eda7da480c6d92a68cc41c9628b7efdae08cae23/README.md). Upstream and third-party media rights remain with their owners and are excluded from this collection's CC0 dedication.
- **Sharpa SuperMimic direct actor:** Mingrui Yu, revision `2d6bbe98aaa59216aedd9fba2b57196e830ef722`; [single-stage simulation rollout](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/2d6bbe98aaa59216aedd9fba2b57196e830ef722/docs/media/sharpa-supermimic-direct-rollout.gif). Embedded at 480 px. This is the SuperMimic simulation GIF, separate from the repository's real-robot demonstration; [source context](https://github.com/Mingrui-Yu/sharpa_rl_unilab/blob/2d6bbe98aaa59216aedd9fba2b57196e830ef722/README.md#demonstrations). Upstream and third-party media rights remain with their owners and are excluded from this collection's CC0 dedication.

## BlinkMimic animated preview

Checked on **2026-11-02**, source revision **`d264658d6c9ce61fb52f9f0f8985a369f3ccc409`**.

- **Source / author:** [fuyichen0725 / blinkmimic](https://github.com/fuyichen0725/blinkmimic).
- **Original preview:** [docs/static/hero.gif](https://github.com/fuyichen0725/blinkmimic/blob/d264658d6c9ce61fb52f9f0f8985a369f3ccc409/docs/static/hero.gif), a 1200 × 370 three-panel comparison.
- **Local excerpt:** [blinkmimic-demo.gif](blinkmimic-demo.gif) crops the right (BlinkMimic) panel to 400 × 370, keeping all 233 frames and their timing (19.4 seconds) and quantizing to at most 128 colors; no frames were interpolated or generated. The README links to the complete upstream GIF.
- **Context:** The policy on `fallAndGetUp1_subject1` after 3.1 minutes of training on one RTX 4090 (seed 0), showing the first 8 seconds and then 30–42 seconds; the blue ghost is the reference motion. This is one demonstration, not the complete 40-clip evaluation or an experiment rerun by this collection.
- **Rights:** The upstream attribution excludes LAFAN1-derived media from its MIT code license and provides them for non-commercial research use only. Rights remain with the source owners; this preview is excluded from this collection's CC0 dedication. See the [upstream terms](https://github.com/fuyichen0725/blinkmimic/blob/d264658d6c9ce61fb52f9f0f8985a369f3ccc409/README.md#attribution-and-licenses).

## InstantTrack animated preview

Checked on **2026-10-29**, source revision **`a33691a08bca8802d9d2985f62e2567479735a8e`**.

- **Source / author:** [Huy-Quang-Dao / instantTrack](https://github.com/Huy-Quang-Dao/instantTrack).
- **Original preview:** [media/equal_time_15min.gif](https://github.com/Huy-Quang-Dao/instantTrack/blob/a33691a08bca8802d9d2985f62e2567479735a8e/media/equal_time_15min.gif). Embedded directly from the pinned upstream revision at 480 pixels wide, preserving aspect ratio, frame order and timing; no local copy or re-encoding.
- **Context:** The author's simulation comparison on `fallAndGetUp1_subject1` after the same 15-minute training budget on one RTX 5090: SuperMimic + EMA on the left and InstantTrack on the right. The left policy falls at 8.4 seconds. This is one demonstration, not the complete 40-clip evaluation or an experiment rerun by this collection.
- **Rights:** The upstream attribution excludes data-derived media from its MIT code license and provides them for non-commercial research and illustration. Rights remain with the source owners; this preview is excluded from this collection's CC0 dedication. See the [upstream terms](https://github.com/Huy-Quang-Dao/instantTrack/blob/a33691a08bca8802d9d2985f62e2567479735a8e/README.md#attribution-and-licenses).

## SuperMimic Mjlab animated preview

Checked on **2026-10-28**, source revision **`77183062eb92026bfbee2daf276f87cad36fd957`**.

- **Source / maintainer:** [Breezewrf / supermimic_mjlab](https://github.com/Breezewrf/supermimic_mjlab).
- **Original preview:** [doc/assets/demo_v0.gif](https://github.com/Breezewrf/supermimic_mjlab/blob/77183062eb92026bfbee2daf276f87cad36fd957/doc/assets/demo_v0.gif), a 60.8-second motion playback demo.
- **Local excerpt:** [mjlab-demo.gif](mjlab-demo.gif) preserves seconds 36–48 of the upstream GIF at its 400 × 260 resolution and 8 fps. It contains 96 frames over 12.01 seconds and is quantized to at most 48 colors; no frames were interpolated or generated. The README links to the complete upstream GIF.
- **Context:** The upstream README labels this file as a general SuperMimic demo; its separate OOD section uses different GIFs. This preview therefore does not establish out-of-distribution performance. The separate configuration ablation table in the source README reports the progression from input normalization through the orientation anchor, world-model normalization and corrected learning-rate schedule. These are upstream demonstrations and reports, not independent measurements by this collection.

Rights in the original footage remain with its authors; it is excluded from this collection's CC0 dedication.

## ScaleBFM_Plus animated preview

Checked on **2026-10-27**, source revision **`65e4d524bd31fdc4284ba8c6e624fb0b0127da03`**.

- **Source / maintainer:** [Hxxxz0 / ScaleBFM_Plus](https://github.com/Hxxxz0/ScaleBFM_Plus), a community extension of [ScaleBFM](https://github.com/zengweishuai/ScaleBFM).
- **Original preview:** [ScaleTrack/assets/demos/supermimic_vs_official.gif](https://github.com/Hxxxz0/ScaleBFM_Plus/blob/65e4d524bd31fdc4284ba8c6e624fb0b0127da03/ScaleTrack/assets/demos/supermimic_vs_official.gif). Embedded directly through GitHub's LFS media endpoint at a display width of 480 pixels, preserving aspect ratio; no copy, excerpt, screenshot preparation, or re-encoding.
- **Context:** The [source README](https://github.com/Hxxxz0/ScaleBFM_Plus/blob/65e4d524bd31fdc4284ba8c6e624fb0b0127da03/ScaleTrack/README.md#fast-training-with-a-learned-world-model-supermimic) identifies the left policy as official ScaleBFM-M and the right as SuperMimic, tracking an unseen LAFAN dance with the same simulator, motion, seed and camera. This is an upstream simulation demonstration, not an independent evaluation or a real-robot result.

Rights in the original footage remain with its authors; it is excluded from this collection's CC0 dedication.

## In-Hand Rotation mjlab animated preview

Checked on **2026-10-28**, source revision **`0ab03eb2244b4a1a020d94ef38a4823bb9e15ba0`**.

- **Source / maintainer:** [Msornerrrr / in-hand-rotation-mjlab](https://github.com/Msornerrrr/in-hand-rotation-mjlab).
- **Original preview:** [assets/sim_fingertip.gif](https://github.com/Msornerrrr/in-hand-rotation-mjlab/blob/0ab03eb2244b4a1a020d94ef38a4823bb9e15ba0/assets/sim_fingertip.gif). Embedded directly from the pinned source at a display width of 480 pixels, preserving aspect ratio; no copy, excerpt, screenshot preparation or re-encoding.
- **Context:** A simulated rollout of the repository's joints-only world-model policy turning four of its 22 objects (sphere, cube, cylinder, cuboid) palm down at pad friction 0.35; each panel shows a view from below and one up the palm normal. This is an upstream simulation demonstration, not an independent evaluation or a real-robot result.

Rights in the original footage remain with its authors; it is excluded from this collection's CC0 dedication.

## Video previews

These GIFs show demonstrations published by the linked projects. They are converted from the original videos; this collection did not run the experiments.

| Preview | Authors / source project | Original video | Duration |
| --- | --- | --- | --- |
| [morphmimic.gif](morphmimic.gif) | [Lizhi Yang and the MorphMimic authors](https://github.com/lzyang2000/morphmimic) | [MP4](https://lzyang2000.github.io/morphmimic/static/videos/dance_hiphop_shuffle_sequence_v_001_R_003__A306.mp4) | 20.02 s |
| [backflip.gif](backflip.gif) | [liudi159](https://github.com/liudi159/supermimic-backflip-5090) | [MP4](https://raw.githubusercontent.com/liudi159/supermimic-backflip-5090/5b313d75e804cdd2ff1ce9bdcfa899a98eca856b/media/v14_blue_checker.mp4) | 11.44 s |
| [flatworld.gif](flatworld.gif) | [swaggyliu](https://github.com/swaggyliu/FlatWorld) | [MP4](https://raw.githubusercontent.com/swaggyliu/FlatWorld/886dad634c44ed652eea951be62370478f367d8b/docs/media/promo_supermimic.mp4) | 33.33 s |
| [wheelbipe-grid.gif](wheelbipe-grid.gif) | [RadiantForever](https://github.com/RadiantForever/supermimic_wheelbipe) | [Bilibili](https://www.bilibili.com/video/BV1haxM6CEGm/) | 1.60 s (excerpt, 4 panels) |

The MorphMimic, Backflip and FlatWorld previews were retrieved on 2026-10-26; FlatWorld was refreshed on 2026-10-28. Each of these three previews preserves the complete selected clip, frame order and original playback speed. MorphMimic and Backflip are scaled to 480 × 270. FlatWorld is cropped to remove large left and right white margins before scaling to 480 × 414. These three previews are sampled at 12 fps and quantized to 128 colors, with no added borders, motion interpolation or generated content. GIF timing is rounded to centiseconds.

- **MorphMimic:** the project website’s street-shuffle demonstration of G1, X2 Ultra and T2 using one shared policy; this is the complete 20.02-second clip, not the longer project film.
- **Backflip:** the final V14 policy rollout. The project reports a failed strict evaluation due to non-foot contact; the GIF is not evidence of passing that evaluation.
- **FlatWorld:** the complete 33.33-second upstream 2D multi-skill promo, covering locomotion, dance, fighting, crouching and fall/get-up.
- **SuperMimic Wheel-Legged:** an excerpt rather than a complete clip. The sources are four separate 1920×1080 / 60 fps four-panel recordings; from each one the right-bottom panel is kept (10 rad/s yaw, 0.20-0.28 m leg cycle, 1.5 m/s forward with leg cycle, and yaw with leg cycle), trimmed to 0.5-2.1 s, resampled to 18 fps, and tiled 2×2 at 480 px total width. Frame order and playback speed are unchanged. Checked on 2026-10-28 against revision `0bf3456299a9f754289da58dce6c97c46afd3f03`.

All rights in the source footage remain with the original authors. These third-party previews are excluded from this collection’s CC0 dedication. Refer to the linked projects for their terms; this collection does not grant new rights to the footage.

The 12 fps previews use this FFmpeg conversion:

```sh
ffmpeg -i source.mp4 -filter_complex \
  "fps=12,scale=480:-1:flags=lanczos,setsar=1,split[a][b];[a]palettegen=max_colors=128[p];[b][p]paletteuse=dither=bayer:bayer_scale=4" \
  -loop 0 preview.gif
```

FlatWorld additionally used a `crop` filter before scaling to remove the unused left and right margins.

## Direct upstream animated previews

These previews are embedded directly from pinned upstream revisions and are not stored in this repository. They were checked on **2026-10-28**.

| Project | Upstream preview | What it shows |
| --- | --- | --- |
| [SuperMimic-Reproduced](https://github.com/CuboiLeo/SuperMimic-Reproduced) | [g1_boneseed_highlights.gif](https://raw.githubusercontent.com/CuboiLeo/SuperMimic-Reproduced/ba6105349069bf040f1fdad60873d13138d505a2/media/g1_boneseed_highlights.gif) | Six highlights from one policy trained on the full BONES-SEED library |
| [Dex SuperMimic](https://github.com/CumulusAlpha/Dex-Supermimic) | [hand1_reorient.gif](https://raw.githubusercontent.com/CumulusAlpha/Dex-Supermimic/3a7c1a33fd8e5c6cc047e381ea9309da96553c27/docs/demos/hand1_reorient.gif) | Wuji Hand 1 cube reorientation |
| [Dex SuperMimic](https://github.com/CumulusAlpha/Dex-Supermimic) | [hand2_pen_spin.gif](https://raw.githubusercontent.com/CumulusAlpha/Dex-Supermimic/3a7c1a33fd8e5c6cc047e381ea9309da96553c27/docs/demos/hand2_pen_spin.gif) | Wuji Hand 2 pen spinning |

All rights in the source footage remain with the original authors. These third-party previews are excluded from this collection's CC0 dedication.

## Static previews

The static previews retain their earlier source snapshots unless an update is explicitly dated below. Each links to a pinned source revision. They show the authors' figures or documented results; this collection did not run the experiments.

### Original project images

These images are embedded directly from their source repositories, without editing. Click a preview in the README for the full-size source.

| Project | Image and source | What it shows |
| --- | --- | --- |
| [InstinctMJ · SuperMimic](https://github.com/project-instinct/InstinctMJ) | [two_methods.png](https://github.com/project-instinct/InstinctMJ/blob/03563ee02665f327425106372264070315673748/src/instinct_mj/rl/supermimic/assets/two_methods.png) | Current method comparison · Render and Latent vision routes |
| [SuperMimic-perceptive](https://github.com/mode1223345/SuperMimic-perceptive) | [Curves.png](https://github.com/mode1223345/SuperMimic-perceptive/blob/3d38bacbaf5bee7e782bdada6a6da678264d0bfa/results/Curves.png) | Training curves · 2026-10-24 snapshot; control comparisons in progress |

### Local result figure copy

Updated on 2026-10-28: [locomujoco-results.png](locomujoco-results.png) is a copy of [SuperMimic on LocoMuJoCo's return_vs_step.png](https://github.com/Alchedata/supermimic-locomujoco/blob/de9f39191b9e8b87ff1afd2b0129dd93d4795e8c/docs/figures/return_vs_step.png), pinned at source revision `de9f39191b9e8b87ff1afd2b0129dd93d4795e8c`. The plot compares return against training step for the ODE and anti-saturation variants. It is an upstream result figure, not a new measurement by this collection.

### Source-table screenshots

The five PNGs below preserve the selected upstream table content. The tables were rendered locally with a dark theme and wrapped cells for legibility, without GitHub navigation. Text and values were not rewritten; the two excerpts are identified below. These are report or code-index screenshots, not simulation frames or new measurements. The original sources remain available as selectable text.

| Screenshot | Pinned source | Selection |
| --- | --- | --- |
| [vibe-results.png](vibe-results.png) | [supermimic_vibe](https://github.com/dhmbb2/supermimic_vibe/blob/072f0910dadc9d95c720e625b546120e9ce917c9/README.md) | Historical reproduction-status table from the linked revision. Kept as an attributed preview; the README text cites the refreshed 2026-10-30 report, including newer BONES-SEED results. |
| [rethinking-comparison.png](rethinking-comparison.png) | [Rethinking SuperMimic](https://github.com/btx0424/rethinking-supermimic/blob/ecdaeb6a916a16cf7eb69b19226c17be31a6bc27/README.md) | Excerpt: header and first three rows — dynamics state, MLP details and world-model loss. |
| [pera-tracking-results.png](pera-tracking-results.png) | [SuperMimic-PERA](https://github.com/shangchaohu718/supermimic-pera/blob/0e89e55187a800341e609129b5d5200a607a467c/README.md) | Complete tracking-checkpoint table. This is the tracker baseline, not the separate skateboarding result. |
| [g05-steering-entry.png](g05-steering-entry.png) | [G0.5 · SuperMimic-style Steering](https://github.com/azizkhadraoui/g05/blob/e3de0de50db7d90068483e2d30f2eacd781300b4/README.md) | Excerpt: code-index header and Noise policies row identifying the SuperMimic-style scripts; not a rollout. |
| [mujoco-evaluation.png](mujoco-evaluation.png) | [SuperMimic-MuJoCo](https://github.com/panhainan2020/SuperMimic-MuJoCo/blob/db045afa9c52458f213e2c66037387e9c109a03a/README.md) | Complete evaluation summary. The external video cover returned HTTP 403 when checked; the README retains the gallery link. |

All rights in the original figures, text and data remain with their respective authors. These third-party previews are excluded from this collection's CC0 dedication; consult the linked sources for their terms. InstinctMJ's source is licensed CC BY-NC 4.0.
