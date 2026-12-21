# Awesome-Minecraft-Agents

## Our Minecraft Agent

<h3><img src="./images/optimus.jpg" style="height: 2em; margin-right: 0.5em;">Optimus-1: Hybrid Multimodal Memory Empowered Agents Excel in Long-Horizon Tasks</h3>  
<p align="center">
    <img src="./images/framework.png" width="80%" height="80%">
</p>

<font size=7><div align='center' > [[🍎 Project Page](https://cybertronagent.github.io/Optimus-1.github.io/)] [[📖 arXiv Paper](https://arxiv.org/abs/2408.03615)] [[🌟 GitHub](https://github.com/JiuTian-VL/Optimus-1)] </div></font>

We propose a **Hybrid Multimodal Memory** module that integrates structured knowledge and multimodal experiences into the memory mechanism of the agent. On top of it, we introduce a powerful Minecraft agent, **Optimus-1**, which achieves a **30\%** improvement over existing agents on **67** long-horizon tasks. ✨  

<h3><img src="./images/optimus2.png" style="height: 2em; margin-right: 0.5em;">Optimus-2: Multimodal Minecraft Agent with Goal-Observation-Action Conditioned Policy</h3>  
<p align="center">
    <img src="./images/framework2.png" width="80%" height="80%">
</p>

<font size=7><div align='center' >[[🍎 Project Page](https://cybertronagent.github.io/Optimus-2.github.io/)] [[📖 arXiv Paper](https://arxiv.org/abs/2502.19902)] [[🌟 GitHub](https://github.com/lizaijing/Optimus-2)] </div></font>

We propose agent Optimus-2 which incorporates a Multimodal Large Language Model for high-level planning, alongside a Goal-Observation-Action Conditioned Policy (GOAP) for low-level control. **Optimus-2** exhibits superior performance across atomic tasks, long-horizon tasks, and open-ended instruction tasks in Minecraft. ✨

<h3><img src="./images/optimus3.png" style="height: 2em; margin-right: 0.5em;">Optimus-3: Towards Generalist Multimodal Minecraft Agents with Scalable Task Experts</h3>  
<p align="center">
    <img src="./images/framework3.png" width="80%" height="80%">
</p>

<font size=7><div align='center' >[[🍎 Project Page](https://cybertronagent.github.io/Optimus-3.github.io/)] [[📖 arXiv Paper](https://arxiv.org/abs/2506.10357)] [[🌟 GitHub](https://github.com/lizaijing/Optimus-3)] </div></font>

We propose generalist agent, **Optimus-3**, endowed with multidimensional capabilities including Captioning, Embodied QA, Planning, Action, Grounding, and Reflection. Our comprehensive evaluation demonstrates that it consistently surpasses existing agents in the Minecraft environment across all assessed dimensions. ✨



---
## Table of Contents

- [Awesome Policy](#awesome-policy)
  - [Visuomotor Policy](#visuomotor-policy)
  - [Goal-conditioned Policy](#goal-conditioned-policy)
- [Awesome Agent](#awesome-agent)
  - [End-to-end Architecture](#end-to-end-architecture)
  - [Hierarchical Architecture](#hierarchical-architecture)
  - [Code-based Agent](#code-based-agent)
  - [Multi-Agent Collaboration](#multi-agent-collaboration)
  - [Social Simulation](#social-simulation)
- [Benchmark](#benchmark)

**Reading the tables.** The 127 works below are grouped by topic. A paper can appear in more than one section. Year follows the proceedings volume, journal issue or workshop year. For preprints and reports it follows the first public release. Competition years appear in the venue column when they differ from publication years.

The Code column identifies partial releases, datasets and environments where appropriate. The Demo column also includes labeled project pages and instructions. A dash means no verified resource is listed here.

---

# Awesome Policy

## Visuomotor Policy

|  Title  |   Venue  |   Year   |   Code   |   Demo   |
|:--------|:--------:|:--------:|:--------:|:--------:|
| ![Star](https://img.shields.io/github/stars/amiranas/minerl_imitation_learning.svg?style=social&label=Star) <br> [**Scaling Imitation Learning in Minecraft**](https://arxiv.org/abs/2007.02701) <br> | arXiv | 2020 | [GitHub](https://github.com/amiranas/minerl_imitation_learning) | [Video link](https://github.com/amiranas/minerl_imitation_learning#readme) |
| ![Star](https://img.shields.io/github/stars/openai/Video-Pre-Training.svg?style=social&label=Star) <br> [**Video PreTraining (VPT): Learning to Act by Watching Unlabeled Online Videos**](https://arxiv.org/abs/2206.11795) <br> | NeurIPS | 2022 | [GitHub](https://github.com/openai/Video-Pre-Training) | - |
| ![Star](https://img.shields.io/github/stars/CraftJarvis/GROOT.svg?style=social&label=Star) <br> [**GROOT: Learning to Follow Instructions by Watching Gameplay Videos**](https://arxiv.org/abs/2310.08235) <br> | ICLR | 2024 | [GitHub](https://github.com/CraftJarvis/GROOT) | [Demo](https://craftjarvis.github.io/GROOT/) |
| ![Star](https://img.shields.io/github/stars/KarolisRam/vpt-mi.svg?style=social&label=Star) <br> [**Interpretability in Action: Exploratory Analysis of VPT, a Minecraft Agent**](https://arxiv.org/abs/2407.12161) <br> | ICML Mechanistic Interpretability Workshop | 2024 | [Notebooks](https://github.com/KarolisRam/vpt-mi) | [Project](https://sites.google.com/view/vpt-mi/) |

## Goal-conditioned Policy

|  Title  |   Venue  |   Year   |   Code   |   Demo   |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**Align-RUDDER: Learning From Few Demonstrations by Reward Redistribution**](https://arxiv.org/abs/2009.14108) <br> | ICML | 2022 | - | [Video link](https://github.com/ml-jku/align-rudder#readme) |
| ![Star](https://img.shields.io/github/stars/MineDojo/MineDojo.svg?style=social&label=Star) <br> [**MineDojo: Building Open-Ended Embodied Agents with Internet-Scale Knowledge**](https://arxiv.org/abs/2206.08853) <br> | NeurIPS Datasets and Benchmarks | 2022 | [GitHub](https://github.com/MineDojo/MineDojo) | [Demo](https://minedojo.org/) |
| ![Star](https://img.shields.io/github/stars/CraftJarvis/MC-Controller.svg?style=social&label=Star) <br> [**Open-World Multi-Task Control Through Goal-Aware Representation Learning and Adaptive Horizon Prediction**](https://arxiv.org/abs/2301.10034) <br> | CVPR | 2023 | [GitHub](https://github.com/CraftJarvis/MC-Controller) | - |
| ![Star](https://img.shields.io/github/stars/Shalev-Lifshitz/STEVE-1.svg?style=social&label=Star) <br> [**STEVE-1: A Generative Model for Text-to-Behavior in Minecraft**](https://arxiv.org/abs/2306.00937) <br> | NeurIPS | 2023 | [GitHub](https://github.com/Shalev-Lifshitz/STEVE-1) | [Demo](https://sites.google.com/view/steve-1) |
| ![Star](https://img.shields.io/github/stars/PKU-RL/PTGM.svg?style=social&label=Star) <br> [**Pre-Training Goal-based Models for Sample-Efficient Reinforcement Learning**](https://proceedings.iclr.cc/paper_files/paper/2024/hash/c1842fcfd74f3c2c2a7693994a4a7c37-Abstract-Conference.html) <br> | ICLR | 2024 | [GitHub](https://github.com/PKU-RL/PTGM) | - |
| ![Star](https://img.shields.io/github/stars/PKU-RL/CLIP4MC.svg?style=social&label=Star) <br> [**Reinforcement Learning Friendly Vision-Language Model for Minecraft**](https://arxiv.org/abs/2303.10571) <br> | ECCV | 2024 | [GitHub](https://github.com/PKU-RL/CLIP4MC) | - |
| ![Star](https://img.shields.io/github/stars/Zhoues/MineDreamer.svg?style=social&label=Star) <br> [**Chain-of-Imagination for Reliable Instruction Following in Decision Making**](https://doi.org/10.1109/IROS60139.2025.11246335) <br> [MineDreamer preprint](https://arxiv.org/abs/2403.12037) | IEEE/RSJ IROS | 2025 | [MineDreamer](https://github.com/Zhoues/MineDreamer) | [Demo](https://sites.google.com/view/minedreamer/main) |
| [**GROOT-2: Weakly Supervised Multimodal Instruction Following Agents**](https://arxiv.org/abs/2412.10410) <br> | ICLR | 2025 | - | - |
| ![Star](https://img.shields.io/github/stars/danijar/dreamerv3.svg?style=social&label=Star) <br> [**Mastering diverse control tasks through world models**](https://www.nature.com/articles/s41586-025-08744-2) <br> [DreamerV3 preprint](https://arxiv.org/abs/2301.04104) | Nature | 2025 | [GitHub](https://github.com/danijar/dreamerv3) | [Project](https://danijar.com/dreamer3) |
| ![Star](https://img.shields.io/github/stars/qiwang067/LS-Imagine.svg?style=social&label=Star) <br> [**Open-World Reinforcement Learning over Long Short-Term Imagination**](https://arxiv.org/abs/2410.03618) <br> | ICLR | 2025 | [GitHub](https://github.com/qiwang067/LS-Imagine) | [Demo](https://qiwang067.github.io/ls-imagine) |
| ![Star](https://img.shields.io/github/stars/CraftJarvis/SkillDiscovery.svg?style=social&label=Star) <br> [**Open-World Skill Discovery from Unsegmented Demonstration Videos**](https://openaccess.thecvf.com/content/ICCV2025/html/Deng_Open-World_Skill_Discovery_from_Unsegmented_Demonstration_Videos_ICCV_2025_paper.html) <br> [Preprint](https://arxiv.org/abs/2503.10684) | ICCV | 2025 | [GitHub](https://github.com/CraftJarvis/SkillDiscovery) | [Demo](https://craftjarvis.github.io/SkillDiscovery/) |
| [**Optimus-2: Multimodal Minecraft Agent with Goal-Observation-Action Conditioned Policy**](https://arxiv.org/abs/2502.19902) <br> | CVPR | 2025 | - | [Demo](https://cybertronagent.github.io/Optimus-2.github.io/) |
| ![Star](https://img.shields.io/github/stars/CraftJarvis/ROCKET-1.svg?style=social&label=Star) <br> [**ROCKET-1: Mastering Open-World Interaction with Visual-Temporal Context Prompting**](https://arxiv.org/abs/2410.17856) <br> | CVPR | 2025 | [GitHub](https://github.com/CraftJarvis/ROCKET-1) | [Demo](https://craftjarvis.github.io/ROCKET-1/) |
| ![Star](https://img.shields.io/github/stars/pr2l/pr2l.github.io.svg?style=social&label=Star) <br> [**Vision-Language Models Provide Promptable Representations for Reinforcement Learning**](https://arxiv.org/abs/2402.02651) <br> | TMLR | 2025 | [Toy notebook](https://github.com/pr2l/pr2l.github.io/blob/master/static/notebooks/PR2LExample.ipynb) | - |
| ![Star](https://img.shields.io/github/stars/CraftJarvis/ROCKET-2.svg?style=social&label=Star) <br> [**Steering Visuomotor Policy in Open Worlds via Cross-View Goal Alignment**](https://ojs.aaai.org/index.php/AAAI/article/view/38876) <br> [ROCKET-2 preprint](https://arxiv.org/abs/2503.02505) | AAAI | 2026 | [GitHub](https://github.com/CraftJarvis/ROCKET-2) | [Demo](https://craftjarvis.github.io/ROCKET-2/) |

---

# Awesome Agent

## End-to-end Architecture

|  Title  |   Venue  |   Year   |   Code   |   Demo   |
|:--------|:--------:|:--------:|:--------:|:--------:|
| ![Star](https://img.shields.io/github/stars/CraftJarvis/JarvisVLA.svg?style=social&label=Star) <br> [**JARVIS-VLA: Post-Training Large-Scale Vision Language Models to Play Visual Games with Keyboards and Mouse**](https://arxiv.org/abs/2503.16365) <br> | Findings of ACL | 2025 | [GitHub](https://github.com/CraftJarvis/JarvisVLA) | [Demo](https://craftjarvis.github.io/JarvisVLA/) |
| ![Star](https://img.shields.io/github/stars/JiuTian-VL/Optimus-3.svg?style=social&label=Star) <br> [**Optimus-3: Dual-Router Aligned Mixture-of-Experts Agent with Dual-Granularity Reasoning-Aware Policy Optimization**](https://arxiv.org/abs/2506.10357v2) <br> | arXiv (revised 2026) | 2025 | [GitHub](https://github.com/JiuTian-VL/Optimus-3) | [Demo](https://cybertronagent.github.io/Optimus-3.github.io/) |
| ![Star](https://img.shields.io/github/stars/CraftJarvis/OpenHA.svg?style=social&label=Star) <br> [**Training One Model to Master Cross-Level Agentic Actions via Reinforcement Learning**](https://arxiv.org/abs/2512.09706) <br> | CVPR | 2026 | [CrossAgent](https://github.com/CraftJarvis/OpenHA/tree/main/CrossAgent) | - |

## Hierarchical Architecture

|  Title  |   Venue  |   Year   |   Code   |   Demo   |
|:--------|:--------:|:--------:|:--------:|:--------:|
| ![Star](https://img.shields.io/github/stars/facebookresearch/craftassist.svg?style=social&label=Star) <br> [**CraftAssist: A Framework for Dialogue-enabled Interactive Agents**](https://arxiv.org/abs/1907.08584) <br> | arXiv (technical report) | 2019 | [GitHub](https://github.com/facebookresearch/craftassist) | [Demo](https://github.com/facebookresearch/craftassist#readme) |
| ![Star](https://img.shields.io/github/stars/viniciusguigo/kairos_minerl_basalt.svg?style=social&label=Star) <br> [**Combining Learning from Human Feedback and Knowledge Engineering to Solve Hierarchical Tasks in Minecraft**](https://arxiv.org/abs/2112.03482) <br> | AAAI Spring Symposium MAKE | 2022 | [GitHub](https://github.com/viniciusguigo/kairos_minerl_basalt) | - |
| [**JueWu-MC: Playing Minecraft with Sample-efficient Hierarchical Reinforcement Learning**](https://arxiv.org/abs/2112.04907) <br> | IJCAI | 2022 | - | - |
| [**SEIHAI: A Sample-Efficient Hierarchical AI for the MineRL Competition**](https://arxiv.org/abs/2111.08857) <br> | DAI 2021 (LNCS) | 2022 | - | - |
| ![Star](https://img.shields.io/github/stars/CraftJarvis/MC-Planner.svg?style=social&label=Star) <br> [**Describe, Explain, Plan and Select: Interactive Planning with LLMs Enables Open-World Multi-Task Agents**](https://proceedings.neurips.cc/paper_files/paper/2023/hash/6b8dfb8c0c12e6fafc6c256cb08a5ca7-Abstract-Conference.html) <br> [Preprint](https://arxiv.org/abs/2302.01560) | NeurIPS | 2023 | [GitHub](https://github.com/CraftJarvis/MC-Planner) | [Demo](https://github.com/CraftJarvis/MC-Planner#readme) |
| ![Star](https://img.shields.io/github/stars/zhoubohan0/STG-Transformer.svg?style=social&label=Star) <br> [**Learning from Visual Observation via Offline Pretrained State-to-Go Transformer**](https://arxiv.org/abs/2306.12860) <br> | NeurIPS | 2023 | [GitHub](https://github.com/zhoubohan0/STG-Transformer) | [Demo](https://sites.google.com/view/stgtransformer) |
| ![Star](https://img.shields.io/github/stars/PKU-RL/Plan4MC.svg?style=social&label=Star) <br> [**Skill Reinforcement Learning and Planning for Open-World Long-Horizon Tasks**](https://arxiv.org/abs/2303.16563) <br> | NeurIPS FMDM Workshop | 2023 | [GitHub](https://github.com/PKU-RL/Plan4MC) | [Demo](https://sites.google.com/view/plan4mc) |
| ![Star](https://img.shields.io/github/stars/PKU-RL/LLaMA-Rider.svg?style=social&label=Star) <br> [**LLaMA-Rider: Spurring Large Language Models to Explore the Open World**](https://arxiv.org/abs/2310.08922) <br> | Findings of NAACL | 2024 | [GitHub](https://github.com/PKU-RL/LLaMA-Rider) | - |
| ![Star](https://img.shields.io/github/stars/IranQin/MP5.svg?style=social&label=Star) <br> [**MP5: A Multi-modal Open-ended Embodied System in Minecraft via Active Perception**](https://arxiv.org/abs/2312.07472) <br> | CVPR | 2024 | [GitHub](https://github.com/IranQin/MP5) | [Demo](https://iranqin.github.io/MP5.github.io/) |
| [**OmniJARVIS: Unified Vision-Language-Action Tokenization Enables Open-World Instruction Following Agents**](https://arxiv.org/abs/2407.00114) <br> | NeurIPS | 2024 | - | [Demo](https://omnijarvis.github.io/) |
| ![Star](https://img.shields.io/github/stars/iLearn-Lab/NeurIPS24-Optimus-1.svg?style=social&label=Star) <br> [**Optimus-1: Hybrid Multimodal Memory Empowered Agents Excel in Long-Horizon Tasks**](https://arxiv.org/abs/2408.03615) <br> | NeurIPS | 2024 | [GitHub](https://github.com/iLearn-Lab/NeurIPS24-Optimus-1) | [Demo](https://cybertronagent.github.io/Optimus-1.github.io/) |
| [**Steve-Eye: Equipping LLM-based Embodied Agents with Visual Perception in Open Worlds**](https://arxiv.org/abs/2310.13255) <br> | ICLR | 2024 | - | [Demo](https://sites.google.com/view/steve-eye) |
| ![Star](https://img.shields.io/github/stars/OpenCausaLab/ADAM.svg?style=social&label=Star) <br> [**ADAM: An Embodied Causal Agent in Open-World Environments**](https://arxiv.org/abs/2410.22194) <br> | ICLR | 2025 | [GitHub](https://github.com/OpenCausaLab/ADAM) | [Project](https://opencausalab.github.io/ADAM/) |
| ![Star](https://img.shields.io/github/stars/SCUNLP/BAR.svg?style=social&label=Star) <br> [**BAR: A Backward Reasoning based Agent for Complex Minecraft Tasks**](https://aclanthology.org/2025.findings-acl.318/) <br> | Findings of ACL | 2025 | [GitHub](https://github.com/SCUNLP/BAR) | - |
| ![Star](https://img.shields.io/github/stars/CraftJarvis/JARVIS-1.svg?style=social&label=Star) <br> [**JARVIS-1: Open-World Multi-Task Agents With Memory-Augmented Multimodal Language Models**](https://arxiv.org/abs/2311.05997) <br> | IEEE TPAMI | 2025 | [GitHub](https://github.com/CraftJarvis/JARVIS-1) | [Demo](https://craftjarvis.github.io/JARVIS-1/) |
| [**M2PA: A Multi-Memory Planning Agent for Open Worlds Inspired by Cognitive Theory**](https://aclanthology.org/2025.findings-acl.1191/) <br> | Findings of ACL | 2025 | - | - |
| [**Metagent-P: A Neuro-Symbolic Planning Agent with Metacognition for Open Worlds**](https://aclanthology.org/2025.findings-acl.1169/) <br> | Findings of ACL | 2025 | - | - |
| [**MrSteve: Instruction-Following Agents in Minecraft with What-Where-When Memory**](https://arxiv.org/abs/2411.06736) <br> | ICLR | 2025 | - | [Demo](https://sites.google.com/view/mr-steve) |
| [**Optimus-2: Multimodal Minecraft Agent with Goal-Observation-Action Conditioned Policy**](https://arxiv.org/abs/2502.19902) <br> | CVPR | 2025 | - | [Demo](https://cybertronagent.github.io/Optimus-2.github.io/) |
| ![Star](https://img.shields.io/github/stars/CraftJarvis/ROCKET-1.svg?style=social&label=Star) <br> [**ROCKET-1: Mastering Open-World Interaction with Visual-Temporal Context Prompting**](https://arxiv.org/abs/2410.17856) <br> | CVPR | 2025 | [GitHub](https://github.com/CraftJarvis/ROCKET-1) | [Demo](https://craftjarvis.github.io/ROCKET-1/) |
| [**VistaWise: Building Cost-Effective Agent with Cross-Modal Knowledge Graph for Minecraft**](https://arxiv.org/abs/2508.18722) <br> | EMNLP | 2025 | - | - |
| ![Star](https://img.shields.io/github/stars/ml-postech/XENON.svg?style=social&label=Star) <br> [**Experience-based Knowledge Correction for Robust Planning in Minecraft**](https://arxiv.org/abs/2505.24157) <br> | ICLR | 2026 | [GitHub](https://github.com/ml-postech/XENON) | - |
| ![Star](https://img.shields.io/github/stars/CatworldLee/Echo.svg?style=social&label=Star) <br> [**Experience Transfer for Multimodal LLM Agents in Minecraft Game**](https://arxiv.org/abs/2604.05533) <br> | CVPR | 2026 | [GitHub](https://github.com/CatworldLee/Echo) | - |
| ![Star](https://img.shields.io/github/stars/CraftJarvis/OpenHA.svg?style=social&label=Star) <br> [**OpenHA: A Series of Open-Source Hierarchical Agentic Models in Minecraft**](https://arxiv.org/abs/2509.13347) <br> | ICML | 2026 | [GitHub](https://github.com/CraftJarvis/OpenHA) | - |
| ![Star](https://img.shields.io/github/stars/labixiaoQ/WISE.svg?style=social&label=Star) <br> [**WISE: A Long-Horizon Agent in Minecraft with Why-Which Reasoning**](https://arxiv.org/abs/2606.12852) <br> | TMLR | 2026 | [GitHub](https://github.com/labixiaoQ/WISE) | - |

## Code-based Agent

|  Title  |   Venue  |   Year   |   Code   |   Demo   |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**Ghost in the Minecraft: Generally Capable Agents for Open-World Environments via Large Language Models with Text-based Knowledge and Memory**](https://arxiv.org/abs/2305.17144) <br> | arXiv | 2023 | - | [Demo](https://github.com/OpenGVLab/GITM#readme) |
| ![Star](https://img.shields.io/github/stars/OpenBMB/AgentVerse.svg?style=social&label=Star) <br> [**AgentVerse: Facilitating Multi-Agent Collaboration and Exploring Emergent Behaviors**](https://arxiv.org/abs/2308.10848) <br> | ICLR | 2024 | [Minecraft branch](https://github.com/OpenBMB/AgentVerse/tree/minecraft) | - |
| [**Auto MC-Reward: Automated Dense Reward Design with Large Language Models for Minecraft**](https://arxiv.org/abs/2312.09238) <br> | CVPR | 2024 | - | [Project](https://yangxue.site/auto_mc-reward) |
| [**Luban: Building Open-Ended Creative Agents via Autonomous Embodied Verification**](https://arxiv.org/abs/2405.15414) <br> | arXiv | 2024 | - | [Project](https://luban-paper.github.io/) |
| ![Star](https://img.shields.io/github/stars/JIA-Lab-research/RL-GPT.svg?style=social&label=Star) <br> [**RL-GPT: Integrating Reinforcement Learning and Code-as-policy**](https://arxiv.org/abs/2402.19299) <br> | NeurIPS | 2024 | [RL training](https://github.com/JIA-Lab-research/RL-GPT) | - |
| ![Star](https://img.shields.io/github/stars/wenhaochai/STEVE.svg?style=social&label=Star) <br> [**See and Think: Embodied Agent in Virtual Environment**](https://arxiv.org/abs/2311.15209) <br> | ECCV | 2024 | [code-v0](https://github.com/wenhaochai/STEVE/tree/code-v0) | [Project](https://github.com/wenhaochai/STEVE#readme) |
| ![Star](https://img.shields.io/github/stars/MineDojo/Voyager.svg?style=social&label=Star) <br> [**Voyager: An Open-Ended Embodied Agent with Large Language Models**](https://arxiv.org/abs/2305.16291) <br> | TMLR | 2024 | [GitHub](https://github.com/MineDojo/Voyager) | [Demo](https://voyager.minedojo.org/) |
| [**WALL-E: World Alignment by Rule Learning Improves World Model-based LLM Agents**](https://arxiv.org/abs/2410.07484v2) <br> | arXiv (MineDojo version) | 2024 | - | - |
| [**CausalMACE: Causality Empowered Multi-Agents in Minecraft Cooperative Tasks**](https://arxiv.org/abs/2508.18797) <br> | Findings of EMNLP | 2025 | - | - |
| ![Star](https://img.shields.io/github/stars/PKU-RL/Creative-Agents.svg?style=social&label=Star) <br> [**Creative Agents: Empowering Agents with Imagination for Creative Tasks**](https://arxiv.org/abs/2312.02519) <br> | UAI | 2025 | [GitHub](https://github.com/PKU-RL/Creative-Agents) | [Demo](https://sites.google.com/view/creative-agents) |
| [**LARM: Large Auto-Regressive Model for Long-Horizon Embodied Intelligence**](https://arxiv.org/abs/2405.17424) <br> | ICML | 2025 | - | [Demo](https://lizhuoling.github.io/LARM_webpage/) |
| ![Star](https://img.shields.io/github/stars/zju-vipa/Odyssey.svg?style=social&label=Star) <br> [**Odyssey: Empowering Minecraft Agents with Open-World Skills**](https://arxiv.org/abs/2407.15325) <br> | IJCAI | 2025 | [GitHub](https://github.com/zju-vipa/Odyssey) | - |
| [**A team of Gemini 4 Argon agents beats Minecraft**](https://arxiv.org/abs/2610.22319) <br> | arXiv (Google DeepMind technical report) | 2026 | - | - |

## Multi-Agent Collaboration

|  Title  |   Venue  |   Year   |   Code   |   Demo   |
|:--------|:--------:|:--------:|:--------:|:--------:|
| [**HogRider: Champion Agent of Microsoft Malmo Collaborative AI Challenge**](https://ojs.aaai.org/index.php/AAAI/article/view/11581) <br> | AAAI | 2018 | - | - |
| ![Star](https://img.shields.io/github/stars/facebookresearch/craftassist.svg?style=social&label=Star) <br> [**CraftAssist Instruction Parsing: Semantic Parsing for a Voxel-World Assistant**](https://aclanthology.org/2020.acl-main.427/) <br> [Preprint](https://arxiv.org/abs/1905.01978) | ACL | 2020 | [CraftAssist](https://github.com/facebookresearch/craftassist) | - |
| ![Star](https://img.shields.io/github/stars/prashant-jayan21/minecraft-bap-models.svg?style=social&label=Star) <br> [**Learning to execute instructions in a Minecraft dialogue**](https://aclanthology.org/2020.acl-main.232/) <br> | ACL | 2020 | [GitHub](https://github.com/prashant-jayan21/minecraft-bap-models) | - |
| ![Star](https://img.shields.io/github/stars/ShiZhengyan/LearnToAsk.svg?style=social&label=Star) <br> [**Learning to Execute Actions or Ask Clarification Questions**](https://arxiv.org/abs/2204.08373) <br> | Findings of NAACL | 2022 | [GitHub](https://github.com/ShiZhengyan/LearnToAsk) | - |
| ![Star](https://img.shields.io/github/stars/naszka/uncertain_builder.svg?style=social&label=Star) <br> [**Aligning Predictive Uncertainty with Clarification Questions in Grounded Dialog**](https://aclanthology.org/2023.findings-emnlp.999/) <br> | Findings of EMNLP | 2023 | [Data](https://github.com/naszka/uncertain_builder) | - |
| [**Artificial Social Intelligence in Action: Lessons Learned from Human-Agent Hybrid Search and Rescue**](https://ahfediscoveries.org/openaccess-publications/article/978-1-958651-89-6/978-1-958651-89-6_16) <br> | AHFE | 2023 | - | - |
| [**Modeling Collaborative Dialogue in Minecraft with Action-Utterance Model**](https://aclanthology.org/2023.ijcnlp-srw.10/) <br> | IJCNLP-AACL Student Research Workshop | 2023 | - | - |
| ![Star](https://img.shields.io/github/stars/sled-group/collab-plan-acquisition.svg?style=social&label=Star) <br> [**Towards Collaborative Plan Acquisition through Theory of Mind Modeling in Situated Dialogue**](https://arxiv.org/abs/2305.11271) <br> | IJCAI | 2023 | [GitHub](https://github.com/sled-group/collab-plan-acquisition) | - |
| [**When and What to Ask Through World States and Text Instructions: IGLU NLP Challenge Solution**](https://arxiv.org/abs/2305.05754) <br> | arXiv (IGLU 2022 competition report) | 2023 | - | - |
| [**Individual and team profiling to support theory of mind in artificial social intelligence**](https://www.nature.com/articles/s41598-024-63122-8) <br> | Scientific Reports | 2024 | - | - |
| [**Limits of Theory of Mind Modelling in Dialogue-Based Collaborative Plan Acquisition**](https://arxiv.org/abs/2405.12621) <br> | ACL | 2024 | - | - |
| [**S-Agents: Self-organizing Agents in Open-ended Environments**](https://arxiv.org/abs/2402.04578) <br> | ICLR LLM Agents Workshop | 2024 | - | [Project](https://github.com/LogosIntelligenceLab/S-Agents) |
| ![Star](https://img.shields.io/github/stars/mindcraft-bots/mindcraft.svg?style=social&label=Star) <br> [**Collaborating Action by Action: A Multi-agent LLM Framework for Embodied Reasoning**](https://arxiv.org/abs/2504.17950) <br> | arXiv (revised version at NeurIPS 2025 LAW Workshop) | 2025 | [MINDcraft](https://github.com/mindcraft-bots/mindcraft) | [Demo](https://mindcraft-minecollab.github.io/) |
| [**CraftUtopia: A LLM-based Multi-Agent System for Collaborative Construction in Minecraft**](https://doi.org/10.65109/PUIJ7087) <br> | AAMAS Demonstrations | 2026 | - | [Demo](https://github.com/craftutopia-demo/CraftUtopia#demo-video) |
| [**Gated Coordination for Efficient Multi-Agent Collaboration in Minecraft Game**](https://arxiv.org/abs/2604.18975) <br> | ACM Multimedia | 2026 | - | - |
| ![Star](https://img.shields.io/github/stars/JulianZJN/GenCoord.svg?style=social&label=Star) <br> [**GenCoord: Executable Commitments for Embodied LLM Agents under Private Information**](https://arxiv.org/abs/2608.22055v3) <br> | arXiv | 2026 | [Data and appendix](https://github.com/JulianZJN/GenCoord) | - |
| ![Star](https://img.shields.io/github/stars/zju-vipa/Odyssey.svg?style=social&label=Star) <br> [**Parallelized Planning-Acting for Multi-Agent LLM Systems in Minecraft**](https://doi.org/10.65109/EXAJ9853) <br> [Preprint](https://arxiv.org/abs/2503.03505) | AAMAS | 2026 | [Multi-Agent](https://github.com/zju-vipa/Odyssey/tree/master/Multi-Agent) | [Demo](https://github.com/zju-vipa/Odyssey/tree/master/Multi-Agent#demo) |

## Social Simulation

|  Title  |   Venue  |   Year   |   Code   |   Demo   |
|:--------|:--------:|:--------:|:--------:|:--------:|
| ![Star](https://img.shields.io/github/stars/JulianYocum/Voyager-Contracts.svg?style=social&label=Star) <br> [**Mitigating Generative Agent Social Dilemmas**](https://aima.cs.berkeley.edu/~russell/papers/russell-neurips23ws-llm-contracts.pdf) <br> | NeurIPS FMDM Workshop | 2023 | [GitHub](https://github.com/JulianYocum/Voyager-Contracts) | [Project](https://social-dilemmas.github.io/) |
| ![Star](https://img.shields.io/github/stars/cocacola-lab/MineLand.svg?style=social&label=Star) <br> [**MineLand: Simulating Large-Scale Multi-Agent Interactions with Limited Multimodal Senses and Physical Needs**](https://arxiv.org/abs/2403.19267) <br> | arXiv | 2024 | [GitHub](https://github.com/cocacola-lab/MineLand) | - |
| [**Project Sid: Many-agent simulations toward AI civilization**](https://arxiv.org/abs/2411.00114) <br> | arXiv (Altera technical report) | 2024 | - | [Demo](https://github.com/altera-al/project-sid) |
| [**MindForge: Empowering Embodied Agents with Theory of Mind for Lifelong Cultural Learning**](https://arxiv.org/abs/2411.12977v6) <br> | NeurIPS | 2025 | [Code ZIP](https://proceedings.nips.cc/paper_files/paper/2025/file/f82cb74b5d40004cb96d1426fc12fccf-Supplemental-Conference.zip) | - |

**Project report** · [Agents in Games](https://labs.ycombinator.com/projects/games/) (YC Labs and Olam Labs, 2026) documents the Civ50 experiment. The [Minecraft agent harness](https://github.com/yc-software/minecraft-agent-harness) is available separately. This web report is outside the paper count.

---

# Benchmark

|  Title  |   Venue  |   Year   |   Code   |   Demo   |
|:--------|:--------:|:--------:|:--------:|:--------:|
| ![Star](https://img.shields.io/github/stars/microsoft/malmo.svg?style=social&label=Star) <br> [**The Malmo Platform for Artificial Intelligence Experimentation**](https://ijcai.org/proceedings/2016/0643.pdf) <br> | IJCAI Demonstrations | 2016 | [GitHub](https://github.com/microsoft/malmo) | [Demo](https://www.microsoft.com/en-us/research/project/project-malmo/) |
| ![Star](https://img.shields.io/github/stars/prashant-jayan21/minecraft-dialogue-models.svg?style=social&label=Star) <br> [**Collaborative Dialogue in Minecraft**](https://aclanthology.org/P19-1537/) <br> | ACL | 2019 | [GitHub](https://github.com/prashant-jayan21/minecraft-dialogue-models) | - |
| ![Star](https://img.shields.io/github/stars/minerllabs/minerl.svg?style=social&label=Star) <br> [**MineRL: A Large-Scale Dataset of Minecraft Demonstrations**](https://arxiv.org/abs/1907.13440) <br> | IJCAI | 2019 | [Environment](https://github.com/minerllabs/minerl) | - |
| ![Star](https://img.shields.io/github/stars/minerllabs/minerl.svg?style=social&label=Star) <br> [**The MineRL 2019 Competition on Sample Efficient Reinforcement Learning using Human Priors**](https://arxiv.org/abs/1904.10079) <br> | NeurIPS 2019 Competition proposal | 2019 | [Environment](https://github.com/minerllabs/minerl) | - |
| ![Star](https://img.shields.io/github/stars/crowdAI/marlo-single-agent-starter-kit.svg?style=social&label=Star) <br> [**The Multi-Agent Reinforcement Learning in MalmÖ (MARLÖ) Competition**](https://arxiv.org/abs/1901.08129) <br> | arXiv (MARLÖ 2018 competition proposal) | 2019 | [Starter kit](https://github.com/crowdAI/marlo-single-agent-starter-kit) | - |
| ![Star](https://img.shields.io/github/stars/minerllabs/minerl.svg?style=social&label=Star) <br> [**Retrospective Analysis of the 2019 MineRL Competition on Sample Efficient Reinforcement Learning**](https://arxiv.org/abs/2003.05012) <br> | NeurIPS 2019 Competition & Demonstration Track (PMLR 123) | 2020 | [v0.3.7](https://github.com/minerllabs/minerl/tree/pypi_0.3.7) | - |
| ![Star](https://img.shields.io/github/stars/sled-group/MindCraft.svg?style=social&label=Star) <br> [**MindCraft: Theory of Mind Modeling for Situated Dialogue in Collaborative Tasks**](https://arxiv.org/abs/2109.06275) <br> | EMNLP | 2021 | [GitHub](https://github.com/sled-group/MindCraft) | - |
| ![Star](https://img.shields.io/github/stars/iglu-contest/iglu.svg?style=social&label=Star) <br> [**NeurIPS 2021 Competition IGLU: Interactive Grounded Language Understanding in a Collaborative Environment**](https://arxiv.org/abs/2110.06536) <br> | NeurIPS 2021 Competition proposal | 2021 | [Environment](https://github.com/iglu-contest/iglu) | [Contest](https://iglu-contest.github.io/) |
| ![Star](https://img.shields.io/github/stars/minerllabs/minerl.svg?style=social&label=Star) <br> [**The MineRL 2020 Competition on Sample Efficient Reinforcement Learning using Human Priors**](https://arxiv.org/abs/2101.11071) <br> | arXiv (NeurIPS 2020 competition design) | 2021 | [Environment](https://github.com/minerllabs/minerl) | - |
| ![Star](https://img.shields.io/github/stars/minerllabs/minerl.svg?style=social&label=Star) <br> [**The MineRL BASALT Competition on Learning from Human Feedback**](https://arxiv.org/abs/2107.01969) <br> | NeurIPS 2021 Competition proposal | 2021 | [Environment](https://github.com/minerllabs/minerl) | - |
| [**Towards robust and domain agnostic reinforcement learning competitions: MineRL 2020**](https://proceedings.mlr.press/v133/guss21a.html) <br> | NeurIPS 2020 Competition & Demonstration Track (PMLR 133) | 2021 | - | - |
| [**Analysis of Dialogue in Human-Human Collaboration in Minecraft**](https://aclanthology.org/2022.lrec-1.431/) <br> | LREC | 2022 | - | - |
| ![Star](https://img.shields.io/github/stars/iglu-contest/iglu-data-collection-tool.svg?style=social&label=Star) <br> [**Collecting Interactive Multi-modal Datasets for Grounded Language Understanding**](https://arxiv.org/abs/2211.06552) <br> | NeurIPS InterNLP Workshop | 2022 | [GitHub](https://github.com/iglu-contest/iglu-data-collection-tool) | [Demo](https://github.com/iglu-contest/iglu-data-collection-tool/blob/main/resources/imgs/voxelwrold_building_dialog.gif) |
| ![Star](https://img.shields.io/github/stars/iglu-contest/gridworld.svg?style=social&label=Star) <br> [**IGLU 2022: Interactive Grounded Language Understanding in a Collaborative Environment at NeurIPS 2022**](https://arxiv.org/abs/2205.13771) <br> | NeurIPS 2022 Competition proposal | 2022 | [Gridworld](https://github.com/iglu-contest/gridworld) | [Contest](https://iglu-contest.github.io/) |
| ![Star](https://img.shields.io/github/stars/iglu-contest/iglu.svg?style=social&label=Star) <br> [**Interactive Grounded Language Understanding in a Collaborative Environment: IGLU 2021**](https://arxiv.org/abs/2205.02388) <br> | NeurIPS 2021 Competitions & Demonstrations (PMLR 176) | 2022 | [Environment](https://github.com/iglu-contest/iglu) | [Contest](https://iglu-contest.github.io/) |
| [**MineRL Diamond 2021 Competition: Overview, Results, and Lessons Learned**](https://arxiv.org/abs/2202.10583) <br> | NeurIPS 2021 Competitions & Demonstrations (PMLR 176) | 2022 | - | - |
| ![Star](https://img.shields.io/github/stars/minerllabs/basalt-benchmark.svg?style=social&label=Star) <br> [**Retrospective on the 2021 MineRL BASALT Competition on Learning from Human Feedback**](https://proceedings.mlr.press/v176/shah22a.html) <br> [Preprint](https://arxiv.org/abs/2204.07123) | NeurIPS 2021 Competitions & Demonstrations (PMLR 176) | 2022 | [Benchmark](https://github.com/minerllabs/basalt-benchmark) | - |
| ![Star](https://img.shields.io/github/stars/minerllabs/basalt-benchmark.svg?style=social&label=Star) <br> [**BEDD: The MineRL BASALT Evaluation and Demonstrations Dataset for Training and Benchmarking Agents that Solve Fuzzy Tasks**](https://arxiv.org/abs/2312.02405) <br> | NeurIPS Datasets and Benchmarks | 2023 | [Benchmark](https://github.com/minerllabs/basalt-benchmark) | - |
| ![Star](https://img.shields.io/github/stars/iglu-contest/gridworld.svg?style=social&label=Star) <br> [**Interactive Grounded Language Understanding in a Collaborative Environment: Retrospective on Iglu 2022 Competition**](https://proceedings.mlr.press/v220/kiseleva23a.html) <br> | NeurIPS 2022 Competitions (PMLR 220) | 2023 | [Gridworld](https://github.com/iglu-contest/gridworld) | [Contest](https://iglu-contest.github.io/) |
| ![Star](https://img.shields.io/github/stars/tufts-ai-robotics-group/polycraft-novelty-detection.svg?style=social&label=Star) <br> [**NovelCraft: A Dataset for Novelty Detection and Discovery in Open Worlds**](https://arxiv.org/abs/2206.11736) <br> | TMLR | 2023 | [GitHub](https://github.com/tufts-ai-robotics-group/polycraft-novelty-detection) | - |
| ![Star](https://img.shields.io/github/stars/PolycraftWorld/PAL.svg?style=social&label=Star) <br> [**Polycraft World AI Lab (PAL): An Extensible Platform for Evaluating Artificial Intelligence Agents**](https://arxiv.org/abs/2301.11891) <br> | arXiv | 2023 | [GitHub](https://github.com/PolycraftWorld/PAL) | - |
| ![Star](https://img.shields.io/github/stars/ml4ai/tomcat.svg?style=social&label=Star) <br> [**The ToMCAT Dataset**](https://proceedings.neurips.cc/paper_files/paper/2023/hash/803d8d4b4a549d0d062fc704f8659ce3-Abstract-Datasets_and_Benchmarks.html) <br> | NeurIPS Datasets and Benchmarks | 2023 | [GitHub](https://github.com/ml4ai/tomcat) | - |
| [**Towards Solving Fuzzy Tasks with Human Feedback: A Retrospective of the MineRL BASALT 2022 Competition**](https://arxiv.org/abs/2303.13512) <br> | NeurIPS 2022 Competitions (PMLR 220) | 2023 | - | - |
| ![Star](https://img.shields.io/github/stars/salavi/MCPDial-A-Minecraft-Persona-driven-Dialogue-Dataset.svg?style=social&label=Star) <br> [**MCPDial: A Minecraft Persona-driven Dialogue Dataset**](https://arxiv.org/abs/2410.21627) <br> | arXiv | 2024 | [Data and prompts](https://github.com/salavi/MCPDial-A-Minecraft-Persona-driven-Dialogue-Dataset) | - |
| ![Star](https://img.shields.io/github/stars/IretonLiu/mine-pddl.svg?style=social&label=Star) <br> [**MinePlanner: A Benchmark for Long-Horizon Planning in Large Minecraft Worlds**](https://arxiv.org/abs/2312.12891) <br> | ICAPS WIPC Workshop | 2024 | [GitHub](https://github.com/IretonLiu/mine-pddl) | - |
| ![Star](https://img.shields.io/github/stars/CraftJarvis/MineStudio.svg?style=social&label=Star) <br> [**MineStudio: A Streamlined Package for Minecraft AI Agent Development**](https://arxiv.org/abs/2412.18293) <br> | arXiv (software report) | 2024 | [GitHub](https://github.com/CraftJarvis/MineStudio) | [Docs](https://craftjarvis.github.io/MineStudio/) |
| ![Star](https://img.shields.io/github/stars/iLearn-Lab/NeurIPS24-Optimus-1.svg?style=social&label=Star) <br> [**Optimus-1: Hybrid Multimodal Memory Empowered Agents Excel in Long-Horizon Tasks**](https://arxiv.org/abs/2408.03615) <br> | NeurIPS | 2024 | [GitHub](https://github.com/iLearn-Lab/NeurIPS24-Optimus-1) | [Demo](https://cybertronagent.github.io/Optimus-1.github.io/) |
| ![Star](https://img.shields.io/github/stars/microsoft/SmartPlay.svg?style=social&label=Star) <br> [**SmartPlay: A Benchmark for LLMs as Intelligent Agents**](https://arxiv.org/abs/2310.01557) <br> | ICLR | 2024 | [GitHub](https://github.com/microsoft/SmartPlay) | - |
| ![Star](https://img.shields.io/github/stars/teamcraft-bench/teamcraft.svg?style=social&label=Star) <br> [**TeamCraft: A Benchmark for Multi-Modal Multi-Agent Systems in Minecraft**](https://arxiv.org/abs/2412.05255) <br> | arXiv | 2024 | [GitHub](https://github.com/teamcraft-bench/teamcraft) | [Demo](https://teamcraft-bench.github.io/) |
| [**VillagerAgent: A Graph-Based Multi-Agent Framework for Coordinating Complex Task Dependencies in Minecraft**](https://arxiv.org/abs/2406.05720) <br> | Findings of ACL | 2024 | [GitHub](https://github.com/cnsdqd-dyb/VillagerAgent-Minecraft-multiagent-framework) | - |
| ![Star](https://img.shields.io/github/stars/sagara-r/BeliefNest.svg?style=social&label=Star) <br> [**BeliefNest: A Joint Action Simulator for Embodied Agents with Theory of Mind**](https://arxiv.org/abs/2505.12321) <br> | arXiv | 2025 | [GitHub](https://github.com/sagara-r/BeliefNest) | - |
| [**Investigating Feasibility of Large Language Model Agent Collaboration in Minecraft and Comparison with Human-Human Collaboration**](https://aclanthology.org/2025.ijcnlp-long.73/) <br> | IJCNLP-AACL | 2025 | - | - |
| ![Star](https://img.shields.io/github/stars/CraftJarvis/MCU.svg?style=social&label=Star) <br> [**MCU: An Evaluation Framework for Open-Ended Game Agents**](https://arxiv.org/abs/2310.08367) <br> | ICML | 2025 | [MCU-turbo](https://github.com/CraftJarvis/MCU) | [Demo](https://craftjarvis.github.io/MCU/) |
| ![Star](https://img.shields.io/github/stars/MineAnyBuild/MineAnyBuild.svg?style=social&label=Star) <br> [**MineAnyBuild: Benchmarking Spatial Planning for Open-world AI Agents**](https://arxiv.org/abs/2505.20148) <br> | NeurIPS Datasets and Benchmarks | 2025 | [GitHub](https://github.com/MineAnyBuild/MineAnyBuild) | [Project](https://mineanybuild.github.io/) |
| ![Star](https://img.shields.io/github/stars/microsoft/mineworld.svg?style=social&label=Star) <br> [**MineWorld: a Real-Time and Open-Source Interactive World Model on Minecraft**](https://arxiv.org/abs/2504.08388) <br> | arXiv (technical report) | 2025 | [GitHub](https://github.com/microsoft/mineworld) | [Local demo](https://github.com/microsoft/mineworld#run-web-demo) |
| ![Star](https://img.shields.io/github/stars/ulab-uiuc/MARBLE.svg?style=social&label=Star) <br> [**MultiAgentBench: Evaluating the Collaboration and Competition of LLM agents**](https://arxiv.org/abs/2503.01935) <br> | ACL | 2025 | [GitHub](https://github.com/ulab-uiuc/MARBLE) | - |
| ![Star](https://img.shields.io/github/stars/JiuTian-VL/Optimus-3.svg?style=social&label=Star) <br> [**Optimus-3: Dual-Router Aligned Mixture-of-Experts Agent with Dual-Granularity Reasoning-Aware Policy Optimization**](https://arxiv.org/abs/2506.10357v2) <br> | arXiv (revised 2026) | 2025 | [GitHub](https://github.com/JiuTian-VL/Optimus-3) | [Demo](https://cybertronagent.github.io/Optimus-3.github.io/) |
| ![Star](https://img.shields.io/github/stars/aialt/PillagerBench.svg?style=social&label=Star) <br> [**PillagerBench: Benchmarking LLM-Based Agents in Competitive Minecraft Team Environments**](https://arxiv.org/abs/2509.06235) <br> | IEEE CoG | 2025 | [GitHub](https://github.com/aialt/PillagerBench) | - |
| ![Star](https://img.shields.io/github/stars/plai-group/PLAICraft_public.svg?style=social&label=Star) <br> [**PLAICraft: Large-Scale Time-Aligned Vision-Speech-Action Dataset for Embodied AI**](https://arxiv.org/abs/2505.12707v3) <br> | arXiv (revised 2026) | 2025 | [Data loader](https://github.com/plai-group/PLAICraft_public) | - |
| ![Star](https://img.shields.io/github/stars/XianzheFan/SoMi-ToM.svg?style=social&label=Star) <br> [**SoMi-ToM: Evaluating Multi-Perspective Theory of Mind in Embodied Social Interactions**](https://arxiv.org/abs/2506.23046) <br> | NeurIPS Datasets and Benchmarks | 2025 | [Environment](https://github.com/XianzheFan/SoMi-ToM) | - |
| ![Star](https://img.shields.io/github/stars/AllenReder/EviCraft.svg?style=social&label=Star) <br> [**EviCraft: Can Minecraft Agents Find What They Cannot See?**](https://arxiv.org/abs/2611.32765) <br> | arXiv | 2026 | [GitHub](https://github.com/AllenReder/EviCraft) | - |
| ![Star](https://img.shields.io/github/stars/TencentARC/GameHorizon.svg?style=social&label=Star) <br> [**GameHorizon Suite: Multi-Horizon Data and Evaluation in Gameplay**](https://arxiv.org/abs/2609.25001) <br> | arXiv | 2026 | [Toolkit](https://github.com/TencentARC/GameHorizon) | [Demo](https://gamehorizon-suite.github.io/) |
| ![Star](https://img.shields.io/github/stars/livecraft-benchmark/livecraft.svg?style=social&label=Star) <br> [**LiveCraft: Benchmarking Long-Horizon Visual Agents in Real-Time Open Worlds**](https://arxiv.org/abs/2611.40397) <br> | arXiv | 2026 | [GitHub](https://github.com/livecraft-benchmark/livecraft) | [Demo](https://github.com/livecraft-benchmark/livecraft#readme) |
| ![Star](https://img.shields.io/github/stars/xzw-ustc/mc-bench-open-source.svg?style=social&label=Star) <br> [**MC-EvoBench: Auditing Experience-Driven Self-Improvement in Minecraft Agents**](https://arxiv.org/abs/2610.13829) <br> | arXiv | 2026 | [GitHub](https://github.com/xzw-ustc/mc-bench-open-source) | - |
| ![Star](https://img.shields.io/github/stars/SewoongLee/mineCEraft.svg?style=social&label=Star) <br> [**MineCEraft: Evaluating Language Models as Construction Engineers in the World of Minecraft**](https://arxiv.org/abs/2608.28884) <br> | Findings of EMNLP | 2026 | [GitHub](https://github.com/SewoongLee/mineCEraft) | - |
| ![Star](https://img.shields.io/github/stars/meituan-longcat/MineExplorer.svg?style=social&label=Star) <br> [**MineExplorer: Evaluating Open-World Exploration of MLLM Agents in Minecraft**](https://arxiv.org/abs/2605.30931) <br> | EMNLP | 2026 | [GitHub](https://github.com/meituan-longcat/MineExplorer) | [Demo](https://github.com/meituan-longcat/MineExplorer#readme) |
| [**MineNPC-Task: Task Suite for Memory-Aware Minecraft Agents**](https://arxiv.org/abs/2601.05215) <br> | arXiv | 2026 | - | - |
| ![Star](https://img.shields.io/github/stars/hkust-nlp/MineOdyssey.svg?style=social&label=Star) <br> [**Mine Odyssey: Benchmarking Spatial Agentic Intelligence in the Wild**](https://arxiv.org/abs/2610.11328) <br> | arXiv | 2026 | [GitHub](https://github.com/hkust-nlp/MineOdyssey) | [Demo](https://mine-odyssey.github.io/) |
| [**MirrorCraft: Paired Evaluation under Hidden Rule Changes in Minecraft**](https://arxiv.org/abs/2607.29218) <br> | arXiv | 2026 | - | - |
| [**Multi-agent Framework for Time-Sensitive Complementary Collaboration in Minecraft**](https://arxiv.org/abs/2606.15684) <br> | arXiv | 2026 | - | - |


