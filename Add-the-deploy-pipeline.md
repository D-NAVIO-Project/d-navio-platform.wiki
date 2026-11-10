*[Hosted at NTUA](Hosted-at-NTUA) · [1. Prepare your code](Prepare-your-code) → 2. [Your values file](Your-values-file) or [Your own chart](Your-own-chart) → **3. Add the deploy pipeline** → [4. Deploy and check](Deploy-and-check)*

The deploy pipeline is one GitHub Actions file in your repository. On every
push to `main` it builds an image for each container and deploys them to the
platform. You can also start it by hand from the **Actions** tab.

The file is the same on both routes, except for one line.

---

## Add this file

Create `.github/workflows/dnavio-deploy.yml`:

```yaml
name: Deploy to D-NAVIO
on:
  push:
    branches: [main]
  workflow_dispatch:            # adds a "Run workflow" button

permissions:
  contents: read

jobs:
  build:                        # one image per container, built on the platform
    strategy:
      max-parallel: 1           # one shared build machine
      matrix:
        container: [inference-api, detector]   # your containers; the build runs once for each
    uses: D-NAVIO-Project/d-navio-platform/.github/workflows/build-component.yml@<version>
    with:
      partner: xyz                       # your Component ID, lowercase
      image: ${{ matrix.container }}     # built as xyz/<container>
      dockerfile: Dockerfile             # path in your repository
      build-args: SERVICE=${{ matrix.container }}   # only if one Dockerfile builds several containers

  deploy:
    needs: build
    uses: D-NAVIO-Project/d-navio-platform/.github/workflows/deploy-component.yml@<version>
    with:
      partner: xyz
      values: deploy/dnavio-values.yaml  # route 1 — on route 2, replace this line (see below)
      environment: dev
      platform-ref: <version>            # the same version as after the @ above
      logs: true                         # print startup logs after deploying
```

---

## What to change

**1. The version.** Replace `<version>` in **three** places with the pipeline
version from the NTUA reply: after `@` in both `uses:` lines, and in
`platform-ref`. All three must be the same.

**2. Your Component ID.** Replace `xyz` (twice) with your Component ID in
lowercase.

**3. Your containers.** List them under `matrix.container`. The names must
match your images: `xyz/<container>`.

**4. Your route.**

| Route | The line in the `deploy` job |
|---|---|
| **1 — Settings file** | `values: deploy/dnavio-values.yaml` (as above) |
| **2 — Your own chart** | Replace it with `chart: deploy/chart` |

**5. Your Dockerfile.** Pick the case that matches your repository:

| Your repository has | Do this |
|---|---|
| **One Dockerfile for all containers** | Keep `dockerfile: Dockerfile` and the `build-args` line. |
| **One Dockerfile per container, in sub-folders** (e.g. `services/inference-api/Dockerfile`) | Replace the `dockerfile` and `build-args` lines with the two lines below. |
| **A single container** | Remove the `strategy` block and `build-args`, and write `image: inference-api`. |

For one Dockerfile per container:

```yaml
      dockerfile: services/${{ matrix.container }}/Dockerfile
      context: services/${{ matrix.container }}   # the folder the Dockerfile's COPY paths start from
```

---

## All settings

**`build`**

| Setting | Meaning | Default |
|---|---|---|
| `partner` | Your Component ID, lowercase | required |
| `image` | Container name; the image is named `<component id>/<image>` | required |
| `dockerfile` | Path to the Dockerfile | `Dockerfile` |
| `context` | The folder sent to the build | `.` (repository root) |
| `build-args` | `KEY=VALUE`, one per line | none |

**`deploy`**

| Setting | Meaning | Default |
|---|---|---|
| `partner` | Your Component ID, lowercase | required |
| `values` | Route 1: your values file | none |
| `chart` | Route 2: the folder of your own chart | none |
| `chart-values` | Route 2: an extra values file for your chart | none |
| `environment` | `dev` or `pilot` | `dev` |
| `platform-ref` | The pipeline version, same as after `@` | `main` |
| `timeout` | How long to wait for your containers to become ready | `5m` |
| `logs` | Print each container's recent logs after a successful deploy | `false` |

> **If your repository is public, so are the pipeline logs.** Never print
> credentials from your code.

---

**Next:** [Deploy and check](Deploy-and-check)
