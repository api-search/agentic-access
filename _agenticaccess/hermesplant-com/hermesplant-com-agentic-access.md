---
acting_count: 25
action_class_counts:
  acting: 25
  connected: 8
api_specs:
- filename: hermesplant-com-action-safety-api-openapi.yml
  format: yaml
  label: Hermes Plant Action Safety API
  slug: hermesplant-com-action-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermesplant-com/openapi/hermesplant-com-action-safety-api-openapi.yml
- filename: hermesplant-com-agent-commerce-assurance-api-openapi.yml
  format: yaml
  label: Hermes Plant Agent Commerce Assurance API
  slug: hermesplant-com-agent-commerce-assurance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermesplant-com/openapi/hermesplant-com-agent-commerce-assurance-api-openapi.yml
- filename: hermesplant-com-agent-safety-api-openapi.yml
  format: yaml
  label: Hermes Plant Agent Safety API
  slug: hermesplant-com-agent-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermesplant-com/openapi/hermesplant-com-agent-safety-api-openapi.yml
- filename: hermesplant-com-agent-spend-api-openapi.yml
  format: yaml
  label: Hermes Plant Agent Spend API
  slug: hermesplant-com-agent-spend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermesplant-com/openapi/hermesplant-com-agent-spend-api-openapi.yml
- filename: hermesplant-com-assurance-api-openapi.yml
  format: yaml
  label: Hermes Plant Assurance API
  slug: hermesplant-com-assurance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermesplant-com/openapi/hermesplant-com-assurance-api-openapi.yml
- filename: hermesplant-com-billing-portal-api-openapi.yml
  format: yaml
  label: Hermes Plant Billing Portal API
  slug: hermesplant-com-billing-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermesplant-com/openapi/hermesplant-com-billing-portal-api-openapi.yml
- filename: hermesplant-com-catalog-api-openapi.yml
  format: yaml
  label: Hermes Plant Catalog API
  slug: hermesplant-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermesplant-com/openapi/hermesplant-com-catalog-api-openapi.yml
- filename: hermesplant-com-checkout-api-openapi.yml
  format: yaml
  label: Hermes Plant Checkout API
  slug: hermesplant-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermesplant-com/openapi/hermesplant-com-checkout-api-openapi.yml
- filename: hermesplant-com-content-api-openapi.yml
  format: yaml
  label: Hermes Plant Content API
  slug: hermesplant-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermesplant-com/openapi/hermesplant-com-content-api-openapi.yml
- filename: hermesplant-com-email-api-openapi.yml
  format: yaml
  label: Hermes Plant Email API
  slug: hermesplant-com-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermesplant-com/openapi/hermesplant-com-email-api-openapi.yml
- filename: hermesplant-com-finance-api-openapi.yml
  format: yaml
  label: Hermes Plant Finance API
  slug: hermesplant-com-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermesplant-com/openapi/hermesplant-com-finance-api-openapi.yml
- filename: hermesplant-com-health-api-openapi.yml
  format: yaml
  label: Hermes Plant Health API
  slug: hermesplant-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermesplant-com/openapi/hermesplant-com-health-api-openapi.yml
- filename: hermesplant-com-investment-analysis-api-openapi.yml
  format: yaml
  label: Hermes Plant Investment Analysis API
  slug: hermesplant-com-investment-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermesplant-com/openapi/hermesplant-com-investment-analysis-api-openapi.yml
- filename: hermesplant-com-mcp-api-openapi.yml
  format: yaml
  label: Hermes Plant MCP API
  slug: hermesplant-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermesplant-com/openapi/hermesplant-com-mcp-api-openapi.yml
- filename: hermesplant-com-portfolio-risk-analysis-api-openapi.yml
  format: yaml
  label: Hermes Plant Portfolio Risk Analysis API
  slug: hermesplant-com-portfolio-risk-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermesplant-com/openapi/hermesplant-com-portfolio-risk-analysis-api-openapi.yml
- filename: hermesplant-com-purchase-api-openapi.yml
  format: yaml
  label: Hermes Plant Purchase API
  slug: hermesplant-com-purchase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermesplant-com/openapi/hermesplant-com-purchase-api-openapi.yml
