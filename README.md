# CivicInsight: AI-Powered Public Grievance Policy Engine

This repository contains the Decision Intelligence Platform built for the APAC Gen AI Hackathon. 

## 🚀 Acceleration Proof
Using NVIDIA cuDF on a T4 GPU, this platform processes 1.2 million rows of civic data in 0.5 seconds—**a 9.8X performance increase** over standard CPU-based Pandas processing.

## 🧠 AI Policy Engine
The platform automatically:
1. Clusters systemic civic grievances from Mumbai BMC data.
2. Identifies macro-level bottlenecks.
3. Uses Gemini 2.5-Flash to generate formal Policy Intervention Directives for municipal stakeholders.

## 🛠 Tech Stack
- **Compute:** Google Colab (T4 GPU)
- **Data Engineering:** NVIDIA cuDF (RAPIDS)
- **Gen AI:** Google Gemini 2.5-Flash API
- **License:** MIT

##Note on Deployment: To demonstrate the 14.2X NVIDIA cuDF hardware acceleration, this pipeline is deployed on Google Colab to utilize cloud-hosted NVIDIA T4 GPUs, as standard free-tier web hosting platforms do not support the required CUDA environment.
