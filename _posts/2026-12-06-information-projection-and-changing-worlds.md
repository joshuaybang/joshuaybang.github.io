---
layout: post
title: Information, projection, and changing worlds
date: 2026-12-06
description: From a work conversation about e-values to sigma-algebras, projection, and changing measures.
tags: [statistics, measure-theory, e-values]
categories: [research]
---

Earlier this year at work, I was talking with an economist friend about anytime-valid sequential inference and e-values. Our conversation drifted to likelihood ratios and why sequential likelihood ratios behave so nicely under continuous monitoring. Then, we realized that a likelihood ratio isn't just a ratio of two density formulas, but literally a **Radon-Nikodym derivative**, something you typically learn in a first-year graduate probability course.

When I first encountered measure-theoretic probability, I assumed it existed mainly to protect us from pathological counterexamples, like non-measurable subsets of $[0, 1]$ that never appear in real data. If that were the entirety of it, I think statisticians could safely ignore it.

Now I don't believe we study measure theory to avoid such rare monsters. We (should) study it because it gives us the right structure and geometry for tracking information, taking conditional expectations, and moving between probability distributions.

---

### 1. $\sigma$-algebras, information, and projection

In measure-theoretic probability, every statement is anchored to a $\sigma$-algebra $\mathcal{F}$, the collection of events whose truth or falsehood you can actually resolve.

In sequential experimentation, data arrives one observation at a time, generating an increasing sequence of $\sigma$-algebras called a **filtration**:

$$\mathcal{F}_1 \subseteq \mathcal{F}_2 \subseteq \cdots \subseteq \mathcal{F}_n \subseteq \cdots$$

Think of $\mathcal{F}_n$ as the exact resolution of what you know after seeing $n$ observations. A decision to stop an experiment at time $\tau$ is only honest if the event $\lbrace \tau \le n \rbrace$ belongs to $\mathcal{F}_n$, meaning you can decide whether to stop using only the information observed up to time $n$, without relying on future outcomes.

Once you bring this information structure into $L^2(\Omega, \mathcal{F}, P)$ (the Hilbert space of square-integrable random variables equipped with the inner product $\langle U, V \rangle = \mathbb{E}[UV]$), conditional expectation becomes genuinely geometric. In an introductory course, $\mathbb{E}[X \mid Y = y]$ is a messy integral over a conditional density that breaks down whenever $Y$ has probability zero at a point or mixes discrete and continuous components. In $L^2(\Omega, \mathcal{F}, P)$, conditional expectation $\mathbb{E}[X \mid \mathcal{G}]$ is simply an **orthogonal projection**.

For any sub-$\sigma$-algebra $\mathcal{G} \subseteq \mathcal{F}$ representing what you observe, the set $L^2(\mathcal{G})$ of all square-integrable $\mathcal{G}$-measurable random variables forms a closed linear subspace of $L^2(\Omega, \mathcal{F}, P)$. Conditioning $X$ on $\mathcal{G}$ drops a perpendicular from the vector $X$ onto that subspace:

$$\mathbb{E}\big[(X - \mathbb{E}[X \mid \mathcal{G}])\, Z\big] = 0 \quad \text{for every } Z \in L^2(\mathcal{G}).$$

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/l2_projection.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption" style="text-align: left;">
<strong>Figure 1.</strong> Conditional expectation $\mathbb{E}[X \mid \mathcal{G}]$ as the orthogonal projection of $X$ onto the closed subspace $L^2(\mathcal{G}) \subseteq L^2(\Omega, \mathcal{F}, P)$. The residual $X - \mathbb{E}[X \mid \mathcal{G}]$ is perpendicular to every $Z \in L^2(\mathcal{G})$.
</div>

In other words, the prediction error $X - \mathbb{E}[X \mid \mathcal{G}]$ is orthogonal to every finite-variance function $Z$ of your observed information. The Pythagorean theorem in this Hilbert space *is* the law of total variance. Best mean-squared prediction is literally finding the closest point in the subspace of things you are allowed to know.

---

### 2. Radon-Nikodym derivatives: changing worlds

Now consider two probability measures $P$ and $Q$ on the same measurable space, say a null hypothesis $P$ and an alternative hypothesis $Q$. Suppose $Q$ is **absolutely continuous** with respect to $P$, denoted by $Q \ll P$: any event that is impossible under $P$ is also impossible under $Q$.

The Radon-Nikodym theorem says there exists an essentially unique nonnegative function $\frac{dQ}{dP}$ such that for every measurable event $A$,

$$Q(A) = \int_A \frac{dQ}{dP} \, dP.$$

Geometrically, think of $P$ and $Q$ as two ways of distributing a unit mass of sand across the sample space $\Omega$. The Radon-Nikodym derivative $\frac{dQ}{dP}(x)$ is the **local stretching factor**, telling you how much denser the alternative world $Q$ is than the null world $P$ in an infinitesimal neighborhood of $x$.

When both $P$ and $Q$ happen to admit densities $p(x)$ and $q(x)$ with respect to a common reference measure $\mu$ (e.g., Lebesgue measure), the chain rule recovers the familiar likelihood ratio:

$$\frac{dQ}{dP}(x) = \frac{dQ/d\mu}{dP/d\mu}(x) = \frac{q(x)}{p(x)}.$$

But the Radon-Nikodym perspective is simply stronger: it doesn't care whether your data is continuous, discrete, mixed, or an entire stochastic trajectory. The likelihood ratio is fundamentally a bridge from $P$ to $Q$, not a quotient of formulas.

---

