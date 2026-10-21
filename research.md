---
title: Research
---

We develop statistical learning and artificial intelligence methods for transforming complex, heterogeneous, and imperfect real-world data into reliable scientific knowledge and actionable decisions. Our research spans statistical machine learning, quality and reliability engineering, optimization, and data-driven systems science, with applications in healthcare, manufacturing, transportation, human behavior, and food systems. Across these areas, we focus on building intelligent systems that are personalized, interpretable, uncertainty-aware, and useful in practice.

Our work supports the national priority of preparing science for the **Age of Intelligence**. Research in multimodal data fusion, collaborative learning, digital twins, synthetic populations, and AI agents explores how artificial intelligence can integrate diverse evidence, simulate alternative interventions, and update models as new data become available. We view AI not as a replacement for scientific judgment and decision-makings, but as a tool that can strengthen discovery and decision-makings when combined with domain knowledge, human expertise, and real-world validation. 

A second theme is **Rigorous and Trustworthy Science**. Real-world data are often noisy, incomplete, heterogeneous, and shaped by changing human and operational conditions. We develop methods for uncertainty quantification, anomaly detection, causal and longitudinal learning, privacy-preserving collaboration, and the identification of meaningful subgroups. These methods are intended to improve the transparency, robustness, and reproducibility of AI-supported research, particularly in high-consequence settings such as **healthcare** and **engineered systems**.

Another emerging direction in our research is the **Participatory and Collective Intelligences** for scientific and engineering intelligence. We study how distributed knowledge from experts, practitioners, patients, workers, and AI agents (i.e., wisdom of crowd) can be systematically collected, evaluated, and combined. Rather than assuming that useful knowledge must come from a single model or authority, we develop methods to identify consensus, structured disagreement, subgroup expertise, and uncertainty across diverse contributors. This work supports more inclusive and adaptive forms of data-driven enterprises, especially in settings where evidence is incomplete, expertise is dispersed, and no single source has a complete view of the problem.

Our research also contributes to the goal of reconnecting research with **technological and industrial capability**. Work in quality engineering, manufacturing analytics, system monitoring, digital twins, and operational decision support addresses the gap between developing an algorithm and deploying it reliably in practice. By studying AI within clinical, production, mobility, and supply-chain environments, we aim to support more effective experimentation, system improvement, and resilient operations.

Finally, we seek to ensure that scientific and technological progress responds to **human and societal needs**. Applications in chronic disease management, aging, mobility, food access, and personalized services are developed through collaborations across engineering, medicine, public health, industry, government, and community organizations. This collaborative approach emphasizes on cross-sector research, and the translation of research progress into broadly shared benefits.

Taken together, our research aims to help build an AI-enabled scientific and engineering ecosystem in which trustworthy data, rigorous methods, and digital models support discovery, practical innovation, and public benefit.




