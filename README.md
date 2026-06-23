# can-autoresearch

> Reverse-engineering vehicle CAN-bus traffic on an **edge device** — an automated
> "research loop" plus on-device LLM workflows for decoding what a car's bus is saying.

## Overview

`can-autoresearch` runs on a CAN-bus-capable **edge device** (an OBD-II / CAN dongle
or similar in-vehicle compute unit) and aims to:

- **Reverse-engineer CAN-bus traffic** — find which arbitration IDs, bytes, and bits
  carry which vehicle signals (speed, gear, lights, steering, brake, indicators, …),
  with a measurable, self-improving research loop rather than manual guesswork.
- **Build an MCP server** for CAN access, so the bus is reachable from LLM-driven
  tooling.
- **Experiment with on-device LLM workflows** — including a pretrained "foundation"
  model for raw CAN streams.

The project is **edge-device-agnostic**; the reference hardware used during
development is an **AutoPi TMU CM4** (a Raspberry Pi CM4-based dongle) — see
[`edge/`](edge/) for device-specific details.

### Inspiration & related work

The "autoresearch" idea — an autonomous, graded, self-iterating research loop — draws
on:

- [karpathy/autoresearch](https://github.com/karpathy/autoresearch)
- [MaxRobinsonTheGreat/fractalsearch](https://github.com/MaxRobinsonTheGreat/fractalsearch)

### Research papers

- **Foundation CAN LM: A Pretrained Language Model for Automotive CAN Data** —
  <https://arxiv.org/html/2602.00866v1>
- **CANdid: An Open-Access Annotated Dataset of Vehicle CAN Bus Traffic**
  (Howson et al., USENIX VehicleSec '25) —
  <https://www.usenix.org/system/files/vehiclesec25-howson.pdf>

### Dataset

- **CANdid** (University of Adelaide, CC BY 4.0) — real captures from 10 vehicles:
  candump CAN traces + timestamped action labels + GPS + metadata —
  <https://adelaide.figshare.com/articles/dataset/CANdid/29068553?file=54550949>

## Repository layout

```
can-autoresearch/
├── README.md      ← this file — project overview
├── edge/          ← everything that runs ON the edge device
│                    (CAN capture, the reverse-engineering loop, MCP server, …)
│                    reference hardware: AutoPi TMU CM4
└── <TODO>/        ← TODO: second top-level component, named later
                     (decided by an agent running on the box)
```

<!-- TODO: name and add the second top-level folder (the "box" component). -->

## Getting started

<!-- TODO: top-level quick-start once the edge code is migrated in. -->
See [`edge/README.md`](edge/README.md) for how the device is set up and how to bring
the CAN interfaces up.

## Status

Early scaffolding. The existing `autopi-canresearch` project is being migrated into
this repository step by step.

<!-- TODO: migrate experiment loop / capture / reveng / validate code into edge/. -->
<!-- TODO: migrate foundation-model (training / dataset prep) code. -->
<!-- TODO: add the MCP server. -->

## License

<!-- TODO: choose and add a license. -->
