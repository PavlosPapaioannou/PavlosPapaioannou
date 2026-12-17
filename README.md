## Hi, I'm Pavlos Papaioannou

Civil engineer (National Technical University of Athens) working on
**computational mechanics and earthquake engineering**: nonlinear finite
element analysis, structural dynamics, and scientific machine learning.

### Currently

Developing **RCFrameLab**, a set of two Python projects built on **OpenSeesPy** for the seismic design
and assessment of multi-storey reinforced-concrete frame buildings.

#### RCFrameLab – Elastic
*Linear seismic analysis and Eurocode design of RC frame buildings*

A Python and **OpenSeesPy** pipeline that takes a reinforced-concrete frame building from its geometry and
loads to the reinforcement of its members. Regular and set-back buildings are modelled as 3D elastic frames
with cracked stiffness, rigid joint offsets, rigid floor diaphragms and T- and L-beams with an effective
flange width.

- **Analysis:** gravity, modal, response spectrum (CQC) and linear time history.
- **Design demand:** gravity and response spectrum results, enveloped over five accidental-eccentricity scenarios.
- **Design to Eurocode 2 and Eurocode 8:** slabs, beams and columns, with strong column – weak beam checks,
  capacity-design shear and column confinement.

The final design is the starting point of the nonlinear model in **RCFrameLab – Inelastic**.

#### RCFrameLab – Inelastic
*Nonlinear analysis and seismic assessment of the designed building*

The second half of the pipeline: it takes the building designed by **RCFrameLab – Elastic**, with its final reinforcement
and confinement, and checks how it performs beyond the elastic range. The beams and columns become 3D fiber-section
elements with mean material strengths, confined concrete, distributed plasticity and P-Δ effects.

- **Model checks:** areas, reinforcement, masses, gravity loads and elastic periods are compared with the elastic
  project before any nonlinear analysis.
- **Analysis:** section moment–curvature, gravity, modal and pushover, with uniform, modal and triangular load
  patterns in both horizontal directions and senses (12 cases).
- **Seismic demand:** target displacements with the **N2 method** (EN 1998-1, Annex B) for three earthquake levels.
- **Assessment to EN 1998-3:** chord rotations of beams and columns against the Damage Limitation, Significant Damage
  and Near Collapse limit states.

Next steps: nonlinear time history analysis and incremental dynamic analysis (IDA).

### Research interests
Finite element methods · Nonlinear structural analysis · Earthquake engineering ·
Stochastic mechanics & uncertainty quantification · Physics-informed neural networks

### Tools
Python · MATLAB · Git 

### Contact
<p.papaioannou.ce@gmail.com> · [LinkedIn](<https://www.linkedin.com/in/pavlos-papaioannou>) · [ORCID](https://orcid.org/0009-0001-2613-8521)
