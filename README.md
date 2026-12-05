# The Late Sample Trap — OpenEMS OCPP meter values

![A late meter sample replaces the stored reference: 4,400 W observed at the next sample](figures/01-late-sample-trap.png)

**A late meter sample leaves the reported power unchanged, but changes the next one.**

When an OCPP charge point reports cumulative energy, OpenEMS can derive charging power from consecutive samples. In OpenEMS `664a534` ([PR #4151](https://github.com/OpenEMS/openems/pull/4151)), this applies to EVCS configurations without a configured `Power.Active.Import` measurand. For such configurations, a meter sample whose timestamp is not newer than the stored reference has two effects:

- the immediately reported power stays unchanged;
- the stored `ChargingProperty` reference (energy and timestamp) is replaced by the late sample.

The next chronological sample's power is then computed over a window that starts at the late sample.

This is a public summary of a completed private verification study by VolMax Studio Lab d.o.o. (4 December 2026). It is a **technical showcase, not an independently reproducible package**. The question was asked publicly in [PR #4151](https://github.com/OpenEMS/openems/pull/4151#issuecomment-7411508584) and has no maintainer answer yet.

## The synthetic scenario

| Sample | Timestamp | Cumulative energy | Arrival |
| --- | ---: | ---: | --- |
| A | 0 s | 10,000 Wh | 1st |
| B | 60 s | 10,100 Wh | 2nd |
| C | 30 s | 10,090 Wh | 3rd (**late**) |
| D | 120 s | 10,200 Wh | 4th |

| | Power at D | Kind of value |
| --- | ---: | --- |
| OpenEMS `664a534`: reference replaced by C | **4,400 W** | Observed in the run |
| VolMax-proposed policy: keep the newer reference B | 6,000 W | Analytical reference: (10,200 − 10,100) Wh over 60 s |

The 6,000 W value is **not an OpenEMS requirement**. It is what a reject-non-newer admission policy, proposed by VolMax, would produce. Other reasonable policies exist, for example accepting the latest arrival, ordering samples by time, or flagging and holding late samples.

The 4,400 W value is the observed runtime value at D. In these runs the test stops at its check of the stored reference, so the value at D is recorded but not separately asserted.

For a malformed input, in which C has the same timestamp as B (60 s) but a lower cumulative energy (10,000 Wh), the next value was observed at **12,000 W**.

## Separately: reconnect handling

After a charge point reconnects and the old session closes, an outbound request now reaches the replacement session. Only the dispatch of a synthetic `DataTransfer` request was verified. Executing `SetChargingProfile` or any other power-limit command, a vendor implementation, a confirmation from the charger, and physical power regulation were **not** verified.

## How it was established

Reproduced in a native Gradle 9.9.3 run (Gradle JVM: OpenJDK 25.0.5.1). The JVM of the forked test worker is not separately attested. The final round of internal adversarial review, conducted by a separate AI agent within VolMax Studio Lab, concluded **Verified with Limitations (Bounded)**. That review inspected the archived evidence. It did not repeat the execution. This was not an external independent review or peer review.

## What is not established

- **No documented policy.** OpenEMS documents no sample-admission policy. The behaviour conflicts with the VolMax-proposed policy, not with a documented upstream contract.
- **No OCPP 1.6 conflict.** The behaviour does not conflict with an OCPP 1.6 requirement. The OCA test case `TC_036_CS` requires charge points to send queued values in chronological order; it does not define how a central system admits late values.
- **No physical or field claim.** Physical charger behaviour and field safety are not established. All inputs are synthetic, and the values depend on them.
- **Scope.** Only energy-derived power in the OCPP server module, and only for configurations without a `Power.Active.Import` measurand.
- **Not reproducible from this package.** The test code and the execution evidence remain private.

Context: in the PR discussion, a maintainer noted that EVCS is being deprecated in favour of EVSE.

## Audited software

| Item | Value |
| --- | --- |
| Upstream | [OpenEMS/openems](https://github.com/OpenEMS/openems), module `io.openems.edge.evcs.ocpp.server` |
| Commit | `664a534be6dea9e839f9fdaf18f23fe717e0a742` ([PR #4151](https://github.com/OpenEMS/openems/pull/4151), merged into `develop` on 30 Nov 2026) |

## Contents

| Path | Content |
| --- | --- |
| `README.md` | This summary |
| `figures/01-late-sample-trap.png`, `.svg` | Headline figure |
| `data/verification-summary.json` | Scenario values, each marked as observed or analytical |
| `PROVENANCE.md` | Where the numbers come from |
| `RIGHTS.md` | Rights and attribution |
| `SHA256SUMS` | Package manifest |

## Attribution

OpenEMS is developed by the OpenEMS Association and contributors and is distributed under its own open-source licenses. PR #4151 was authored by scienceworks-germany. This package contains no OpenEMS source code. It names the module, class and commit to identify what was examined. Naming them does not imply endorsement by their authors.

---

VolMax Studio Lab d.o.o. · Independent Technical Verification · [www.volmax-studio.rs](https://www.volmax-studio.rs) · volmax.core@gmail.com
Copyright © 2026 VolMax Studio Lab d.o.o. All rights reserved. See [RIGHTS.md](RIGHTS.md).
