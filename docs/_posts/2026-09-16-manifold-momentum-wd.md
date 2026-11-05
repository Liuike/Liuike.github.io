---
layout: post
title: "On Momentum and Weight Decay for Manifold Muon"
date: 2026-09-16
tags: [CS, Research]
math: true
toc_auto: true
toc_title: "Contents"
excerpt_only: true
---

Momentum and weight decay are both widely agreed-upon methods for the Adam-family optimizers. Recent research has also empirically shown their benefits for Muon as well. However, Manifold Muon, where the weight space is constrained to the Stiefel Manifold, makes momentum and weight decay implementation and effectiveness much more nuanced. 

## Momentum

In an unconstrained weight space, we have an intuitive and simple implementation of momentum: Polyak momentum, better known as the "momentum" in SGD Momentum. However, for Manifold Muon, there are two natural places for momentum to act. 

I tested 6 variants of Manifold Muon to see if there's a clear winner in simple training tasks. 
- No momentum
- Ambient gradient: decayed sum of raw gradients
- Tangent gradient: project decayed sum of raw gradients onto tangent space before solving
- Heavy-ball momentum: 

## Weight Decay

It's important to note that ordinary decoupled weight decay does not regularize the weight norm at all. Matter of fact, the weight decay gets absorbed by the manifold retraction step and is effective to modifying the learning rate. We will show this both through a derivation and an experiment. 

Take an ordinary Manifold Muon step, lets denote $\msign[\Gr + 2\Weights(\dualvar + \dualvar^\top)]$ as $D$:

$$
  \begin{equation}
    \Weights \gets \msign[\Weights - \eta D]
  \label{eq:manifold-update}
  \end{equation}
$$

Adding ordinary decoupled weight decay yields:

$$
  \begin{equation}
    \Weights \gets \msign[\Weights - \eta (D + \lambda \Weights)]
  \label{eq:manifold-wd-update}
  \end{equation}
$$

First observe that msign is invariant to positive scalar multiplication. msign is defined as:

$$
  \begin{equation}
    \msign[X] := X(X^\top X)^{-\frac{1}{2}}
  \end{equation}
$$

and for any scalar $c > 0$:

$$
  \begin{align*}
    \msign[cX] &= cX((cX)^\top (cX))^{-\frac{1}{2}} \\
    &= cX(c^2 X^\top X)^{-\frac{1}{2}} \\
    &= cX \frac{1}{c} (X^\top X)^{-\frac{1}{2}} \\
    &= X(X^\top X)^{-\frac{1}{2}} = \msign[X]
  \end{align*}
$$

Now let's look at what the RHS actually is:

$$
  \begin{align*}
    & \msign[\Weights - \eta(D + \lambda \Weights)] \\
    =& \ \msign[(1 - \eta\lambda) (\Weights - \frac{\eta}{1 - \lambda\eta} D )] \\
    =& \ \msign[\Weights - \frac{\eta}{1 - \lambda\eta} D ]
  \end{align*}
$$

Hence we get the exact same update as without weight decay, but the learning rate is now $\frac{\eta}{1 - \lambda\eta}$

Training a small MLP on CIFAR-10 with different weight decay shows the same result:

<figure class="post-figure">
  <img src="/assets/img/manifold-wd/wd-sweep.png" alt="Weight Decay Experiment">
</figure>