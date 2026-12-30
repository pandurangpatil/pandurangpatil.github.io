---
title: About me
subtitle: Chief Architect · Static code analysis · LLM & Agentic AI · 22+ years of hands-on engineering
description: Engineering leader and Chief Architect with 22+ years of hands-on experience, building privacy-focused static code analysis and taking LLMs and agentic AI from experiments to production.
comments: false
layout: about

# Everything below the markdown body is rendered by layouts/about.html.
headline: Agentic AI, engineered for production
lead: >-
  I'm Pandurang, Chief Architect at Privado.ai and an engineering leader with 22+ years of
  hands-on coding. I architect Privado's privacy-focused static code analysis platform, which
  traces how sensitive data flows through large codebases, and the agentic AI built on top of it:
  fine-tuned models for code intelligence, ReAct agents connected to business systems through MCP,
  and the sandboxing and governance that make them safe for enterprise customers.
buttons:
  - label: Download résumé
    url: https://drive.google.com/file/d/1G0kFUjbphniTTbe56v3gvQMiOfp2kTeN/view?usp=drive_link
  - label: Connect on LinkedIn
    url: https://www.linkedin.com/in/pandurangpatil

stats:
  - value: "22+"
    label: Years of hands-on engineering
  - value: "400 RPS"
    label: Ad server built from scratch on 2 vCPUs, 2 GB
  - value: "10 → 45"
    label: Engineers, team scaled at Privado
  - value: "60%"
    label: Infra cost cut at cARscan

capabilities:
  - id: ai
    eyebrow: LLM & Agentic AI
    title: LLMs and agents, from model to platform
    intro: >-
      On top of the static analysis platform I lead Privado's AI platform end to end:
      fine-tuning the models, designing the agent architecture, and building the execution,
      sandboxing and governance layers that let agents automate real privacy workflows.
    items:
      - title: LLM-powered code intelligence
        text: Fine-tuned Llama 3 models with LoRA to strengthen static code analysis, identifying data subjects, PII elements and third-party integrations in source code.
      - title: ReAct agent platform
        text: Evolved task-specific agents into a ReAct-based platform that exposes business APIs as tools through an MCP layer, automating ROPA creation, assessments and review triage.
      - title: Real-time agent execution
        text: Asynchronous LLM execution on Celery workers with Redis-backed streaming over SSE, so users see each agent step and tool result as it happens.
      - title: Advanced agent capabilities
        text: Reusable skills, planning and human-in-the-loop approval workflows, multi-agent handoffs, workspace memory, context management and artifact generation.
      - title: Sandboxed data processing
        text: AWS Code Interpreter sandboxes for large tool responses, documents and customer source-code repositories during privacy policy evaluations.
      - title: Multi-model orchestration
        text: Model-agnostic execution across Claude, Gemini and OpenAI, with fallback paths and fail-safe execution when a provider misbehaves.
      - title: AI governance and observability
        text: An AI Gateway for cost attribution by configuration, developer and project, plus Langfuse monitoring, usage limits, alerting and spend controls.
      - title: AI-native engineering
        text: Brought coding agents such as Claude Code into the development lifecycle with guidelines, review workflows and guardrails, and drove organisation-wide LLM adoption.
    stack: [LangChain, LangGraph, MCP, ReAct agents, Multi-agent workflows, Claude, Gemini, OpenAI, Llama 3, LoRA fine-tuning, Ollama, vLLM, Langfuse, AI Gateway, AWS Code Interpreter, Celery, Redis, SSE, Claude Code, CNN training]
  - id: sca
    eyebrow: Static code analysis
    title: The privacy analysis platform underneath
    intro: >-
      The AI work sits on a static code analysis platform I architected and scaled at Privado.
      It reads customers' source code to find where personal data enters, how it flows and where
      it leaves, and it has to do that accurately on very large codebases, inside the customer's
      own security boundaries.
    items:
      - title: Privacy-focused static analysis
        text: Architected and scaled the platform that detects sensitive data flows, privacy violations and compliance risks across large, complex codebases.
      - title: More languages on Joern
        text: Extended the Joern-based analysis engine to Go and Ruby, widening the platform's reach. Joern, privado-core and goastgen are open source.
      - title: Analysis at very large scale
        text: Performance and memory work that lets the analysis complete on very large customer codebases rather than running out of resources.
      - title: Privacy regressions caught in PRs
        text: Automated pull-request comparison that flags new privacy risks before they merge, improving developer productivity and reducing risk.
      - title: Cloud, on-premises or hybrid
        text: Deployment architectures that let customers with strict source-code security rules run the platform entirely inside their own infrastructure.
      - title: Regulation into architecture
        text: Worked with product, engineering and compliance teams to turn privacy regulations into scalable technical solutions, and re-architected workers into stateless, autoscaling microservices on ECS.
    stack: [Joern, Code property graphs, Data-flow analysis, Scala, Java, Go, Ruby, AWS ECS, Autoscaling, Zero-trust infrastructure]

