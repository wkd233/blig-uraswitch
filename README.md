# B.L.I.G. UraSwitch

**Best Foundational Synthetic & Molecular Biology (Track 3)**  
BioInnovation Hackathon 2026 · Duke Kunshan University · Solo project by **Kundi Wang**

## Research question

Can a urate-responsive transcription factor retain its response to urate while reducing cross-response to xanthine, a closely related purine? UraSwitch evaluates **HucR A69S**, a candidate biosensor component in which alanine at position 69 is replaced by serine.

## What I did

I defined the comparison, selected the candidate, configured the computing environment, and submitted and retrieved GROMACS jobs on the Duke Kunshan Computing Cluster (DKUCC). Vecura Vee supported structure screening, ligand docking, input preparation, and trajectory analysis. ChatGPT helped develop the workflow, and Codex assisted with Python and MDAnalysis data processing and plotting.

I compared wild-type HucR and A69S under three conditions: urate-bound, xanthine-bound, and ligand-free (apo). Each system had one **10 ns** trajectory with **2,001 saved frames**, for **12,006 frames** across six systems.

## Results

| Readout | Hackathon result |
| --- | --- |
| Urate pose in A69S | Mean displacement from the starting pose was **0.73 Å** and **0.76 Å** across the two pockets. Urate contacts with Asp73 and Arg80 persisted in **100%** of sampled frames in both pockets. |
| Xanthine pose and contacts | At site A, mean displacement increased from **1.34 Å** in WT to **2.33 Å** in A69S. At site 1, His147 contact occupancy fell from **94.8%** to **40.5%**, and Trp20 contact occupancy rose from **3.4%** to **87.7%**. |
| Switch-loop motion | Urate-bound A69S and WT sampled overlapping switch-loop conformations in both chains. |
| Recognition-helix geometry | The A69S helices were closer together with urate and farther apart with xanthine relative to WT. The spacing shifts were comparable in magnitude to drift within individual trajectories. |

These simulations support A69S as a candidate for functional testing. Urate induction and xanthine cross-response remain experimental questions.

- [Analysis notes and structural references](docs/analysis-notes.md)
- [Six-system simulation summary (CSV)](data/simulation-summary.csv)

## 中文摘要

B.L.I.G. UraSwitch 是我在 BioInnovation Hackathon 2026 独立完成的计算生物学项目，获 Track 3 **Best Foundational Synthetic & Molecular Biology**。我研究了 HucR 的 A69S 突变能否保留尿酸响应并减少黄嘌呤交叉响应，并使用 DKUCC 和 GROMACS 完成了六组 10 ns 分子动力学模拟。模拟中，A69S 保留了尿酸的主要接触，同时改变了黄嘌呤在结合口袋中的姿态和接触。实际的配体响应仍需功能实验验证。
