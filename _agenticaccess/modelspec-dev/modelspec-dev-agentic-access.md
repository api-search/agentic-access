---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 7
api_specs:
- filename: modelspec-dev-auth-check-api-openapi.yml
  format: yaml
  label: modelspec-dev Auth Check API
  slug: modelspec-dev-auth-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-auth-check-api-openapi.yml
- filename: modelspec-dev-billing-api-openapi.yml
  format: yaml
  label: modelspec-dev Billing API
  slug: modelspec-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-billing-api-openapi.yml
- filename: modelspec-dev-compare-api-openapi.yml
  format: yaml
  label: modelspec-dev Compare API
  slug: modelspec-dev-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-compare-api-openapi.yml
- filename: modelspec-dev-compare-models-api-openapi.yml
  format: yaml
  label: modelspec-dev Compare Models API
  slug: modelspec-dev-compare-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-compare-models-api-openapi.yml
- filename: modelspec-dev-credits-api-openapi.yml
  format: yaml
  label: modelspec-dev Credits API
  slug: modelspec-dev-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-credits-api-openapi.yml
- filename: modelspec-dev-decide-api-openapi.yml
  format: yaml
  label: modelspec-dev Decide API
  slug: modelspec-dev-decide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-decide-api-openapi.yml
- filename: modelspec-dev-feedback-api-openapi.yml
  format: yaml
  label: modelspec-dev Feedback API
  slug: modelspec-dev-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-feedback-api-openapi.yml
- filename: modelspec-dev-hardware-fit-api-openapi.yml
  format: yaml
  label: modelspec-dev Hardware Fit API
  slug: modelspec-dev-hardware-fit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-hardware-fit-api-openapi.yml
- filename: modelspec-dev-health-api-openapi.yml
  format: yaml
  label: modelspec-dev Health API
  slug: modelspec-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-health-api-openapi.yml
- filename: modelspec-dev-human-status-api-openapi.yml
  format: yaml
  label: modelspec-dev Human Status API
  slug: modelspec-dev-human-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-human-status-api-openapi.yml
- filename: modelspec-dev-policy-check-api-openapi.yml
  format: yaml
  label: modelspec-dev Policy Check API
  slug: modelspec-dev-policy-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-policy-check-api-openapi.yml
- filename: modelspec-dev-rank-api-openapi.yml
  format: yaml
  label: modelspec-dev Rank API
  slug: modelspec-dev-rank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-rank-api-openapi.yml
- filename: modelspec-dev-signals-api-openapi.yml
  format: yaml
  label: modelspec-dev Signals API
  slug: modelspec-dev-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-signals-api-openapi.yml
- filename: modelspec-dev-visit-token-api-openapi.yml
  format: yaml
  label: modelspec-dev Visit Token API
  slug: modelspec-dev-visit-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-visit-token-api-openapi.yml
- filename: modelspec-dev-vocabulary-api-openapi.yml
  format: yaml
  label: modelspec-dev Vocabulary API
  slug: modelspec-dev-vocabulary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-vocabulary-api-openapi.yml
consequence_counts:
  physical: 3
  read: 7
  safety-critical: 1
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: modelspec-dev Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/billing/rotate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/claim
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/feedback
operation_count: 23
overview: 'modelspec-dev exposes 23 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 12 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: modelspec-dev
provider_slug: modelspec-dev
slug: modelspec-dev-agentic-access
source_filename: modelspec-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/modelspec-dev-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 7\n    acting: 16\n  by_consequence:\n    read: 7\n    write: 12\n    physical: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/human-status\n  method: get\n  operationId: humanStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credits\n  method: get\n  operationId: credits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rank\n  method: post\n  operationId: rank\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decide\n  method: post\n  operationId: decide\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/compare\n  method: post\n  operationId: compareDecisions\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/compare-models\n  method: post\n  operationId: compareModels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/hardware-fit\n  method: post\n  operationId: hardwareFit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/policy-check\n  method: post\n  operationId: policyCheck\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/feedback\n  method: post\n  operationId: feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/feedback\n  method: delete\n  operationId: feedbackWithdraw\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/signals\n  method: post\n  operationId: releaseSignalIntake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signals/discovered\n  method: post\n  operationId: releaseDiscoveryIntake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signals/pending\n  method: get\n  operationId: releaseSignalsPending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/ack\n  method: post\n  operationId: releaseSignalAcknowledge\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/checkout\n  method: post\n  operationId: billingCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/stripe-webhook\n  method: post\n  operationId: billingStripeWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/claim\n  method: get\n  operationId: billingClaimGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/claim\n  method: post\n  operationId: billingClaimPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/rotate\n  method: post\n  operationId: billingRotate\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n\
  \    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/auth-check\n  method: get\n  operationId: authCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vocabulary\n  method: get\n  operationId: displayVocabulary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/visit-token\n  method: post\n  operationId: verifyVisit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/modelspec-dev/agentic-access/modelspec-dev-agentic-access.yml
summary_line: 23 operations · 16 acting · 1 human-in-the-loop
tags:
- AI Model Selection
- Cost Analysis
---