outcomes:
  - value: "$30K → $3M"
    label: cARscan
    text: Yearly revenue for an AI car-damage detection SaaS after a full re-architecture.
  - value: "$6K → $2M"
    label: ugaoo.com
    text: Yearly revenue for an e-commerce portal, with zero-downtime operations.
  - value: "$600K → $12M"
    label: Gromor
    text: Yearly loan disbursal capacity after a PHP to Java platform migration.

experience:
  - years: 2022 – now
    role: Chief Architect, Privacy & Static Code Analysis
    company: Privado.ai
    text: Own the architecture of a privacy-focused static code analysis platform and the agentic AI layer built on it.
    points:
      - Architected and scaled static analysis that detects sensitive data flows, privacy violations and compliance risks across large, complex codebases.
      - Extended the Joern-based engine to Go and Ruby, and made analysis work on very large customer codebases through performance and memory optimisation.
      - Built automated pull-request comparison to catch privacy regressions before they merge.
      - Designed cloud, fully on-premises and hybrid deployments for customers with strict source-code security requirements.
      - Re-architected worker-based systems into stateless, autoscaling microservices on AWS ECS, and moved environments to zero-trust principles.
      - Led AI integration into the product, from fine-tuned Llama 3 models to a ReAct agent platform with MCP tools, sandboxing and cost governance.
      - Helped grow engineering from 10 to 45 with structured hiring, onboarding, training and mentoring.
  - years: 2019 – 2022
    role: Founder
    company: Agnie Media Software
    text: Rescued and re-architected cARscan, an AI car-damage detection SaaS, from 10 to 250 RPS with ~60% lower infra cost and deploys cut from 4 hours to 15 minutes. Also scaled YuktaMedia's data pipelines and ugaoo.com.
  - years: 2017 – 2019
    role: CTO
    company: Gromor Finance
    text: Moved a multi-tenant B2B lending platform from PHP to Java without disrupting business, grew the team from 8 to 35, and raised loan processing from 15 to 120 applications a day.
  - years: 2014 – 2017
    role: Founder, AdSirver
    company: Agnie Media Software
    text: Built a multi-tenant, white-labelled ad server from scratch, tuned from 70 to 400 RPS on 2 cores and 2 GB, and live-migrated it from Rackspace to Azure with no downtime. Now open source.
  - years: 2013 – 2014
    role: Architect & Engineering Manager, Adworks
    company: Paytm
    text: Ran the OpenX-based ad network and designed a low-latency bidder and ad-serving platform.
  - years: 2012 – 2013
    role: Lead Server Engineer, DealWall
    company: A2O Software
    text: Redesigned the backend for a multi-tenant architecture.
  - years: 2010 – 2012
    role: Senior Software Engineer, Audience Platform
    company: PubMatic
    text: Led audience platform design, development and release management.
  - years: 2004 – 2010
    role: Engineer to Senior Consultant
    company: EkSource, Ness, Veritas (Symantec), BMC, Cybage
    text: From the DART Enterprise ad server (DoubleClick, now Google) to identity management, storage management and multi-tenant platforms built from scratch.

opensource:
  - name: AdServer
    url: https://github.com/agnieadserver/adserver
  - name: Joern
    url: https://github.com/joernio/joern
  - name: privado-core
    url: https://github.com/Privado-Inc/privado-core
  - name: goastgen
    url: https://github.com/Privado-Inc/goastgen
  - name: gwt-youtube
    url: https://github.com/pandurangpatil/gwt-youtube
  - name: gwt-recaptcha
    url: https://github.com/pandurangpatil/gwt-recaptcha
---

I have spent more than two decades building systems from scratch across Privacy, AdTech, FinTech and E-commerce, and setting up the engineering organisations that run them: hiring, architecture, development process and delivery, from zero to production scale.

### How I work

- **Platforms that scale.** Distributed, multi-tenant, high-performance systems, plus large migrations across stacks and clouds with zero downtime.
- **From ambiguity to a plan.** Turning unclear business problems into clear requirements, architectural decisions and structured, iterative delivery.
- **Teams and process.** Building and scaling engineering teams, introducing DevOps practices and setting up repeatable delivery across startups and growth-stage companies.
- **AI in the workflow.** Embedding LLM capabilities into products and into engineering itself, with fine-tuning, agentic architectures and human-in-the-loop systems.

### Engineering wins

- **Performance.** ugaoo.com from 100 to 2,000 concurrent users; cARscan from 10 to 250 RPS with async processing; memory and performance work that lets static analysis run on very large customer codebases.
- **Migrations.** Gromor from PHP to Java/GWT in 6 months and cARscan from Python to Java and Angular in 8 months, both incremental and without business interruption.
- **Infrastructure cost.** 60% lower at cARscan, 30% at Gromor, 25% at Privado and 20% at YuktaMedia, through autoscaling, ECS with Fargate, ARM instances, CDNs, right-sizing and shutting down idle resources.
