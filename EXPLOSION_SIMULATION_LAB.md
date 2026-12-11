# Explosion Simulation Lab for Windows

*An independent companion program. It is not part of blastFoam, is not a Windows build of blastFoam, and is not
affiliated with or endorsed by Synthetik Applied Technologies or the OpenFOAM Foundation.*

**Explosion Simulation Lab** is a Windows desktop program for explosives safety, teaching and research. It
computes how the blast wave of a detonating charge travels, reflects and decays in free air, over the ground,
around buildings and inside rooms, with a window in which the site is sketched to scale or built from rooms,
windows and doors typed as numbers.

It was written because blastFoam, the software of this repository, has no graphical interface and runs inside
OpenFOAM on Linux. The program follows physical models and numerical methods that the
[blastFoam User Guide](BlastFoam_User_Guide.pdf) documents, with its own solver written from nothing.
**It contains no source code of blastFoam or of OpenFOAM**, and its results for a given case will differ in
detail from those of blastFoam.

## Download

The installer, a zip of the program folder and the teaching manual (PDF) are attached to the
[releases of this fork](../../releases). Windows 10 or 11, 64-bit; no other software is needed.

The program is proprietary. Its source code is not published here.

## Credits

**blastFoam** is the work of its authors, to whom all credit for it belongs: J. Heylmun, P. Vonk and T. Brewer,
*blastFoam: An OpenFOAM Solver for Compressible Multi-Fluid Flow with Application to High-Explosive
Detonation*, [Synthetik Applied Technologies](https://www.synthetik-technologies.com). blastFoam is licensed
under the GNU General Public License v3 (see [COPYING](COPYING)). Everything else in this repository is
theirs and is unchanged from [synthetik-technologies/blastfoam](https://github.com/synthetik-technologies/blastfoam).

**Explosion Simulation Lab**

- Copyright (c) 2026 International Network Hosting, LLC (INHo.st). All rights reserved.
- Developer: Hasan Ahmed.

The case study of the program uses the dimensions, material properties and results published in Y. Park,
K. Kim, S.-W. Park, S.-G. Yum and J.-W. Baek, *Experimental Evaluation on Blast Resistance of Reinforced
Concrete Structures under Partially Confined Explosion*, International Journal of Concrete Structures and
Materials 18:34 (2024), <https://doi.org/10.1186/s40069-024-00663-2> (open access, CC BY 4.0).

The methods and their sources (the five-equation model of Allaire, Clerc and Kokh; the JWL equation of state;
the HLLC, AUSM+ and Kurganov-Tadmor fluxes; Löhner's error estimator; the afterburn model of Miller; the blast
correlations of Kinney and Graham, Brode, Henrych, Sadovsky and Mills; the structural-response method of Biggs
and of UFC 3-340-02; the effects criteria of IATG 02.20 and IATG 01.80 of the United Nations and of DESR 6055.09
of the US Department of Defense) are listed in the manual, with the open-source libraries the program is built
on.

## What the program covers of blastFoam, and what it does not

| Capability of blastFoam | In Explosion Simulation Lab |
|---|---|
| Compressible Euler equations, finite volumes; two-fluid (five-equation) model | Yes: detonation products and air |
| Equations of state | JWL (TNT constants) and ideal-gas air only; every charge is converted to its TNT equivalent |
| Activation models | *none* (instantaneous) and *linear* (detonation points with delays) |
| Afterburn models | *constant*, *linear*; *Miller* in a reduced form (one burn fraction for the whole charge) |
| Flux schemes | HLLC, AUSM+, Kurganov, Tadmor |
| Time integration | Euler, RK2, RK2-SSP, RK3-SSP, RK4 |
| Adaptive mesh refinement | Yes, block-structured, in 1D, 2D and 3D; *delta* and *Lohner* estimators, a simpler density gradient |
| 1D, 2D axisymmetric, 2D planar and 3D cases; rigid walls, symmetry planes, open boundaries | Yes |
| Peak overpressure and impulse fields, probes | Yes, with arrival time, temperature, tables, maps, animation |
| More than two phases, the other equations of state, other activation models | No |
| Fluid-structure interaction, particles, reacting flow, deflagration to detonation, turbulence, radiation | No |
| Unstructured and body-fitted meshes, MPI on clusters, ParaView output | No |

For any of the capabilities in the last three rows, use blastFoam itself.

## What the program adds

- **A sketch of the site** drawn to scale with the mouse. A 3D case is cut at a chosen height as a building
  plan is, and is shown beside its plan in perspective and in elevation (since version 1.1). Windows and doors
  are cut through the walls and roofs and floors are drawn as slabs (since version 1.2).
- **A structure builder** (since version 1.1). Rooms with their walls, roof, windows, doors and vents, and free
  walls, columns, slabs and polygon bodies, are typed as numbers and drawn at once in plan, elevation and
  perspective with their dimensions. One button turns the structure into a 3D case with a mesh that fits the
  walls and with its gauges. The structures are rigid in the calculation: a wall does not deform or fail, and a
  panel that closes an opening is a plate that is removed when the blast has pushed it a set distance.
- **A TNT-equivalence table** and **a blast calculator** with five handbook correlations, in free air or for a
  charge on the ground, in the open, in a closed room or in a vented room.
- **Effects on people, windows and buildings** (since version 1.2), by published explosives-safety criteria
  (IATG 02.20 and 01.80, DESR 6055.09), each named with its table: eardrum rupture, lung damage and lethality,
  window breakage and the injuries it causes, damage to brick houses and un-strengthened buildings, and the
  quantity distances.
- **A single-degree-of-freedom estimate** of the response of a reinforced-concrete wall or slab. After a run
  every wall, slab, window and door of the case is judged by itself and drawn in the colour of its damage, with
  its deflection history, maps of the zones of injury and a video of the damage as it grows (since version
  1.2). This judgement comes after the flow calculation, in which the structures stay rigid.
- **The case study** of Park et al. (2024).
- **Export** to CSV, Excel, GIF and video.
- **A teaching manual** whose figures and numbers are computed by the program, with two worked examples.

## Teaching and research tool

The pressures, impulses and structural responses are numerical and handbook estimates. They are not test data
and are no substitute for the approved explosives-safety and protective-design manuals, for the judgement of a
qualified engineer, or for tests. The program has no function for designing a charge, a device or an attack.
