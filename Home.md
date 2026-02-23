# Data Science Batch Inference Lab

Welcome to the `ai-inference-datascience` study guide. 

This repository demonstrates how to build an event-driven, "scale-to-zero" inference platform for Data Science teams using Terraform on Google Cloud Platform. 

## The Use Case
Data Science teams often need substantial compute power (CPU/RAM) to run inference across massive datasets. However, these batch jobs are sporadic. Running a static GKE cluster or a fleet of VMs 24/7 is a massive waste of capital.

## The Architecture
This repository deploys an event-driven pipeline that scales dynamically:
1. **Google Cloud Storage (GCS):** The landing zone where data scientists upload their datasets.
2. **Pub/Sub Topic:** An event bus that triggers the inference engine.
3. **Cloud Run (Serverless Compute):** The inference engine that scales from 0 to 50 concurrent containers when a batch job hits.
4. **Least Privilege IAM:** The Cloud Run service account is strictly scoped, and the service is not exposed to the public internet (`INGRESS_TRAFFIC_INTERNAL_ONLY`).