- filename: hermesplant-com-wallet-risk-scoring-api-openapi.yml
  format: yaml
  label: Hermes Plant Wallet Risk Scoring API
  slug: hermesplant-com-wallet-risk-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermesplant-com/openapi/hermesplant-com-wallet-risk-scoring-api-openapi.yml
- filename: hermesplant-com-x402-api-openapi.yml
  format: yaml
  label: Hermes Plant X402 API
  slug: hermesplant-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermesplant-com/openapi/hermesplant-com-x402-api-openapi.yml
consequence_counts:
  physical: 5
  read: 8
  safety-critical: 4
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Hermes Plant Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/agent-services/action-safety/quick
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/agent-services/action-safety/run
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/agent-services/destructguard/score
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/agent-services/reviewqueue/submit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent-services/payment-policy/decide
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent-services/spend-assurance/run
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/assurance/decisions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/purchase/{slug}
operation_count: 33
overview: 'Hermes Plant exposes 33 API operations that an AI agent could call, of which 25 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 16 write, 5 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hermes Plant
provider_slug: hermesplant-com
slug: hermesplant-com-agentic-access
source_filename: hermesplant-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hermesplant-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 8\n    acting: 25\n  by_consequence:\n    read: 8\n    physical: 5\n    write: 16\n    safety-critical: 4\n  human_in_the_loop_required: 4\noperations:\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/catalog\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /api/checkout\n  method: get\n  operationId: getCheckoutInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/checkout\n  method: post\n  operationId: createCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/purchase/{slug}\n  method: get\n  operationId: probePurchaseWithX402\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/purchase/{slug}\n  method: post\n  operationId: purchaseWithX402\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/content\n  method: get\n  operationId: listContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing-portal\n  method: get\n  operationId: getBillingPortalInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing-portal\n  method: post\n  operationId: createBillingPortalSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/assurance/decisions\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/assurance/receipts\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/assurance/history\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent-workflows/action-safety/status/{workflowId}\n\
  \  method: get\n  operationId: get_action_safety_workflow_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent-services/action-safety/quick\n  method: post\n  operationId: action_safety_quick_gate\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/agent-services/action-safety/run\n  method: post\n  operationId: agent_action_safety_loop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n     \
  \ human-in-the-loop: required\n    audit: required\n- path: /api/agent-services/x402-provenance/check\n  method: post\n  operationId: x402_demand_provenance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-services/destructguard/score\n  method: post\n  operationId: destructguard_command_score\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/agent-services/reviewqueue/submit\n  method: post\n  operationId: reviewqueue_agent_submit\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/agent-services/payment-policy/decide\n  method: post\n  operationId: payment_policy_decide\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-services/evidence/verify\n  method: post\n  operationId: evidence_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-services/assurance/attest\n  method: post\n  operationId: assurance_attest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-services/mcp-risk/score\n  method: post\n  operationId: mcp_risk_score\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-services/walletguard/score\n  method: post\n  operationId: walletguard_score\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-services/emailguard/validate\n  method: post\n  operationId: emailguard_validate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-services/portfolioguard/score\n  method: post\n  operationId: portfolioguard_score\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-services/cashflowlens/analyze\n  method:\
  \ post\n  operationId: cashflowlens_analyze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-services/waterfall/distribute\n  method: post\n  operationId: waterfall_distribute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-services/bond/analyze\n  method: post\n  operationId: bond_analyze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-services/options/price\n  method: post\n  operationId: options_price\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-services/dealanalyzer/analyze\n  method: post\n  operationId: dealanalyzer_analyze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-services/spend-assurance/run\n  method: post\n  operationId: spend_assurance\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-services/investment-evidence/analyze\n  method: post\n  operationId: investment_evidence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-services/assurance/verify\n  method: post\n  operationId: assurance_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hermesplant-com/agentic-access/hermesplant-com-agentic-access.yml
summary_line: 33 operations · 25 acting · 4 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Agent Safety
- Finance
- Compliance
- Automation
---
