---
title: "Seismic displacements in Robot: should they be multiplied by K?"
titre_court: "Robot seismic displacements: multiply by K?"
description: "Robot divides seismic forces by K, but not displacements. A test on an RPS 2011 frame and what it means for the checks of article 8.4."
date: 2026-12-07 10:00:00 +0100
---

RPS 2011 checks displacements in the form K·Δel, where Δel is the displacement computed under the actions reduced by the behaviour factor K. In Robot, the question comes up in every design report: are the displacements displayed for a seismic case the Δel, to be multiplied by K, or are they already multiplied?

A simple test answers it, and the answer is clear: **Robot divides the forces by K, but displays unreduced displacements.** They must not be multiplied a second time.

## 1. What the code says

The factor K reduces the design seismic force to account for the ability of the structure to dissipate energy through inelastic behaviour (art. 3.3.4, Table 3.3). The equivalent static method states it directly: F = υ·S·D·I·W / K (art. 6.2.1.3, eq. 6.1).

Commentary 3.1 gives the counterpart: under the actual earthquake, inelastic deformations can be several times larger than elastic deformations. The code accounts for this in two checks:

- **inter-storey drift**: K·Δel ≤ 0.007 h (class I) or 0.010 h (class II, and class III by consistency with RPS 2000), art. 8.4 b, eq. 8.3;
- **stability index**: θ = K·W·Δel / (V·h), art. 8.2.3, eq. 8.1.

In both cases, Δel is the displacement obtained under the design actions, that is, under the forces reduced by K. The product K·Δel brings this displacement back to its actual value.

## 2. The test

### Model

| Item | Value |
|---|---|
| Structure | Reinforced concrete frame, 3 storeys of 3.00 m, one 5.00 m bay (X) and one 4.00 m bay (Y) |
| Columns | 30 × 30 cm, fixed at the base |
| Beams | 25 × 45 cm |
| Masses | 3.57 t at each floor node (14.3 t per level) |
| Modal analysis | 6 modes |

![Reinforced concrete test frame: 3D view and plan view, earthquake along X](/assets/blog/deplacements-k/01-modele-en.png)

### Seismic case

Robot's RPS 2011 case, direction X: class III, site S1, zones Zv = 3 and Za = 3, all other settings at their defaults. The same case is computed twice, changing only K.

### Results

| Result | K = 1.0 | K = 3.5 |
|---|---|---|
| UX displacement level 1 | 2.780 mm | 2.780 mm |
| UX displacement level 2 | 5.903 mm | 5.903 mm |
| UX displacement level 3 | 7.721 mm | 7.721 mm |
| Base shear | 71.82 kN | 20.52 kN |

The base shear is divided exactly by 3.5 (71.82 / 20.52 = 3.50). The force at each level follows the same ratio:

![Seismic forces per level for K = 1 and K = 3.5: all divided by 3.5](/assets/blog/deplacements-k/02-efforts-reduits-en.png)

The displacements, on the other hand, do not change: the deformed shape is the same to the thousandth of a millimetre.

![Deformed shape of the frame for K = 1 and K = 3.5: identical displacements at every level](/assets/blog/deplacements-k/03-deplacements-en.png)

The same test run with Robot's RPS 2000 case, for K = 1, 2 and 3.5, shows the same behaviour: forces divided by K, identical displacements.

## 3. Interpretation

In a linear analysis, forces divided by K produce displacements divided by K. If Robot displayed Δel, the level 3 displacement would have dropped from 7.721 mm to 7.721 / 3.5 = 2.206 mm. It stayed at 7.721 mm: the displayed displacements do not depend on K, as if Robot multiplied them back by K before displaying them.

The displacements of an RPS seismic case in Robot are therefore **K·Δel**, the actual displacement the code sets out to limit. The forces, for their part, are reduced, and they are the ones used for the reinforcement design.

## 4. Consequences for the design report

| Check | With Robot's results |
|---|---|
| Inter-storey drift (art. 8.4 b) | The displayed drift is compared directly with 0.007 h (class I) or 0.010 h (classes II and III) |
| Total displacement Δg ≤ 0.004 H (eq. 8.4) | The displayed value divided by K (see below) |
| Stability index θ (art. 8.2.3) | θ = W·δ / (V·h), with δ the displayed drift and V the reduced storey shear |

**The case of the total displacement.** Unlike equation 8.3, equation 8.4 does not involve K. Read literally, the total displacement is assessed, like Δel, under the reduced design actions: it is the value displayed by Robot divided by K. Comparing it as displayed with 0.004 H remains acceptable, but makes the check K times stricter.

The opposite mistake, multiplying by K a second time, does not endanger the structure: it overestimates the drifts and θ by the factor K, between 2 and 5 for a reinforced concrete frame. But it leads to declaring compliant structures non-compliant, and to stiffening them for no reason.

## 5. Checking your own model

The behaviour described here was observed in Robot 2026. Checking it on another model or another version takes two minutes:

1. note the displacement of a node at the top and the base shear for the seismic case;
2. open the case parameters, replace K with 1, then run the analysis again;
3. compare: the base shear must be multiplied by K, which confirms the change has been taken into account. If the displacement does not change, Robot already displays K·Δel.

## Conclusion

In Robot, for an RPS 2011 seismic case:

- the **forces** are reduced by K;
- the **displacements** are not: they already equal K·Δel and are compared directly with the inter-storey drift limit; for the total displacement, whose formula does not contain K, they are divided by K under a literal reading.

This test complements the general procedure described in [RPS 2000 (2011 version) seismic analysis in Robot: settings and checks](/en/blog/rps-2000-robot-analyse-sismique/).
