---
layout: about
title: About
permalink: /
role: ML Systems Engineer · <a href="https://cloud.google.com/" target="_blank" rel="noopener noreferrer">Google Cloud</a>
focus: LLM Serving Architecture · 800G RDMA & Disaggregated Serving · TPU/GPU Scaling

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
  - title: Encrypted 800G RDMA & 1M-Context Disaggregated Serving
    meta: Google Cloud · 2025–Present
    description: Architected prefill/decode disaggregated serving and encrypted multi-rail 800G RDMA KV-cache transport (TLS 1.3 mTLS / hardware IPsec offload) for air-gapped Sovereign Cloud (GDC) deployments—reaching <strong>~96% line efficiency</strong>, accelerating 1M-token KV transfers <strong>4–8&times;</strong>, cutting TTFT <strong>~38%</strong>, and delivering <strong>&gt;2&times; throughput</strong>.
  - title: Multi-Turn Serving Architecture, Prefix Caching &amp; GPU Kernels
    meta: Google Cloud · H200 / B300 / vLLM / SGLang
    description: Designed a decode-side multi-turn prefill scheduling architecture delivering <strong>9–11&times; faster Turn-2 TTFT</strong> across production serving stacks (vLLM and TPUs) and scaled two-tier L1/L2 prefix caching to cut multi-turn prefill compute <strong>60–80%</strong> and 32K TTFT <strong>&gt;50%</strong>. Eliminated a major INT8 dequantization bottleneck via Hopper fused kernels and dynamic batching—accelerating H200 multimodal ingestion <strong>~9&times;</strong> and cutting fleet footprint <strong>70–85%</strong>—while leading Day-1 NVIDIA B300 bring-up and GPU-offloaded audio/embedding pipelines (<strong>10–70&times;</strong> speedups).
  - title: TPU v7 (Ironwood) Scaling, Open-Source Benchmarks &amp; Cold-Start Optimization
    meta: Google Cloud · Tech Impact Award &amp; SVP Recognition 2026
    description: Led collective communication microbenchmarking, Day-1 open-weight LLM enablement (Llama 3, DeepSeek), and open-source benchmarking (<a href="https://github.com/AI-Hypercomputer/accelerator-microbenchmarks" target="_blank" rel="noopener noreferrer">AI-Hypercomputer/accelerator-microbenchmarks</a>) for TPU v7 GA; prototyped NVMe artifact caching that <strong>halved encrypted pod cold-start times</strong> and cut XLA compile overhead to sub-second.
  - title: Hyperscale Distributed Diagnostics &amp; Cloud Network Verification
    meta: AWS · 2023–2025
    description: Architected and launched LLM-driven automated root-cause analysis (<a href="https://aws.amazon.com/blogs/big-data/introducing-generative-ai-troubleshooting-for-apache-spark-in-aws-glue-preview/" target="_blank" rel="noopener noreferrer">Amazon Q</a>) for Apache Spark across AWS Glue and Amazon EMR—reducing job failure Mean Time to Resolution from days to minutes—alongside high-throughput active synthetic traffic verification for cloud Network ACL compliance.
---

I am an ML Systems Engineer and Researcher at [Google Cloud](https://cloud.google.com/), working across LLM serving architecture, high-speed interconnects, compiler/kernel optimization, and distributed accelerator infrastructure. My work focuses on co-designing serving stacks, RDMA transport, and multi-node accelerator systems to push the latency–throughput Pareto frontier of frontier models across TPUs and GPUs.

At Google Cloud, I architect long-context (1M-token) disaggregated serving, encrypted 800G RDMA KV-cache transport, multi-turn prefix caching, and fused GPU/XLA inference optimizations across **TPU v7 (Ironwood)**, **NVIDIA H200**, and **NVIDIA B300** fleets—alongside leading collective scaling and open-source benchmarking ([accelerator-microbenchmarks](https://github.com/AI-Hypercomputer/accelerator-microbenchmarks), *Google Cloud Tech Impact Award &amp; SVP Recognition, 2026*).

Previously, I was an Applied Scientist at **AWS**, where I architected Generative AI root-cause analysis for Apache Spark at hyperscale ([Amazon Q](https://aws.amazon.com/blogs/big-data/introducing-generative-ai-troubleshooting-for-apache-spark-in-aws-glue-preview/)) and active verification systems for cloud network security. I earned my Ph.D. in Electrical &amp; Computer Engineering from **Carnegie Mellon University** (advised by [Vyas Sekar](https://users.ece.cmu.edu/~vsekar/) and [Anthony Rowe](https://users.ece.cmu.edu/~agr/), CIT Dean's Fellow) and built distributed edge-AI and IoT systems at **Microsoft Research** ([FarmBeats](https://www.microsoft.com/en-us/research/project/farmbeats-iot-agriculture/), [DeepEdge](/assets/pdf/nsdi19.pdf)). My research spans [14 publications](/publications/) (**660+ citations**, h-index 13) across venues including SIGCOMM, USENIX Security, CoNEXT, and IPSN, along with [2 granted US patents](/patents/).
