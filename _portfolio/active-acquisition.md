---
title: "Active target acquisition during multi-UAV handoff"
excerpt: "Receiver-side visibility recovery when the target is outside the field of view or physically occluded."
collection: portfolio
permalink: /research/active-acquisition/
---

A receiving UAV may have no local target-observation history when a handoff begins. Even while the sender continues tracking, the receiver can fail to acquire the target because of field-of-view limitations or environmental occlusion.

This work studies sender-guided first acquisition. The receiver distinguishes field-of-view failure from physical occlusion, proposes failure-specific recovery motion, and evaluates candidate motion under handoff-aware constraints before execution.

The method has been evaluated in closed-loop simulation and physical two-UAV field experiments. Public details are intentionally kept concise while the manuscript is under review.

## Simulation demonstration

{% assign simulation_video = site.static_files | where: "path", "/files/harp_sim.mp4" | first %}
{% if simulation_video %}
<video controls playsinline preload="metadata" style="display:block;width:100%;max-width:960px;height:auto;border-radius:4px;" aria-label="Active target acquisition simulation demonstration">
  <source src="{{ '/files/harp_sim.mp4' | relative_url }}" type="video/mp4">
  Your browser does not support embedded video. <a href="{{ '/files/harp_sim.mp4' | relative_url }}">Download the simulation video</a>.
</video>
{% else %}
<p>Simulation video forthcoming.</p>
{% endif %}
