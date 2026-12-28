## Hi, I’m Chen Yang — exploring embodied AI and physical AI.

### About Me

<a href="https://www.cqu.edu.cn/"><img src="https://img.shields.io/badge/Chongqing_University-005aa6?style=flat-square" alt="Chongqing University"></a>
<a href="https://github.com/yachyc?tab=repositories"><img src="https://badges.strrl.dev/repos/yachyc?style=flat-square&amp;logo=github" alt="Public repositories"></a>
<a href="https://github.com/yachyc?tab=repositories&amp;sort=stargazers"><img src="https://img.shields.io/github/stars/yachyc?affiliations=OWNER%2CCOLLABORATOR&amp;style=flat-square&amp;logo=github&amp;label=Total%20Stars&amp;color=E3B341" alt="Total GitHub stars"></a>
<a href="https://arxiv.org/abs/2606.29879"><img src="https://img.shields.io/badge/arXiv-2606.29879-b31b1b?logo=arxiv&amp;style=flat-square" alt="LWDrive on arXiv"></a>

I’m **Chen Yang (杨晨)**. I studied at **Chongqing University** as an undergraduate and stayed on for my master’s.

I’m currently interning at **NIO (蔚来汽车)**, where I help design the overall architecture of a foundation model for pretraining.

I’m interested in how **vision-language-action (VLA) models** help robots adapt to changing surroundings, and how **agent harnesses** enable general-purpose agents to use tools and recover from mistakes.

On the systems side, I’m interested in **training and inference infrastructure**, from writing GPU kernels with **CUDA and Triton** to running models on edge devices with limited memory and power.

### Selected Research

- **[LWDrive](https://github.com/yachyc/LWDrive)（AAAI2027）** · [Paper](https://arxiv.org/abs/2606.29879) · [Framework](https://github.com/yachyc/LWDrive/blob/main/assets/lwdrive_framework.png)<br>
  We use a world model to refine a vision-language model’s driving plan one layer at a time.
- **[ManeuverFlow](https://github.com/wyh-autonomy/maneuverflow)** · [Paper](https://arxiv.org/abs/2610.13409) · [Framework](https://github.com/wyh-autonomy/maneuverflow/blob/main/assets/maneuverflow_overview.png)<br>
  In this joint project, we generate possible driving trajectories and use predicted future scenes to evaluate and refine them.

### Current Interests

<img align="left" src="https://raw.githubusercontent.com/yachyc/yachyc/main/interests.svg" width="14" hspace="4" alt="">

- Vision-Language-Action (VLA) Models
- General-Purpose Agents and Agent Harnesses
- Physical AI and World Models
- Training and Inference Infrastructure
- On-Device AI and Edge Infrastructure

### Tech Stack

- **Model development** &nbsp;
  ![Python](https://img.shields.io/badge/-Python-333333?style=flat&logo=python)
  ![PyTorch](https://img.shields.io/badge/-PyTorch-333333?style=flat&logo=pytorch)
  ![Transformers](https://img.shields.io/badge/-Transformers-333333?style=flat&logo=huggingface)
- **Large-scale distributed training** &nbsp;
  [![verl](https://img.shields.io/badge/-verl-333333?style=flat)](https://github.com/verl-project/verl)
  [![Megatron-LM](https://img.shields.io/badge/-Megatron--LM-333333?style=flat&logo=nvidia&logoColor=76B900)](https://github.com/NVIDIA/Megatron-LM)
- **GPU programming** &nbsp;
  ![CUDA](https://img.shields.io/badge/-CUDA-333333?style=flat&logo=nvidia&logoColor=76B900)
  ![Triton](https://img.shields.io/badge/-Triton-333333?style=flat)
- **Autonomous driving** &nbsp;
  ![Qwen3-VL](https://img.shields.io/badge/-Qwen3--VL-333333?style=flat&logo=qwen)
  ![NAVSIM](https://img.shields.io/badge/-NAVSIM-333333?style=flat)
  &nbsp; World models and trajectory planning

### A Few Thoughts on the Future of AI Agents

I imagine that future AI products may evolve in two complementary forms, embodied agents and software agents, both built upon a shared foundation of general-purpose models, agent harnesses, tools, and skills. While companies continue to improve these general capabilities, embodied agents may leverage **personalized data generated through interactions with users and the physical environment** to continually update their memories, acquire new skills, develop tools, and adapt their own agent harnesses through on-device learning and exploration. Software agents may similarly evolve through digital interactions, accumulated experience, and personalized workflows. I find it particularly interesting that two agents sharing the same initial capabilities could gradually develop very different behaviors and expertise. Perhaps, as agents learn to improve their own learning mechanisms, this could be a small step toward **recursive self-improvement (RSI)**.
