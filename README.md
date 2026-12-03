# Awesome Latent World Models

[![Awesome](https://img.shields.io/badge/Awesome-List-FC60A8.svg)](https://github.com/sindresorhus/awesome)
[![License](https://img.shields.io/badge/License-CC0_1.0-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Awesome Lint](https://img.shields.io/badge/lint-markdownlint-brightgreen.svg)](.github/workflows/awesome-lint.yml)

![Latent World Models banner](assets/banner.png)

**Learning to predict, reason, and plan in latent space.**

A curated reading map for latent world models, latent reasoning, JEPA-style predictive architectures, and latent planning/control. The focus is work where latent representations are used as the substrate for prediction, imagination, planning, control, action-conditioned modeling, or reasoning. Generic embedding papers are intentionally out of scope unless the latent space itself does useful dynamics, planning, or decision-making work.

Last curated: 2026-06-13.

## Table of Contents

- [Start Here](#start-here)
- [Latent Meme Corner](#latent-meme-corner)
- [Surveys and Position Papers](#surveys-and-position-papers)
- [Yann LeCun / JEPA Series](#yann-lecun--jepa-series)
- [Classical Latent World Models](#classical-latent-world-models)
- [Latent Planning and Control](#latent-planning-and-control)
- [Latent Reasoning in Language Models](#latent-reasoning-in-language-models)
- [Latent Reasoning in VLMs](#latent-reasoning-in-vlms)
- [Latent Action Models](#latent-action-models)
- [Video World Models](#video-world-models)
- [Embodied AI and Robotics](#embodied-ai-and-robotics)
- [Evaluation, Interpretability, and Benchmarks](#evaluation-interpretability-and-benchmarks)
- [Open-Source Codebases](#open-source-codebases)
- [Related Awesome Lists](#related-awesome-lists)
- [Contributing](#contributing)
- [License](#license)

## Start Here

1. **Why latent world models?** Read LeCun's position paper, Ha and Schmidhuber's *World Models*, and PlaNet.
2. **How do agents plan in latent space?** Follow Dreamer, TD-MPC, TD-MPC2, MuZero, and EfficientZero.
3. **Why JEPA?** Read I-JEPA, V-JEPA, V-JEPA 2, V-JEPA 2.1, and LeWorldModel.
4. **What is new in latent reasoning?** Compare COCONUT, recurrent-depth latent reasoning, concept-space models, and visual latent reasoning in VLMs.
5. **Where does embodied control enter?** Study latent action policies, LAPA/LAWM, V-JEPA 2-AC, WAMs, and robotics world models.

## Latent Meme Corner

![World Models registration desk meme](assets/latent-meme.png)

> The model said it was thinking, but all we found was a beautifully compressed hidden state.

## Surveys and Position Papers

- **A Path Towards Autonomous Machine Intelligence** — LeCun's position paper frames JEPA-style predictive world models as a route from perception to planning and common-sense reasoning. [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=BZ5a1r-kVsf)
- **Foundation Models for Decision Making: Problems, Methods, and Opportunities** — Places world models, planning, and control inside the broader foundation-model-for-agents agenda. [![arXiv](https://img.shields.io/badge/arXiv-2303.04129-b31b1b.svg)](https://arxiv.org/abs/2303.04129)
- **A Tutorial on World Models and Physical AI** — A recent physical-AI tutorial that distinguishes explicit rollout models from implicit predictive representations. [![arXiv](https://img.shields.io/badge/arXiv-2606.12783-b31b1b.svg)](https://arxiv.org/abs/2606.12783)

## Yann LeCun / JEPA Series

- **Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture** — Introduces I-JEPA, predicting target block representations from context blocks without pixel reconstruction. [![arXiv](https://img.shields.io/badge/arXiv-2301.08243-b31b1b.svg)](https://arxiv.org/abs/2301.08243) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/facebookresearch/ijepa)
- **Learning and Leveraging World Models in Visual Representation Learning** — Extends JEPA-style prediction beyond masking by learning latent effects of image transformations. [![arXiv](https://img.shields.io/badge/arXiv-2403.00504-b31b1b.svg)](https://arxiv.org/abs/2403.00504)
- **Revisiting Feature Prediction for Learning Visual Representations from Video** — Introduces V-JEPA and shows that feature prediction from video can learn strong motion-aware representations. [![arXiv](https://img.shields.io/badge/arXiv-2404.08471-b31b1b.svg)](https://arxiv.org/abs/2404.08471) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/facebookresearch/jepa)
- **V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning** — Scales video JEPA and includes V-JEPA 2-AC, a latent action-conditioned world model for robot planning. [![arXiv](https://img.shields.io/badge/arXiv-2506.09985-b31b1b.svg)](https://arxiv.org/abs/2506.09985)
- **V-JEPA 2.1: Unlocking Dense Features in Video Self-Supervised Learning** — Improves dense spatial-temporal features while retaining video understanding and robotics transfer. [![arXiv](https://img.shields.io/badge/arXiv-2603.14482-b31b1b.svg)](https://arxiv.org/abs/2603.14482)
- **LeWorldModel: Stable End-to-End Joint-Embedding Predictive Architecture from Pixels** — Trains a compact JEPA world model end-to-end from pixels for fast latent planning and surprise detection. [![arXiv](https://img.shields.io/badge/arXiv-2603.19312-b31b1b.svg)](https://arxiv.org/abs/2603.19312)
- **A Lightweight Library for Energy-Based Joint-Embedding Predictive Architectures** — Provides small, reproducible JEPA examples that connect representation learning, temporal prediction, and action-conditioned world models. [![arXiv](https://img.shields.io/badge/arXiv-2602.03604-b31b1b.svg)](https://arxiv.org/abs/2602.03604) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/facebookresearch/eb_jepa)

## Classical Latent World Models

- **Embed to Control: A Locally Linear Latent Dynamics Model for Control from Raw Images** — An early control-from-pixels model that constrains dynamics to be locally linear in latent space. [![arXiv](https://img.shields.io/badge/arXiv-1506.07365-b31b1b.svg)](https://arxiv.org/abs/1506.07365)
- **World Models** — Compresses observations with a VAE, models temporal dynamics with an RNN, and trains compact policies inside imagined rollouts. [![arXiv](https://img.shields.io/badge/arXiv-1803.10122-b31b1b.svg)](https://arxiv.org/abs/1803.10122) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://worldmodels.github.io/)
- **Recurrent World Models Facilitate Policy Evolution** — Shows that compact policies can exploit recurrent latent world models trained separately from controllers. [![arXiv](https://img.shields.io/badge/arXiv-1809.01999-b31b1b.svg)](https://arxiv.org/abs/1809.01999) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://worldmodels.github.io/)
- **Learning Latent Dynamics for Planning from Pixels** — PlaNet learns stochastic latent dynamics from images and uses online planning directly in latent space. [![arXiv](https://img.shields.io/badge/arXiv-1811.04551-b31b1b.svg)](https://arxiv.org/abs/1811.04551) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/danijar/planet)
- **Dream to Control: Learning Behaviors by Latent Imagination** — Dreamer learns behavior by backpropagating value gradients through imagined latent trajectories. [![arXiv](https://img.shields.io/badge/arXiv-1912.01603-b31b1b.svg)](https://arxiv.org/abs/1912.01603) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/danijar/dreamer)
- **Stochastic Latent Actor-Critic: Deep Reinforcement Learning with a Latent Variable Model** — SLAC separates representation learning from task learning by performing RL over learned stochastic latent states. [![arXiv](https://img.shields.io/badge/arXiv-1907.00953-b31b1b.svg)](https://arxiv.org/abs/1907.00953)
- **Mastering Atari with Discrete World Models** — DreamerV2 uses discrete latent world states to train policies by imagination at Atari scale. [![arXiv](https://img.shields.io/badge/arXiv-2010.02193-b31b1b.svg)](https://arxiv.org/abs/2010.02193) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/danijar/dreamerv2)
- **Mastering Diverse Domains through World Models** — DreamerV3 demonstrates a robust general world-model agent across control, Atari, Minecraft, and more. [![arXiv](https://img.shields.io/badge/arXiv-2301.04104-b31b1b.svg)](https://arxiv.org/abs/2301.04104) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/danijar/dreamerv3)

## Latent Planning and Control

- **Temporal Difference Learning for Model Predictive Control** — TD-MPC learns a task-oriented latent dynamics model and plans with value-guided trajectory optimization. [![arXiv](https://img.shields.io/badge/arXiv-2203.04955-b31b1b.svg)](https://arxiv.org/abs/2203.04955) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/nicklashansen/tdmpc)
- **TD-MPC2: Scalable, Robust World Models for Continuous Control** — Scales decoder-free latent world models to many tasks, embodiments, and action spaces. [![arXiv](https://img.shields.io/badge/arXiv-2310.16828-b31b1b.svg)](https://arxiv.org/abs/2310.16828) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/nicklashansen/tdmpc2)
- **Hierarchical Planning with Latent World Models** — Learns latent world models at multiple temporal scales so long-horizon embodied planning can use coarser abstractions before fine control. [![arXiv](https://img.shields.io/badge/arXiv-2604.03208-b31b1b.svg)](https://arxiv.org/abs/2604.03208)
- **Mastering Atari, Go, Chess and Shogi by Planning with a Learned Model** — MuZero learns hidden dynamics for search without reconstructing observations or knowing environment rules. [![arXiv](https://img.shields.io/badge/arXiv-1911.08265-b31b1b.svg)](https://arxiv.org/abs/1911.08265)
- **Learning and Planning in Complex Action Spaces** — Sampled MuZero extends latent planning to large and continuous action spaces by sampling candidate actions. [![arXiv](https://img.shields.io/badge/arXiv-2104.06303-b31b1b.svg)](https://arxiv.org/abs/2104.06303)
- **Mastering Atari Games with Limited Data** — EfficientZero improves MuZero-style latent planning with better sample efficiency in visual RL. [![arXiv](https://img.shields.io/badge/arXiv-2111.00210-b31b1b.svg)](https://arxiv.org/abs/2111.00210) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/YeWR/EfficientZero)
- **EfficientZero V2: Mastering Discrete and Continuous Control with Limited Data** — Extends EfficientZero-style model-based planning across visual, low-dimensional, discrete, and continuous domains. [![arXiv](https://img.shields.io/badge/arXiv-2403.00564-b31b1b.svg)](https://arxiv.org/abs/2403.00564)

## Latent Reasoning in Language Models

- **Training Large Language Models to Reason in a Continuous Latent Space** — COCONUT replaces some verbal chain-of-thought tokens with continuous hidden-state reasoning steps. [![arXiv](https://img.shields.io/badge/arXiv-2412.06769-b31b1b.svg)](https://arxiv.org/abs/2412.06769)
- **Scaling up Test-Time Compute with Latent Reasoning: A Recurrent Depth Approach** — Studies recurrent-depth language models that spend extra inference compute by iterating hidden states rather than emitting more tokens. [![arXiv](https://img.shields.io/badge/arXiv-2502.05171-b31b1b.svg)](https://arxiv.org/abs/2502.05171)
- **Large Concept Models: Language Modeling in a Sentence Representation Space** — Models sequences at a higher-level concept embedding scale instead of only next-token space. [![arXiv](https://img.shields.io/badge/arXiv-2412.08821-b31b1b.svg)](https://arxiv.org/abs/2412.08821)
- **Dynamic Large Concept Models: Latent Reasoning in an Adaptive Semantic Space** — Allocates computation between tokens and compressed concept latents through learned semantic boundaries. [![arXiv](https://img.shields.io/badge/arXiv-2512.24617-b31b1b.svg)](https://arxiv.org/abs/2512.24617)
- **Spatiotemporal Hidden-State Dynamics as a Signature of Internal Reasoning in Large Language Models** — Proposes hidden-state transition statistics for probing when reasoning-like computation is happening internally. [![arXiv](https://img.shields.io/badge/arXiv-2605.01853-b31b1b.svg)](https://arxiv.org/abs/2605.01853)

## Latent Reasoning in VLMs

- **Latent Chain-of-Thought for Visual Reasoning** — Treats LVLM reasoning as posterior inference and learns latent visual CoT with amortized variational inference rather than only supervised textual rationales. [![arXiv](https://img.shields.io/badge/arXiv-2510.23925-b31b1b.svg)](https://arxiv.org/abs/2510.23925)
- **Multimodal Latent Reasoning via Hierarchical Visual Cues Injection** — HIVE injects global-to-regional visual cues into recurrent latent reasoning loops for grounded slow thinking in MLLMs. [![arXiv](https://img.shields.io/badge/arXiv-2602.05359-b31b1b.svg)](https://arxiv.org/abs/2602.05359)
- **Multimodal Latent Reasoning via Predictive Embeddings** — Pearl uses JEPA-inspired predictive embedding alignment to internalize multimodal tool-use trajectories in latent space. [![arXiv](https://img.shields.io/badge/arXiv-2604.08065-b31b1b.svg)](https://arxiv.org/abs/2604.08065)
- **Self-Consistent Latent Reasoning: Long Latent Sequence Reasoning for Vision-Language Model** — SCOLAR addresses information-gain collapse in long visual latent CoT by anchoring auxiliary visual tokens to the original visual space. [![arXiv](https://img.shields.io/badge/arXiv-2605.12163-b31b1b.svg)](https://arxiv.org/abs/2605.12163)
- **ReGuLaR: Relation-Grounded Latent Reasoning for Large Vision-Language Models** — Grounds latent reasoning states in question-relevant objects and relations so LVLMs can reason beyond unstructured continuous traces. [![arXiv](https://img.shields.io/badge/arXiv-2605.30587-b31b1b.svg)](https://arxiv.org/abs/2605.30587)

## Latent Action Models

- **Learning Latent Plans from Play** — Play-LMP learns a latent plan space from unlabeled play data and reuses those plans for goal-conditioned control. [![arXiv](https://img.shields.io/badge/arXiv-1903.01973-b31b1b.svg)](https://arxiv.org/abs/1903.01973) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://learning-from-play.github.io/)
- **Actionable Models: Unsupervised Offline Reinforcement Learning of Robotic Skills** — Learns goal-reaching skills from offline robot data by turning a functional world understanding into action. [![arXiv](https://img.shields.io/badge/arXiv-2104.07749-b31b1b.svg)](https://arxiv.org/abs/2104.07749) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://actionable-models.github.io/)
- **Learning to Act without Actions** — LAPO recovers latent actions from videos so policies and world models can be pretrained without labeled actions. [![arXiv](https://img.shields.io/badge/arXiv-2312.10812-b31b1b.svg)](https://arxiv.org/abs/2312.10812)
- **Latent Action Pretraining from Videos** — LAPA quantizes frame-to-frame changes into latent actions for VLA pretraining from web and robot videos. [![arXiv](https://img.shields.io/badge/arXiv-2410.11758-b31b1b.svg)](https://arxiv.org/abs/2410.11758)
- **Latent Action Pretraining Through World Modeling** — LAWM learns latent actions through world modeling to reduce dependence on teleoperation labels. [![arXiv](https://img.shields.io/badge/arXiv-2509.18428-b31b1b.svg)](https://arxiv.org/abs/2509.18428)
- **OA-WAM: Object-Addressable World Action Model for Robust Robot Manipulation** — Introduces slot-addressable world-action latents so robot policies can bind instructions to persistent objects. [![arXiv](https://img.shields.io/badge/arXiv-2605.06481-b31b1b.svg)](https://arxiv.org/abs/2605.06481)
- **Light-WAM: Efficient World Action Models with State-Fusion Action Decoding** — Makes WAM-style future-video supervision cheaper by decoding actions from compact fused latent states. [![arXiv](https://img.shields.io/badge/arXiv-2606.08242-b31b1b.svg)](https://arxiv.org/abs/2606.08242)
- **RepWAM: World Action Modeling with Representation Visual-Action Tokenizers** — Learns semantic visual-action tokens for instruction-following robot world-action modeling. [![arXiv](https://img.shields.io/badge/arXiv-2606.13674-b31b1b.svg)](https://arxiv.org/abs/2606.13674) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/wdrink/RepWAM)

## Video World Models

- **Learning Interactive Real-World Simulators** — UniSim combines heterogeneous interaction datasets to learn controllable real-world visual simulation. [![arXiv](https://img.shields.io/badge/arXiv-2310.06114-b31b1b.svg)](https://arxiv.org/abs/2310.06114) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://universal-simulator.github.io/)
- **Genie: Generative Interactive Environments** — Learns action-controllable environments from unlabeled videos using a tokenizer, latent action model, and dynamics model. [![arXiv](https://img.shields.io/badge/arXiv-2402.15391-b31b1b.svg)](https://arxiv.org/abs/2402.15391)
- **Learning Interactive Real-Robot Action Simulators** — IRASim generates realistic robot-action videos from initial frames and action trajectories for scalable robot learning. [![arXiv](https://img.shields.io/badge/arXiv-2406.14540-b31b1b.svg)](https://arxiv.org/abs/2406.14540) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://gen-irasim.github.io/)
- **Diffusion Models Are Real-Time Game Engines** — GameNGen shows a neural video model can act as an interactive game simulator conditioned on actions. [![arXiv](https://img.shields.io/badge/arXiv-2408.14837-b31b1b.svg)](https://arxiv.org/abs/2408.14837)
- **Learning Generative Interactive Environments By Trained Agent Exploration** — GenieRedux studies open implementations of Genie-style interactive environments using trained-agent exploration data. [![arXiv](https://img.shields.io/badge/arXiv-2409.06445-b31b1b.svg)](https://arxiv.org/abs/2409.06445) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/insait-institute/GenieRedux)
- **Exploration-Driven Generative Interactive Environments** — Uses world-model uncertainty to collect better interaction data for Genie-like simulators. [![arXiv](https://img.shields.io/badge/arXiv-2504.02515-b31b1b.svg)](https://arxiv.org/abs/2504.02515) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/insait-institute/GenieRedux)

## Embodied AI and Robotics

- **XIRL: Cross-embodiment Inverse Reinforcement Learning** — Learns task-progress embeddings from cross-embodiment videos and uses latent distances as rewards. [![arXiv](https://img.shields.io/badge/arXiv-2106.03911-b31b1b.svg)](https://arxiv.org/abs/2106.03911) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://x-irl.github.io/)
- **RoboDreamer: Learning Compositional World Models for Robot Imagination** — Factorizes language-conditioned video imagination to improve compositional robot planning. [![arXiv](https://img.shields.io/badge/arXiv-2404.12377-b31b1b.svg)](https://arxiv.org/abs/2404.12377)
- **ManipDreamer: Boosting Robotic Manipulation World Model with Action Tree and Visual Guidance** — Adds action-tree structure and visual guidance to robotic manipulation world-model videos. [![arXiv](https://img.shields.io/badge/arXiv-2504.16464-b31b1b.svg)](https://arxiv.org/abs/2504.16464)
- **VLA-JEPA: Enhancing Vision-Language-Action Model with Latent World Model** — Brings leakage-free JEPA-style future state prediction to VLA pretraining and robot manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2602.10098-b31b1b.svg)](https://arxiv.org/abs/2602.10098)
- **PlayWorld: Learning Robot World Models from Autonomous Play** — Trains robot video world simulators from unsupervised self-play and uses them for policy evaluation and RL. [![arXiv](https://img.shields.io/badge/arXiv-2603.09030-b31b1b.svg)](https://arxiv.org/abs/2603.09030)
- **Grounded World Model for Semantically Generalizable Planning** — Scores imagined visuomotor futures in a vision-language latent space rather than against fixed goal images. [![arXiv](https://img.shields.io/badge/arXiv-2604.11751-b31b1b.svg)](https://arxiv.org/abs/2604.11751)
- **Toward Safe Autonomous Robotic Endovascular Interventions using World Models** — Applies TD-MPC2-style world models to safety-critical robotic navigation under visual feedback. [![arXiv](https://img.shields.io/badge/arXiv-2604.20151-b31b1b.svg)](https://arxiv.org/abs/2604.20151)

## Evaluation, Interpretability, and Benchmarks

- **PHYRE: A New Benchmark for Physical Reasoning** — Tests whether agents can solve mechanics puzzles that require compact physical models and intervention planning. [![arXiv](https://img.shields.io/badge/arXiv-1908.05656-b31b1b.svg)](https://arxiv.org/abs/1908.05656)
- **CLEVRER: CoLlision Events for Video REpresentation and Reasoning** — Evaluates causal, predictive, and counterfactual video reasoning over simple physical scenes. [![arXiv](https://img.shields.io/badge/arXiv-1910.01442-b31b1b.svg)](https://arxiv.org/abs/1910.01442)
- **IntPhys 2: Benchmarking Intuitive Physics Understanding In Complex Synthetic Environments** — Uses violation-of-expectation videos to test intuitive physics in richer scenes. [![arXiv](https://img.shields.io/badge/arXiv-2506.09849-b31b1b.svg)](https://arxiv.org/abs/2506.09849)
- **A Shortcut-aware Video-QA Benchmark for Physical Understanding via Minimal Video Pairs** — MVPBench pairs minimally changed videos to expose shortcut-based physical reasoning. [![arXiv](https://img.shields.io/badge/arXiv-2506.09987-b31b1b.svg)](https://arxiv.org/abs/2506.09987)
- **PhysicsMind: Sim and Real Mechanics Benchmarking for Physical Reasoning and Prediction in Foundational VLMs and World Models** — Tests whether VLMs and video world models obey mechanics principles such as center of mass, lever equilibrium, and Newtonian inertia. [![arXiv](https://img.shields.io/badge/arXiv-2601.16007-b31b1b.svg)](https://arxiv.org/abs/2601.16007)
- **WISER Benchmark** — Introduced with Grounded World Models to test semantically generalizable visuomotor planning in latent language-vision space. [![arXiv](https://img.shields.io/badge/arXiv-2604.11751-b31b1b.svg)](https://arxiv.org/abs/2604.11751)

## Open-Source Codebases

- **facebookresearch/ijepa** — Official I-JEPA implementation for image-based joint-embedding predictive learning. [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/facebookresearch/ijepa) [![arXiv](https://img.shields.io/badge/arXiv-2301.08243-b31b1b.svg)](https://arxiv.org/abs/2301.08243)
- **facebookresearch/jepa** — Official Meta JEPA codebase for video feature prediction experiments. [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/facebookresearch/jepa) [![arXiv](https://img.shields.io/badge/arXiv-2404.08471-b31b1b.svg)](https://arxiv.org/abs/2404.08471)
- **facebookresearch/eb_jepa** — Lightweight educational JEPA library covering image, video, and action-conditioned examples. [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/facebookresearch/eb_jepa) [![arXiv](https://img.shields.io/badge/arXiv-2602.03604-b31b1b.svg)](https://arxiv.org/abs/2602.03604)
- **danijar/dreamerv3** — Reference DreamerV3 implementation for world-model reinforcement learning across domains. [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/danijar/dreamerv3) [![arXiv](https://img.shields.io/badge/arXiv-2301.04104-b31b1b.svg)](https://arxiv.org/abs/2301.04104)
- **nicklashansen/tdmpc2** — Official TD-MPC2 implementation for scalable latent model-predictive control. [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/nicklashansen/tdmpc2) [![arXiv](https://img.shields.io/badge/arXiv-2310.16828-b31b1b.svg)](https://arxiv.org/abs/2310.16828)
- **YeWR/EfficientZero** — Official EfficientZero code for sample-efficient MuZero-style visual planning. [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/YeWR/EfficientZero) [![arXiv](https://img.shields.io/badge/arXiv-2111.00210-b31b1b.svg)](https://arxiv.org/abs/2111.00210)
- **werner-duvaud/muzero-general** — Popular open-source MuZero implementation for studying learned hidden dynamics and MCTS. [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/werner-duvaud/muzero-general) [![arXiv](https://img.shields.io/badge/arXiv-1911.08265-b31b1b.svg)](https://arxiv.org/abs/1911.08265)
- **insait-institute/GenieRedux** — Open implementation and dataset work for Genie-style generative interactive environments. [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/insait-institute/GenieRedux) [![arXiv](https://img.shields.io/badge/arXiv-2409.06445-b31b1b.svg)](https://arxiv.org/abs/2409.06445)
- **wdrink/RepWAM** — Code and weights location announced for representation-centric world-action modeling. [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/wdrink/RepWAM) [![arXiv](https://img.shields.io/badge/arXiv-2606.13674-b31b1b.svg)](https://arxiv.org/abs/2606.13674)

## Related Awesome Lists

- **Awesome World Models** — A broad world-model collection; use this repo as the narrower latent-reasoning and latent-control companion. [![List](https://img.shields.io/badge/List-GitHub-blueviolet.svg)](https://github.com/knightnemo/Awesome-World-Models)
- **Awesome Robotics Foundation Models** — A robotics foundation-model reading list useful for embodied and VLA context. [![List](https://img.shields.io/badge/List-GitHub-blueviolet.svg)](https://github.com/robotics-survey/Awesome-Robotics-Foundation-Models)
- **Awesome Embodied AI** — A bilingual companion reference with an embodied world-model index and links to robot-learning models and simulators. [![List](https://img.shields.io/badge/List-GitHub-blueviolet.svg)](https://github.com/fendouai/awesome-embodied-ai)

## Contributing

Contributions are welcome when they keep the latent-world-model focus sharp. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR or use the [paper suggestion issue template](.github/ISSUE_TEMPLATE/paper-suggestion.yml) for candidates that need discussion.

Short version: explain why the latent representation matters, prefer primary links, avoid dumping generic embedding papers, and add one useful sentence per entry.

## License

This list is released under [CC0-1.0](LICENSE). Public-domain curation is the easiest latent space to share.
