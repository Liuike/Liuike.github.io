---
layout: post
title: "Why Wasn't My Network Losing Plasticity?"
tags: [CS, Research]
---

I expected my RL agent to get worse at learning new tasks. Instead, it kept learning. What was I missing?

Show the first surprising learning curve, then walk through the ablations that helped me trace the effect to loss clipping and network dimensions. End with the baseline where I could reliably reproduce plasticity loss.