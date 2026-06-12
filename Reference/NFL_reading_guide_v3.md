# Reading Guide: Wolpert & Macready (1997), *No Free Lunch Theorems for Optimization*

**Audience**: Graduate Learning Theory peers who know PAC learning, bias–variance, and Bayesian priors.
**Goal**: Internalise the two NFL theorems well enough to present and defend them.

---

## Notation key

To keep things readable, this guide uses notation that diverges slightly from the paper. The paper's symbols are listed alongside as a translation aid.

| This guide | Paper | Meaning |
|---|---|---|
| $\mathcal{X}$ | $\mathcal{X}$ | Finite search space |
| $\mathcal{Y}$ | $\mathcal{Y}$ | Finite cost-value space |
| $\mathcal{F} = \mathcal{Y}^{\mathcal{X}}$ | $\mathcal{F}$ | Space of all cost functions $f : \mathcal{X} \to \mathcal{Y}$ |
| $\vec{x}^{(m)} = (x_1, \ldots, x_m)$ | $d_m^x$ | Sequence of $m$ queried points |
| $\vec{y}^{(m)} = (y_1, \ldots, y_m)$ | $d_m^y$ | Sequence of $m$ observed cost values |
| $D_m = (\vec{x}^{(m)}, \vec{y}^{(m)})$ | $d_m$ | The full sample (sequence of $(x, y)$ pairs) |
| $\{\vec{x}^{(m)}\}$ | (implicit) | The **set** of visited points (the sequence with ordering dropped) |
| $\mathcal{A}$ | $a$ | A deterministic optimisation algorithm |
| $P(\vec{y}^{(m)} \mid f, m, \mathcal{A})$ | $P(d_m^y \mid f, m, a)$ | Probability of observing cost-value sequence $\vec{y}^{(m)}$ |
| $f\|_S$ | (not used) | Restriction of $f$ to subset $S \subseteq \mathcal{X}$ |

The arrow notation $\vec{x}^{(m)}$ emphasises that this is a **sequence** with $m$ components; the components are written without arrows as $x_1, \ldots, x_m$.

---

## Pass 1 — The one-paragraph version (read first, ~2 minutes)

Across the uniform distribution over all cost functions $f : \mathcal{X} \to \mathcal{Y}$, every black-box optimiser produces the same distribution over cost-value histories. Hill climbing, simulated annealing, evolutionary algorithms, and uniform random search are *indistinguishable on average*. Any algorithm's gain on one class of problems is exactly offset by losses elsewhere. The "skill" of a real-world optimiser is therefore not intrinsic — it is an alignment between the algorithm's inductive bias and the (non-uniform) prior $P(f)$ over problems actually encountered. This is the optimisation analogue of Wolpert's earlier NFL for supervised learning.

---

## Pass 2 — The framework you must be fluent in (read second, ~12 minutes)

Four objects do all the work. Be able to state these without notes.

1. **Sample**: $D_m = (\vec{x}^{(m)}, \vec{y}^{(m)})$ where $\vec{x}^{(m)} = (x_1, \ldots, x_m)$ are the **distinct** points queried so far and $\vec{y}^{(m)} = (y_1, \ldots, y_m)$ are the cost values observed, in order. The "distinct" qualifier matters: it removes the artefact of algorithms wastefully revisiting points, so two algorithms are compared on equal oracle budgets.
2. **Algorithm**: a deterministic map $\mathcal{A} : D \mapsto x \notin \{\vec{x}^{(m)}\}$ (expanded below).
3. **Performance**: fully encoded by $P(\vec{y}^{(m)} \mid f, m, \mathcal{A})$ — the probability the algorithm produces cost-value sequence $\vec{y}^{(m)}$ on cost function $f$ after $m$ queries. Any scalar performance measure $\Phi(\vec{y}^{(m)})$ (best-so-far, mean, etc.) is a function of this.
4. **Prior**: $P(f)$ over $\mathcal{F}$. The set $\mathcal{F}$ has $|\mathcal{Y}|^{|\mathcal{X}|}$ elements — large but finite.

**Why probability theory if the algorithm is deterministic?** Three reasons: (i) extends cleanly to stochastic algorithms, (ii) provides a clean proof framework, (iii) lets us encode our ignorance of $f$ as a prior even when $f$ is technically fixed.

