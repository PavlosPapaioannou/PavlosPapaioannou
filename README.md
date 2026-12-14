## Hi, I'm <Pavlos Papaioannou>

Civil engineer (National Technical University of Athens) working on
**computational mechanics and earthquake engineering**: nonlinear finite
element analysis, structural dynamics, and scientific machine learning.

### Currently

Developing **RCFrameLab**, a set of two Python projects built on **OpenSeesPy** for the seismic design
and assessment of multi-storey reinforced-concrete frame buildings.

#### RCFrameLab – Elastic
*Linear analysis and Eurocode design*

Regular and set-back buildings are modelled as 3D linear-elastic frames with rigid floor diaphragms,
cracked member stiffness and accidental mass eccentricity. Each model goes through gravity, modal,
response spectrum and time history analysis, and the gravity and response spectrum results are combined
into a single design envelope. Slabs, beams and columns are then reinforced according to **Eurocode 2**
and **Eurocode 8**, including strong column – weak beam checks at the joints, capacity-design shear and
confinement detailing of the columns.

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
