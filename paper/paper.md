---
title: 'PiperABM: A Python Library for Resilience-Based Agent Modeling'
tags:
  - python
  - simulation
  - abm
  - socio-technical system
  - agent-based model
  - community resilience
  - infrastructure
  - society
  - decision-making
authors:
  - name: Aslan Noorghasemi 
    orcid: 0009-0004-3387-4502
    affiliation: '1'
    corresponding: true
  - name: Sierra Hicks
    orcid: 0009-0008-6787-4243
    affiliation: '2'
  - name: Christopher McComb
    orcid: 0000-0002-5024-7701
    affiliation: '1'
affiliations:
  - index: 1
    name: Department of Mechanical Engineering, Carnegie Mellon University, USA
    ror: 05x2bcf33
  - index: 2
    name: Department of Natural Resources and the Environment, Cornell University, USA
    ror: 05bnh6r87
date: 13 October 2025
reviewers:
  - github: EwoutH
    given-names: Ewout
    surname: ter Hoeven
    orcid: 0009-0002-0805-3425
bibliography: paper.bib
---

# Summary

_PiperABM_ is an open-source Python library for building agent-based simulations that couple human behavior with degrading infrastructure on real-world geospatial layouts. In PiperABM, infrastructure includes homes, markets, and the roads connecting them. The library provides lightweight primitives to enable agents with a customizable decision loop, infrastructure with spatial graphs whose effective travel costs evolve, and built-in analysis for accessibility to resources and travel distance, plus optional animation. Because it is implemented with familiar scientific tools like NumPy and NetworkX, researchers can inspect and extend models directly, integrate empirical data, and reuse standard workflows. PiperABM supports resilience research by examining how people’s choices and infrastructure conditions co-evolve, seeking to reduce the setup overhead typical of one-off models while remaining flexible enough for diverse hazards, places, and policies.

# Statement of Need

One established definition describes resilience as a community’s capacity to withstand, adapt to, and recover from disruptions while maintaining or restoring essential functions [@UNDRR2017Resilience]. PiperABM provides a flexible foundation for resilience research: users can adopt study-specific definitions and metrics, customize agent behavior and infrastructure dynamics, and analyze simulation outputs accordingly.

Agent-based models (ABMs) represent systems “from the bottom up” using heterogeneous, interacting agents whose local rules and behaviors generate macro-level patterns [@epstein1999; @epstein_axtell_1996; @schelling_2006]. ABM has also been highlighted as a framework that engages diverse stakeholders, enables the forecasting of equitable futures, and empowers policy [@thearcticinstituteAgentsArctic]. Over recent decades, ABM has matured into a practical research method supported by the scientific Python ecosystem [@Mesa_3]. This paradigm is well-suited to infrastructure and community resilience, particularly within the Food–Energy–Water (FEW) nexus, where access to essential resources depends on both physical networks (e.g., roads linking homes to markets) and human decisions, and where nonlinear feedbacks, thresholds, and cascades are common [@Xue2024; @Zhang2019; @CansinoLoeza2022].

Resilience studies require graded performance and progressive degradation, such as road deterioration that increases travel costs [@ASCE_Pavement_Performance_2020; @LlopisCastello2024]. They also require two-way feedback between infrastructure and human behavior [@Michaelis2020; @Anshuka2022], and geospatial layouts for place-based analysis [@MesaGeo2022]. Reproducible ensemble experiments need consistent reporting and data handling for parameter sweeps, stochastic replications, and uncertainty and sensitivity analysis [@GrimmODD2020; @McCulloch2022; @Razavi2021]. Accessible model state supports custom metrics, including spatiotemporal resource accessibility under disruption [@Tariverdi2023; @Enderami2024].

PiperABM is built to address these needs and reduce the setup effort required for place-based resilience studies. PiperABM has been used to investigate how infrastructure degradation, household size, and disruption patterns affect resource accessibility and social-network robustness in an Arctic community context [@Noorghasemi2025-conf; @Noorghasemi2025-paper].

Intended users are researchers and practitioners in infrastructure and community resilience, including urban planners, policymakers, and decision‑makers who need transparent, reproducible, place‑based simulations.

# Comparison to Existing Tools

Among general frameworks, Mesa provides agent definition, scheduling, data collection, and browser visualization [@Mesa_3]; modelers supply infrastructure degradation, accessibility metrics, and behavior–infrastructure coupling. InfraRisk models hazards, cascades, and recovery in interdependent power, water, and transport networks [@InfraRisk], with human decision-making typically added separately. Repast4Py supports distributed and parallel ABMs [@Repast4Py], leaving resilience-specific logic to modelers. PiperABM integrates continuous degradation, resource accessibility, and coupled behavior–infrastructure dynamics with customizable decision rules, reducing setup effort for resilience studies.

Purpose-built models address multilayer recovery after Hurricane Harvey [@Xue2024], household recovery after Sandy (RecovUS) [@Moradi2020], storm-induced power-outage restoration with crew dispatch [@Walsh2018], community resilience under tornado hazards [@Aghababaei2025], and flood risk–insurance dynamics [@Dubbelboer2017]. These models serve specific studies, and adapting them to other settings often requires reimplementing similar components. PiperABM provides reusable components and extension points for adapting models to new hazards, geographies, and policies, while supporting consistent scenario comparisons and analysis with standard Python tools.

# Model Overview

PiperABM couples infrastructure and society networks represented as NetworkX graphs, with their interactions summarized in \autoref{fig:overview}.

The infrastructure network represents the physical layout: nodes represent homes, markets, and junctions; edges represent streets and access connections from homes and markets to streets. Spatial layouts can be constructed manually or imported from map data.

Society nodes represent individual agents, with family, neighbor, and friendship ties as edges. Family ties connect agents assigned to the same home. Agents have a home assignment, current location, monetary balance, socioeconomic status, resource inventories, and sufficiency thresholds, with food, water, and energy as the default resources. Home assignments and agent locations link the two networks. Markets hold resource inventories, while social ties identify friends’ and neighbors’ homes as potential destinations.

![PiperABM overview: Infrastructure locations and social relationships shape agents’ travel and resource exchanges.](./assets/interconnected.png){#fig:overview}

The baseline decision mechanism follows OODA-style logic: observing, orienting, deciding, and acting [@brehmer_dynamic_ooda; @Johnson02012023_ooda]. When an agent’s queued actions finish, it selects a new destination, considering markets first and socially connected homes if no suitable market is found. Destinations are ranked by resource value minus estimated travel resource costs, with travel-time constraints determining feasibility. Agents queue travel, a stay at the destination, a return home, and rest. At each simulation step, the model coordinates resource exchanges among agents at the same home or with markets where agents are present, using a cooperative, centralized Nash bargaining formulation [@nash_bargaining_1950]. Market inventories are replenished each step.

Agents consume resources while staying and traveling, and travel accumulates usage on infrastructure edges. With degradation enabled, usage and aging increase streets’ effective lengths, which determine A* routing costs [@foead_systematic_2021] and travel duration. Infrastructure conditions therefore affect subsequent routes and feasible destinations, while agent movement contributes to further degradation.

Outputs include travel distance and resource accessibility, measured as inventory relative to a sufficiency threshold and capped at one. KeepDelta can store human-readable changes in model state [@Noorghasemi_KeepDelta_A_Python_2025], and optional animation supports face-validity assessment. Researchers can replace the baseline decision and degradation rules through user-defined extensions.

# Acknowledgements

This work was supported by the U.S. National Science Foundation through Grant RISE-1927718. Any opinions, findings, conclusions, or recommendations expressed in this article are those of the authors and do not necessarily reflect the views of the sponsors.

# References
