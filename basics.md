### Plan of the talk

About understanding the world

- scientific method, scientifc modelling, analytic thinking
- is it enough? what is beyond?

### Understanding the world

- "world": a self-contained *system*
    - what is the world like and why is that so?
    - to know the world: collect information (big data, information society)
- goal: predict the future
    - "future" can be also labels (as the consequence of the data)
    - no explicit time dependence $\to$ introduce a variable is necessary
    - today fully determines tomorrow; what is totally forgotten, can not have effect $\to$ *Markovian*, first order recursion
    - the fewest data we use, the more efficient we are

- world models
    - **state** ($S$): every information that fully determines the future as a Markov process
        - we do not need *all* facts $\to$ chosen facts that carry enough information
        - to represent the state we need **state variables**: singled out observables to fully encode the state
        - not unique, but number of them is determined $\to$ amount of information needed to describe the world (degrees of freedom, $N_\text{dof}$)
        - all other measurements can be expressed by the state variables
    - **dynamics** ($\mathcal D$): the actual recursion $\mathcal D: S\to S$, mapping today's state to tomorrow's state



- **contexts** ($\mathcal C$)
    - we do want to describe every detail!
        - too many of them
        - has no relevance for our goals!
    - let us choose a set of target observables we are interested in: $q$ $\to$ context
        - can be expressed by the state variables $q(X)$
        - example: "IR physics", a pendulum, meteorology, etc.
    - aligned coordinate system:  $X\to Y\times Y'$
        - if chosen wisely, $q$ just depends just on $Y$
        - **relevant** variables: $Y$
        - **irrelevant** variables: $Y'$
        - remark: this is the basis of all understanding [AJ, D Berenyi, P Posfay, arXiv:2010.13482](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=OUemOeEAAAAJ&cstart=20&pagesize=80&sortby=pubdate&citation_for_view=OUemOeEAAAAJ:D_sINldO8mEC)
    - this separation depends on the context
    - dynamics: describes the time evolution of the relevant quantities $\to \mathcal D_\mathcal C$
        - usually not fully causal
        - evolution of the average (mean field)
        - include statistics of the omitted variables (noise, stochastic description)
    - we can define a (partial) ordering among contexts by "detailedness" $\mathcal C\succ \mathcal C'$
        - more detailed (finer) context ($\mathcal C$) can explain all the target observables of the less detailed (coarser) one ($\mathcal C'$)
        - in mathematical terms $\to$ measurable

- **analytic thinking**
    - in a given context the variables can have complicated relations (contraints, complicated dynamics)
    - common cause: $$x=f(z),\; y=g(z)\;\Rightarrow\; y=g\circ f^{-1}(x)$$
        - it is worth to **build a model for the common cause**, even if has more components, or not directly observable
        - common cause $\to$ ingredients, parts, usually lying in a smaller scale (but c.f. for example gravity)
        - the $x$ and $y$ observables are derived quanties
    - used *everywhere*:
        - clockwork: knowing the parts and the construction rules we can understand the working of the clockwork
        - atom: knowing the ingredients and the underlying dynamics (QM) we can explain the properties of the atom
        - medicine: body $\to$ organs $\to$ tissues $\to$ cells $\to$ biochemistry and biophysics
        - other examples from biology, chemistry, physics

    - leads to hierarchy of ingredients
    - ultimate goal: TOE (Theory of Everything) $\to$ Standard Model is a good candidate!
    - TOE provides a complete description $\to$ a complete understanding of the world
        -  that is why it is worth to deal with physics!

- extra bonus: the fundamental model is **simple**
    - **generic argument** 
        - for a distant object the fine details do not matter
        - fundamental model is valid "in the infinity", far from anything else $\Rightarrow$ only the most robust characteristics count
    - technically: **path integral**
        - microscopic state variables: fields $\Phi$ living on an ultraviolet (UV) mesh with  lattice spacing $a$   
            - $a\to0$ continuum limit
        - context (set of target obervables): infrared (IR) observables $O$
            - represent them as functions of the field: $O\mapsto O(\Phi)$
            - usually a multipolynomial of field components at different position (locality, causality $\to$ usually treated in derivative expansion)
        - value of the observable: (weighted) expected value over the field configurations $$ O = \left\langle O(\Phi) e^{-S(\Phi, g)} \right\rangle_\Phi$$
            - $S$ is the action/Hamiltonian $\to$ lot of nice theorems help to find out its form, e.g. generator of a symmetry is the conserved quantity associated to the symmetry
            - $g$ parameters $\to$ coupling constants if we use polynomial expansion
            - result: $O(g)$, so coupling constants can be adapted to observations
            - $N_\text{dof} = $ number of coupling constants
    - dimensional analysis
        - define the dimension of a quantity: if unit of measure of distance is changed by $r$, the quantity value changes as $x\to x r^{d_x}$
        - lattice spacing $\to$ -1, differentiation $\to$ 1
        - action $\to$ 0 (since it appears in the exponent)
        - in polynomila expansion fields and coupling constants have a definite dimension
    - IR observable $O(g)$ is a generic function, so the argument must be dimensionless $\to$ $\bar g = a^{-d_g} g$
        - for couplings with negative dimension: $\bar g \stackrel {a\to0} \longrightarrow 0$
        - only couplings with positive or zero dimension may survive!
        - just a finite number of such terms exist (in 3+1D): fundamental theories are simple!
    - examples: we use this fact all over QFT
        - Fermi coupling (neutrino interaction strength) $d_F=-2$ $\Rightarrow$ neutrino weakly interacting in IR: confirmed
        - gauge theories: $$\mathcal L = -\frac14 \mathop{\text{Tr}} F_{\mu\nu}F^{\mu\nu} + \sum_a \bar \Psi_a( iD_\mu\gamma^\mu -m)\Psi_a$$
            - covariant derivative: $D_\mu = \partial_\mu+ie_a A_\mu$
            - field strength: $F_{\mu\nu}=[D_\mu, D_\nu]$
            - $N_\text{dof}\to$ charges, masses
        - lattice discretization: lattice action $\neq$ continuum action, still the difference is irrelevant (c.f. staggered or Wilson fermions, Symanzik, clover, etc. improvements)
        - Standard Model: 21 parameters + gravity
        - string theory: just 1 parameter (string tension)

- corollary:
    - TOE has a finite number of parameters (finite $N_\text{dof}$)
    - the world is a finite dimensional manifold!
    - pretty robust and convincing!
    - but not true...

### Failiure of the scientific method

- positive example: gas or fluid
    - UV degrees of freedom: molecules
    - IR relevant quantities
        - densities ($e$, $n$, $s$) $\Rightarrow$ can be expressed as functions of the UV modes
        - show up as conserved quanties from the point of view of the UV physics
        - entropy (density) $\to$ number of UV configurations
    - IR physics can be explained from the UV (maybe complicated, requires numerical simulations)

- the tale of a simple-minded physicistgranny's cake
    - the physicist understood (finally) the SM $\Rightarrow$ knows the simplest possible explanation of the world
    - go out to the kitchen finding his granny making cakes
    - ha can not make cake even though we know SM $\to$ the reason is that the cake is too complicated multiquark compound (even not clear what is the difference between the granny and the cake) so it is ok.
    - the problem is that the granny knowns nothing about SM (the most simple description of the world), and still, she can make great cakes!

- software-hardware
    - software does not require a given hardware $\Rightarrow$ knowing the software we do not know anything about the hardware
    - hardware does not specify a given software $\Rightarrow$ knowing the hardware we do not know anything about the software
    - the two are analytically independent!

- It seems that to almost every field in real life physics is irrelevant. Why was the previous argumentation incorrect? How can we describe this behavior mathematically?


### The simplest case: $2\to2$ scattering

- the surprise is not that there are multi-quark states, but that they are living so long

- what is a derived quantity and what is a fundamental state variable?
    - in *electrodynamics* we can integrate out the photons: results in a nonlocal matter theory (Coulomb theory)
    - in *QCD* we can integrate out the quarks: results in a nonlocal gauge theory (Yang-Mills + determinant)
    - a long living ($\sim$ asymptotic) state must be a state variable
    - mathematical reason: we can associate a parameter (chemical potential) to a (local)conserved quantity, it is part of the action, becomes a degree of freedom
    - granny must be a fundamental state variable??

- consider a two-particle state that evolves into a two-particle state
    - correponds to a 4-particle interaction
    - there is no genuine 4-fermion interaction in the fundamental model (c.f. dimensional analysis above) $\to$ it is a derived quantity
    - in accord: electron-neutrino scattering is weak at low energies
    - **but** electron-proton, quark-quark, gluon-gluon scattering dominate the IR physics as bound states! $\Rightarrow$ unserstanding bound states is the clue for understanding the IR world
    - the exact solution in Yang-Mills theories is a Milleneum Prize Problem (the Yang-Mills mass gap) $\to$ but we can understand what is going on without the explicit formulae!

- what shall we do with the 4-particle interaction?
    - if we include in the fundamental model: it dies out (dimensionality) $\Rightarrow$ irrelavant
    - if we do not include it: we miss the IR physics $\Rightarrow$ relevant in the IR


- gradual approach to the IR $\to$ **renormalization group**
    - study in detail what happens at different scales by gradually activating IR modes
        - FRG logics: shadow IR by auxiliary dynamics
            - shadow scale $k$, large $k$ corresponds exclusively to the UV physics
            - technically: add extra mass term $\sim k$
        - gradually remove shadowing $k\to0$, and derive *exact* equations to describe $k$-evolution: ERG euqations (Wilson-Polchinski, Wetterich, Wegner-Houghton)
        - follow the change of the dynamics as differential equation for the couplings $$\frac{dg}{dk} = \beta(g)$$

    - standard analysis
        - $\beta(g)=0$ are the fixed points, corresponding to scale-invariant systems (e.g. critical points, asymptotic safety)
        - linearizing around fixed points: critical exponents
        - near $g=0$ (Gaussian fixed point) no linear term, quadratic expansion $$\beta =\beta'_2(k) g^2+\dots\quad\Rightarrow\quad \bar g(k) = \dfrac{g_\text{UV}}{1+g_\text{UV} \beta_2(k)}\, \left(\frac{k}{k_\text{UV}}\right)^{-d_g}$$ (assuming $\beta_2(k_\text{UV})=0$)
        - for negative mass dimensions the power law decay is dominant (c.f. dimensional analysis)
    - *but there is a potential pole behavior* if $$g_\text{UV} \beta_2(k_\text{pole}) = -1\qquad \text{(pole condition)}$$
        - if $\beta_2(k)\sim \log k/k_0$, then it can always be satisfied $\Rightarrow$ Landau pole behaviour (c.f. running of QED, QCD couplings)
        - if $\beta_2(k)$ is bounded we never leave the perturbative regime
    - **loophole**: if $\beta_2(k)$ is a matrix, it can have large eigenvalues even if the individual matrix elements are small!
    
        - in electron+proton QED the $e^-,p^+\to e^-,p^+$ scattering amplitude exhibits exactly this behaviour in the s-channel [AJ, PRD 2026](https://journals.aps.org/prd/pdf/10.1103/3wv1-fbg9); [AJ, A Patkós
Int. J. Mod. Phys. A 2019](https://arxiv.org/pdf/1811.09418)
        - pole condition is formally the Bethe-Salpeter-equation (used for finding bound states)
        - bound states show up as singularities in the 4-point function scale evolution!
        - singularity is caused by a large number of modes instead of a divergent Feynman diagram
        - so the 4-point function is not sensible below $k_\text{pole}$ scale
    - solution
        - introduce representing bound-state fields (H-atom, hadrons) $\to$ singularity goes into their propagator
        - but it also changes the dynamics of the fundamental particles $\to$ they usually disappear from the spectrum!
        - IR physics has completely different degrees of freedom as the UV ones
    - remarks
        - spontaneous symmetry breaking can be discussed with the same logics $\to$ [AJ, P Mati, P Pósfay, PRD 2022](https://journals.aps.org/prd/pdf/10.1103/PhysRevD.106.025017)
        - other formalism uses exact relations among high-point functions ("gap equations"): can have autonomous solutions under certain conditions



### General thoughts and consequences


- summarize the lessons from the microscopic analysis
    - the dimensional analysis argument fails because of the potential singularities in the scale evolution of would-be irrelevant couplings
    - we need an interplay between modes $\to$ very particular cases
    - we do not know beforehand which operators become singular, and then relevant in the IR
    - once the singularities appear we can not go on with the same set of relevant operators $\to$ (completely) different states and dynamics
    - knowing UV physics does not help to describe, predict or understand the IR world!

- on the use of exact simulations (e.g. MC simulation, or more)
    - assume we can exactly simulate SM (or TOE in general) $\to$ is it enough to predict the IR world?
    - it can drive through the consecutive IR fixed points
    - jumping to another fixed point can be
        - relevant operator of the starting fixed point (e.g. temperature in critical systems)
        - singular behaviour of a would-be irrelevant one (e.g. bound state formation)
    - in this latter case: unexpected, fast process (accelerated evolution)
    - exact simulation can go through the consequtive fixed points, **provided** there is just one fixed point in a given scale!
    - if there are multiple, mutually exclusive IR worlds (IR fixed points) $\Rightarrow$
    the separatrix may lie in an UV unobservable operator set $\;\Rightarrow\;$ **no chance to tell which fixed point will we arrive at!**

- **QM measurement theory** (if we do not believe in fundamental randomness)
    - multiple fixed points exist (e.g the position of the measured particle in a screen, or Stern-Gerlach experiment)
    - which is chosen depends on other factors than the measurable properties of the incoming particle (no local realism, c.f. EPR paradox and Bell inequalities)
    - result of the measurement depends on the state of the particle + measurment instrument
    - IR (classical) physics has nothing to do with the quantum partners! (no "wave function collapse"), they are quasi-conserved quantities from a complicated self-interacting UV (quantum) theory
    - no particle-wave dualism!
        - wave: the singled out quasi-closed subsystem of a single electron
        - particle: the local operator describing the IR physics
        - they are connected by conservation laws (e.g. charge, particle number)

### Conclusion

- we want to understand the world $\to$ scientific method
    - to simplify description (Occham's razor) we shall reveal common causes behind observable reality
    - common causes (ingredients, parts) lie on smaller scales
    - analytic thinking is the correct strategy (used everywhere from physics to medicin)
    - fundamental model is simple $\leftarrow$ dimensional analysis in path integrals
- but this picture fails
    - seemingly irrelevant interactions can revive as long-lived excitations (quasi-conserved quantities)
    - when this happens, the dyanmics of the system changes completely
    - there is no hint in the UV, which operator will be IR singular
- corollary
    - UV phyisics is useless for describing and understanding IR world
    - large-scale exact simulations may succeed, provided only one fixed point describes the IR
    - generically: IR world is completely independent on the UV
