> Current = number of electrons that flow at any given moment in time

Not convenient to talk about the number of electrons flowing in any unit of time because electrons are tiny and so many of them are flowing. Instead, we talk about them in terms of **coulombs**

> **1 Coloumb** = $6, 241, 500, 000, 000, 000, 000$ electrons ($6.2415 × 10^{18}$ electrons)

> **1 Ampere (Amp)** is 1 Coulomb per second.

In order to do any kind of work, we require energy.

Electric lightbulbs require electrical energy, so they can convert it to light energy.

> Energy is measured in Joules (J)

The number of Joules that each Coulomb gives to a component is known as volts:
> $1V = 1 J/C$

We refer to voltage as potential difference.

Potential difference is what we get when we compare the electrical potentials of two points.

$V_{AB}=V_A-V_B$




Misa convo:
When you put a volt meter before and after a bulb like this:

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}
    % Battery and light bulb
    \draw (0,0)
        to[battery1] (0,3)
        -- (2,3)
        to[lamp] (4,3)
        -- (4,0)
        -- (0,0);

    % Voltmeter connected in parallel across the bulb
    \draw (2,3)
        -- (2,1.5)
        to[voltmeter] (4,1.5)
        -- (4,3);
\end{circuitikz}
\end{document}
```

You're measuring the difference in the potential energy between the two points the volt meter is connected to.

The idea is that the battery will provide a certain amount of current, which gives the electrons a certain amount of energy. You measure the current just before it enters the lightbulb, and then the electrons go through the lightbulb, which has some internal resistance, (because it's converting the energy into light energy?), so it drains the energy out of the electrons, and the electrons come out and there's less energy, and we measure that energy 

continue this...
$V = \frac{E}{Q}$
$E = V \times I \times t$

![[Pasted image 20261224111401.png]]
$\text{potential difference}=\frac{e_2}{q_2}-\frac{e_1}{q_1}$

Where
$e$ = energy
$q$ = charge








# What does it mean for a battery to have voltage?
When we say a battery has voltage, we mean two things:
1. There is a voltage, or electrochemical potential in the negative terminal (-4V let's say) and there is voltage, or eletrochemical potential in the positive terminal (+4V)
2. The difference between two individual voltages. This is called electrochemical potential difference.

When an element's outer shell has 1 electron in it, AND it's extremely far away from the nucleus, it has high electrochemical potential.
	This means that it's weakly attracted to the nucleus, and wants to leave more, and there's more electrons missing, so the outer shell wants to lose that electron so that it's stable.
	- This is gonna be your negative, because it is extremely likely to lose an electron rather than gain it

When an element's outer shell has 1 electron MISSING, AND it's close to the nucleus, it has low electrochemical potential. 
	This means that it's strongly attracted to the nucleus, and wants to leave less, and there's less electrons missing, so they want to GAIN electrons.
	- This is gonna be your positive, because it is extremely likely to gain an electron rather than lose it

The'res a lot of inbetweens though, let's say you're choosing which will be the anode and cathode between:

Element1 (2 shells, wants to lose 1 electron to become positive) and Element2 (3 shells, wants to lose 2 electrons to become positive)
> [!question]
> Actually how do you work out which one has more potential here?

I'm making an assumption here, but let's say you calculate, and realise that Element1 has more potential - so 2 shells are tightly bound to the nucleus, but it has a single electron it would lose to become positive, so because of that, it's enough to give it more potential. Element 2 isn't as tightly bound with 3 shells, but it has to lose 2, so it's slightly harder for it to lose 2 than element1 to lose 1.

If you then made Element2 have 6 shells, then the electrons are so weak that that'll be more favourable.

> [!todo] Todo
> Find where to put this diagram:

![[Pasted image 20261224122028.png]]

### Table format:

| Half reaction           | Standard potential (V) |
| ----------------------- | ---------------------- |
| $F₂ + 2e⁻ \rightleftharpoons 2F⁻$        | +2.87                  |
| $Pb⁴⁺ + 2e⁻ \rightleftharpoons Pb²⁺$     | +1.67                  |
| $Cl₂ + 2e⁻ \rightleftharpoons 2Cl⁻$      | +1.36                  |
| $O₂ + 4H⁺ + 4e⁻ \rightleftharpoons 2H₂O$ | +1.23                  |
| $Ag⁺ + 1e⁻ \rightleftharpoons Ag$        | +0.80                  |
| $Fe³⁺ + 1e⁻ \rightleftharpoons Fe²⁺$     | +0.77                  |
| $Cu²⁺ + 2e⁻ \rightleftharpoons Cu$       | +0.34                  |
| $2H⁺ + 2e⁻ \rightleftharpoons H₂$        | 0.00                   |
| $2Pb²⁺ + 2e⁻ \rightleftharpoons Pb$      | −0.13                  |
| $Fe²⁺ + 2e⁻ \rightleftharpoons Fe$       | −0.44                  |
| $Zn²⁺ + 2e⁻ \rightleftharpoons Zn$       | −0.76                  |
| $Al³⁺ + 3e⁻ \rightleftharpoons Al$       | −1.66                  |
| $Mg²⁺ + 2e⁻ \rightleftharpoons Mg$       | −2.36                  |
| $Li⁺ + 1e⁻ \rightleftharpoons Li$        | −3.05                  |

The format of these half reactions:
$$\text{Reactant} + \text{Electrons} \rightleftharpoons \text{Product}$$





**Example: Chlorine + Iron(II)**
Reduction half equation: $Cl_2 + 2e^- \rightleftharpoons 2Cl^-$
Oxidation half equation: $Fe^{2+} \rightleftharpoons Fe^{3+} + e^-$
Scale the oxidization (is this the same as balancing equations?): $2Fe^{2+} \rightleftharpoons 2Fe^{3+} + 2e^-$
Overall reaction: $Cl_2 + 2Fe^{2+} \rightleftharpoons 2Cl^- + 2Fe^{3+}$

> [!question] WHere does this fit in everything? Looks like the context for all of this and the sort of thing that you use reduction in. I did have a quesition about the fact that the half reactions are all reduction equations in this table but why? Do I need to know them as well or is it just sandard to use reduction ones and everything is calculated relative to them?


The table is called the **standard electrode potential series** (or electrochemical series).

Every half-equation in this table is written as a reduction reaction.

The arrow indicates that the reaction is reversible.

Basically, this table tells us how strongly different chemical substances want to **gain or lose electrons**.

**Oxidising agents (reactants)**
The reactants become stronger oxidising agents as you move up the table.

An oxidising agent accepts electrons (causing another substance to be oxidised).
- $F_2$ is the strongest oxidising agent.
- $Li^+$ is the weakest oxidising agent.

**Reducing agents (products)**
Also correct. The products become stronger reducing agents as you move down the table.

A reducing agent donates electrons (causing another substance to be reduced).
- $Li$ is the strongest reducing agent.
- $F^-$ is the weakest reducing agent.

There are three things we need to understand first:

### 1.  Oxidation and reduction.
- Oxidation = losing electrons.
- Reduction = gaining electrons.

Let's use zinc and copper as an example.

Imagine we have zinc atoms and copper ions.

**Zinc:**

$Zn \rightarrow Zn^{2+} + 2e^-$

A zinc atom loses two electrons and becomes a zinc ion.
This is oxidation.

Copper:

$Cu^{2+} + 2e^- \to Cu$

A copper ion gains two electrons and becomes a copper atom.
This is reduction.

Here, we chose zinc and copper because they release or gain the same amount of electrons.

When zinc is oxidised, and two electrons are released, that's the exact amount of electrons that are needed by copper ions to reduce them, and make them stable.




1. What electrode potential actually means.
2. How to read the table.
