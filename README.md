<div align="center">

# Shashank Dev

**Independent Researcher · Co-Founder & CTO, [Syntheta AI](https://synthetaai.com/)**
Patna, Bihar, India

Safe reinforcement learning · World models & simulation for robotics · Auditable estimation and autonomy

[![Portfolio](https://img.shields.io/badge/Portfolio-mindofshashank.vercel.app-00ffcc?style=for-the-badge&labelColor=0d1117)](https://mindofshashank.vercel.app/)
[![Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white&labelColor=0d1117)](https://scholar.google.com/citations?user=eY7K5-sAAAAJ)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0008--7568--4036-A6CE39?style=for-the-badge&logo=orcid&logoColor=white&labelColor=0d1117)](https://orcid.org/0009-0008-7568-4036)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&labelColor=0d1117)](https://www.linkedin.com/in/shashankdev0/)
[![X](https://img.shields.io/badge/X-@cto__shashank-000000?style=for-the-badge&logo=x&labelColor=0d1117)](https://x.com/cto_shashank)

</div>

---

## About

I work on how learning systems behave when consequences are delayed, when the world can only be observed through noisy sensors, and when decisions must be auditable. My research connects safe RL, differentiable and tactile simulation, and world models that robots can train in.

I completed school in Patna (2026) and deferred undergraduate admission to Rutgers University to do physical-AI research full-time and co-found Syntheta AI.

## Research interests

- **Safe and constrained RL**: delayed consequences, causal credit assignment, state-conditioned Lagrange multipliers
- **World models for robotics**: grounded prompt-to-physics, 3D spatial memory, real-to-sim pipelines
- **Differentiable deformable and tactile simulation**: XPBD in PyTorch, pressure simulation
- **Estimation and sensor fusion**: EKF and adaptive IMM tracking, auditable multi-target decision systems

## Publications

| Year | Paper | Venue | Status |
|:--:|---|---|---|
| 2026 | **World Studio: Grounded Prompt-to-Physics with Explicit Human Checkpoints** (with H. Singh, J. Aditya) [PDF](https://sciencebanda09.github.io/world-studio/paper/World_Studio_Humanoids2026_HRB.pdf) · [DOI](https://doi.org/10.31224/9145) · [Code](https://github.com/sciencebanda09/world-studio) | IEEE-RAS Humanoids 2026, HRB Workshop | Accepted (6.00 / 6.00) |
| 2026 | **AEGIS-X: An Integrated, Auditable Decision Engine for Counter-Drone Defense** [PDF](https://sciencebanda09.github.io/AEGIS-X/paper/AEGIS-X_RAAI2026_paper.pdf) · [Code](https://github.com/sciencebanda09/AEGIS-X) | RAAI 2026, Singapore | Accepted (Oral) |
| 2026 | **Causal Consequence-Penalized Learning: Correcting the TD Target for Stochastic Delay and Action Attribution** [PyPI](https://pypi.org/project/ccpl-rl/) | Preprint | Coming soon |
| 2023 | **Smart Safety Protector** [Zenodo](https://zenodo.org/records/10615353) | IJNRD, Vol. 8, Issue 12 | Published |

## Research highlights

**World Studio.** Prompts are grounded in 2,595 verified models. A 3.2M-parameter 3D memory world model (WorldModel3D) stores RGB-D observations, reaching 27.0 dB revisit PSNR versus 22.0 dB without memory, at 47 ms per step on CPU.

**CCPL.** A contraction-verified, delay-corrected Bellman operator with state-conditioned Lagrange multipliers λ(s) and interventional causal attribution. Benchmarked against 8 constrained-RL baselines and 3 zero-shot reward-hacking transfers. Implemented in pure NumPy.

**AEGIS-X.** Air-gapped counter-UAS decision engine (about 36k LoC, 9.4k LoC of tests): 4-mode Dirichlet-adaptive IMM tracking, an 18-term Hungarian allocator with GRU / double-DQN consequence penalties, a fail-closed safety gate under 2 ms, and HMAC hash-chained logs.

## Selected projects

| Project | Area | What it does |
|---|---|---|
| [World Studio](https://github.com/sciencebanda09/world-studio) | Robotics | Prompt to physics scene, explored from new viewpoints |
| [Topoloka](https://github.com/sciencebanda09/topoloka) | 3D & sim | One phone video to a metric indoor digital twin |
| [GridCCPL](https://github.com/sciencebanda09/GridCCPL) | RL | Consequence-aware load balancing under delayed thermal penalties |
| [TRACE](https://github.com/sciencebanda09/trace) | AI tools | Finds coverage and failure gaps in robot demonstration data |
| [Turbojet Digital Twin](https://github.com/sciencebanda09/Turbojet-Digital-Twin) | Sim | Physics-informed engine health monitoring and RUL estimation |
| [SH-WFS AO Pipeline](https://github.com/sciencebanda09/shwfs-ao-pipeline) | Optics | Wavefront sensing to deformable-mirror control, C-accelerated |
| [UAV-X Swarm](https://github.com/sciencebanda09/uav-x-resilient-swarm) | Autonomy | Decentralized disaster-response swarm simulator |

## Writing

- [Can you tell an engine is getting tired?](https://x.com/cto_shashank/status/2135713138288804133) (Dec 2026)
- [Why Delayed Consequences Break Credit Assignment in Constrained RL](https://dev.to/sciencebanda09/why-delayed-consequences-break-credit-assignment-in-constrained-rl-28l7) (Aug 2026)

## Recognition

- 2026: Two papers accepted (IEEE-RAS Humanoids HRB Workshop, RAAI Singapore Oral)
- 2025: National Championship 2nd, Robotex India · Technoxian Innovation Challenge, 2nd
- 2024: **World Champion**, FPV Drone Rescue, Technoxian World Robotics Championship
- 2023: India Book of Records · INSPIRE Awards MANAK (DST, India)

## Experience

- **Co-Founder & CTO, Syntheta AI** (2026 to present): grounded prompt-to-physics simulation, 3D spatial-memory world models, real-to-sim robot training
- **Founder in cohort, Entrepreneurs First** (Dec 2026 to present)
- **Founder / CEO, D.MechatronicX** (2024 to 2026): autonomous aerial systems, defense autonomy research

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![C](https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=c&logoColor=white)
![Julia](https://img.shields.io/badge/Julia-9558B2?style=flat-square&logo=julia&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)
![MuJoCo](https://img.shields.io/badge/MuJoCo-444?style=flat-square)
![LeRobot](https://img.shields.io/badge/LeRobot-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)

## Open to

- Research collaboration on safe RL, world models and simulation for robotics
- Critical review of CCPL and World Studio. If you can break them, tell me.
- Syntheta AI pilots and partnerships: ctoshashank@synthetaai.com

<div align="center">

<img src="https://github-readme-stats-sigma-rouge.vercel.app/api?username=sciencebanda09&show_icons=true&theme=dark&bg_color=0d1117&title_color=00ffcc&icon_color=00ffcc&text_color=c9d1d9&border_color=00ffcc33" height="165"/>
<img src="https://github-readme-stats-sigma-rouge.vercel.app/api/top-langs/?username=sciencebanda09&layout=compact&theme=dark&bg_color=0d1117&title_color=00ffcc&text_color=c9d1d9&border_color=00ffcc33&langs_count=6" height="165"/>

</div>
