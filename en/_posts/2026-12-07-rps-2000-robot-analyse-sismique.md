---
title: "RPS 2000 (2011 version) seismic analysis in Robot: settings and checks"
titre_court: "RPS 2011 seismic analysis in Robot: a practical guide"
description: "RPS 2011 seismic analysis in Robot: the analysis settings, then the five checks the Moroccan code requires, from base shear to torsion."
date: 2026-12-07 09:00:00 +0100
---

Robot Structural Analysis includes the Moroccan seismic code: RPS 2000 and its 2011 version are both in its list of seismic codes. Running a modal response spectrum analysis takes a few minutes. The justification comes afterwards: a mis-reported ψ coefficient, a shear force read at the wrong level or a displacement multiplied twice by K is enough to invalidate a design report.

This article follows the order of the analysis (masses, modes, seismic case, combinations), then details the five checks that RPS 2011 requires and that the engineer has to carry out. Each rule refers to its clause.

If the model comes from Revit, it must be sound before any seismic analysis: a disconnected node distorts the mode shapes. The relevant checks are described in [Revit analytical model: finding disconnected nodes before export](/en/blog/controle-modele-analytique-revit/).

## 1. Seismic masses: W = G + ψQ

The seismic weight is W = G + ψQ (art. 6.2.1.3, eq. 6.2). The coefficient ψ depends on the use of the building (Table 6.1):

| Use | ψ |
|---|---|
| Housing, offices | 0.20 |
| Periodic use by the public: exhibition halls, function halls | 0.30 |
| Restaurants, classrooms | 0.40 |
| Long-term loads: warehouses, libraries, silos | 1.00 |

In Robot, loads become masses through the load case conversion of the modal analysis: G with a factor of 1, Q with the factor ψ.

**Check:** the ψ used for the masses must be the one used in the combinations. Two different values are a common inconsistency.

## 2. Modal analysis: number of modes and combination

RPS requires at least **four modes** for a spatial model and three for a plane model (art. 6.4.3.1). Enough modes should be kept to mobilise most of the mass in each direction. The usual 90% mass threshold is not an RPS requirement, but it avoids leaving out a significant mode.

To combine the modal responses, RPS cites the square root of the sum of the squares. Robot also offers the CQC combination, which is more accurate when two modes have close periods.

## 3. RPS 2011 seismic case: the parameters to enter

The seismic case is defined by four data items from the code:

- **the zones** for acceleration Za and velocity Zv of the municipality (zoning maps, art. 5.2.2);
- **the site**, according to the nature of the soil (Table 5.2);
- **the class** of the building, which sets the importance factor I (Table 3.1);
- **the behaviour factor K**, which depends on the lateral load-resisting system and the ductility level (Tables 3.2 and 3.3).

The earthquake is analysed **separately in each principal direction**: one case along X, one case along Y. RPS accepts that these two separate analyses are sufficient (art. 6.1).

## 4. Accidental combinations

The code combination is G + E + 0.3N + ψQ (art. 7.1, eq. 7.1). Without snow, and with the two directions analysed separately, it gives four combinations:

- G + ψQ + Ex and G + ψQ − Ex;
- G + ψQ + Ey and G + ψQ − Ey.

Every permanent load case enters each combination, including line loads entered in a separate case.

## 5. The five RPS 2011 checks

### 5.1 Base shear

The seismic force used must not be less than **0.90 times** the force from the equivalent static method (art. 6.4.1 b). That method gives F = υ·S·D·I·W / K (art. 6.2.1.3, eq. 6.1). If the modal analysis gives less, the forces are scaled up by the ratio 0.90 F / V modal.

**Common pitfall:** the force to compare is the shear **at the base**, read at the lowest level of Robot's storey table, not the sum of the storey shears.

### 5.2 Inter-storey drift

RPS limits K·Δel to 0.007 h for class I buildings and to 0.010 h for class II (art. 8.4 b, eq. 8.3).

The text does not mention class III, which nonetheless covers ordinary buildings: housing, offices, shops (art. 3.1.1.3). The reason is historical. RPS 2000 had only two classes, and its class II was that of ordinary buildings. The 2011 version split this class into class II (buildings open to the public) and class III (ordinary buildings), without amending article 8.4. The 0.010 h limit, set in 2000 for ordinary buildings, therefore remains the consistent reading for class III.

The tricky point is the factor K. Robot divides the seismic forces by K, but it displays **unreduced** displacements: they already equal K·Δel and are compared directly with the limit, without multiplying again. The test that demonstrates this, and how to check it on your own model, are detailed in [Seismic displacements in Robot: should they be multiplied by K?](/en/blog/deplacements-sismiques-robot-coefficient-k/).

### 5.3 Total lateral displacement

The total lateral displacement is limited to 0.004 H, H being the total height of the building (eq. 8.4). It is read in the storey table: it is the largest displacement of a node, torsion included, not the sum of the storey drifts, which may be smaller.

Unlike equation 8.3, equation 8.4 does not involve K. Read literally, the total displacement is assessed, like Δel, under the reduced design actions: it is the value displayed by Robot divided by K. Comparing it as displayed with 0.004 H remains acceptable, but makes the check K times stricter.

### 5.4 Stability index θ

At each storey, θ = K·W·Δel / (V·h) (art. 8.2.3, eq. 8.1), with W the weight above the storey and V the storey shear. With Robot's results, K·Δel is the displayed drift and V the reduced shear: θ = W·δ / (V·h), without multiplying by K a second time.

- θ ≤ 0.10: stability satisfied;
- 0.10 < θ ≤ 0.20: second-order effects must be taken into account;
- θ > 0.20: stability not satisfied.

### 5.5 Torsion: eccentricities e1 and e2

At each level, the seismic force is offset by e1 = 0.5e + 0.05L in one direction, then by e2 = 0.05L in the other (art. 6.5, eq. 6.10). The eccentricity e is the distance between the centre of mass and the centre of rigidity, perpendicular to the direction of the earthquake; L is the floor dimension in that same direction.

Robot's storey table gives the coordinates of both centres at each level, so e follows directly. Entering 0.05L as the actual eccentricity is a common mistake: the accidental part is then counted twice.

## Before signing the design report

Robot carries out the analysis; compliance with RPS still has to be demonstrated. Five checks are enough to rule out the most common errors:

- the same ψ in the masses and in the combinations;
- the base shear, at least 0.90 times the static force;
- Robot's displacements taken as displayed for inter-storey drift (they already include K), and divided by K for the total displacement (literal reading of eq. 8.4);
- the index θ computed with Robot's drift and the reduced shear;
- the eccentricity derived from the coordinates of the centres of mass and rigidity.
