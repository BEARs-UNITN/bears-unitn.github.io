---
title: 'Home'
date: 2023-10-24
type: landing

sections:
  - block: hero-split
    id: section-hero
    content:
      announcement:
        text: "New thesis topics are online!"
        link:
          text: "See them"
          url: "/join/#theses"
      title: "**B**iomedicine, **E**ngineering & **A**I **R**esearch Group"
      text: "We are **BEAR**, the **B**iomedicine, **E**ngineering & **A**I **R**esearch Group, and we are expert in designing and developing AI systems that process and analyze medical images alongside clinical and biological data to support diagnosis, prognosis, and treatment planning."
      primary_action:
        text: Meet the team
        url: /people/
      secondary_action:
        text: Discover the thesis topics
        url: /join/#theses
    design:
      spacing:
        padding: [0, 0, 0, 0]

  - block: facts
    content:
      # count: members | theses | clinical are computed automatically at build time
      items:
        - count: members
          description: Members
          url: /people/
        - count: theses
          description: Open theses
          url: /join/#theses
        - count: clinical
          description: Clinical partners
          url: /collaborations/
    design:
      spacing:
        padding: [0, 0, 0, 0]

  - block: text-section
    id: about
    content:
      subtitle: About
      title: Why we do it
      text: |
        Medical images are interpreted alongside clinical histories, prior examinations, and other patient data. Bringing that information together can be time-consuming, especially when examinations are incomplete or when findings need to be compared over time.

        At the University of Trento’s Department of Information Engineering and Computer Science (DISI), we design and develop **AI-based clinical decision support systems** to help clinicians identify and document relevant imaging findings and assess how disease changes over time. Our goal is to reduce diagnostic delays, ease clinicians’ workload, and mitigate the risk of cognitive bias. We also aim to improve diagnostic accuracy, make access to care more equitable, and support healthcare professionals in making complex clinical decisions.
    design:
      spacing:
        padding: ["6rem", 0, "2rem", 0]

  - block: research-list
    id: research
    content:
      title: What we work on
      subtitle: Research
      text: Several research lines in medical imaging, from methodology to clinical impact. Each one comes with open thesis topics.
      columns: 2
      items:
        - name: Multimodal learning
          description: Combining complementary imaging modalities with clinical and biological data to develop robust and interpretable models, even when some scans are missing or degraded.
          topics: [Clinical and imaging data, Missing and degraded data, Diagnostic imaging]
          theses: [multimodal-fusion, missing-modality-reconstruction]
        - name: Generative AI
          description: Generating anatomically plausible images under specified disease or treatment conditions to augment datasets and simulate clinical scenarios.
          topics: [Data augmentation, Image generation and synthesis]
          theses: [clinically-conditioned-generation]
        - name: Disease progression & prognosis
          description: Forecasting disease progression from longitudinal data and combining these forecasts with diagnostic findings to inform personalized care.
          topics: [Longitudinal data, Forecasting, Prognosis]
          theses: [disease-progression-forecasting]
        - name: Trustworthy & explainable AI
          description: Detecting poor-quality inputs, flagging uncertain predictions, and linking statements in generated reports to the image regions that support them.
          topics: [Quality control, Uncertainty estimation, Visual grounding]
          theses: [quality-awareness, image-to-text-grounding]
        - name: Multi-task learning
          description: Investigating how a single model can learn related tasks from volumetric images, including detection, segmentation, classification, and report generation.
          topics: [3D image analysis, Volume estimation and rendering]
          theses: [multi-task-learning]
        - name: Agentic AI
          description: Assessing how AI agents can retrieve relevant information, coordinate specialized tools, and assist with multi-step clinical tasks.
          topics: [LLM agents, Multi-agent systems]
      domains_title: Clinical partners
      domains: [Breast Imaging and Mammography Screening, Internal Medicine, Maxillofacial Surgery, Medical Physics, Nephrology and Dialysis, Neurology, Neuroradiology, Neurosurgery, Obstetrics and Gynecology, Ophthalmology, Radiology, Vascular Surgery]
    design:
      spacing:
        padding: ["6rem", 0, "6rem", 0]

  - block: projects-list
    id: projects
    content:
      subtitle: Projects
      title: Current projects
      status: [active]
      count: 3
      hide_if_empty: true
      link:
        text: All projects
        url: /projects/
    design:
      spacing:
        padding: [0, 0, 0, 0]

  - block: news-list
    id: news
    content:
      subtitle: News
      title: Latest updates
      section: post
      count: 3
      link:
        text: All news
        url: /news/
    design:
      spacing:
        padding: ["4rem", 0, "6rem", 0]
  - block: text-section
    id: opportunities
    content:
      subtitle: Join us
      title: Work with us
      text: |
        Interested in AI for medicine? Explore our **open positions** and **thesis projects**. We also welcome **applications for PhD and postdoc positions outside advertised calls**, inquiries from **visiting researchers**, and proposals for **clinical and industrial collaborations**.
      link:
        text: Open positions, available theses & EoI
        url: /join/
    design:
      spacing:
        padding: ["2rem", 0, "7rem", 0]
---
