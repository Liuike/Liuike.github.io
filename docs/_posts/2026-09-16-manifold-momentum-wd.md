---
layout: post
title: "On Momentum and Weight Decay for Manifold Muon"
date: 2026-11-11
tags: [CS, Research]
math: true
toc_auto: true
toc_title: "Contents"
excerpt_only: true
---

Momentum and weight decay are both widely agreed-upon ingredients for Adam-family optimizers, and recent work has also shown their practical benefits for standard [Muon](/blog/understanding-muon/). In Manifold Muon, however, weight matrices are constrained to the Stiefel manifold throughout training, which complicates an attempt to directly copy the same techniques.

This post looks at both components through a mix of derivation and controlled experiments on CIFAR-10 and TinyStories. All code and replication instructions can be found on [Github](https://github.com/Liuike/Manifold-Muon-Public). 

## Background: Manifold Muon

Manifold Muon is an optimizer proposed by Jeremy Bernstein in the [Modular Manifolds](https://thinkingmachines.ai/blog/modular-manifolds/) post. I will quickly go over the general setup; please read the original post if you would like a more detailed explanation of the optimizer.

Manifold Muon constrains each hidden weight matrix $\Weights \in \R^{m \times n}$ to the unit Stiefel manifold $\mathcal{S}$, where $\transpose{\Weights}\Weights = I$ (transposing wide matrices so they are tall before solving). Every optimization step has two stages:

1. **Tangent-space solve:** find an update direction $\Tangent$ in the tangent space $T_{\Weights}\mathcal{S}$ with bounded spectral norm that best aligns with the gradient $\Gr$. In practice, this constrained subproblem is solved approximately via a short dual-ascent loop (here, $T = 10$ steps, written DA-10).
2. **Retraction:** step along the update direction and project the updated weights back onto the Stiefel manifold via `msign`.

<figure class="post-algorithm" id="alg-manifold-muon">
  <figcaption class="post-algorithm-title">Algorithm 1 — Manifold Muon</figcaption>
  <p class="post-algorithm-require"><span class="alg-kw">Require:</span> learning rate $\eta$, dual ascent learning rate $\alpha$, iterations $T$, tolerance $\epsilon$</p>
  <ol class="post-algorithm-lines">
    <li>$\textit{transpose} \gets (m \lt n)$</li>
    <li><span class="alg-kw">if</span> $\textit{transpose}$ <span class="alg-kw">then</span></li>
    <li class="alg-indent">$\Weights \gets \transpose{\Weights}$, $\Gr \gets \transpose{\Gr}$</li>
    <li><span class="alg-kw">end if</span></li>
    <li>$\dualvar \gets -\frac{1}{4}(\transpose{\Weights}\Gr + \transpose{\Gr}\Weights)$</li>
    <li>$\dualvar \gets$ <span class="alg-sc">DualAscent</span>$(\Weights, \Gr, \dualvar, \alpha, T, \epsilon)$</li>
    <li>$\Weights \gets \Weights - \eta \times \msign[\Gr + 2\Weights\dualvar]$</li>
    <li>$\Weights \gets \msign[\Weights]$</li>
    <li><span class="alg-kw">if</span> $\textit{transpose}$ <span class="alg-kw">then</span></li>
    <li class="alg-indent">$\Weights \gets \transpose{\Weights}$</li>
    <li><span class="alg-kw">end if</span></li>
    <li><span class="alg-kw">return</span> $\Weights$</li>
  </ol>
</figure>

<figure class="post-algorithm" id="alg-dual-ascent">
  <figcaption class="post-algorithm-title">Algorithm 2 — Dual Ascent (for Vanilla Manifold Muon)</figcaption>
  <p class="post-algorithm-require"><span class="alg-kw">Require:</span> $\Weights, \Gr, \dualvar, \alpha, T, \epsilon$</p>
  <ol class="post-algorithm-lines">
    <li><span class="alg-kw">for</span> $t = 1, \dots, T$ <span class="alg-kw">do</span></li>
    <li class="alg-indent">$\Tangent \gets \msign[\Gr + 2\Weights\dualvar]$</li>
    <li class="alg-indent">$H \gets \transpose{\Weights}\Tangent + \transpose{\Tangent}\Weights$</li>
    <li class="alg-indent"><span class="alg-kw">if</span> $\frobeniusnorm[H] / \sqrt{|H|} \lt \epsilon$ <span class="alg-kw">then</span></li>
    <li class="alg-indent-2"><span class="alg-kw">break</span></li>
    <li class="alg-indent"><span class="alg-kw">end if</span></li>
    <li class="alg-indent">$\dualvar \gets \dualvar - \alpha(1 - t/T)H$</li>
    <li><span class="alg-kw">end for</span></li>
    <li><span class="alg-kw">return</span> $\dualvar$</li>
  </ol>
</figure>

As a note for notation, in the following post, at optimization step $k$, $\Pi_{\Weights[k]}(\cdot)$ denotes orthogonal projection onto the tangent space $T_{\Weights[k]}\mathcal{S}$, and $\mathcal{A}(\Weights[k], V)$ denotes the tangent direction $\Tangent[k] = \msign[V + 2\Weights[k]\dualvar]$ produced by the update shown on line 7 of Algorithm 1. For momentum, let $\beta$ be the momentum coefficient, and let $\widehat{\Momentum[k-1]} = \Pi_{\Weights[k]}(\Momentum[k-1])$ denote the previous momentum buffer orthogonally projected (vector-transported) onto $T_{\Weights[k]}\mathcal{S}$.

## Momentum

In an unconstrained weight space, momentum has an intuitive default: Polyak momentum, which maintains an exponential moving average of gradients. For Manifold Muon, however, the update has a nonlinear tangent-space solver in the middle, which creates two natural places for momentum to act:

1. **Before the solver (gradient momentum):** accumulate gradients into a momentum buffer first, then pass the accumulated buffer into the dual ascent loop (Algorithm 2).
2. **After the solver (direction momentum):** solve for a fresh tangent direction from the current gradient first, then combine it with the previous direction after transporting the previous state into the new tangent space $T_{\Weights[k]}\mathcal{S}$.

I investigate four potential momentums for Manifold Muon:

1. **No momentum:** solve directly on the raw gradient without state:

   $$
     \Tangent[k] = \mathcal{A}(\Weights[k], \Gr[k])
   $$

2. **Ambient gradient:** accumulate raw gradients in the ambient Euclidean space before solving:

   $$
     \Momentum[k] = \beta \Momentum[k-1] + \Gr[k], \qquad \Tangent[k] = \mathcal{A}(\Weights[k], \Momentum[k])
   $$

3. **Tangent gradient:** project the decayed sum onto the current tangent space before solving. Because $\Weights[k] \ne \Weights[k-1]$, this simultaneously transports $\Momentum[k-1]$ into $T_{\Weights[k]}\mathcal{S}$ and removes the normal component of $\Gr[k]$:

   $$
     \Momentum[k] = \Pi_{\Weights[k]}(\beta \Momentum[k-1] + \Gr[k]), \qquad \Tangent[k] = \mathcal{A}(\Weights[k], \Momentum[k])
   $$

4. **Heavy-ball direction:** solve for the fresh tangent direction $\tilde{\Tangent[k]} = \mathcal{A}(\Weights[k], \Gr[k])$, then add it to the transported previous direction without rescaling:

   $$
     \Momentum[k] = \beta \widehat{\Momentum[k-1]} + \tilde{\Tangent[k]}, \qquad \Tangent[k] = \Momentum[k]
   $$

Because heavy-ball direction accumulates solver directions without rescaling, its buffer can grow in norm across steps and therefore requires a noticeably smaller nominal learning rate.

### Momentum Results

I evaluated all four variants on two benchmarks:

1. Width-256 two-layer MLP on CIFAR-10 (20 epochs)
2. GPT-28M on TinyStories (50M tokens)

Each mode received its own learning-rate sweep.

| Momentum mode | CIFAR-10 min val loss | CIFAR-10 test acc (%) | CIFAR-10 time to val ≤ 1.4 | TinyStories final val loss | TinyStories time to train ≤ 2.2 |
| --- | ---: | ---: | ---: | ---: | ---: |
| No momentum | 1.410 ± 0.011 | 51.43 ± 0.38 | Not reached | 2.111 ± 0.021 | 15.2 ± 1.6 min |
| Ambient gradient | 1.344 ± 0.001 | 53.86 ± 0.03 | **28.7 ± 0.5 s** | **2.002 ± 0.010** | **9.4 ± 1.8 min** |
| Tangent gradient | **1.343 ± 0.001** | 53.77 ± 0.14 | 32.7 ± 2.2 s | 2.003 ± 0.009 | **9.4 ± 1.8 min** |
| Heavy-ball direction | 1.352 ± 0.004 | **53.89 ± 0.28** | 47.7 ± 5.2 s | 2.095 ± 0.002 | 11.8 ± 0.9 min |

Across these runs, we see accumulating gradients before the solver (ambient and tangent gradient) consistently outperforms no momentum and heavy-ball direction. However, between ambient and tangent gradient, there is no significant difference. In fact, they seem to have an almost identical loss curve. 

Upon doing a bit more analysis, it's actually because both methods pass in the same tangent component of the momentum buffer. This is caused by the initialization of $\dualvar$, where, in fact, only the tangent component is passed into `msign` anyway. However, the two methods end up being slightly different because they store different momentum buffers. 

<figure class="post-figure">
  <img src="/assets/img/manifold-wd/02-tinystories-convergence-overlay.png" alt="TinyStories GPT-28M training loss convergence over 50M tokens comparing four Manifold Muon momentum modes">
  <figcaption>TinyStories GPT-28M training loss over 50M tokens. Shading spans the observed range across seeds.</figcaption>
</figure>

Additionally, we also see both gradient momentum methods converge substantially faster. Both ambient and tangent momentum reach the target loss significantly sooner than heavy-ball momentum, which in turn also reaches the target significantly sooner than no momentum. 

<figure class="post-figure">
  <img src="/assets/img/manifold-wd/04-mlp-overfitting.png" alt="CIFAR-10 MLP full-training and validation loss over 20 epochs showing severe late overfitting for gradient momentum and a much smaller late validation rise for heavy-ball direction">
  <figcaption>CIFAR-10 MLP full-training (left) and validation (right) loss over 20 epochs. Shading spans the observed range across seeds.</figcaption>
</figure>

Another interesting observation is that while gradient momentum drives training loss down faster, it also causes validation loss to climb rapidly after the first few epochs. On the other hand, heavy-ball direction seems to be much more robust against overfitting, having only a small increase in validation loss after converging. 

## Weight Decay

It is important to note that ordinary decoupled weight decay does not regularize the weight norm at all on the Stiefel manifold. In fact, when applied before retraction, decoupled weight decay gets completely absorbed by the polar retraction step and is mathematically equivalent to rescaling the learning rate. Below we show this through a short derivation and verify it experimentally.

### Derivation: Decoupled Weight Decay Is an Effective Learning Rate Change

Start from lines 7–8 of Algorithm 1, denoting $\Tangent = \msign[\Gr + 2\Weights\dualvar]$:

$$
  \begin{equation}
    \Weights \gets \msign[\Weights - \sqrt{\frac{\fanout}{\fanin}}\eta \Tangent]
  \label{eq:manifold-update-repeat}
  \end{equation}
$$

Adding ordinary decoupled weight decay before retraction yields:

$$
  \begin{equation}
    \Weights \gets \msign[\Weights - \eta \!\left(\sqrt{\frac{\fanout}{\fanin}}\Tangent + \lambda \Weights\right)]
  \label{eq:manifold-wd-update}
  \end{equation}
$$

First observe that `msign` is invariant to positive scalar multiplication. For any tall full-column-rank matrix $X$, recall:

$$
  \begin{equation}
    \msign[X] := X(\transpose{X} X)^{-\frac{1}{2}}
  \label{eq:msign-def}
  \end{equation}
$$

so for any scalar $c > 0$ (and likewise for rank-deficient $X$ via its SVD $cX = U(c\Sigma)\transpose{V}$, since $c > 0$ preserves $U$, $V$, and the active singular subspace):

$$
  \begin{align*}
    \msign[cX] &= cX(\transpose{(cX)} (cX))^{-\frac{1}{2}} \\
    &= cX(c^2 \transpose{X} X)^{-\frac{1}{2}} \\
    &= cX \frac{1}{c} (\transpose{X} X)^{-\frac{1}{2}} \\
    &= X(\transpose{X} X)^{-\frac{1}{2}} = \msign[X]
  \end{align*}
$$

Now factor $(1 - \eta\lambda)$ out of the right-hand side of $\eqref{eq:manifold-wd-update}$. Assuming the standard positive-scale condition $1 - \eta\lambda > 0$ (i.e., $\eta\lambda < 1$; otherwise the retraction sign flips or $\Weights$ cancels completely):

$$
  \begin{align*}
    \msign[\Weights - \eta\!\left(\sqrt{\frac{\fanout}{\fanin}}\Tangent + \lambda \Weights\right)]
    &= \msign[(1 - \eta\lambda)\!\left(\Weights - \frac{\eta}{1 - \eta\lambda} \sqrt{\frac{\fanout}{\fanin}}\Tangent\right)] \\
    &= \msign[\Weights - \frac{\eta}{1 - \eta\lambda} \sqrt{\frac{\fanout}{\fanin}}\Tangent]
  \end{align*}
$$

Hence we obtain the exact same update as without weight decay (with or without the $\sqrt{\frac{\fanout}{\fanin}}$ factor), except the effective learning rate is now:

$$
  \begin{equation}
    \eta_{\text{eff}} = \frac{\eta}{1 - \eta\lambda}
  \label{eq:effective-lr}
  \end{equation}
$$

### Verification

To test $\eqref{eq:effective-lr}$ empirically without confounding head-LR shifts, I trained the width-256 CIFAR-10 MLP with DA-10 and no momentum across four decay values $\lambda \in \lbrace 0, 0.01, 16, 64\rbrace$ and 5 seeds (large decays `16` and `64` were included so the predicted shift $\frac{\eta}{1 - \eta\lambda}$ would stand out clearly above seed noise). For each run, the nominal trunk LR was set to $\eta = \frac{\eta_{\text{eff}}}{1 + \eta_{\text{eff}}\lambda}$ while keeping the classifier head LR fixed at $\eta_{\text{eff}}$.

<figure class="post-figure">
  <img src="/assets/img/manifold-wd/wd-sweep.png" alt="CIFAR-10 MLP final test loss versus nominal trunk LR and effective trunk LR across weight decay 0, 0.01, 16, and 64">
  <figcaption>Final CIFAR-10 test loss around the bracketed minima for DA-10 without momentum across weight decays {0, 0.01, 16, 64} (5-seed means with standard-error bands; stars mark each decay's minimum). Plotted against nominal trunk LR (left), larger decay shifts curves sharply left; plotted against effective trunk LR η / (1 − ηλ) (right), all four curves collapse onto one another.</figcaption>
</figure>

The empirical results match the derivation rather closely. On the nominal trunk LR (left), increasing $\lambda$ shifts the loss curve cleanly to the left, which confirms that larger weight decay increases the effective step size at a given nominal LR. On the effective trunk LR (right), all four curves approximately collapse onto one another, with closely aligned minima across every decay value. 

## Practical Takeaways and Open Questions

Putting both parts of the post together for practitioners using Manifold Muon (DA-10):

- **Start with ambient gradient momentum ($\beta = 0.9$).** High performance compared with other methods, matching tangent and beating no momentum and heavy-ball direction. It also saves the extra projection step from the tangent momentum. 
- **Be careful of overfit-prone tasks.** On CIFAR-10 MLP, gradient momentum fits the training set fast and overfits sharply later in training when compared to no momentum and heavy-ball direction.
- **Do not use standard weight decay on Stiefel parameters.** Pre-retraction decoupled weight decay acts only as an effective learning-rate boost (and alters the trunk-to-head LR ratio if applied globally).

We also have several questions that remain unanswered:

- Why is heavy-ball direction momentum more robust to overfitting on CIFAR-10? 
- What should replace weight decay on the Stiefel manifold? 
- Why does direction momentum lag on TinyStories, and how sensitive are these rankings to solver and momentum design? 

## Sources

{% bibliography --file manifold-momentum-wd %}
