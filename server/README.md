# Server

Everything in this folder runs **on the server** — the heavier off-vehicle
compute the edge device can't do: dataset aggregation and prep, foundation-model
training and evaluation, and serving model checkpoints back to `edge/`.

The project is edge-device-agnostic, and the server side is the same: it has no
hard dependency on any particular machine. The setup below documents the
**reference server** used during development — a single workstation-class box —
but anything that can host the toolchain (a bigger multi-GPU node, a cloud
instance, …) works equally well.

<!-- TODO: document the minimum requirements a *generic* server must meet
     (NVIDIA GPU + recent CUDA, x86_64, enough disk for the dataset store) so
     non-reference machines are covered. -->

## Role

The edge device captures CAN traffic and runs the on-vehicle research loop; the
server does the work that doesn't fit on a dongle:

- **Dataset prep / aggregation** — collect raw `candump` traces (from the edge
  and from public corpora such as CANdid), normalise/decode them, and build the
  training datasets.
- **Foundation-model training & evaluation** — pretrain and fine-tune the CAN
  language model on the aggregated data, then evaluate it.
- **Checkpoint exchange** — hand trained model checkpoints back to `edge/` so
  the on-device workflows can use them; ingest new captures coming the other
  way.
- **Heavier compute generally** — long batch jobs, large in-memory datasets, and
  anything GPU-bound that the edge device has neither the power budget nor the
  thermal headroom to run.

The two halves coordinate through this monorepo (shared code / config) plus a
dataset-and-checkpoint exchange — see [How it connects to the edge](#how-it-connects-to-the-edge).

## Hardware (reference server)

| Component | Hardware                                              | Notes                                                                 |
|-----------|-------------------------------------------------------|-----------------------------------------------------------------------|
| CPU       | **Intel Xeon E5-1630 v3** @ 3.70 GHz                  | 4 cores / 8 threads (Haswell-EP), x86_64.                             |
| GPU       | **NVIDIA Quadro M4000**, 8 GB GDDR5                   | Maxwell (compute capability 5.2), no Tensor cores. Drives dataset prep and prototyping/fine-tuning of small models comfortably; large-scale pretraining wants a bigger card — see below. |
| RAM       | **32 GB**                                             | Comfortable for dataset prep; the training set is kept on disk and streamed. |
| Storage   | **256 GB** Samsung NVMe SSD                           | Hosts OS + the dataset/checkpoint store. Fast random reads help trace decoding. |

> The reference GPU is modest by foundation-model standards. It's sized for
> **dataset work and prototyping**, not weeks-long pretraining runs. Treat the
> training pipeline as portable to a larger GPU (or a cloud node) when the model
> grows.

<!-- TODO: confirm/adjust the storage budget once the dataset store layout and
     retention policy are decided. -->

## Platform / OS

- **OS:** Debian GNU/Linux **13 (trixie)**, x86_64.
- **Kernel:** `6.12.x` (`amd64`).
- **GPU stack:** NVIDIA proprietary driver (550.x series) with **CUDA 12.4**.
- **Python:** system **Python 3.13**, with [`uv`](https://docs.astral.sh/uv/) for
  fast, reproducible virtualenvs and dependency locking.
- **Containers:** **Docker** is available for pinning the CUDA/PyTorch toolchain
  to a known-good image, independent of the host's CUDA packages.

> The Maxwell-generation GPU is supported by CUDA 12.4 but is deprecated in newer
> CUDA releases; pin the CUDA/PyTorch versions (via `uv` lockfile or a Docker
> image) so a host upgrade can't silently drop support.

<!-- TODO: decide and document the canonical environment — bare-metal uv venv vs.
     a pinned CUDA/PyTorch Docker image — and add the lockfile / Dockerfile. -->

## How it connects to the edge

The server and the edge device exchange two things: **captures in, checkpoints
out.**

- **Code & config** travel through this **git monorepo** — it's the single source
  of truth shared by both `edge/` and `server/`.
- **Captures (edge → server):** raw `candump` traces recorded on the edge device
  are pulled over the local network into the server's dataset store, where they
  feed dataset prep.
- **Checkpoints (server → edge):** trained model checkpoints are published back
  to the edge device for on-device inference, transported the same way.

The transport itself is intentionally generic — any file sync over the local
network (or a shared/mounted filesystem) works; nothing in the pipeline assumes a
specific link. No device addresses, credentials, or network topology are baked
into this repo.

<!-- TODO: pin down the concrete exchange mechanism (sync command / shared mount /
     checkpoint registry) and document the directory layout of the dataset +
     checkpoint store once it lands. -->

## Quick start

Bring up the Python environment with `uv`:

```bash
# from server/
uv venv                 # create the virtualenv
uv sync                 # install pinned dependencies (once the lockfile lands)
```

Verify the GPU is visible to the toolchain:

```bash
nvidia-smi              # driver + GPU present
python -c "import torch; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))"
```

Recommended toolchain:

```bash
# dataset prep / CAN decoding (shared with edge/)
uv pip install python-can cantools     # cantools = DBC decode; python-can = scripting

# training / evaluation
uv pip install torch                   # CUDA build matching the host driver
```

<!-- TODO: add the real training entry point (e.g. `uv run train ...`) and the
     dataset-prep command once the code is migrated. -->

## Code

<!-- TODO: migrate foundation-model training / evaluation code here. -->
<!-- TODO: migrate dataset prep / aggregation (trace ingest, decode, dataset build) here. -->
_Not yet migrated — see the project root README for status._
