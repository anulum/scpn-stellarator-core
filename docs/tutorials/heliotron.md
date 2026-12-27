<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN Stellarator Core — tutorial: a heliotron declaration
-->

# Tutorial: a heliotron from declaration to canonical record

This page follows one synthetic design through the package: a validated
configuration, what a diagnostic of it may claim, and the canonical record that
others can check. The package holds no physics model yet, and this page says so at
its end. The numbers describe no real machine. Every example runs in the test suite,
so the output shown is the output of the code.

## Declare the configuration

A configuration names its device class, the shape of the plasma, the coils, the
operating limits, and the registry version that the class identifier comes from.

```pycon
>>> from scpn_stellarator_core import (
...     CoilRealisation,
...     DeviceConfiguration,
...     OperationalLimits,
...     RegistryBinding,
...     StellaratorGeometry,
... )
>>> registry = RegistryBinding(
...     version="1.0.0",
...     digest_sha256="786d9542ce76c56dd7748fa948b17efed6c073525e527ce90e6d5e29a2d00090",
... )
>>> configuration = DeviceConfiguration(
...     identifier="heliotron",
...     geometry=StellaratorGeometry(
...         major_radius_m=5.0,
...         average_minor_radius_m=0.5,
...         field_periods=5,
...         rotational_transform=1.0,
...     ),
...     coils=CoilRealisation(kind="helical", coil_count=2, auxiliary_coil_count=4),
...     limits=OperationalLimits(
...         field_on_axis_t=2.5,
...         volume_averaged_beta_percent=3.0,
...         flat_top_duration_s=100.0,
...     ),
...     registry=registry,
... )
>>> configuration.geometry.aspect_ratio
10.0
>>> configuration.consistency_report()
()

```

A heliotron has continuous helical windings, so the same class with modular coils is
refused:

```pycon
>>> from dataclasses import replace
>>> replace(
...     configuration,
...     coils=CoilRealisation(kind="modular", coil_count=50, auxiliary_coil_count=0),
... )
Traceback (most recent call last):
    ...
scpn_stellarator_core.errors.DeviceConfigurationError: identifier: heliotron requires a helical coil realisation, got 'modular'

```

A design that is valid but unusual is accepted and reported. The message names the
field and the declared bound:

```pycon
>>> compact = replace(
...     configuration, geometry=replace(configuration.geometry, major_radius_m=1.0)
... )
>>> for finding in compact.consistency_report():
...     print(f"{finding.field}: {finding.message}")
geometry.aspect_ratio: aspect ratio 2.000 is below the declared stellarator aspect-ratio bound 3.0

```

## What a diagnostic of this device may claim

A diagnostic plan binds each channel to one phenomenon of a catalogue. The class of
the phenomenon decides what its signal can be: a profile has no phase, and only a
resolved mode carries one that was derived from measurements.

```pycon
>>> from scpn_stellarator_core import APPLICABLE_CANDIDATES
>>> for candidate in APPLICABLE_CANDIDATES:
...     print(f"{candidate.phenomenon}: {candidate.observability_class}")
magnetic equilibrium, geometry, and transport profiles: noncyclic_feature
spatially and temporally resolved MHD mode: derived_cyclic
model-owned synthetic oscillator coordinate: numerical_only

```

Each class asks for its own evidence before a channel is accepted:

```pycon
>>> for item in sorted(APPLICABLE_CANDIDATES[0].required_evidence):
...     print(item)
calibration
clock_epoch
coordinate_frame
provenance
quality
uncertainty
units
validity

```

## The canonical record

The configuration is written as canonical bytes with one digest. Reading them gives
the same configuration back:

```pycon
>>> from scpn_stellarator_core import configuration_from_bytes
>>> data = configuration.canonical_bytes()
>>> configuration.digest_sha256()
'd4554762e9057b76a06dedd8927401275be6bf3701e9e39e898fd552cca721bb'
>>> configuration_from_bytes(data) == configuration
True

```

The same content in another spelling is refused, so one configuration has one digest:

```pycon
>>> configuration_from_bytes(data + b"\n")
Traceback (most recent call last):
    ...
scpn_stellarator_core.errors.DeviceConfigurationError: record: non-canonical document is rejected

```

## Where to go next

- [Architecture](../ARCHITECTURE.md) places the package among its neighbours and names
  what it does not hold: no equilibrium, transport or coil model.
- [ADR 0002](../adr/0002-device-configuration-model.md) explains the configuration
  model.
- [ADR 0004](../adr/0004-signal-frame-clock-depth.md) describes the signals, frames and
  clocks of a diagnostic plan.
