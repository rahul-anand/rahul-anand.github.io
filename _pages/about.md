---
layout: about
title: About
permalink: /
role: ML Systems Engineer · <a href="https://cloud.google.com/" target="_blank" rel="noopener noreferrer">Google Cloud</a>
focus: LLM Serving Architecture · Accelerator Scaling (TPU/GPU) · Distributed Systems

profile:
  image: prof_pic_headshot.jpg

news: false
selected_papers: true
social: false

announcements:
  enabled: false

latest_posts:
  enabled: false

scope_items:
  - title: LLM Serving Architecture & Sovereign Cloud Inference
    meta: Google Cloud · 2025–Present
    description: Cross-stack inference optimization for Gemini models across GPU and TPU fleets targeting XLA/runtime efficiency, KV-cache memory utilization, and end-to-end TTFT/TPOT latency. Designed prefill/decode disaggregated serving architectures for air-gapped Sovereign Cloud deployments on Google Distributed Cloud (GDC) under strict isolation and control-plane constraints.
  - title: Next-Gen Accelerator Scaling & Day-1 Model Enablement
    meta: Google Cloud · Tech Impact Award 2026
    description: Built collective communication microbenchmarks (AllReduce, AllGather, AllToAll) and automated performance regression pipelines for TPU v7 (Ironwood) multi-slice topologies. Characterized ICI/DCN scaling limits and led XLA/JAX optimizations for Day-1 open-weight frontier LLM enablement (Llama 3, DeepSeek).
  - title: Hyperscale Distributed Diagnostics & Cloud Network Verification
    meta: AWS · 2023–2025
    description: Architected and launched LLM-driven automated root-cause analysis (<a href="https://aws.amazon.com/blogs/big-data/introducing-generative-ai-troubleshooting-for-apache-spark-in-aws-glue-preview/" target="_blank" rel="noopener noreferrer">Amazon Q</a>) for Apache Spark across AWS Glue and Amazon EMR—reducing job failure Mean Time to Resolution from days to minutes—alongside high-throughput active synthetic traffic verification for cloud Network ACL compliance.
---

I am an ML Systems Engineer and Researcher at [Google Cloud](https://cloud.google.com/), working at the intersection of LLM serving architecture, compiler runtimes, and distributed accelerator infrastructure. My work focuses on co-designing serving stacks and multi-node accelerator systems to push the latency–throughput Pareto frontier of frontier models across TPUs and GPUs.

At Google Cloud, I work on inference optimization for **Gemini** across GPU and TPU fleets—including disaggregated serving for air-gapped Sovereign Cloud environments on **Google Distributed Cloud (GDC)**—and led collective communication microbenchmarking, scaling analysis, and Day-1 open-weight LLM enablement for **TPU v7 (Ironwood)** (*Google Cloud Tech Impact Award, 2026*).

Previously, I was an Applied Scientist at **AWS**, where I architected Generative AI root-cause analysis for Apache Spark at hyperscale ([Amazon Q](https://aws.amazon.com/blogs/big-data/introducing-generative-ai-troubleshooting-for-apache-spark-in-aws-glue-preview/)) and active verification systems for cloud network security. I earned my Ph.D. in Electrical & Computer Engineering from **Carnegie Mellon University** (advised by [Vyas Sekar](https://users.ece.cmu.edu/~vsekar/) and [Anthony Rowe](https://users.ece.cmu.edu/~agr/), CIT Dean's Fellow) and built distributed edge-AI and IoT systems at **Microsoft Research** ([FarmBeats](https://www.microsoft.com/en-us/research/project/farmbeats-iot-agriculture/), [DeepEdge](/assets/pdf/nsdi19.pdf)). My research spans [14 publications](/publications/) (**660+ citations**, h-index 13) across venues including SIGCOMM, USENIX Security, CoNEXT, and IPSN, along with [2 granted US patents](/patents/).
