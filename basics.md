### Understanding the world

- "world": a self-contained *system*
    - what is the world like and why is that so?
    - to know the world: collect information (big data, information society)
- goal: predict the future
    - including artificial time dependence like a label is the "consequence" of the data
    - no explicit time dependence $\to$ introduce a variable is necessary
    - today fully determines tomorrow; what is totally forgotten, can not have effect $\to$ *Markovian*, first order recursion
    - the fewest data we need, the more efficient we are

- world models
    - **state** ($S$): every information that fully determines the future as a Markov process
        - we do not need *all* facts $\to$ chosen facts that carry enough information
        - to represent the state we have to choose **state variables**
        - not unique, but number of them is determined $\to$ amount of information needed to describe the world (degrees of freedom, $N_\text{dof}$)
        - all other measurements can be expressed by the state variables
    - **dynamics** ($\mathcal D$): the actual recursion $\mathcal D: S\to S$, mapping today's state to tomorrow's state



- **contexts** ($\mathcal C$)
    - we do want to describe every detail!
        - too many of them
        - has no relevance for our goals!
    - let us choose a set of target variables: $q$ $\to$ context
        - can be expressed by the state variables $q(X)$
    - aligned coordinate system:  $X\to Y\times Y'$
        - if chosen wisely, $q$ just depends on one of them $q(Y)$
        - **relevant** variables: $Y$
        - **irrelevant** variables: $Y'$
    - depends on the context!
    - dynamics: describes the time evolution of the relevant quantities $\to \mathcal D_\mathcal C$

- **nested contexts** 
    - define (partial) ordering among contexts $\mathcal C\succ \mathcal C'$ $\to$ more detailed (finer) context ($\mathcal C$) can explain all the target variables of the less detailed (coarser) one ($\mathcal C'$)
    - usage: if a context seems to be very complicated because of a lot of constraints, try to understand the underlying finer one
    - examples
        - clockwork: knowing the parts and the construction rules we can understand the working of the clockwork
        - atom: knowing the ingredients and the underlying dynamics (QM) we can explain the properties of the atom

- consequence: **analytic thinking**
    - in a given context the variables can have complicated relations (contraints, complicated dynamics)
    - common cause: $$x=f(z),\; y=g(z)\; y=g\circ f^{-1}(x)$$
        - it is worth to build a model for the common cause, even if has more components, or not directly observable
        - common cause $\to$ ingredients, parts
        - the $x$ and $y$ observables are derived quanties
    - hierarchy of ingredients $\to$ ultimate goal: TOE (Theory of Everything) $\to$ Standard Model is a good candidate!
    - seems to be a complete description $\to$ leads to complete understanding of the world
        -  that is why it is worth to deal with physics!

- extra bonus: the fundamental model is **simple**
    - generic argument: for a distant object the fine details do not matter
    - technically:
        - microscopic state variables: fields $\Phi$ defined on an ultraviolet (UV) mesh with  lattice spacing $a$   
            - $a\to0$ continuum limit
        - context: infrared (IR) observables $O$
            - represent them as functions of the field: $O\mapsto O(\Phi)$
            - usually a multipolynomial $\to$ field components and derivations
        - find the value of the observable as a (weighted) expected value over the field configurations $$ O = \left\langle O(\Phi) e^{-S(\Phi, g)} \right\rangle_\Phi$$
            - $g$ parameters $\to$ coupling constants if we use polynomial expansion
            - result: $O(g)$, so coupling constants can be adapted to observations
            - $N_\text{dof} = $ number of coupling constants
    - dimensional analysis
        - dimension of a quantity: if unit of measure of distance is changed by $r$, the quantity value changes as $x\to x r^{-d_x}$
        - lattice spacing $\to$ -1, differentiation $\to$ 1
        - action $\to$ 0 (since it appears in the exponent)
        - fields and coupling constants have a definite dimension
    - IR observable $O(g)$ $\to$ argument must be dimensionless $\to$ $\bar g = a^{-d_g} g$
        - for couplings with negative dimension: $\bar g \stackrel {a\to0} \longrightarrow 0$
        - only couplings with positive or zero dimension may survive!
            - exmaple: Fermi coupling (neutrino interaction strength) $d_F=-2$ $\Rightarrow$ neutrino weakly interacting in IR: confirmed
        - there is just a finite such terms exist (in 3+1D)
    - examples:
        - electrodynamics: $$\mathcal L = \frac12 F_{\mu\nu}F^{\mu\nu} + \sum_a \bar \Psi_a( iD_\mu\gamma^\mu -m)\Psi_a$$
            - covariant derivative: $D_\mu = \partial_\mu+ie_a A_\mu$
            - field strength: $F_{\mu\nu}=[D_\mu, D_\nu]$
            - $N_\text{dof}\to$ charges, masses
        - Standard Model: 21 parameters + gravity
        - string theory: just 1 parameter (string tension)
