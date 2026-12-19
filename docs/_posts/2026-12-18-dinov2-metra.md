---
layout: post
title: "Visual Preference Transfer for METRA"
tags: [CS, Research]
math: true
toc_auto: true
toc_title: "Contents"
excerpt_only: true
---

As a tangent from a class research project, I was interested in looking at whether we can guide unsupervised skill discovery methods on unseen robots, specifically METRA, using a small collection of video examples. 

This idea was motivated by DoDont, where the paper proposed training a small CNN and using it as a neural network for guiding unsupervised skill discovery. I wanted to push this idea one step further. Intuitively, robots with similar shapes should share some common high-level features that are pleasant to a human observer. This could be being upright, walking in a certain fashion, speed of movement, etc. I wanted to see if we can extract these features from a small set of synthesized clips from DoDont's setup: 4 expert policy rollouts, and 4 random policy rollouts, with the expert policy receiving a positive label, and the random policy receiving a negative label. 

Using a Posture-Gated DINOv2 scorer, I tested whether the visual preference reward could be used to directly steer METRA towards upright locomotion on unseen robots. This process is completely free of labels, demonstrations, or reward tuning for unseen robots. Results show that on an unseen quadruped, the learned skills sustained more upright walking and generally performed better. I also tested a cross-embodiment transfer to a 2D side-view HalfCheetah, which produced smaller and mixed gains. All code, frozen scorers, and replication scripts are available on [GitHub](https://github.com/Liuike/Visual-Preference-Transfer-for-METRA).

<figure class="post-figure">
  <img src="/assets/img/dinov2-metra/compare-quad-target.gif" alt="Side-by-side 2M rollout GIF on the held-out long-light red quadruped comparing Vanilla METRA and Posture-Gated DINOv2">
  <figcaption>Held-out long-light red quadruped: Vanilla METRA (left) versus Posture-Gated DINOv2 (right).</figcaption>
</figure>

## Setup

### Source clips, target robots, and state normalization

All visual preference scorers were fitted once on eight 6-second clips (25 fps, 150 frames per clip, side tracking camera) of one nominal tan DeepMind Control quadruped (`quad_nominal`): four expert upright-walking "Do" clips from MaskDP rollouts and four random-policy "Don't" clips. The fitted scorer was then frozen and used to guide METRA on unseen target robots:

- **Held-out 3D quadruped (`quad_target`):** longer limbs (`1.28×`), lighter density (`0.75×`), slightly weaker actuators (`0.95×`), tighter joint range (`0.88×`), lower damping (`0.85×`) and foot friction (`1.40` vs. `1.50`), and a red/pink torso color shift.
- **Unseen 2D planar runner (`cheetah`):** a side-view HalfCheetah (`cheetah_run_forward_color`) with a different body plan and camera geometry.

Since the quadruped and cheetah state observations are extremely different, I also introduced a state observation normalization. For each run, the robot uses a fixed per-dimension `(mean, std)` normalizer estimated from $10{,}000 \times 50$ unlabeled random rollouts.

### Posture-Gated DINOv2 scorer

From each frozen DINOv2 forward pass, the scorer extracts two signals—whether the robot is upright and whether it is moving like a walk:

1. **Static posture ($s_{\text{st}}$):** cosine-similarity margin between the frame's normalized `[CLS]` embedding $z_t$ and the "Do" / "Don't" source prototypes (averaged across color-jittered views so torso color shifts matter less):

   $$
   s_{\text{st}} = \cos(z_t, \mu_{\text{do}}) - \cos(z_t, \mu_{\text{dont}})
   $$

2. **Motion ($s_{\text{mo}}$):** an L2-regularized linear classifier trained on changes in patch embeddings across a matched 40 ms frame gap.

Both raw scores are standardized using source statistics and squashed with $\tanh$ into $(-1, 1)$ to give $u_{\text{st}}$ and $u_{\text{mo}}$. They are then combined with an asymmetric posture gate so moving vigorously while inverted earns less credit, while neutral posture still receives full motion credit:

$$
u_{\text{mo}}^{\text{gated}} = \begin{cases}
u_{\text{mo}}, & u_{\text{mo}} \le 0 \\
\operatorname{clip}(1 + u_{\text{st}}, 0, 1)\,u_{\text{mo}}, & u_{\text{mo}} > 0
\end{cases}, \qquad
s_t = \tfrac{1}{2}\big(u_{\text{st}} + u_{\text{mo}}^{\text{gated}}\big)
$$

During online training, $s_t$ is added to METRA's Soft Actor-Critic updates using an adaptive scale while keeping METRA's own representation objective untouched (details in the [appendix](#appendix)).

## Full online training results

All main runs trained for two million environment steps (three seeds per arm), and each final checkpoint was evaluated on 96 rollouts. The quadruped locomotion score multiplies torso uprightness by horizontal speed; on Cheetah, the primary score is $\lvert\text{speed}\rvert / 10$ clipped to $[0, 1]$, with uprightness tracked separately. Uprightness is measured over the second half of each rollout, and endpoint spread is the median pairwise distance between the 32 skill endpoints.

### Quadrupeds

<figure class="post-figure">
  <img src="/assets/img/dinov2-metra/metrics-quadrupeds.png" alt="Quadrupeds 2M-step results comparing Vanilla METRA and Posture-Gated DINOv2 on nominal and held-out red quadrupeds across locomotion score, uprightness, net displacement, and endpoint spread">
  <figcaption>Quadruped results across three seeds (bars show mean ± SD; dots show individual seeds).</figcaption>
</figure>

Posture-Gated DINOv2 substantially outperformed plain METRA on both the source nominal quadruped and the held-out longer, lighter red quadruped—keeping the robots upright for most of the rollout instead of flipping, while roughly doubling how far the discovered skills travel and spread apart. Native DeepMind Control rewards rose in step, and every guided seed sat well above the best baseline seed with zero overlap. In a matched FrameDiff control on the held-out quadruped, motion-only shaping improved uprightness over plain METRA but saturated early and trailed Posture-Gated DINOv2 across every metric.

### Cross-embodiment: Cheetah

<figure class="post-figure">
  <img src="/assets/img/dinov2-metra/metrics-cheetah.png" alt="Cheetah 2M-step results comparing Vanilla METRA and Posture-Gated DINOv2 across locomotion score, uprightness, net displacement, and endpoint spread">
  <figcaption>Cheetah results across three seeds (bars show mean ± SD; dots show individual seeds).</figcaption>
</figure>

Against the strong normalized Cheetah baseline, Posture-Gated DINOv2 improved speed and displacement consistently across all three seeds, but uprightness varied widely across seeds and endpoint spread dropped on average (driven by one seed collapsing in spread).

<figure class="post-figure">
  <img src="/assets/img/dinov2-metra/compare-cheetah.gif" alt="Side-by-side 2M rollout GIF on side-view Cheetah comparing Vanilla METRA and Posture-Gated DINOv2">
  <figcaption>Cross-embodiment side-view Cheetah: Vanilla METRA (left) versus Posture-Gated DINOv2 (right).</figcaption>
</figure>

## Other experiments

### Offline scorer benchmark

To understand what different visual representations capture when fitted on the exact same eight nominal quadruped clips, I ran an offline four-family benchmark comparing Posture-Gated DINOv2, FrameDiff CNN, CLIP ViT-B/32 (raw and 6-view color-jittered prototypes), and a raw RGB DoDont CNN. The audit tested two questions: whether each scorer separates walking from idling and tumbling on held-out red quadruped rollouts, and whether it still prefers upright over flipped running on Cheetah once speed is controlled.

<figure class="post-figure">
  <img src="/assets/img/dinov2-metra/offline-benchmark.png" alt="Offline four-scorer benchmark showing held-out red quadruped rollout ROC-AUC and Cheetah upright vs flipped audit">
  <figcaption>Offline four-scorer audit: (A) rollout discrimination on the held-out red quadruped and (B) speed-filtered upright-vs-flipped discrimination on Cheetah.</figcaption>
</figure>

We obtain two results from this experiment. First, naive appearance features do not transfer cleanly: raw RGB DoDont overfit the source robot (even ranking idle red-quadruped rollouts above walking), while CLIP could tell moving from still but struggled to separate upright walking from tumbling. Second, motion alone is not enough for posture. FrameDiff matched Posture-Gated DINOv2 on the fixed red-quadruped rollouts, but on the Cheetah flip test both FrameDiff and DINOv2's motion stream scored flipping higher than upright running. Only DINOv2's static posture stream continued to separate upright from inverted poses. That gap helps explain why FrameDiff, during an online run, failed to perform well.

## Conclusion and open questions

Fitting a frozen Posture-Gated DINOv2 scorer on eight clips of one quadruped and coupling it to state-normalized METRA was enough to turn upside-down tumbling into sustained upright locomotion on a held-out, unseen quadruped. Transfer to a completely different 2D topology (Cheetah) was much more modest.

Several open questions and caveats remain:

- **Dispersion versus true behavioral diversity.** On both quadrupeds, net displacement grew slightly more than median endpoint spread. Staying upright lets skills travel farther before falling, which increases endpoint spread in meters without yet proving distance-normalized directional coverage or richer skill diversity.
- **Scope of the zero-shot claim.** No target preference labels or demonstrations were used to fit the scorer, but target policies still trained for two million steps with embodiment-specific unlabeled state normalizers and matched 40 ms lags. In addition, the asymmetric posture gate was motivated by diagnostics on earlier Cheetah runs, so Cheetah is not a blind prospective test of that gate revision.
- **Small sample size and untested controls.** Three seeds per arm provide limited statistical power for higher-variance trade-offs like Cheetah spread. Isolating the individual scorer and scaling changes in a dedicated ablation remains open.

## Sources

{% bibliography --file dinov2-metra %}

## Appendix

### Detached SAC-only shaping and adaptive reward scaling

Rollout frames are rendered, scored in GPU batches, and discarded before replay insertion so zero RGB frames are stored in the replay buffer. The policy still takes simulator state as input, and METRA's trajectory encoder $\phi_\theta$ and Wasserstein dual constraint remain completely unmodified on raw $r_{\text{METRA}}$. The visual score enters only as a detached additive bonus inside Soft Actor-Critic's reward target:

$$
r_{\text{SAC}} = \operatorname{sg}\!\big(r_{\text{METRA}} + \lambda_{\text{eff}}\,s_t\big)
$$

Instead of tuning a raw reward weight $\lambda$ for each robot or scorer, I fixed one dimensionless target ratio $\rho = 0.25$ and scaled $\lambda_{\text{eff}}$ online using running exponential moving averages (EMAs) of minibatch standard deviations:

$$
\lambda_{\text{eff}} = \rho \cdot \frac{\widehat{\text{EMA}}\big(\operatorname{std}(r_{\text{METRA}})\big)}{\widehat{\text{EMA}}\big(\operatorname{std}(s_t)\big)}
$$

<figure class="post-figure">
  <img src="/assets/img/dinov2-metra/training-dynamics.png" alt="Training dynamics over 2M steps showing auto-scaled lambda_eff, realized std ratio pinned near 0.25, and online visual preference scores">
  <figcaption>2M-step training dynamics across three seeds.</figcaption>
</figure>

Across training, the EMA controller kept the relative reward scale steady across all embodiments and scorers without per-robot tuning. Notably, the online score curves for the nominal tan quadruped and the held-out red quadruped tracked each other closely, whereas FrameDiff saturated early on most transitions.
