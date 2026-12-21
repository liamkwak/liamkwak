# About Me 👋
Hi, I'm Liam, a computational biophysicist working at the intersection of molecular simulation and machine learning. Specifically, I use **molecular dynamics (MD) simulations to understand the conformational ensembles of highly flexible and disordered proteins, and to apply this knowledge to develop new therapeutics that target them**. My research spans intrinsically disordered proteins (IDPs), G protein-coupled receptors (GPCRs), force field development for disordered proteins, and computer-aided drug design.

I'm a postbaccalaureate fellow in the Department of Chemistry at Pomona College, working with Dr. Roberto A. Garza-López. I'm also the CEO/CSO and founder of Atomix Labs, a nonprofit research organization that brings together undergraduate and high school students interested in using molecular simulations to understand human biology and disease. I'd love to connect if you share similar interests (liam.kwak@pomona.edu)!

See summary of research and projects below ⬇️.

# Research 🔬

## Conformational dynamics and disorder of HPV-16 E6
E6 is an oncoprotein from human papillomavirus type 16 (HPV-16), and a major driver of cervical and head-and-neck cancers. Crystal structures show E6 in one well-defined shape, usually bound to a partner protein. In solution, however, parts of E6 are flexible or disordered, and these regions are hard to see with experiments alone. This matters for drug design, because a binding pocket that looks open in a crystal may be closed most of the time in the cell.

I ran microsecond-scale unbiased MD simulations (3 × 10 µs and 1 × 5 µs) and well-tempered metadynamics of partner-free E6. I then described the conformational landscape with Markov state models, ELViM projections and comparison to a BioEmu generative ensemble, and checked the simulations against NMR chemical shifts. Together, these show which regions of E6 are ordered, which are disordered, and how the shape of the LxxLL-binding pocket changes over time.

[Code](https://github.com/liamkwak/Kwak_Conformational_Dynamics_HPV16E6_2026) | [Paper](https://doi.org/10.1021/acs.jpcb.6c04908) | [Trajectories](https://doi.org/10.5281/zenodo.23779443)

## Mechanistic basis of μ-opioid receptor allosteric modulation
The μ-opioid receptor (MOR) is the GPCR targeted by morphine and fentanyl. Positive and negative allosteric modulators bind away from the orthosteric site and tune how the receptor responds to its ligands. They are a promising route to safer analgesics, but how they change receptor signaling at the atomic level is not well understood.

I used enhanced sampling MD simulations of membrane-embedded MOR to study how allosteric modulators change the receptor's behavior. The analysis tracks ligand–residue interactions, activation microswitches, water in the receptor core, and Na⁺ occupancy at the conserved allosteric sodium site. This work was my senior thesis, which received Distinction in the Senior Exercise, and I presented it at ACS Spring 2026.

[Preprint](https://doi.org/10.26434/chemrxiv.15010296/v1)

## Small molecule binding to intrinsically disordered proteins (ongoing)
Most drug design assumes a stable binding pocket. IDPs have no single structure, yet some small molecules still bind them, for example to NUPR1 in pancreatic cancer. I am using enhanced sampling MD to describe how these molecules bind to a moving target. I am also developing an explicitly polarizable force field for IDP simulations, and a pipeline that validates IDP ensembles against experimental data (NMR, SAXS) and reweights them by maximum entropy.

## Computer-aided drug design
With collaborators, I used virtual screening, docking, MD and free energy perturbation (FEP) to look for new inhibitors of disease targets:
- A dihydrobenzo[h]quinazoline scaffold that targets HPV-16 E6. [Preprint](https://doi.org/10.26434/chemrxiv-2026-64n5z/v2)
- Inhibitors of cycloguanil-resistant *Plasmodium falciparum* dihydrofolate reductase (malaria). [Preprint](https://doi.org/10.26434/chemrxiv.15011956/v1)
- Copper(II) inhibition of the SARS-CoV-2 main protease. [Paper](https://doi.org/10.1002/ntls.70012)

## Protein–protein and protein–ligand binding: simulation meets experiment
In collaboration with the Johal group at Pomona College, I combined MD simulations with quartz crystal microbalance (QCM-D) measurements to explain binding:
- The multivalent binding mechanism of LRP1 to fibrinogen. [Paper](https://doi.org/10.1016/j.bpj.2026.01.008)
- Flavonoid binding to tyrosinase. [Paper](https://doi.org/10.1021/acs.langmuir.6c04466)

# Tools

- **Simulation and modeling:** GROMACS, Desmond, Schrödinger Maestro (FEP+), ORCA, Gaussian, MDAnalysis, deeptime, CryoSPARC
- **Methods:** MD, enhanced sampling (metadynamics), Markov state models, FEP, DFT, QM/MM, virtual screening
- **Programming:** Python, Linux, Git, Jupyter

---

Last updated: December 2026
