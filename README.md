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
*Nonlinear analysis and seismic assessment*

The designed building, with its final reinforcement, becomes a 3D fiber-section model with confined
concrete, distributed plasticity and P-Δ effects. Pushover analyses are run in both horizontal directions
with uniform, modal and triangular load patterns. Target displacements follow from the **N2 method**
(EN 1998-1, Annex B), and the chord rotations of beams and columns are checked against the Damage
Limitation, Significant Damage and Near Collapse limit states of **EN 1998-3**.
Next steps: nonlinear time history analysis and incremental dynamic analysis (IDA).

### Research interests
Finite element methods · Nonlinear structural analysis · Earthquake engineering ·
Stochastic mechanics & uncertainty quantification · Physics-informed neural networks

### Tools
Python · MATLAB · Git

### Contact
<p.papaioannou.ce@gmail.com> · [LinkedIn](<www.linkedin.com/in/pavlos-papaioannou>)
