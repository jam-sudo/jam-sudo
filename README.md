## Jae Min Yoon

**[Portfolio · jam-sudo.github.io](https://jam-sudo.github.io/)**

MS Bioinformatics student at Northeastern University (BS Pharmaceutical Sciences, MCPHS).
I work on single-cell perturbation data end to end: raw reads, analysis, modeling, and evaluation.

### Projects

**[NGSpipeline](https://github.com/jam-sudo/NGSpipeline)** · Nextflow DSL2, nf-core template

Perturb-seq raw-read pipeline: FASTQ to count matrices, per-cell guide assignment, and an analysis-ready h5ad.
- Validated on all 12 GEM groups of Replogle 2022 K562: 95.3 to 96.3% agreement with the authors' guide identities
- Byte-identical output across local Docker, SLURM Singularity, and a 12-sample SLURM run
- nf-test coverage, CI, versioned releases with a Zenodo DOI

**[Perturb-seq and DepMap](https://github.com/jam-sudo/perturbseq-de-depmap)** · R, edgeR, Python

In a preregistered comparison of 8,476 K562 gene knockdowns with DepMap, larger transcriptional responses tracked stronger genetic dependency (adjusted Spearman ρ = −0.36; −0.26 after post hoc calibration for cell count). Across 638 shared targets, K562 and RPE1 fell short of the registered threshold for response conservation.

**[Tahoe-100M and DepMap](https://github.com/jam-sudo/tahoe-target-dependency)** · I found little correlation between target dependency and adjusted transcriptional response within drugs (exploratory median ρ = 0.031 across 25 drugs).

**[ALIVE](https://github.com/jam-sudo/alive)** · Python

Preregistered, leakage-controlled evaluation for perturbation-response prediction on Replogle K562 Perturb-seq: an error-aware trust gate with a split-conformal error bound, scored once on a sealed cohort. Result: the error bound was valid; the gate did not beat its comparators. Ongoing work covers combinatorial perturbations (Norman K562 CRISPRa).

**[Sisyphus](https://github.com/jam-sudo/Sisyphus)** · Python

Topology-compiled PBPK model: the body as a 34-compartment typed directed multigraph with YAML-configured ODE assembly.
- Preprint: [ChemRxiv, doi:10.26434/chemrxiv.15004452/v5](https://chemrxiv.org/doi/full/10.26434/chemrxiv.15004452/v5)

**[Virtual Cell Challenge 2026](https://jam-sudo.github.io/vcc2026-writeup/)** · Python

As a solo entrant, I used public CRISPRi screens to predict how three unseen cell lines would respond to 300 gene knockdowns. I finished 177th of 807 teams with a final score of 0.18280553.

### Contact

[LinkedIn](https://www.linkedin.com/in/jae-min-yoon-b14491408)
