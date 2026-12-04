# Analysis notes

## Study design

The comparison paired wild-type (WT) HucR and A69S under urate-bound, xanthine-bound, and apo conditions. The urate pair used the experimental ligand pose from 8YLM. The xanthine pair used a docked HucR pose. Each pair shared its ligand condition and starting pose. All six simulation systems were DNA-free.

Each system contributed one 10 ns GROMACS trajectory sampled every 5 ps, including the initial frame. The [summary CSV](../data/simulation-summary.csv) records the resulting 2,001 frames per trajectory and the reported median helix geometry over 0–10 ns.

## How to read the results

- **Ligand position and contacts.** The reported pose displacements describe changes relative to each starting pose. Contact occupancy is the fraction of sampled frames meeting the contact criterion. These are trajectory descriptors.
- **Recognition helices.** Spacing is the distance between the Cα centroids of residues 100–113 in the two HucR chains. The angle is between the N-to-C axes of those two helices. The A69S spacing was about 2.7 Å lower with urate and 1.9 Å higher with xanthine. Adjacent 2.5 ns windows in individual bound trajectories could differ by roughly 2–3 Å.
- **Structural comparison.** The homolog MftR provided a DNA-bound reference. Its DNA overlay with HucR produced steric clashes, so it was used as a structural illustration. Helix geometry was measured directly from the HucR trajectories.
- **Follow-up water-bridge analysis.** In urate-bound A69S, the Ser69-to-urate C8 oxygen water bridge appeared in 1 of 2,001 frames per chain. The corresponding C2 and C6 bridge counts were zero in both chains.

This is a summary of the hackathon analysis. Each condition has one trajectory, which limits estimates of variability across independent runs. The next functional questions are whether urate weakens operator binding and whether a reporter distinguishes urate from xanthine.

## Structural references

| PDB entry | Role in the project |
| --- | --- |
| [8YLM](https://www.rcsb.org/structure/8YLM) | Urate-bound HucR |
| [2FBK](https://www.rcsb.org/structure/2FBK) | Apo HucR |
| [8YLG](https://www.rcsb.org/structure/8YLG) | DNA-bound MftR structural reference |
| [8YLL](https://www.rcsb.org/structure/8YLL) | Xanthine-bound MftR structural reference |
