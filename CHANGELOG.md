# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This image tracks upstream [AUTOMATIC1111 Stable Diffusion Web UI](
https://github.com/AUTOMATIC1111/stable-diffusion-webui) releases, so most
entries correspond to a Web UI version bump along with any base image, CUDA,
Python, torch, xformers, extension or tooling changes that shipped alongside
it.

## [1.10.1.post13] - 2026-12-22

### Added

- Allow extra A1111 command line arguments to be passed with the
  `A1111_EXTRA_ARGS` environment variable. The value is appended to the default
  arguments.

## [1.10.1.post12] - 2026-12-22

### Added

- Install the LoRA Block Weight extension, pinned to commit `d9a20b0`, so LoRA
  strengths can be set per U-Net block with the `lbw=` prompt syntax.

### Updated

- Build on the 2.7.2 base images.

## [1.10.1.post11] - 2026-12-15

### Updated

- Build both cu128 images on the base images with torch 2.11.0 preinstalled.

### Fixed

- Do not install xformers or pass `--xformers` to A1111 on the cu128 variants.
  xformers has no supported `memory_efficient_attention` kernels on Blackwell
  GPUs (compute capability 12.x), which raised `NotImplementedError: No
  operator found for memory_efficient_attention_forward`. A1111 falls back to
  its built-in PyTorch attention optimization instead. xformers stays enabled
  on the cu124 variants.
- Strip `--xformers` from `/workspace/stable-diffusion-webui/webui-user.sh` at
  startup when the image does not ship xformers, so workspaces synced from
  earlier releases are fixed too.

## [1.10.1.post10] - 2026-12-15

### Updated

- Bump base image to 2.7.0.
- Bump Application Manager to 2.0.3.
- Bump CivitAI Downloader to 3.1.0.
- Both cu128 images now install torch 2.11.0 and xformers 0.0.35. This needs
  an NVIDIA driver of R570 or newer.

## [1.10.1.post9] - 2026-12-07

The `.post4` to `.post8` image tags were built from commits in this range but
were never tagged in Git, so their changes are listed here.

### Added

- Multi-variant build matrix with `cu124-py311`, `cu124-py312`,
  `cu128-py311` and `cu128-py312` targets, plus a GitHub Actions workflow that
  builds and pushes them.
- Retry the ReActor clone from Codeberg, which returns 504s often enough to
  fail otherwise reproducible builds.

### Updated

- Bump base image to 2.4.19.
- `cu128-py312` now builds on the CUDA 12.8.1 base image with torch 2.7.1 and
  xformers 0.0.31.post1, since torch 2.7.1 has no cu124 wheels.
- Python 3.12 builds use the system Pillow, `blendmodes>=2024`,
  `tokenizers>=0.14`, `transformers>=4.36` and scikit-image 0.22.0.
- Pin mediapipe 0.10.18, the oldest release still on PyPI that keeps the
  legacy solutions API needed by controlnet_aux.

### Fixed

- Remove TensorFlow, TensorBoard and ml_dtypes from the base image
  site-packages. Their numpy 1.x compiled extensions crash with numpy 2.x and
  broke extensions that import TensorFlow transitively.
- Reinstall scikit-image to fix a numpy binary incompatibility.
- Install the ControlNet extension requirements last so the other extensions
  cannot override them.
- Use the w-e-w/stablediffusion community fork since Stability-AI made the
  original repo private.
- Drop the av version constraint since Deforum installs a compatible av 16.x.

### Changed

- Image tags now include the variant, for example
  `cu124-py311-1.10.1.post9`, instead of a single `${RELEASE}` tag.

## [1.10.1.post3] - 2025-11-18

### Updated

- Bump Python to 3.11.12.
- Bump base image to 2.4.9.
- Bump Application Manager to 1.3.0.

## [1.10.1.post2] - 2025-10-14

### Updated

- Bump base image to 2.4.8.

## [1.10.1.post1] - 2025-10-08

### Updated

- Bump base image to 2.4.7.
- Bump CivitAI Downloader to 3.0.0.

## [1.10.1] - 2025-05-13

### Updated

- Bump A1111 to 1.10.1.
- Bump CUDA to 12.4, base image to 2.4.2, torch to 2.6.0 and xformers to
  0.0.29.post3.