### What exactly is $\mathcal{A}$?

The paper's definition is terse and easy to misread. Formally, $\mathcal{A}$ is a function

$$\mathcal{A} : \bigcup_{m \geq 0} (\mathcal{X} \times \mathcal{Y})^m \longrightarrow \mathcal{X}$$

with the constraint that $\mathcal{A}(D_m) \notin \{\vec{x}^{(m)}\}$ — the algorithm never outputs a point it has already queried. The domain is "all possible samples of any length" (including the empty sample, which triggers the algorithm's first query). The codomain is $\mathcal{X}$.

Concretely, an algorithm is a giant lookup table:

| Sample seen so far | Next point to query |
|---|---|
| $\emptyset$ | $x_1$ (the algorithm's fixed starting point) |
| $((x_1, y_1))$ for each possible $y_1$ | some $x_2 \in \mathcal{X} \setminus \{x_1\}$ depending on $y_1$ |
| $((x_1, y_1), (x_2, y_2))$ for each $(y_1, y_2)$ | some $x_3$ depending on the history |
| $\vdots$ | $\vdots$ |

The table is huge but finite, and fully specified in advance.

**Concrete instantiations**:

- *Random search*: $\mathcal{A}$ maps every sample to the next $x$ in some fixed ordering (or a deterministically-seeded pseudo-random point); it ignores $\vec{y}^{(m)}$ entirely.
- *Hill climbing*: $\mathcal{A}$ maps the sample to a neighbour of the current point with the lowest observed cost, with deterministic tie-breaking.
- *Simulated annealing / GA with fixed seed*: the entire SA or GA dynamics — temperature schedule, acceptance probabilities, selection, crossover, mutation — collapsed into a deterministic function of the history.

**Two things that often surprise people**:

- *"Where is $f$?"* $\mathcal{A}$ doesn't take $f$ as input — only the sample. This is the whole point of "black-box" optimisation: $\mathcal{A}$ knows $f$ only through the values it has queried. Information about $f$ enters $\mathcal{A}$ only via the $y$-values in past samples.
- *"But SA and GAs use randomness."* The paper treats them as deterministic by absorbing the random seed into $\mathcal{A}$'s specification. Section III-B then extends to genuinely stochastic algorithms by replacing $\mathcal{A}$ with a probability distribution $\sigma$ over next queries; the proof goes through unchanged.

This representation is exactly what licenses the key proof step: because $\mathcal{A}$'s next query depends syntactically only on $D_m$ (not on $f$), $f$'s values inside and outside the visited set decouple.

---

## Pass 3 — The theorems and their proof intuitions (read third, ~25 minutes)

### Theorem 1 (Static NFL)

$$\sum_{f \in \mathcal{F}} P(\vec{y}^{(m)} \mid f, m, \mathcal{A}_1) = \sum_{f \in \mathcal{F}} P(\vec{y}^{(m)} \mid f, m, \mathcal{A}_2) \quad \text{for any } \mathcal{A}_1, \mathcal{A}_2.$$

**What it actually says**: fix a target cost-value sequence $\vec{y}^{(m)}$ you'd like to obtain. The number of cost functions on which algorithm $\mathcal{A}$ achieves exactly that sequence is the *same* for every $\mathcal{A}$. Averaged over $f$, all algorithms look identical.

For deterministic algorithms, $P(\vec{y}^{(m)} \mid f, m, \mathcal{A})$ is either 0 or 1, so each sum is literally a count of cost functions. That count turns out to be $|\mathcal{Y}|^{|\mathcal{X}|-m}$ — but for the proof, what matters is that the count is the same for every $\mathcal{A}$, not its specific value.

#### Proof by induction on $m$

**Base case ($m = 1$).** The algorithm hasn't observed anything yet, so its first query $x_1 = \mathcal{A}(\emptyset)$ is some fixed point in $\mathcal{X}$ (different algorithms may pick different $x_1$). The event "$y_1 = y$" requires $f(x_1) = y$, which pins down one coordinate of $f$ and leaves the other $|\mathcal{X}| - 1$ coordinates free. So

$$\sum_f P(y_1 \mid f, m=1, \mathcal{A}) = |\mathcal{Y}|^{|\mathcal{X}| - 1}.$$

This count is independent of $\mathcal{A}$ because it doesn't depend on *which* $x_1$ the algorithm chose — only that one coordinate of $f$ is constrained. ✓

**Inductive step.** Assume the result holds for samples of length $m$; prove it for length $m+1$. The full algebra has three substeps.

*Substep 1: chain-rule decomposition.* Write

$$P(\vec{y}^{(m+1)} \mid f, m+1, \mathcal{A}) = P(y_{m+1} \mid \vec{y}^{(m)}, f, \mathcal{A}) \cdot P(\vec{y}^{(m)} \mid f, m, \mathcal{A}).$$

The first factor is the probability of the new observation given the past; the second is the probability of the past trajectory.

*Substep 2: identify which coordinates of $f$ each factor depends on.* A function $f \in \mathcal{F} = \mathcal{Y}^{\mathcal{X}}$ is a tuple of $|\mathcal{X}|$ values, one per point in $\mathcal{X}$. Split this tuple by defining two disjoint subsets of $\mathcal{X}$:

- $S_{\text{in}} = \{\vec{x}^{(m)}\}$ — the set of $m$ points visited so far.
- $S_{\text{out}} = \mathcal{X} \setminus S_{\text{in}}$ — the remaining $|\mathcal{X}| - m$ points.

Writing $f|_S$ for $f$ restricted to subset $S$, we have:

| Factor | Depends on $f$ through |
|---|---|
| $P(\vec{y}^{(m)} \mid f, m, \mathcal{A})$ | $f\|_{S_{\text{in}}}$ — the algorithm only observed $f$ at visited points |
| $P(y_{m+1} \mid \vec{y}^{(m)}, f, \mathcal{A})$ | $f\|_{\{x_{m+1}\}}$ — only the new query's value matters, and $x_{m+1} \in S_{\text{out}}$ by the no-revisit rule |

These two sets of coordinates are **disjoint**.

*Substep 3: factorise the sum.* Because $S_{\text{in}}$ and $S_{\text{out}}$ partition $\mathcal{X}$, specifying $f$ is equivalent to independently specifying $f|_{S_{\text{in}}}$ and $f|_{S_{\text{out}}}$. So the sum over $f \in \mathcal{F}$ re-indexes as a double sum:

$$\sum_{f \in \mathcal{F}} = \sum_{f|_{S_{\text{in}}} \in \mathcal{Y}^{S_{\text{in}}}} \;\; \sum_{f|_{S_{\text{out}}} \in \mathcal{Y}^{S_{\text{out}}}}.$$

Because the two probability factors depend on disjoint sets of coordinates, the double sum factorises by the distributive law:

$$\sum_f P(\vec{y}^{(m+1)} \mid f, m+1, \mathcal{A}) = \underbrace{\left[\sum_{f|_{S_{\text{out}}}} P(y_{m+1} \mid \vec{y}^{(m)}, f|_{S_{\text{out}}}, \mathcal{A})\right]}_{\text{= }|\mathcal{Y}|^{|\mathcal{X}|-m-1}\text{, independent of }\mathcal{A}} \cdot \underbrace{\left[\sum_{f|_{S_{\text{in}}}} P(\vec{y}^{(m)} \mid f|_{S_{\text{in}}}, m, \mathcal{A})\right]}_{\text{independent of }\mathcal{A}\text{ by IH}}.$$

The outside sum: $f(x_{m+1})$ must equal a specific target value (1 choice) and the remaining $|\mathcal{X}| - m - 1$ outside coordinates are free ($|\mathcal{Y}|$ choices each). Total: $|\mathcal{Y}|^{|\mathcal{X}|-m-1}$.

The inside sum: independent of $\mathcal{A}$ by the inductive hypothesis.

A product of two $\mathcal{A}$-independent quantities is $\mathcal{A}$-independent. ∎

**The core insight in one line**: any deterministic algorithm just picks coordinates of $f$ in some order; summing over all $f$ makes every order equivalent.

**Where the "no-revisit" assumption is load-bearing**: if the algorithm could revisit, $x_{m+1}$ might land in $S_{\text{in}}$, making both factors depend on $f|_{\{x_{m+1}\}}$. The disjoint-coordinate argument would collapse and the factorisation would fail.

### Theorem 2 (Time-dependent NFL)

For cost functions evolving via a bijection $T : \mathcal{F} \times \mathbb{N} \to \mathcal{F}$ (so $f_{i+1} = T_i(f_i)$), averaging over **all** $T$ (rather than all $f$) for fixed initial $f_1$ gives the same algorithm-independence — under either of two definitions of the sample (the paper's $d_m^y$ vs. $D_m^y$, which we'll call "record-at-query-time" vs. "re-evaluate-at-end").

**Why bijection?** A non-bijective $T$ could funnel $f$ into a region favourable to particular algorithms — that would be an a priori bias, not NFL.

**Proof sketch (Appendix B)**: replace the single sum over $f$ with a chain of sums over $T_1, T_2, \ldots, T_{m-1}$. Each inner sum counts bijections mapping a fixed function to a target — a constant $(|\mathcal{F}|-1)!$, independent of $\mathcal{A}$. The remaining algebra mirrors Theorem 1.

### Extension to stochastic algorithms (Section III-B)

Trivial: replace $\mathcal{A}$ with a hyperparameter $\sigma$ specifying $P(x_{m+1} \mid D_m, \sigma)$. The proof goes through identically.

### When NFL holds beyond uniform $P(f)$

This is critical for defending against the "but real problems aren't uniformly distributed" objection. NFL also holds for:

- Any factorisable prior $P(f) = \prod_x P'(f(x))$ — cost values at different points are i.i.d.
- Any prior closed under permutations of rank-ordered cost values.

So uniform $P(f)$ is *typical* among priors yielding NFL, not pathological. The mere *existence* of structure in $P(f)$ is not enough to justify any particular algorithm — the structure must be **known and exploited**.

---

## Pass 4 — The geometric picture (read fourth, ~5 minutes)

This is the most presentation-friendly part of the paper.

Define vectors in $|\mathcal{F}|$-dimensional space, one component per cost function:

- $\vec{v}_{\vec{y}^{(m)}, \mathcal{A}, m}(f) \equiv P(\vec{y}^{(m)} \mid f, m, \mathcal{A})$ — the algorithm's "behaviour vector".
- $\vec{p}(f) \equiv P(f)$ — the prior over problems.

Then

$$P(\vec{y}^{(m)} \mid m, \mathcal{A}) = \vec{v}_{\vec{y}^{(m)}, \mathcal{A}, m} \cdot \vec{p}.$$

**NFL = all $\vec{v}$ have the same projection onto $\vec{1}$** (the uniform-prior diagonal). Different algorithms sit on a cone around the diagonal; their length is fixed (since $\sum_f P^2 = c(\vec{y}^{(m)}, m)$), but their direction off the diagonal varies. An algorithm performs well on a problem class $\vec{p}$ iff $\vec{v}$ points in a similar direction to $\vec{p}$ — i.e., iff the algorithm is **aligned** with the true prior.

This reframes "good algorithm for problem class X" as a geometric matching condition, not an intrinsic property.

---

## Pass 5 — Calculational consequences (skim, return as needed)

You don't need to memorise these formulas for a presentation, but you should know they exist as evidence the framework is more than a curiosity. Let $\vec{c} = (c_1, \ldots, c_{|\mathcal{Y}|})$ be the histogram of $\vec{y}^{(m)}$ — i.e., $c_i$ is the number of times cost value $\mathcal{Y}_i$ appears.

- **Theorem 3**: fraction of $f$ giving histogram $\vec{c}$ is multinomial $/\, |\mathcal{Y}|^m$ — for large $m$, dominated by $\exp[m S(\vec{\alpha})]$ where $\vec{\alpha} = \vec{c}/m$ and $S$ is Shannon entropy. Information-theoretic quantities appear *because of* NFL: since the answer is algorithm-independent, you can pick the simplest algorithm (canonical-order enumeration) to compute it.
- **Theorem 4**: fraction of *algorithms* producing $\vec{c}$ on fixed $f$ (with value histogram $\vec{\beta}$) decays as $\exp[-m \, D_{KL}(\vec{\alpha} \| \vec{\beta})]$.
- **Theorems 5–7**: three benchmarks for whether your algorithm has actually beaten chance — (i) the $f$-averaged best-so-far, (ii) the random algorithm's performance, (iii) the fraction of all algorithms you've beaten on this $(f, m)$. If you're below the median on (iii), you've performed worse than half of all conceivable algorithms.

The takeaway: NFL is constructive, not just negative. It lets you compute baselines.

---

## Pass 6 — Subtleties to be ready for in Q&A

### "But surely SA beats random search on real problems?"
Yes — because real problems are not uniformly distributed. SA's bias toward local search aligns with the local-correlation structure of typical engineering problems. NFL says this alignment must be *paid for* by SA's poor performance on problems where local structure is misleading (deceptive functions, needle-in-haystack).

### "Doesn't NFL contradict the existence of universal learners?"
No. PAC-style universal learners assume restricted hypothesis classes or smoothness conditions on the target — they encode a non-uniform prior. NFL is consistent with all such results; it just says you cannot have universality *without* such restrictions.

### "Head-to-head minimax distinctions"
Section VI shows NFL does **not** preclude asymmetries on individual $f$. Example (Appendix F, $|\mathcal{X}|=|\mathcal{Y}|=3$): two algorithms where $\mathcal{A}_1$ beats $\mathcal{A}_2$ dramatically on some $f$ but never loses dramatically on any $f$. The averages still match because $\mathcal{A}_2$ wins on many $f$ by tiny margins. **Theorem 9** rules this out when the two algorithms' sampled $x$-sets never overlap — relevant when comparing two hill climbers started far apart.

### "What about choosing procedures?"
Section VII / Theorems 10–11: even on a *fixed* $f$, picking between two algorithms based on their observed performance carries no a priori justification. The "rational" choosing procedure (use the one with the better sample so far) has the same expected future performance as the "irrational" one (use the worse one) when averaged over algorithm pairs. Past performance on $f$ does not predict future performance on $f$ without further assumptions linking the algorithms to $f$.

### "Is this a deep result or a tautology?"
Mathematically it is almost a counting argument — every $f$ appears once in the sum, every algorithm visits coordinates in some order, end of story. The depth is *conceptual*: it forces the field to abandon vague claims of algorithmic superiority and articulate what prior is being assumed.

---

## A 10-minute presentation outline

1. **Hook** (1 min): "Which is better — simulated annealing or random search? Trick question."
2. **Setup** (2 min): finite $\mathcal{X}, \mathcal{Y}$; the four objects; the "distinct queries" convention; $\mathcal{A}$ as a function from sample histories to next queries.
3. **Theorem 1 statement and intuition** (2 min): equation on slide; explain in words; sketch the inductive proof at the "split $f$ into $S_{\text{in}}$/$S_{\text{out}}$ coordinates" level.
4. **Geometric picture** (2 min): the cone diagram (Fig. 1); algorithms differ by where they point off the diagonal; performance = alignment with $\vec{p}$.
5. **Implications and caveats** (2 min): NFL extends to time-varying problems, stochastic algorithms, many non-uniform priors; head-to-head asymmetries still possible; choosing procedures gain you nothing a priori.
6. **Q&A** (1 min): the "but real problems" objection and the PAC-comparison are the two you should rehearse.

---

## Sections you can safely skip on first read

- Appendix B's algebra (the $D_m^y$ case) — know that Theorem 2 has two sample-definition variants and both yield NFL; the algebra is bookkeeping.
- Appendices C–H — only revisit if a peer asks about a specific theorem.
- The detailed discussion of $\Omega(\varepsilon)$ in Theorem 6 — the existence and form of the benchmark matters more than the closed-form expression.

---

## Connection to course themes (for framing)

NFL for optimisation is the direct analogue of Wolpert's earlier NFL for supervised learning ([Wolpert, 1996], reference [11] in the paper). Both say: averaged over all possible targets, all learners/optimisers are equivalent; learning/optimisation succeeds only via prior assumptions that align with the true distribution. This is the formal counterpart to the **inductive bias** discussion that pervades learning theory — VC dimension, regularisation, and structural risk minimisation are all ways of encoding such bias. NFL tells you why that encoding is mandatory, not optional.