- corollary:
    - TOE has a finite parameter (finite $N_\text{dof}$)
    - the world is a finite dimensional manifold!
    - pretty convincing!
    - but not true...



### Failiure of the scientific method

- positive example: gas or fluid
    - UV degrees of freedom: molecules
    - IR relevant quantities
        - densities ($e$, $n$, $s$) $\Rightarrow$ can be expressed as functions of the UV modes
        - show up as conserved quanties from the point of view of the UV physics
        - entropy (density) $\to$ number of UV configurations
    - IR physics can be explained from the UV (maybe complicated, requires numerical simulations)

- granny's cake
    - paradox:
        - we can not make cake even though we know SM
        - granny does not know shit, still can make great cakes $\to$ to almost every field in real life physics is irrelevant
    - UV degrees of freedom: quarks ($\to$ molecules)
    - IR relevant quantities: granny, cake
        - extremely complicated multi-quark systems (even not clear what is the difference between the granny and the cake)
        - multi-molecule systems: according to our argumentation they are weakly interacting, falling apart quickly
        - still they are considerably conserved (at least long living) quantities

- software-hardware
    - software does not require a given hardware $\Rightarrow$ knowing the software we do not know anything about the hardware
    - hardware does not specify a given software $\Rightarrow$ knowing the hardware we do not know anything about the software
    - the two are analytically independent!

- Why? How can we describe this behavior mathematically?

- how to find the model?
    - observation: collect a lot of facts
    - **scientific method** $\to$ the traditional way; System II.
        - modelling: choose a finite number of state variables, and try to express the dynamics as well as the other observables in a given approximation
        - give predicions, verify them with experiments
        - refine the model gradually
        - state variables and models are explicit
    - **AI method** $\to$ the new way; System I.
        - choose a large functional space for the target variables
        - fit the parameters for the best description in a training set $\to$ test is in a test set
        - variables and models are implicit
    - why we needed the AI method, once we had an old reliable method?
- models $-$ examples from physics
    - **mechanics** systems
        - state variables: describing matter configuration $\to$ positions and velocity of point masses
        - dynamic model: Newton equations, or Hamiltonian/Lagrangian
    - **electrodynamics**
        - state variables: vectorpotential, currents
        - dynamics: Maxwell-equations
    - **large energy world**
        - state variables: matter and gauge fields
        - dynamics: Standard Model
    - all of them contain very large number (infinite number) of state variables!


### addendum: he Millenial Prize Problems, and the mass gap problem

- David Hilbert 1900: 23 problems to guide mathematical research
    - several physics related
    - not very precise question, rather orientation
- Clay Mathemticcs Institute: 7 open problems, each $1M prize for the solution
    - Poincaré conjecture: 2002-3 G. Perelman
    - Riemann hypothesis: proved recently (Levent Alpöge) using Claude
- two physics-related problems:
    - Navier-Stokes existence and smoothness: partially solved by OpenAI
    - Yang-Mills mass gap: existence solved by OpenAI
- mass gap problem
    - why is it significant?
    - why is it true?