**Highlights of Our Recent Work**
- [CrowdLLM](https://arxiv.org/abs/2512.07890): We are building LLM-based digital/synthetic populations, enabling scalable virtual experimentation and more personalized decision support with applications in healthcare, innovations, population-based research. (2026 INFORMS QSR Best Paper Competition, Honorable Mention; forthcoming at INFORMS Journal on Data Science)
- [Team, Then Trim](https://arxiv.org/abs/2602.04785): We use teams of specialized LLM agents to generate realistic, task-relevant tabular data, helping address data scarcity, imbalance, and the high cost of real-world data collection particularly in healthcare. (2026 IISE DAIS Best Student Paper Competition, 1st Place.)
- Consensus Discovery: We develop methods that uncover meaningful agreement, disagreement, and expertise within crowds, creating a foundation for more reliable human–AI collective intelligence.
(2026 IISE QCRE Best Student Paper Competition, 1st Place).
- [ALARM](https://pubsonline.informs.org/doi/10.1287/ijds.2025.0107) — We integrate multimodal LLMs with uncertainty quantification, self-reflection, and ensemble reasoning to detect ambiguous, context-dependent anomalies and support trustworthy monitoring in smart homes, healthcare, and other complex environments.
- [Causal Discovery through the Wisdom of Crowds](https://arxiv.org/pdf/2603.02678): We develop methods that combine distributed knowledge from experts, practitioners, and AI agents to guide causal structure learning, reduce the search space, and make causal discovery more transparent and scientifically grounded.
- [AgentSoV: Virtual Sensing for LLM Multi-Agent Systems](https://arxiv.org/abs/2610.24845) — We recast multi-agent AI as a dynamic system whose information and errors propagate across interacting agents. By introducing virtual sensing and a state-space [Stream-of-Variation](https://www.routledge.com/Stream-of-Variation-Modeling-and-Analysis-for-Multistage-Manufacturing-Processes/Shi/p/book/9780849321511) framework (i.e., that was originally developed for multi-stage manufacturing quality control), AgentSoV enables systematic failure attribution, influence analysis, and cost-aware monitoring across heterogeneous agent architectures—helping make increasingly complex AI systems more observable, diagnosable, and trustworthy.





<!---

-7/2026
Our research focuses on the identification and characterization of some novel statistical nature of modern complex systems that would lead to better modeling, prediction, and uncertainty quantification. We have studied complex systems that range from healthcare, manufacturing, and transportation, and have recently begun studying food systems in terms of its complex system nature and its intersection with health (i.e., food is medicine). Examplary projects include

- Quality Science for Networked Systems: we develop methodologies for modeling, monitoring, anomaly detection, diagnosis, and prognosis of [complex networked systems](https://www.tandfonline.com/doi/abs/10.1080/24725854.2017.1301692). These networked systems are continuously monitored by a distributed structure of sensors. The statistical uncertainty, interdependency of the variables and the underlying causality are complex and can't be sufficiently characterized by classic multivariate statistical models. Examples of these networked systems are abundant in manufacturing, healthcare, and any application that implementes internet of things (IoT).
- Multi-modal Data Fusion: We develop machine learning models to integrate heterogeneous datasets such as neuroimaging, genomics, proteomics, laboratory tests, demographics, and clinical variables, for facilitating scientific [discoveries](https://ieeexplore.ieee.org/abstract/document/8888210) in biomedical research and better [decision making](https://ieeexplore.ieee.org/abstract/document/9413157) in clinical practices.
- User Behavioral Modeling: We develop user behavioral and choice-making models (i.e., under rewards) to characterize how users interact with an APP system and make decisions. We also develop methods to detect [anomalous users](https://www.tandfonline.com/doi/abs/10.1080/24725854.2023.2279080) (the so-called "bad actors") from their behavioral patterns.
- Personalized Machine Learning Models: We develop the [collaborative learning framework](https://pubsonline.informs.org/doi/10.1287/ijds.2024.0029) that can achieve multi-level characterization of a population: it builds a canonical structure shared by all individuals and the individual models together, extending the traditional mixed effect models to a more fine-grained statistical characterization of the population heterogeneity, while also borrowing strength from modern optimization tools to generate robust and generalizable personalized models even under sparse individual data and uneven distribution of samples across individuals.
- Digital twin and AI Agentic Systems: We develop digital twin (DT) models (evolving from dynamic system based DTs to Large Language Model (LLM)-based DTs) that are mostly inspired by healthcare applications (such as patient monitoring and [lifestyle management](https://www.tandfonline.com/doi/abs/10.1080/24725579.2019.1640814)) but can also be used in many other fields such as [transportation](https://www.sciencedirect.com/science/article/pii/S0191261524001887), marketing, [pricing](https://www.sciencedirect.com/science/article/abs/pii/S0968090X20307191), to name a few. These digital twins are further integrated with AI agentic frameworks, guarded by uncertainty quantifications and empowered by principled statistical/causality-supported reasoning to support autonomous decision-makings to improve the agency of individual users (e.g., for health management of a chronic condition) and efficiency of scientific discoveries.


before 07/26

Our research is driven by challenging data analytics and AI problems, emphasizes innovation in machine learning and AI modeling for [complex systems and processes](https://www.sciencedirect.com/science/article/abs/pii/S1053811909014281) in the [connected world](https://ieeexplore.ieee.org/abstract/document/8169076), automates the [integration of human](https://ieeexplore.ieee.org/abstract/document/8304661) with these data-driven learning systems, and targets [interpretable and explainable](https://www.sciencedirect.com/science/article/abs/pii/S1532046421000204) decision-makings. 

We develop methodologies for modeling, monitoring, anomaly detection, diagnosis, and prognosis of [complex networked systems](https://www.tandfonline.com/doi/abs/10.1080/24725854.2017.1301692), such as brain connectivity networks, manufacturing processes, enterprise systems, cyber-physics systems, and Internet of Things (IoT). 

 

Working with domain experts, these data-driven learning and decision-making models are applied to a range of applications such as healthcare ([precision medicine](https://www.mpowercare.org), [disease research](https://link.springer.com/article/10.1007/s41666-020-00085-1), [biomarker discovery](https://www.tandfonline.com/doi/abs/10.1080/24725579.2018.1496494)), neuroscience, system biology, [IoT](http://proceedings.mlr.press/v108/huo20a.html), [monitoring and anomaly detection](https://www.tandfonline.com/doi/abs/10.1080/24725854.2017.1301692), and [transportation](https://ieeexplore.ieee.org/abstract/document/9292970) ([mobility data analysis](https://sites.uw.edu/bigdata4mobility/), [user behavior modeling](https://www.sciencedirect.com/science/article/abs/pii/S0968090X20307191) for smart transportation demand management (TDM)).



**Example Projects**

*Collaborative Construction of Models for Networked Systems by Human-AI Collaboration*

<br>

<p align="center">
  <img src='./images/research_humanAI.png' alt='research'/>
</p>

<br>

*Mitigate Data Disparities (such as minority bias, aggregation bias) by Collaborative Learning*

<br>

<p align="center">
  <img src='./images/research_collaborative learning.png' alt='research'/>
</p>

<br>

*Improve the Interpretability, Transparency, and Fairness of Risk Prediction of Type 1 Diabetes by Rule-based Methods*

<br>

<p align="center">
  <img src='./images/research_transparency.png' alt='research'/>
</p>

<br>

*Understand the Bias and Uncertainties in Human Mobility Data*

*Check out our project [website](https://sites.uw.edu/bigdata4mobility/)*

<br>

<p align="center">
  <img src='./images/research_bias_mobility.png' alt='research'/>
</p>

<br>

*Modeling of User Choice Behavior and Interactions with Reward-offering AI Systems*

<br>

<p align="center">
  <img src='./images/research_userbehavior.png' alt='research'/>
</p>


*Other examples from my previous website*

- Brain connectivity modeling using Neuroimaging data ([link](https://sites.google.com/site/shuaihuang28/research/research-thrust-1/brain-connectivity?authuser=0))
- Towards mechanistic understanding of type 1 diabetes ([link](https://sites.google.com/site/shuaihuang28/research/research-thrust-1/t1d?authuser=0))
- Smart monitoring of complex diseases ([link](https://sites.google.com/site/shuaihuang28/research/thrust-2/smart-monitoring?authuser=0))
- Integration with mHealth technology ([link](https://sites.google.com/site/shuaihuang28/research/thrust-2/mpower?authuser=0))




___

**Research Thrust 1: Mechanistic Understanding of Complex System Problems**

*Examples*

- Brain connectivity modeling using Neuroimaging data ([link](https://sites.google.com/site/shuaihuang28/website-builder/thrust-1/brain-c))
- Towards mechanistic understanding of type 1 diabetes ([link](https://sites.google.com/site/shuaihuang28/website-builder/thrust-1/t1d))
- User-app interaction; user decision-making process modeling
- Characterization of bias and uncertainties of human mobility patterns derived from mobile devices

___
**Research Thrust 2: Translation of Mechanistic Understanding into Decision Makings**

*Examples*

- Smart monitoring of complex diseases ([link](https://sites.google.com/site/shuaihuang28/website-builder/thrust-2/smart-monitoring))
- Integration with mHealth technology ([link](https://sites.google.com/site/shuaihuang28/website-builder/thrust-2/mpower))

___
**Research Thrust 3: Applications**

*Examples*

- Precision medicine (disease progression modeling, patient monitoring by wearable devices, personalized prediction models)
- Neuroscience and brain diseases (brain connectivity modeling, biomarker discovery, health index construction)
- IoT (context-aware computing, uncertainty quantification, adaptive monitoring and cost-effective sensing)
- Prognostics and health management (PHM) 

-->


<br><br>


**Acknowledgment for Funding Support**
- National Science Foundation (CMMI-1505260, CMMI-1536398, CMMI-1824623, CCF-1715027, CIS-2114260)
- Breakthrough T1D (formerly known as the Juvenile Diabetes Research Foundation)
- NIH
- AHRQ
- DARPA WASH; DARPA D3M 
- AFOSR DDDAS
- USDOT
- Byrd Alzheimer's Institute 
- Royalty Research Foundation
- Helmsley Foundation
- Amazon
- Meta
