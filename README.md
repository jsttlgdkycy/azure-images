Docker images for jobs on the Azure Singularity cluster (submitted with `rj`).
Build: `gh workflow run build -f image=dflash -f tag=v1` → `ghcr.io/<owner>/dflash:v1` (package must be public for `rj image import`).
No secrets, code or weights in this repo.
