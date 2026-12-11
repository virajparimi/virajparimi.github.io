---
title: "A Scalable Configuration-Search Framework for Multi-Agent Path Finding with Precedence Constraints"
collection: publications
permalink: /publication/2026-08-01-scalable-configuration-search-framework-for-mapf-with-precedence-constraints-15
date: 2027-02-16
venue: "AAAI Conference on Artificial Intelligence (AAAI)"
venue_short: 'AAAI 2027'
acceptance_rate: '13.2%'
pub_type: conference
authors:
  - Viraj Parimi
  - Brian C. Williams
summary: "Extends configuration-based search to precedence-constrained goals by tracking task progress and donating priority to the robots that must finish prerequisites, scaling to 6,000 robots."
links:
  - label: Paper
    url: https://arxiv.org/abs/2612.10390
    icon: file-pdf
    btn_class: btn--primary
  - label: Code
    url: https://github.com/virajparimi/scalable-mapf-pc
    icon: code
  - label: Website
    url: https://scalable-mapf-pc-mers.csail.mit.edu/
    icon: globe
  - label: Video
    page_only: true
    url: https://youtu.be/nSIiJNAe19k
    icon: file-video
abstract: |-
  Multi-Agent Path Finding with Precedence Constraints (MAPF-PC) requires agents to visit ordered goal sequences while satisfying arbitrary acyclic dependencies among goals. Existing MAPF-PC solvers coordinate complete single-agent paths with CBS-PC providing completeness and optimality but demonstrated only at the scale of dozens of agents, while PBS-PC reaches hundreds by sacrificing both guarantees. Scalable MAPF methods based on priority inheritance and lazy configuration search do not transfer directly to MAPF-PC because active goals depend on task progress, and an agent blocked by precedence constraints may be unable to resolve the blockage itself. We extend these paradigms to MAPF-PC by augmenting joint configurations with task progress and introducing precedence donation, which propagates priority through the dependency graph to agents that own the blocking goals. Building on this mechanism, we introduce three planners. PIBT-PC is a fast online solver that constructs one joint move at a time but is incomplete. LaCAM-PC embeds PIBT-PC within lazy configuration search to revisit earlier coordination decisions, achieving completeness. LaCAM\*-PC further retains and rewires the explored configuration graph, providing anytime improvement and eventual optimality. We also release a benchmark of over 5,000 fixed-assignment instances spanning fourteen maps, varying goal-sequence lengths and precedence structures. Our methods solve up to 91.7% of the 5,020 standard instances, compared with 2.6% and 24.0% for CBS-PC and PBS-PC respectively, and the LaCAM variants remain within 3% of their sum of loss on jointly solved instances. They can also scale to instances with up to 6,000 agents and 12,000 goals, more than an order of magnitude beyond the previously reported MAPF-PC frontier.
bibtex: |-
  @inproceedings{parimi2027scalable,
    title     = {A Scalable Configuration-Search Framework for Multi-Agent Path Finding with Precedence Constraints},
    author    = {Parimi, Viraj and Williams, Brian C.},
    booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence (AAAI)},
    year      = {2027}
  }
header:
  teaser: MAPF_PC_runtime.png
  teaser_alt: "Runtime against instances solved for CBS-PC, PBS-PC, PIBT-PC, LaCAM-PC, and LaCAM*-PC"
lead_video: /images/highlights/mapfpc_maze.mp4
lead_video_poster: /images/highlights/mapfpc_maze.jpg
lead_video_alt: "CBS-PC showing no solution next to PIBT-PC moving 17 robots through a maze"
lead_video_caption: "On a maze with 17 robots, CBS-PC finds no solution within the 30-second limit, while PIBT-PC plans in under a millisecond."
---

Existing solvers for MAPF with precedence constraints plan complete paths for individual robots and have been shown to handle only dozens (CBS-PC) or hundreds (PBS-PC) of robots. This work generates one joint move at a time while tracking both robot positions and task progress, and introduces precedence donation, which transfers priority from a robot waiting on an unfinished prerequisite to the robot responsible for completing it. PIBT-PC generates joint moves efficiently, LaCAM-PC embeds it in lazy configuration search for completeness, and LaCAM\*-PC adds anytime improvement and eventual optimality.

<figure class="page__lead-media">
  <img src="/images/MAPF_PC.png" alt="Joint-move planning lets a robot step aside while still completing goal A before goal B" loading="lazy">
  <figcaption>(a) When the precedence order decides which robot goes first, robot 1 is planned first and parks at A, which seals robot 2 in the dead end with no path to B. (b) Planning one joint move at a time lets robot 1 step aside so that robot 2 can leave the dead end first, and A is still completed before B.</figcaption>
</figure>

Across 5,020 instances on twelve maps, LaCAM\*-PC **solves 91.7% of instances within 30 seconds**, compared with 24.0% for PBS-PC and 2.6% for CBS-PC, and the planners **scale to warehouse instances with 6,000 robots and 12,000 goals**.

<figure class="page__lead-media" style="max-width: 560px; margin-left: auto; margin-right: auto;">
  <img src="/images/MAPF_PC_runtime.png" alt="Runtime against the percentage of 5,020 instances solved for each planner" loading="lazy">
  <figcaption>Runtime against the share of the 5,020 benchmark instances solved by each planner.</figcaption>
</figure>
