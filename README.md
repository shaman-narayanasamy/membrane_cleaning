# Membrane cleaning analysis (legacy)

This repository preserves the original membrane-cleaning metagenomics and
metatranscriptomics workflows for provenance. It is no longer the active
implementation surface and should not be extended in place.

## Current replacements

- [multiomics_pipeline](https://github.com/shaman-narayanasamy/multiomics_pipeline)
  contains the reusable MG/MT preprocessing, assembly, binning, annotation, and
  quantification workflows.
- [host_phage_linking](https://github.com/shaman-narayanasamy/host_phage_linking)
  contains reusable host-phage linking workflows.
- [community_uv_response](https://github.com/shaman-narayanasamy/community_uv_response)
  contains reusable community UV-signature and population-genomics utilities.
- [phage_uv_ecology_analysis](https://github.com/shaman-narayanasamy/phage_uv_ecology_analysis)
  is the active PRJEB79569 manuscript-analysis workspace.

## Preserved contents

```text
config/      historical project and scheduler configuration
docs/        workflow documentation
envs/        historical Conda environment definitions
launchers/   historical SLURM entrypoints
rules/       Snakemake rule implementations
scripts/     original analysis notebooks and helper scripts
workflows/   top-level Snakemake workflows
```

The checked-in configurations and launchers contain historical cluster paths.
They are retained to document how the original analysis ran, not as current
portable entrypoints. New analyses should use the replacement repositories
above.

Generated outputs, caches, rendered notebooks, scheduler logs, and local
configuration must remain outside version control.
