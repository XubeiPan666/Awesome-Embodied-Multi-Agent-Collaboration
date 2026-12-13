

<h1 align="center">Awesome-Embodied-Multi-Agent-Collaboration</h1>
<p align="center">
    <b> Curated collection of papers and resources on Multi-Agent Collaboration.</b>
</p>


[![Awesome](https://awesome.re/badge.svg)](https://github.com/XubeiPan666/Awesome-Embodied-Multi-Agent-Collaboration)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
![Last Commit](https://img.shields.io/github/last-commit/XubeiPan666/Awesome-Embodied-Multi-Agent-Collaboration?color=green)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-red)
![GitHub Repo stars](https://img.shields.io/github/stars/XubeiPan666/Awesome-Embodied-Multi-Agent-Collaboration?style=social)


> 🧭 Exploring Embodied AI and Multi-Agent Collaboration? We hope this collection proves useful in your journey. If you'd like to support the project, feel free to ⭐️ the repo and share it with your peers. Contributions are warmly welcome!

---

## 🔥 News

> 📢 This list is **actively maintained**, and community contributions are always appreciated!  
> Feel free to [open a pull request](https://github.com/XubeiPan666/Awesome-Embodied-Multi-Agent-Collaboration/pulls) if you find any relevant papers.

- 🎉 `2026-05`: **Repository launched to curate a comprehensive list of Embodied Multi-Agent Collaboration.**

---
- [🌟 Introduction](#-introduction)
- [📜 Papers](#-papers)
  - [🤖 Robotic Foundation Models & VLA](#-robotic-foundation-models--vla)
  - [🤝 Multi-Agent Collaboration Frameworks](#-multi-agent-collaboration-frameworks)
  - [🎮 Multi-Agent Reinforcement Learning](#-multi-agent-reinforcement-learning)
  - [📋 Task Planning & Coordination](#-task-planning--coordination)
  - [🦾 Manipulation & Dexterity](#-manipulation--dexterity)
  - [🌍 World Models & Generation](#-world-models--generation)
  - [🧠 LLM & Transformer Architecture](#-llm--transformer-architecture)

---
## 🌟 Introduction
This repository offers a **comprehensive and up-to-date collection** of research papers on **Embodied Multi-Agent Collaboration**.

> As embodied agents are increasingly integrated into complex real-world applications, the synergy of Multi-Agent Collaboration becomes essential, enabling groups of robots to coordinate their actions and perceptions to achieve collective goals far beyond the capability of any individual agent.


Whether you're a researcher, developer, or enthusiast, this is your go-to hub for exploring Embodied Multi-Agent Collaboration.

---
## 📜 Papers

### 🤖 Robotic Foundation Models & VLA
1. **VLA-Fabric: Learning Interaction for Composable Multi-Arm VLA Agents.**  
   *Chenglong Zhang, Shuaijun Liu, Feiyang You, Shuyang Hao, Chengyu Wu, Ningxin Su.* [[abs](https://arxiv.org/abs/2610.23018)] [[project](https://nebulis-lab.com/VLA-Fabric/)], Arxiv 2026.10

2. **Arm-wise Compositional Generalization in Dual-Arm Vision-Language-Action Models.**  
   *Zaibin Zhang, Binghao Ran, Yuhan Wu, Zhongbo Zhang, Yifan Wang, Junwei Jiang, Junlan Xiao, Wangcheng Shi, Li Kang, Yiran Qin, Zhenfei Yin, Lijun Wang, Huchuan Lu.* [[abs](https://arxiv.org/abs/2610.06184)], Arxiv 2026.10

2. **MA-VLA: Multi-Arm Vision-Language-Action Model for Collaboration and Compositional Generalization.**  
   *Zaibin Zhang, Junlan Xiao, Zhongbo Zhang, Yifan Wang, Li Kang, Yiran Qin, Changxing Xia, Heng Zhou, Talas Fu, Enshen Zhou, Ruimao Zhang, Zhenfei Yin, Huchuan Lu, Lijun Wang.* [[abs](https://arxiv.org/abs/2608.25864)] [[code](https://github.com/zhangzaibin/future-robots)], ECCV 2026

2. **Prism-GRPO: Faster VLA Policy Optimization via Splitting Same-outcome Groups.**  
   *Zeyun Deng, Yuzhe Lu, Yawei Wang, Linbo Liu, Qing Ping, Han Ding, Guande Wu, Panpan Xu, Jun Huan.* [[abs](https://arxiv.org/abs/2608.17423)], Arxiv 2026.08

3. **Galaxea G0.5: One Autoregressive Stream for Robot Reasoning and Action.**  
   *Galaxea Team.* [[abs](https://arxiv.org/abs/2608.11739)] [[project](https://opengalaxea.github.io/G05/)] [[code](https://github.com/OpenGalaxea/GalaxeaVLA)], Arxiv 2026.08

4. **ActFovea: Runtime Safeguarding for VLA Policies via Spatiotemporal Visual-Action Consistency.**  
   *Wenda Yu, Tianshi Wang, Fengling Li, Xin Li, Jingjing Li, Lei Zhu.* [[abs](https://arxiv.org/abs/2607.29169)] [[code](https://github.com/SunnyYWD/ActFovea)], Arxiv 2026.07

5. **Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents.**  
   *Yixian Zhang, Huanming Zhang, Feng Gao, Xiao Li, Zhihao Liu, Chunyang Zhu, Jiaxing Qiu, Yuchen Yan, Jiyuan Liu, Wenhao Tang, Zhengru Fang, Yi Nie, Changxu Wei, Yu Wang, Wenbo Ding, Chao Yu.* [[abs](https://arxiv.org/abs/2607.08448)] [[project](https://harnessvla.github.io/)] [[code](https://github.com/RLinf/RPent)], Arxiv 2026.07

6. **Qwen-RobotManip Technical Report: Alignment Unlocks Scale for Robotic Manipulation Foundation Models.**  
   *Qwen Team.* [[abs](https://arxiv.org/abs/2606.17846)] [[project](https://qwen.ai/blog?id=qwen-robotmanip)] [[code](https://github.com/QwenLM/Qwen-RobotManip)], Arxiv 2026.06

7. **LIBERO-Safety: A Comprehensive Benchmark for Physical and Semantic Safety in Vision-Language-Action Models.**  
   *Rongxu Cui, Zongzheng Zhang, Jingrui Pang, Haohan Chi, Jinbang Guo, Saining Zhang, Shaoxuan Xie, Xin Jin, Yao Mu, Jiaolong Yang, Guocai Yao, Xianyuan Zhan, Ya-Qin Zhang, Hao Zhao.* [[abs](https://arxiv.org/abs/2606.23686)] [[project](https://libero-safety.github.io/)], ECCV 2026

8. **SafeDojo: Safe Reinforcement Learning for VLA via Interactive World Model.**  
   *Kai Tang, Peidong Jia, Zhong Chu, Jiajun Cao, Jixian Wu, Bohua Zhang, Rui Ma, Fangyuan Zhao, Sixiang Chen, Yichen Guo, Xiaowei Chi, Chun-Kai Fan, Kevin Zhang, Jinchang Xu, Fubing Yang, Weishi Mi, Xiaozhu Ju, Jian Tang, Shanghang Zhang.* [[abs](https://arxiv.org/abs/2606.20698)], CoRL 2026

9. **T-Rex: Tactile-Reactive Dexterous Manipulation.**  
   *Dantong Niu, Zhuoyang Liu, Zekai Wang, Boning Shao, Zhao-Heng Yin, Anirudh Pai, et al.* [[abs](https://arxiv.org/abs/2606.17055)] [[project](https://tactile-rex.github.io/)] [[code](https://github.com/ZhuoyangLiu2005/T-Rex)], Arxiv 2026.06

9. **What Matters in Orchestrating Robot Policies: A Systematic Study of Hierarchical VLA Agents.**  
   *Jiaheng Hu, Mohit Shridhar, Caden Lu, Dhruv Shah, Hao-Tien Lewis Chiang, Jie Tan, Annie Xie.* [[abs](https://arxiv.org/abs/2606.10267)] [[project](https://jiahenghu.github.io/hi-vla)], Arxiv 2026.06

10. **Your Model Already Knows: Attention-Guided Safety Filter for Vision-Language-Action Models.**  
   *Seongbin Park, Fan Zhang, Baharan Mirzasoleiman, Shahriar Talebi, Nader Sehatbakhsh.* [[abs](https://arxiv.org/abs/2606.09749)], Arxiv 2026.06

11. **π0.7: a Steerable Generalist Robotic Foundation Model with Emergent Capabilities.**  
   *Physical Intelligence (Bo Ai, Ali Amin, Raichelle Aniceto, et al.).* [[abs](https://arxiv.org/abs/2604.15483)] [[project](https://www.pi.website/blog/pi07)] [[code](https://github.com/Physical-Intelligence/openpi)], Arxiv 2026.04

12. **TCoT: Trajectory Chain-of-Thoughts for Robotic Manipulation with Failure Recovery in Vision-Language-Action Model.**  
   *Xiang Li, Ya-Li Li, Yuan Wang, Huaqiang Wang, Shengjin Wang.* [[abs](https://ojs.aaai.org/index.php/AAAI/article/view/37577)] [[code](https://github.com/Serenos/TCoT)], AAAI 2026

13. **Adaptive Action Chunking at Inference-time for Vision-Language-Action Models.**  
   *Yuanchang Liang, Xiaobo Wang, Kai Wang, Shuo Wang, Xiaojiang Peng, Haoyu Chen, David Kim Huat Chua, Prahlad Vadakkepat.* [[abs](https://arxiv.org/abs/2604.04161)] [[project](https://lance-lot.github.io/adaptive-chunking.github.io/)], CVPR 2026

14. **Robotic Manipulation is Vision-to-Geometry Mapping (f(v) -> G): Vision-Geometry Backbones over Language and Video Models.**  
   *Zijian Song, Qichang Li, Jiawei Zhou, Zhenlong Yuan, Tianshui Chen, Liang Lin, Guangrun Wang.* [[abs](https://arxiv.org/abs/2604.12908)], Arxiv 2026.04

15. **Stable Language Guidance for Vision-Language-Action Models.**  
   *Zhihao Zhan, Yuhao Chen, Jiaying Zhou, Qinhan Lv, Hao Liu, Keze Wang, Liang Lin, Guangrun Wang.* [[abs](https://arxiv.org/abs/2601.04052)], Arxiv 2026.01

16. **SkillVLA: Tackling Combinatorial Diversity in Dual-Arm Manipulation via Skill Reuse.**  
    *Xuanran Zhai, Zekai Huang, Longyan Wu, Qianyou Zhao, Qiaojun Yu, Jieji Ren, Ce Hao, Harold Soh.* [[abs](https://arxiv.org/abs/2603.03836)] [[project](https://clear-nus.github.io/blog/skillvla)], Arxiv 2026.03

17. **Towards Generalizable Robotic Manipulation in Dynamic Environments.**  
   *Heng Fang, Shangru Li, Shuhan Wang, Xuanyang Xi, Dingkang Liang, Xiang Bai.* [[abs](https://arxiv.org/abs/2603.15620)] [[project](https://h-embodvis.github.io/DOMINO/)] [[code](https://github.com/H-EmbodVis/DOMINO)], ECCV 2026

17. **VLA Models Are More Generalizable Than You Think: Revisiting Physical and Spatial Modeling.**  
   *Weiqi Li, Quande Zhang, Ruifeng Zhai, Liang Lin, Guangrun Wang.* [[abs](https://arxiv.org/abs/2512.02902)], Arxiv 2025.12

18. **EvoVLA: Self-Evolving Vision-Language-Action Model.**  
   *Zeting Liu, Zida Yang, Zeyu Zhang, Hao Tang.* [[abs](https://arxiv.org/abs/2511.16166)] [[project](https://aigeeksgroup.github.io/EvoVLA)] [[code](https://github.com/AIGeeksGroup/EvoVLA)], Arxiv 2025.11

19. **SimpleVLA-RL: Scaling VLA Training via Reinforcement Learning.**  
   *Haozhan Li, Yuxin Zuo, Jiale Yu, Yuhao Zhang, Zhaohui Yang, Kaiyan Zhang, Xuekai Zhu, Yuchen Zhang, Tianxing Chen, Ganqu Cui, Dehui Wang, Dingxiang Luo, Yuchen Fan, Youbang Sun, Jia Zeng, Jiangmiao Pang, Shanghang Zhang, Yu Wang, Yao Mu, Bowen Zhou, Ning Ding.* [[abs](https://arxiv.org/abs/2509.09674)] [[code](https://github.com/PRIME-RL/SimpleVLA-RL)], ICLR 2026

20. **π0.5: a Vision-Language-Action Model with Open-World Generalization.**  
   *Kevin Black, Noah Brown, James Darpinian, Karan Dhabalia, Danny Driess, Adnan Esmail, Michael Equi, Chelsea Finn, Niccolo Fusai, Manuel Y. Galliker, Dibya Ghosh, Lachy Groom, Karol Hausman, Brian Ichter, Szymon Jakubczak, Tim Jones, Liyiming Ke, Devin LeBlanc, Sergey Levine, Adrian Li-Bell, Mohith Mothukuri, Suraj Nair, Karl Pertsch, Allen Z. Ren, Lucy Xiaoyang Shi, Laura Smith, Jost Tobias Springenberg, Kyle Stachowicz, James Tanner, Quan Vuong, Homer Walke, Anna Walling, Haohuan Wang, Lili Yu, Ury Zhilinsky.* [[abs](https://arxiv.org/abs/2504.16054)] [[project](https://pi.website/blog/pi05)] [[code](https://github.com/Physical-Intelligence/openpi)], CoRL 2025

21. **π0: A Vision-Language-Action Flow Model for General Robot Control.**  
   *Kevin Black, Noah Brown, Danny Driess, Adnan Esmail, Michael Equi, Chelsea Finn, Niccolo Fusai, Lachy Groom, Karol Hausman, Brian Ichter, Szymon Jakubczak, Tim Jones, Liyiming Ke, Sergey Levine, Adrian Li-Bell, Mohith Mothukuri, Suraj Nair, Karl Pertsch, Lucy Xiaoyang Shi, James Tanner, Quan Vuong, Anna Walling, Haohuan Wang, Ury Zhilinsky.* [[abs](https://arxiv.org/abs/2410.24164)] [[project](https://physicalintelligence.company/blog/pi0)] [[code](https://github.com/Physical-Intelligence/openpi)], Arxiv 2024.10

22. **SMART-LLM: Smart Multi-Agent Robot Task Planning using Large Language Models.**  
   *Shyam Sundar Kannan, Vishnunandan L. N. Venkatesh, Byung-Cheol Min.* [[abs](https://arxiv.org/abs/2309.10062)] [[code](https://github.com/SMARTlab-Purdue/SMART-LLM)], IROS 2024


### 🤝 Multi-Agent Collaboration Frameworks
1. **RoboTeam: Benchmarking Vision-Based Multi-Agent Control of Many Robot Arms in Real Time.**  
   *Changxuan Fan, Zhongwei Xie, Boyi Zhang, Shaoli Hu, Chang Xu, Xiyu Ren, Yufei Li, Qiao Xiao, Huihao Jing, Kawai Chung, Wenbin Hu, Hongyu Luo, Lingyun Xie, Yisen Gao, Chunyang Li, Haoyu Huang, Wuganjing Song, Yuxuan Liu, Chiu Yeung Tang, Fangneng Zhan, Xi Yang.* [[abs](https://arxiv.org/abs/2611.22138)], Arxiv 2026.11

2. **Before We Act: Learning Action-Conditioned Team-Response Beliefs for Decentralized Multi-Robot Manipulation.**  
   *Zihao Li, Yanan Zhou, Ranpeng Qiu, Guoqiang Ren, Weiming Zhi.* [[abs](https://arxiv.org/abs/2610.14551)] [[project](https://jeong-zju.github.io/care/)], Arxiv 2026.10

3. **CoRE: Learning Collaboration-Role Experts for Decentralized Collaborative Manipulation with One Policy.**  
   *Yanan Zhou, Zhaoyan Qian, Zihao Li, Mingyuan Ba, Ranpeng Qiu, Weiming Zhi.* [[abs](https://arxiv.org/abs/2610.07752)] [[project](https://aus.bot/research/core/)], Arxiv 2026.10

2. **DuoMind: Enabling Distributed Multi-Robot Coordination with Semantic Communication.**  
   *Hanchu Zhou, Dechen Gao, Hang Wang, Brendan Lynch, Boqi Zhao, Qiyao Ma, Raman Goyal, Junshan Zhang.* [[abs](https://arxiv.org/abs/2610.02161)], Arxiv 2026.10

3. **Cooperative Multi-Agent Vision-Language-Action Models via Reinforced Fine Tuning.**  
   *Ruixiao Xu, Wong Lik Hang Kenny, Zhiqian Liu, Jianing Guo, Hanxiao Li, Kejian Shi, Shuning Zhang, Pu Feng, Yongjia Ma, Yuqing Ma, Kai Chen, Qi Dou, Yaodong Yang, Xianglong Liu, Simin Li.* [[abs](https://arxiv.org/abs/2609.36588)] [[code](https://anonymous.4open.science/r/mavla_rft-2BC0/)], Arxiv 2026.09

2. **LTLDiff: Finite Linear Temporal Logic-Guided Data Generation and Diffusion Policies for Multi-agent Robotic Manipulation.**  
   *Chuhan Meng, Haiyan Yin.* [[abs](https://arxiv.org/abs/2609.11043)], Arxiv 2026.09

2. **A Closed-Loop Multi-Agent Framework for Robust Multi-Robot Manipulation.**  
   *Yi-Xiang He, Lan Wei, Haoming Cen, Jian-Jian Jiang, Zhuohao Li, Guanxing Lu, Yihan Yang, Dandan Zhang, Wei-Shi Zheng.* [[abs](https://arxiv.org/abs/2607.06990)], RSS 2026

3. **LLawCo: Learning Laws of Cooperation for Modeling Embodied Multi-Agent Behavior.**  
   *Qinhong Zhou, Chuang Gan, Anoop Cherian.* [[abs](https://arxiv.org/abs/2606.28182)] [[project](https://merl.com/research/highlights/LLawCo)] [[code](https://github.com/merlresearch/llawco)], ICML 2026

4. **Distilling Collaborative Dynamics into Latent Space for Implicit Coordination in Decentralized Multi-Agent Manipulation.**  
   *Chanyoung Park, Minsung Yoon, Andrew Jeong, Sung-eui Yoon.* [[abs](https://arxiv.org/abs/2606.22982)] [[project](https://cosdeneb.github.io/cls-dp/)], IROS 2026

5. **CHORUS: Decentralized Multi-Embodiment Collaboration with One VLA Policy.**  
   *Ria Doshi, Tian Gao, Annie Chen, Chelsea Finn, Jeannette Bohg.* [[abs](https://arxiv.org/abs/2606.12352)] [[project](https://chorus-model.github.io)], Arxiv 2026.06

6. **Sentinel: Embodied Cooperative Spatial Reasoning and Planning.**  
   *Xiangye Lin, Hongxin Zhang, Ruxi Deng, Qinhong Zhou, Chuang Gan.* [[abs](https://arxiv.org/abs/2605.26239)] [[code](https://github.com/UMass-Embodied-AGI/Sentinel)], Arxiv 2026.05

7. **Seeing Together: Multi-Robot Cooperative Egocentric Spatial Reasoning with Multimodal Large Language Models.**  
   *Kunyu Peng, Zhikun Zhou, Kailun Yang, Di Wen, Yufan Chen, Junwei Zheng, Luc Van Gool.* [[abs](https://arxiv.org/abs/2605.18431)] [[code](https://github.com/KPeng9510/seeing-together)], Arxiv 2026.05

8. **CoEnv: Driving Embodied Multi-Agent Collaboration via Compositional Environment.**  
   *Li Kang, Yutao Fan, Rui Li, Heng Zhou, Yiran Qin, Zhemeng Zhang, Songtao Huang, Xiufeng Song, Zaibin Zhang, Bruno N.Y. Chen, Zhenfei Yin, Dongzhan Zhou, Wangmeng Zuo, Lei Bai.* [[abs](https://arxiv.org/abs/2604.05484)] [[code](https://github.com/MARS-EAI/CoEnv)], Arxiv 2026.04

9. **RoboOS-NeXT: A Unified Memory-based Framework for Lifelong, Scalable, and Robust Multi-Robot Collaboration.**  
   *Huajie Tan, Cheng Chi, Xiansheng Chen, Yuheng Ji, Zhongxia Zhao, Xiaoshuai Hao, Yaoxu Lyu, Mingyu Cao, Junkai Zhao, Huaihai Lyu, Enshen Zhou, Ning Chen, Yankai Fu, Cheng Peng, Wei Guo, Dong Liang, Zhuo Chen, Mengsi Lyu, Chenrui He, Yulong Ao, Yonghua Lin, Pengwei Wang, Zhongyuan Wang, Shanghang Zhang.* [[abs](https://arxiv.org/abs/2510.26536)] [[code](https://github.com/FlagOpen/RoboOS)], Arxiv 2025.10

10. **Thought Communication in Multiagent Collaboration.**  
    *Yujia Zheng, Zhuokai Zhao, Zijian Li, Yaqi Xie, Mingze Gao, Lizhu Zhang, Kun Zhang.* [[abs](https://arxiv.org/abs/2510.20733)], NeurIPS 2025

11. **RoboOS: A Hierarchical Embodied Framework for Cross-Embodiment and Multi-Agent Collaboration.**  
    *Huajie Tan, Xiaoshuai Hao, Cheng Chi, Minglan Lin, Yaoxu Lyu, Mingyu Cao, Dong Liang, Zhuo Chen, Mengsi Lyu, Cheng Peng, Chenrui He, Yulong Ao, Yonghua Lin, Pengwei Wang, Zhongyuan Wang, Shanghang Zhang.* [[abs](https://arxiv.org/abs/2505.03673)] [[code](https://github.com/FlagOpen/RoboOS)], Arxiv 2025.05

12. **Latent Theory of Mind: A Decentralized Diffusion Architecture for Cooperative Manipulation.**  
    *Chengyang He, Gadiel Sznaier Camps, Xu Liu, Mac Schwager, Guillaume Sartoretti.* [[abs](https://arxiv.org/abs/2505.09144)] [[project](https://stanfordmsl.github.io/LatentToM/)], Arxiv 2025.05

13. **RoboFactory: Exploring Embodied Agent Collaboration with Compositional Constraints.**  
    *Yiran Qin, Li Kang, Xiufeng Song, Zhenfei Yin, Xiaohong Liu, Xihui Liu, Ruimao Zhang, Lei Bai.* [[abs](https://arxiv.org/abs/2503.16408)] [[code](https://github.com/MARS-EAI/RoboFactory)], ICCV 2025

13. **Building Cooperative Embodied Agents Modularly with Large Language Models.**  
    *Hongxin Zhang, Weihua Du, Jiaming Shan, Qinhong Zhou, Yilun Du, Joshua B. Tenenbaum, Tianmin Shu, Chuang Gan.* [[abs](https://arxiv.org/abs/2307.02485)] [[project](https://umass-embodied-agi.github.io/CoELA/)] [[code](https://github.com/UMass-Embodied-AGI/CoELA)], ICLR 2024


### 🎮 Multi-Agent Reinforcement Learning
1. **Ego to World: Collaborative Spatial Reasoning in Embodied Systems via Reinforcement Learning.**  
   *Heng Zhou, Li Kang, Yiran Qin, Xiufeng Song, Ao Yu, Zilu Zhang, Haoming Song, Kaixin Xu, Yuchen Fan, Dongzhan Zhou, Xiaohong Liu, Ruimao Zhang, Philip Torr, Lei Bai, Zhenfei Yin.* [[abs](https://arxiv.org/abs/2603.14811)], Arxiv 2026.03

2. **Learning to Deliberate: Meta-policy Collaboration for Agentic LLMs with Multi-agent Reinforcement Learning.**  
   *Wei Yang, Jesse Thomason.* [[abs](https://arxiv.org/abs/2509.03817)], AAAI 2026

3. **GauDP: Reinventing Multi-Agent Collaboration through Gaussian-Image Synergy in Diffusion Policies.**  
   *Ziye Wang, Li Kang, Yiran Qin, Jiahua Ma, Zhanglin Peng, Lei Bai, Ruimao Zhang.* [[abs](https://arxiv.org/abs/2511.00998)] [[code](https://github.com/Ziyeeee/Policy-Lightning)], NeurIPS 2025

4. **VIKI-R: Coordinating Embodied Multi-Agent Cooperation via Reinforcement Learning.**  
   *Li Kang, Xiufeng Song, Heng Zhou, Yiran Qin, Jie Yang, Xiaohong Liu, Philip Torr, Lei Bai, Zhenfei Yin.* [[abs](https://arxiv.org/abs/2506.09049)] [[code](https://github.com/MARS-EAI/VIKI-R)], NeurIPS 2025


### 📋 Task Planning & Coordination
1. **NSDL: Neuro-Symbolic Division of Labor for Multi-Robot Task Planning.**  
   *Xincheng Tan, Ke Wang, Yining Di, Minfeng Zhu.* [[abs](https://arxiv.org/abs/2611.16671)] [[code](https://github.com/Xincheng-Tan/NSDL)], Arxiv 2026.11

2. **BiPOP: Partial-Order Planning for Long-Horizon Bimanual Robotic Manipulation.**  
   *Kun Chu, Xufeng Zhao, Jan-Gerrit Habekost, Cornelius Weber, Stefan Wermter.* [[abs](https://arxiv.org/abs/2611.15317)] [[code](https://github.com/Kchu/BiPOP)], Arxiv 2026.11

3. **From Assumptions to Actions: Turning LLM Reasoning into Uncertainty-Aware Planning for Embodied Agents.**  
   *SeungWon Seo, SooBin Lim, Seongrae Noh, Haneul Kim, HyeongYeop Kang.* [[abs](https://arxiv.org/abs/2602.04326)] [[code](https://github.com/ssw03270/PCE_ICLR-26)], ICLR 2026

2. **Grounding Generative Planners in Verifiable Logic: A Hybrid Architecture for Trustworthy Embodied AI.**  
   *Feiyu Wu, Xu Zheng, Yue Qu, Zhuocheng Wang, Zicheng Feng, Hui Li.* [[abs](https://arxiv.org/abs/2602.08373)] [[project](https://sn0wm1an.github.io/)] [[code](https://github.com/Sn0wm1an/VIRF)], ICLR 2026

3. **RoboSafe: Safeguarding Embodied Agents via Executable Safety Logic.**  
   *Le Wang, Zonghao Ying, Xiao Yang, Quanchen Zou, Zhenfei Yin, Tianlin Li, Jian Yang, Yaodong Yang, Aishan Liu, Xianglong Liu.* [[abs](https://arxiv.org/abs/2512.21220)], Arxiv 2025.12

4. **ELHPlan: Efficient Long-Horizon Task Planning for Multi-Agent Collaboration.**  
   *Shaobin Ling, Yun Wang, Chenyou Fan, Tin Lun Lam, Junjie Hu.* [[abs](https://arxiv.org/abs/2509.24230)], Arxiv 2025.09

5. **Open-World Skill Discovery from Unsegmented Demonstration Videos.**  
   *Jingwen Deng, Zihao Wang, Shaofei Cai, Anji Liu, Yitao Liang.* [[abs](https://arxiv.org/abs/2503.10684)] [[project](https://craftjarvis.github.io/SkillDiscovery/)] [[code](https://github.com/CraftJarvis/SkillDiscovery)], ICCV 2025

6. **Collaborative Tree Search for Enhancing Embodied Multi-Agent Collaboration.**  
   *Lizheng Zu, Lin Lin, Song Fu, Na Zhao, Pan Zhou.* [[abs](https://openaccess.thecvf.com/content/CVPR2025/html/Zu_Collaborative_Tree_Search_for_Enhancing_Embodied_Multi-Agent_Collaboration_CVPR_2025_paper.html)] [[code](https://github.com/zulihit/CoTS)], CVPR 2025


### 🦾 Manipulation & Dexterity
1. **ASPIRE: Agentic Skill Programming through Iterative Robot Exploration.**  
   *Runyu Lu, Yubo Wu, Ethan Kou, Letian Fu, Wenli Xiao, Ajay Mandlekar, Yinzhen Xu, Guanya Shi, Ken Goldberg, Ang Chen, Mosharaf Chowdhury, Yuke Zhu, Linxi "Jim" Fan, Guanzhi Wang.* [[abs](https://arxiv.org/abs/2607.00272)] [[project](https://research.nvidia.com/labs/gear/aspire/)] [[code](https://github.com/NVlabs/ASPIRE)], Arxiv 2026.07

2. **Co-VLA: Coordination-Aware Structured Action Modeling for Dual-Arm Vision-Language-Action Systems.**  
   *Yandong Wang, Jiaqian Yu, Xiongfeng Peng, Lu Xu, Yamin Mao, Weiming Li, Jaewook Yoo, Dongwook Lee, Daehyun Ji, Mingbo Zhao, Chao Zhang.* [[abs](https://arxiv.org/abs/2606.20285)], Arxiv 2026.06

3. **Bimanual Robot Manipulation via Multi-Agent In-Context Learning.**  
   *Alessio Palma, Indro Spinelli, Vignesh Prasad, Luca Scofano, Yufeng Jin, Georgia Chalvatzaki, Fabio Galasso.* [[abs](https://arxiv.org/abs/2604.20348)], Arxiv 2026.04

4. **EnergyAction: Unimanual to Bimanual Composition with Energy-Based Models.**  
   *Mingchen Song, Xiang Deng, Jie Wei, Dongmei Jiang, Liqiang Nie, Weili Guan.* [[abs](https://arxiv.org/abs/2603.20236)] [[code](https://github.com/codeshop715/EnergyAction)], CVPR 2026

5. **ADM-DP: Adaptive Dynamic Modality Diffusion Policy through Vision-Tactile-Graph Fusion for Multi-Agent Manipulation.**  
   *Enyi Wang, Wen Fan, Dandan Zhang.* [[abs](https://arxiv.org/abs/2602.21622)], ICRA 2026

6. **TwinVLA: Data-Efficient Bimanual Manipulation with Twin Single-Arm Vision-Language-Action Models.**  
   *Hokyun Im, Euijin Jeong, Andrey Kolobov, Jianlong Fu, Youngwoon Lee.* [[abs](https://arxiv.org/abs/2511.05275)] [[project](https://jellyho.github.io/TwinVLA/)] [[code](https://github.com/jellyho/TwinVLA)], ICLR 2026

7. **ManiGaussian++: General Robotic Bimanual Manipulation with Hierarchical Gaussian World Model.**  
   *Tengbo Yu, Guanxing Lu, Zaijia Yang, Haoyuan Deng, Season Si Chen, Jiwen Lu, Wenbo Ding, Guoqiang Hu, Yansong Tang, Ziwei Wang.* [[abs](https://arxiv.org/abs/2506.19842)] [[code](https://github.com/April-Yz/ManiGaussian_Bimanual)], IROS 2025

8. **Fabrica: Dual-Arm Assembly of General Multi-Part Objects via Integrated Planning and Learning.**  
   *Yunsheng Tian, Joshua Jacob, Yijiang Huang, Jialiang Zhao, Edward Gu, Pingchuan Ma, Annan Zhang, Farhad Javid, Branden Romero, Sachin Chitta, Shinjiro Sueda, Hui Li, Wojciech Matusik.* [[abs](https://arxiv.org/abs/2506.05168)] [[project](https://fabrica.csail.mit.edu)] [[code](https://github.com/yunshengtian/Fabrica)], CoRL 2025 (Best Paper Award)

9. **Rethinking Bimanual Robotic Manipulation: Learning with Decoupled Interaction Framework.**  
   *Jian-Jian Jiang, Xiao-Ming Wu, Yi-Xiang He, Ling-An Zeng, Yi-Lin Wei, Dandan Zhang, Wei-Shi Zheng.* [[abs](https://arxiv.org/abs/2503.09186)] [[code](https://github.com/iSEE-Laboratory/DIF-of-Bimanual-Robotic-Manipulation)], ICCV 2025

10. **AnyBimanual: Transferring Unimanual Policy for General Bimanual Manipulation.**  
    *Guanxing Lu, Tengbo Yu, Haoyuan Deng, Season Si Chen, Yansong Tang, Ziwei Wang.* [[abs](https://arxiv.org/abs/2412.06779)] [[project](https://anybimanual.github.io)] [[code](https://github.com/Tengbo-Yu/AnyBimanual)], ICCV 2025


### 🌍 World Models & Generation
1. **MAWAM: A Multi-Agent World-Action Model for Coordinated Manipulation.**  
   *Xianzhe Fan, Chi-Pin Huang, Fu-En Yang, Jing Wang, Yecheng Wu, Yu-Cheng Chou, Johan Bjorck, Linxi "Jim" Fan, Jan Kautz, Yu-Chiang Frank Wang, Zhiding Yu, Hengshuang Zhao, Zhiqi Li.* [[abs](https://arxiv.org/abs/2611.25105)], Arxiv 2026.11

2. **Qwen-RobotWorld Technical Report: Unifying Embodied World Modeling through Language-Conditioned Video Generation.**  
   *Qwen Team.* [[abs](https://arxiv.org/abs/2606.17030)], Arxiv 2026.06

2. **Test-Time Mixture of World Models for Embodied Agents in Dynamic Environments.**  
   *Jinwoo Jang, Minjong Yoo, Sihyung Yoon, Honguk Woo.* [[abs](https://arxiv.org/abs/2601.22647)] [[code](https://github.com/doldam0/tmow)], ICLR 2026

3. **Efficient-WAM: A 1B-Parameter World-Action Model with Low-Cost Future Imagination.**  
   *Jiajun Li, Tiecheng Guo, Yifan Ye, Rongyu Zhang, Xiaowei Chi, Qianpu Sun, Ying Li, Yunfan Lou, Yan Huang, Zhihe Lu, Meng Guo, Shanghang Zhang.* [[abs](https://arxiv.org/abs/2606.10040)] [[code](https://github.com/jiajun613/Efficient-WAM)], Arxiv 2026.06

4. **Gamma-World: Generative Multi-Agent World Modeling Beyond Two Players.**  
   *Fangfu Liu, Kai He, Tianchang Shen, Tianshi Cao, Sanja Fidler, Yueqi Duan, Jun Gao, Igor Gilitschenski, Zian Wang, Xuanchi Ren.* [[abs](https://arxiv.org/abs/2605.28816)] [[project](https://research.nvidia.com/labs/toronto-ai/gamma-world/)] [[code](https://github.com/nv-tlabs/Gamma-World)], Arxiv 2026.05

5. **VGGT-Ω: Scaling Feed-Forward Reconstruction with Register Attention.**  
   *Jianyuan Wang, Minghao Chen, Shangzhan Zhang, Nikita Karaev, Johannes Schonberger, Patrick Labatut, Piotr Bojanowski, David Novotny, Andrea Vedaldi, Christian Rupprecht.* [[abs](https://arxiv.org/abs/2605.15195)] [[project](https://vggt-omega.github.io)] [[code](https://github.com/facebookresearch/vggt)], CVPR 2026 (Oral)

6. **MultiWorld: Scalable Multi-Agent Multi-View Video World Models.**  
   *Haoyu Wu, Jiwen Yu, Yingtian Zou, Xihui Liu.* [[abs](https://arxiv.org/abs/2507.18235)] [[project](https://cintellifusion.github.io/MultiWorld/)] [[code](https://github.com/CIntellifusion/MultiWorld)], Arxiv 2025.07

7. **Empowering Multi-Robot Cooperation via Sequential World Models.**  
   *Zijie Zhao, Honglei Guo, Shengqian Chen, Kaixuan Xu, Bo Jiang, Yuanheng Zhu, Dongbin Zhao.* [[abs](https://arxiv.org/abs/2509.13095)] [[code](https://github.com/zhaozijie2022/seqwm)], ICLR 2026

8. **VGGT: Visual Geometry Grounded Transformer.**  
   *Jianyuan Wang, Minghao Chen, Nikita Karaev, Andrea Vedaldi, Christian Rupprecht, David Novotny.* [[abs](https://arxiv.org/abs/2503.11651)] [[project](https://huggingface.co/spaces/facebook/vggt)] [[code](https://github.com/facebookresearch/vggt)], CVPR 2025 (Best Paper Award)


### 🧠 LLM & Transformer Architecture
1. **WhiteMatter: All-to-All Cross-Layer Connections via KV Mixing.**  
   *Wenbo Zhang, Xiang Ren.* [[abs](https://arxiv.org/abs/2608.18486)], Arxiv 2026.08

    
---
## 🎉 Contributing
⭐ Help us grow this repository! If you know any valuable works we’ve missed, don’t hesitate to contribute — every suggestion makes a difference!

We welcome and appreciate all contributions! Here’s how you can help:

- 📄 **Add or Update a Paper**  
  Contribute by adding a new paper or improving details of an existing one. Please consider the most appropriate category for the work.

- ✍️ **Use Consistent Formatting**  
  Follow the format of the existing entries to maintain clarity and consistency across the list.

- 🔗 **Include Abstract Link**  
  If the paper is from arXiv, use the `/abs/` link format for the abstract (e.g., `https://arxiv.org/abs/xxxx.xxxxx`).

- 💡 **Explain Your Edit (Optional but Helpful)**  
  A short note on why you think the paper deserves to be added or updated is appreciated and helps maintainers process your PR faster.

> **✅ Don't worry about getting everything perfect!**  
> Minor mistakes are totally fine — we’ll help fix them. What matters most is your contribution. Let's highlight your awesome work together!

---
## Acknowledgement
Thanks for the wonderful projects: [Awesome-LLM-Empathy](https://github.com/JhCircle/Awesome-LLM-Empathy) and [Awesome-Affordance-Learning](https://github.com/hq-King/Awesome-Affordance-Learning). This project is built upon them.

## 📄 License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).

## Contributors

<a href="https://github.com/XubeiPan666/Awesome-Embodied-Multi-Agent-Collaboration/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=XubeiPan666/Awesome-Embodied-Multi-Agent-Collaboration" />
</a>