- Keep Python on 3.10.12 after a Python 3.12.9 trial.
- Remove the SDXL models from the image, so the build no longer needs 32GB of
  system memory to cache them.

### Fixed

- Fix the installation of the Dynamic Thresholding extension.
- Fix the Docker build and broken download links.

### Removed

- TensorRT extension, which was breaking several samplers.

## [1.10.0.post7] - 2024-07-31

### Fixed

- Bump the base image for cpio.
- Revert the syncing speedup attempt.

## [1.10.0.post6] - 2024-07-31

### Changed

- Default to not using compression when syncing.

## [1.10.0.post5] - 2024-07-31

### Updated

- Bump base image to 2.2.2.
- Pin transformers to 4.42.4.
- Re-add the Inpaint Anything extension.

### Fixed

- Fix loading SD3 models.
- Do not downgrade protobuf.
- Add better logs and purge caches after installation.

## [1.10.0.post3] - 2024-07-30

### Fixed

- Fix the protobuf breakage that occurred without `--skip-install`.
- Use different sync strategies for different storage types.

## [1.10.0.post2] - 2024-07-30

### Fixed

- Sync when the template name is different.
- Use parallel tar with fast compression and exclusions.

## [1.10.0.post1] - 2024-07-29

### Updated

- Bump base image to 2.1.3.
- Update ui-config.json.

### Changed

- Change the default venv path.
- Improve syncing and add a new sync function.

## [1.10.0] - 2024-07-27

### Updated

- Bump A1111 to 1.10.0.

## [1.9.4.post8] - 2024-07-26

### Updated

- Bump torch to 2.4.0 and xformers to 0.0.27.post2.

## [1.9.4.post7] - 2024-07-16

### Updated

- Bump ControlNet to v1.1.455.

## [1.9.4.post6] - 2024-07-15

### Updated

- Bump base image and ControlNet commit.

## [1.9.4.post5] - 2024-07-10

### Updated

- Bump ControlNet to v1.1.454.

## [1.9.4.post4] - 2024-07-10

### Updated

- Bump torch to 2.3.1 and xformers to 0.0.27.

## [1.9.4.post3] - 2024-07-04

### Updated

- Bump Application Manager to 1.2.0 and 1.2.1.

## [1.9.4.post2] - 2024-07-03

### Updated

- Bump ControlNet to v1.1.452.

## [1.9.4.post1] - 2024-07-02

### Added

- code-server.
- Stable Diffusion Dynamic Thresholding (CFG Scale Fix) extension.

### Updated

- Bump base image to 1.7.0.
- Bump ADetailer to 24.6.0.

### Changed

- Move the installation from the Dockerfile to a bash script.
- Keep the Application Manager on the container disk instead of syncing it.
- Improve syncing.

### Fixed

- Fix model caching.

## [1.9.4] - 2024-05-28

### Updated

- Bump A1111 to 1.9.4.
- Bump CUDA to 12.1.1, base image to 1.3.0, torch to 2.3.0 and xformers to
  0.0.26.post1.

### Fixed

- Fix `CU_VERSION`.

## [1.9.3] - 2024-04-22

### Updated

- Bump A1111 to 1.9.3.

## [1.9.2] - 2024-04-22

### Updated

- Bump A1111 to 1.9.1 and 1.9.2.
- Bump ControlNet to v1.1.445.
- Bump base image to 1.0.2.

### Changed

- Try the TensorRT extension with its polygraphy requirement, then remove it
  again because it removed several samplers.

## [1.9.0] - 2024-04-13

### Updated

- Bump A1111 to 1.9.0.
- Bump CivitAI Browser Plus to v3.5.4.
- Bump base image to 1.0.1.
- Bump Application Manager to 1.0.1 and 1.0.2.

## [1.8.0] - 2024-04-10

### Added

- First tagged release, with A1111 1.8.0, ControlNet v1.1.443, ADetailer
  24.4.0, CivitAI Browser Plus v3.5.2, CivitAI Downloader 2.1.0 and the
  Application Manager.
- Optional `JUPYTER_LAB_PASSWORD`, with no password by default.

### Changed

- Build the image with `docker buildx bake` on CUDA 11.8, torch 2.1.2 and
  xformers 0.0.23.post1.

### Fixed

- Start the SSH service when `PUBLIC_KEY` is not set.
