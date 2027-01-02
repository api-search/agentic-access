---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 30
api_specs:
- filename: utility-matrix-com-calculate-api-openapi.yml
  format: yaml
  label: Utility Matrix Calculate API
  slug: utility-matrix-com-calculate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utility-matrix-com/openapi/utility-matrix-com-calculate-api-openapi.yml
consequence_counts:
  physical: 1
  read: 30
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Utility Matrix Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /calculate/software-purchase-risk-calculator
operation_count: 31
overview: 'Utility Matrix exposes 31 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Utility Matrix
provider_slug: utility-matrix-com
slug: utility-matrix-com-agentic-access
source_filename: utility-matrix-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/utility-matrix-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 30\n    acting: 1\n  by_consequence:\n    read: 30\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /calculate/error-budget-calculator\n  method: post\n  operationId: calculate_error_budget_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/slo-burn-rate-calculator\n  method: post\n  operationId: calculate_slo_burn_rate_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/incident-cost-calculator\n  method: post\n  operationId: calculate_incident_cost_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/reserved-instance-breakeven\n  method: post\n  operationId: calculate_reserved_instance_breakeven\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/availability-sla-calculator\n  method: post\n  operationId: calculate_availability_sla_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/apdex-score-calculator\n  method: post\n  operationId: calculate_apdex_score_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/dora-metrics-calculator\n  method: post\n  operationId: calculate_dora_metrics_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/pipeline-cost-calculator\n  method: post\n  operationId: calculate_pipeline_cost_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/connection-pool-calculator\n  method: post\n  operationId: calculate_connection_pool_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/cluster-capacity-calculator\n  method: post\n  operationId: calculate_cluster_capacity_calculator\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/precision-recall-f1-calculator\n  method: post\n  operationId: calculate_precision_recall_f1_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/egress-cost-calculator\n  method: post\n  operationId: calculate_egress_cost_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/detect-secrets-scanner\n  method: post\n  operationId: calculate_detect_secrets_scanner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/known-vulnerability-checker\n  method: post\n  operationId: calculate_known_vulnerability_checker\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/certificate-expiry-checker\n  method: post\n  operationId: calculate_certificate_expiry_checker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/kubernetes-manifest-linter\n  method: post\n  operationId: calculate_kubernetes_manifest_linter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/dockerfile-linter\n  method: post\n  operationId: calculate_dockerfile_linter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/query-cost-estimator\n  method: post\n  operationId: calculate_query_cost_estimator\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/canonical-url-auditor\n  method: post\n  operationId: calculate_canonical_url_auditor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/rate-limit-utilization-calculator\n  method: post\n  operationId: calculate_rate_limit_utilization_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/alert-fatigue-calculator\n  method: post\n  operationId: calculate_alert_fatigue_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/change-failure-rate-calculator\n  method: post\n\
  \  operationId: calculate_change_failure_rate_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/cloud-waste-calculator\n  method: post\n  operationId: calculate_cloud_waste_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/deployment-frequency-calculator\n  method: post\n  operationId: calculate_deployment_frequency_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/ec2-cost-calculator\n  method: post\n  operationId: calculate_ec2_cost_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/mttr-calculator\n\
  \  method: post\n  operationId: calculate_mttr_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/on-call-burden-calculator\n  method: post\n  operationId: calculate_on_call_burden_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/rightsizing-calculator\n  method: post\n  operationId: calculate_rightsizing_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/software-purchase-risk-calculator\n  method: post\n  operationId: calculate_software_purchase_risk_calculator\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n \
  \     exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calculate/terraform-plan-cost-estimator\n  method: post\n  operationId: calculate_terraform_plan_cost_estimator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/total-cost-of-ownership-calculator\n  method: post\n  operationId: calculate_total_cost_of_ownership_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/utility-matrix-com/agentic-access/utility-matrix-com-agentic-access.yml
summary_line: 31 operations · 1 acting
tags:
- Engineering Calculators
- DevOps Tools
- FinOps
- Security
- Kubernetes
- Database
- Platform Engineering
- Cost Intelligence
---
