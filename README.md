<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN Stellarator Core — README
-->

<div align="center">
  <img src="docs/assets/repo_header.png"
       alt="Non-planar coils surround the twisted magnetic surface of a stellarator.">
</div>

# SCPN Stellarator Core

[![CI](https://github.com/anulum/scpn-stellarator-core/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-stellarator-core/actions/workflows/ci.yml)
[![CodeQL](https://github.com/anulum/scpn-stellarator-core/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-stellarator-core/actions/workflows/codeql.yml)
[![Pre-commit](https://github.com/anulum/scpn-stellarator-core/actions/workflows/pre-commit.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-stellarator-core/actions/workflows/pre-commit.yml)
[![Security audit](https://github.com/anulum/scpn-stellarator-core/actions/workflows/security-audit.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-stellarator-core/actions/workflows/security-audit.yml)
[![Docs](https://github.com/anulum/scpn-stellarator-core/actions/workflows/docs.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-stellarator-core/actions/workflows/docs.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/anulum/scpn-stellarator-core/badge)](https://scorecard.dev/viewer/?uri=github.com/anulum/scpn-stellarator-core)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24958716.svg)](https://doi.org/10.5281/zenodo.24958716)
[![License: AGPL-3.0-or-later](https://img.shields.io/badge/License-AGPL--3.0--or--later-blue.svg)](LICENSE)
[![Commercial license available](https://img.shields.io/badge/Commercial_license-available-success.svg)](mailto:protoscience@anulum.li?subject=SCPN%20Stellarator%20Core%20Commercial%20License)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)

Governed device-family repository for stellarator-class fusion systems within
the SCPN Reactor Systems Research Group. This repository is the designated
owner of device-level truth for the three stellarator-family configurations of
the SCPN Phase Orchestrator reactor registry: `stellarator`
(three-dimensional torus), `heliotron` (helical-coil torus), and `torsatron`
(continuous-helical-coil torus).

**Evidence maturity: `computational_prototype`** (per-capability; ADR 0002).
Two capabilities are implemented: the device configuration model —
validated parameter objects with documented consistency estimates,
canonical serialisation, and a data-only SPO registry pin
(evidence: `VALIDATION.md#device-configuration-model`) — and the
diagnostic and clock semantics model — synthetic channel and clock
declarations aligned fail-closed with the pinned SPO observability
catalogue (ADR 0003, evidence:
`VALIDATION.md#diagnostic-and-clock-semantics`). No parameter set or
channel describes any real machine or diagnostic; the claim inventory
is empty and verified by the domain validator.

## Scope

This repository owns, for the stellarator device family:

- the device boundary: plant and experiment truth, discharge lifecycle, and
  configuration policy for stellarators, heliotrons, and torsatrons — devices
  whose rotational transform is produced by external non-axisymmetric coil
  systems rather than by a driven plasma current;
- diagnostic semantics, three-dimensional reference frames, and clock
  identity declarations;
- actuator-response model boundaries and the declared safety envelope;
- the device-owned CONTROL adapter specification (observation, state, and
  actuator-capability schemas; replay fixtures contract; explicit
  no-direct-actuation semantics);
- the binding to the SCPN Phase Orchestrator reactor registry
  (version `1.0.0`, digest
  `786d9542ce76c56dd7748fa948b17efed6c073525e527ce90e6d5e29a2d00090`);
- the machine-readable domain manifest `reactor-domain.json` and the derived
  Studio portfolio descriptor (integration state `not_federated`).

## Explicit exclusions

- **Axisymmetric tokamaks** (conventional and spherical): `SCPN-TOKAMAK-CORE`.
- **Reversed-field pinch**: `SCPN-RFP-CORE`. **Spheromak**:
  `SCPN-SPHEROMAK-CORE`. **Field-reversed configuration**: `SCPN-FRC-CORE`.
- **Solver mathematics and validation evidence**: `SCPN-FUSION-CORE` remains
  the canonical owner of shared solver surfaces — explicitly including its
  current three-dimensional equilibrium and stellarator solver work — until
  an exact surface passes the reactor family migration gate. No solver code
  exists in, or was copied into, this repository.
- **Typed signal semantics and comparability**: `SCPN-PHASE-ORCHESTRATOR`
  (review-only output; never actuation).
- **Control admission and action formation**: `SCPN-CONTROL` is the sole
  software authority that forms an admitted `ControlAction`.
- **Machine protection**: independent systems retain the final veto; nothing
  in this repository participates in, or substitutes for, that path.
- **Portfolio presentation, identity, entitlement, and execution gating**:
  `SCPN-STUDIO`.

## Non-claims

This repository is not machine-ready, not safety-certified, and not
reactor-ready. It contains no implemented solver, no controller, no
benchmark result, no experimental correlation, no dataset, and no published
artefact, and no parameter set describes or validates any real machine. Coil-set optimisation strategies (quasi-symmetry classes, island
divertor layouts) and fuel-cycle choices are configuration facets of the
stellarator family, not separate claims. No capability has reached any
evidence-maturity state beyond `computational_prototype`.

## Installation

The package needs Python 3.13 or later and has no runtime dependencies. It is
installed from this repository; it is not on PyPI yet.

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install "scpn-stellarator-core @ git+https://github.com/anulum/scpn-stellarator-core.git@v0.1.0"
```

For an environment whose every download is checked against a hash, install
from a checkout of the release tag. The build back-end comes from its own
hash-locked set first, and the package is then built without build
isolation, so pip fetches nothing unhashed:

```bash
git clone --branch v0.1.0 https://github.com/anulum/scpn-stellarator-core.git
cd scpn-stellarator-core
python -m pip install --require-hashes -r requirements-build.txt
python -m pip install --no-build-isolation --no-deps .
```

## Quick start

Validate a synthetic heliotron configuration and read its advisory
consistency report, which compares the declared aspect ratio and
volume-averaged beta with the stellarator bounds the configuration model
declares. The parameter set describes no real machine; the registry pin
is the one this repository binds to.

```python
from scpn_stellarator_core import configuration_from_record

record = {
    "identifier": "heliotron",
    "geometry": {
        "major_radius_m": 5.0,
        "average_minor_radius_m": 0.5,
        "field_periods": 5,
        "rotational_transform": 1.0,
    },
    "coils": {"kind": "helical", "coil_count": 2, "auxiliary_coil_count": 4},
    "limits": {
        "field_on_axis_t": 2.5,
        "volume_averaged_beta_percent": 3.0,
        "flat_top_duration_s": 100.0,
    },
    "registry": {
        "version": "1.0.0",
        "digest_sha256": "786d9542ce76c56dd7748fa948b17efed6c073525e527ce90e6d5e29a2d00090",
    },
}
configuration = configuration_from_record(record)
print(configuration.digest_sha256())
aspect = configuration.geometry.aspect_ratio
findings = configuration.consistency_report()
print(f"aspect ratio {aspect:.1f}, findings {len(findings)}")
```

It prints the configuration digest, the aspect ratio and the number of
findings:

```text
d4554762e9057b76a06dedd8927401275be6bf3701e9e39e898fd552cca721bb
aspect ratio 10.0, findings 0
```

`tests/test_readme_quick_start.py` runs this example and compares its output
with the text above. The tutorial
[`docs/tutorials/heliotron.md`](docs/tutorials/heliotron.md) continues
from here to the complete level-0 record.

## Architecture

The five-surface boundary (governing physics, driver and energy delivery,
plant lifecycle, diagnostics and clocks, solver/evidence/control contract)
and the position of this repository in the SCPN ecosystem are defined in
[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and fixed by
[`docs/adr/0001-repository-boundary.md`](docs/adr/0001-repository-boundary.md).
The threat model is in [`docs/THREAT_MODEL.md`](docs/THREAT_MODEL.md); the
CONTROL adapter contract is in
[`docs/CONTROL_ADAPTER_SPECIFICATION.md`](docs/CONTROL_ADAPTER_SPECIFICATION.md).

## Validation

Every gate currently active in this repository is listed in
[`VALIDATION.md`](VALIDATION.md). Local checks include:

```bash
make lint        # ruff, pydoclint, bandit, import contracts, declared dependencies
make typecheck   # mypy --strict and basedpyright
make test        # pytest with 100 % statement and branch coverage, then with runtime type checks
make validate    # domain manifest, descriptor, inventory, workflow and public API checks
make links       # strict documentation site and its internal links
make changelog   # change fragments render
make docs        # documentation encoding and relative links
```

Run the tests relevant to the changed behaviour during local development.
Before an owner-authorised push, `make test` runs the full suite with 100 %
statement and branch coverage of `src/` and `tools/`, and `make preflight`
runs the complete gate sequence. CI enforces the same typing and coverage
scope.

## Security

See [`SECURITY.md`](SECURITY.md) for the supported states and the private
reporting route (<protoscience@anulum.li>).

## Licensing

AGPL-3.0-or-later for the public repository, with a commercial licence
available (see [`NOTICE.md`](NOTICE.md)). Licence texts are under
[`LICENSES/`](LICENSES/); machine-readable licensing metadata follows
REUSE 3.x (`REUSE.toml`).

## Citation

Citation metadata is provided in [`CITATION.cff`](CITATION.cff). Every release
is archived on Zenodo under the concept DOI
[10.5281/zenodo.24958716](https://doi.org/10.5281/zenodo.24958716), which always
resolves to the latest version. The source archive of version 0.1.0 has the
version DOI [10.5281/zenodo.24958717](https://doi.org/10.5281/zenodo.24958717).

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/anulum_logo.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-10-19. Requests for permission: contact the
rightsholder through the contact listed in this repository.