### 3. Back to e-values and the mSPRT

In continuous A/B testing, standard fixed-sample $p$-values break down if we peek at the data as it arrives and stop early whenever $p < \alpha$. **E-values** offer a clean alternative. An e-variable is any nonnegative random variable $E$ whose expectation under the null satisfies

$$\mathbb{E}_P[E] \le 1.$$

By Markov's inequality, $\mathbb{P}\_P(E \ge 1/\alpha) \le \alpha \mathbb{E}\_P[E] \le \alpha$. Better still, if a sequence $(E\_n)\_{n \ge 1}$ forms a nonnegative **$P$-martingale** (meaning its expected future value under the null $P$, given everything observed so far, equals its current value) with $\mathbb{E}\_P[E\_1] \le 1$, then **Ville's inequality**, the sequential version of Markov's inequality, guarantees that the entire trajectory stays controlled simultaneously:

$$\mathbb{P}_P\!\left(\sup_{n \ge 1} E_n \ge \frac{1}{\alpha}\right) \le \alpha.$$

As long as the data truly comes from the null distribution $P$, you can monitor the experiment every day and stop the moment $E_n$ crosses $1/\alpha$, with no Type I error inflation.

Now look at how the Radon-Nikodym view constructs such a process. Let $P_n$ and $Q_n$ denote the restrictions of $P$ and $Q$ to the information $\mathcal{F}_n$ observed up to time $n$, and define the sequential likelihood ratio

$$E_n = \frac{dQ_n}{dP_n}.$$

$E_n$ has mean $1$ under the null because integrating the stretching factor over the whole sample space $\Omega$ simply recovers the total probability mass of $Q_n$:

$$\mathbb{E}_P[E_n] = \int_\Omega \frac{dQ_n}{dP_n} \, dP_n = Q_n(\Omega) = 1.$$

Also, $(E\_n)$ is automatically a $P$-martingale with respect to $(\mathcal{F}\_n)$. To see this, take any event $A \in \mathcal{F}\_{n-1}$. Because $Q\_{n-1}$ and $Q\_n$ are restrictions of the same underlying measure $Q$ to nested collections $\mathcal{F}\_{n-1} \subseteq \mathcal{F}\_n$, the event $A$ has the exact same probability under both:

$$\int_A E_n \, dP = Q_n(A) = Q_{n-1}(A) = \int_A E_{n-1} \, dP.$$

In measure theory, conditional expectation $\mathbb{E}\_P[E\_n \mid \mathcal{F}\_{n-1}]$ is defined as the unique $\mathcal{F}\_{n-1}$-measurable random variable whose integral matches that of $E\_n$ over every event $A \in \mathcal{F}\_{n-1}$. Since $E\_{n-1}$ is $\mathcal{F}\_{n-1}$-measurable and satisfies the equality above for every $A \in \mathcal{F}\_{n-1}$, we immediately get $\mathbb{E}\_P[E\_n \mid \mathcal{F}\_{n-1}] = E\_{n-1}$ almost surely. No algebra, no Gaussian density manipulations: just a two-line consequence of what a measure and conditional expectation are.

It gets even better when you move from a single point alternative to the **mixture SPRT (mSPRT)**. Let $P_0$ denote the null distribution (effect size $\delta = 0$) and $P_\delta$ denote the alternative distribution with effect size $\delta$, with $P_{0, n}$ and $P_{\delta, n}$ denoting their restrictions to $\mathcal{F}_n$. In practice, we rarely know the exact effect size $\delta$ in advance; guessing too aggressively costs power against smaller true effects, while guessing too conservatively delays detection. The mSPRT solves this by placing a prior distribution $\Pi$ over $\delta$, say $\delta \sim \mathcal{N}(0, \tau^2)$, and averaging the likelihood ratios:

$$E_n^m = \int \frac{dP_{\delta, n}}{dP_{0, n}} \, d\Pi(\delta).$$

Why does averaging over $\delta$ preserve the exact martingale property and anytime validity? Imagine a single two-stage alternative world: first draw an effect size $\delta \sim \Pi$, and then generate the data stream from $P_\delta$. This defines a single **mixture probability measure** $Q_{\text{mix}}(A) = \int P_\delta(A) \, d\Pi(\delta)$ on the data stream. By Fubini-Tonelli, $E_n^m$ is simply the Radon-Nikodym derivative of $Q_{\text{mix}, n}$ with respect to $P_{0, n}$:

$$E_n^m = \frac{dQ_{\text{mix}, n}}{dP_{0, n}}.$$

The moment you recognize that a mixture of likelihood ratios is still just the Radon-Nikodym derivative of *one* valid probability measure ($Q_{\text{mix}}$) against the null, all the sequential guarantees come for free.

Of course, it is worth being honest about what e-values do *not* fix. Anytime validity protects you against peeking, not against a misspecified null or a shifting world. In real product experimentation, sudden external shocks (like Black Friday sales or a major launch like GTA 6 pulling players across games) can abruptly change traffic composition, variance, and user behavior. If an e-process relies on parametric assumptions like constant variance or i.i.d. observations that break under such shifts, its Type I error guarantee breaks with them unless the e-process is built to hold across a broader, nonparametric null. And even when validity holds, stopping early during an unusual week only tells you an effect was present during that window, not necessarily what happens in steady state.

---

That is ultimately why measure theory is worth knowing, at least for me. It isn't about memorizing technicalities for their own sake. It strips away coordinate-specific details to reveal the underlying structure: information as subspaces, conditioning as projection, and likelihood ratios as the map between two worlds.