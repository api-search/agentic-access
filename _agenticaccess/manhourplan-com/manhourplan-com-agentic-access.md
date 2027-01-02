---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 16
api_specs:
- filename: manhourplan-com-approvals-api-openapi.yml
  format: yaml
  label: ManHourPlan Approvals API
  slug: manhourplan-com-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-approvals-api-openapi.yml
- filename: manhourplan-com-balance-api-openapi.yml
  format: yaml
  label: ManHourPlan Balance API
  slug: manhourplan-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-balance-api-openapi.yml
- filename: manhourplan-com-checkout-api-openapi.yml
  format: yaml
  label: ManHourPlan Checkout API
  slug: manhourplan-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-checkout-api-openapi.yml
- filename: manhourplan-com-company-enrich-api-openapi.yml
  format: yaml
  label: ManHourPlan Company Enrich API
  slug: manhourplan-com-company-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-company-enrich-api-openapi.yml
- filename: manhourplan-com-domain-api-openapi.yml
  format: yaml
  label: ManHourPlan Domain API
  slug: manhourplan-com-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-domain-api-openapi.yml
- filename: manhourplan-com-drain-forensics-api-openapi.yml
  format: yaml
  label: ManHourPlan Drain Forensics API
  slug: manhourplan-com-drain-forensics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-drain-forensics-api-openapi.yml
- filename: manhourplan-com-headers-api-openapi.yml
  format: yaml
  label: ManHourPlan Headers API
  slug: manhourplan-com-headers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-headers-api-openapi.yml
- filename: manhourplan-com-injection-api-openapi.yml
  format: yaml
  label: ManHourPlan Injection API
  slug: manhourplan-com-injection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-injection-api-openapi.yml
- filename: manhourplan-com-links-api-openapi.yml
  format: yaml
  label: ManHourPlan Links API
  slug: manhourplan-com-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-links-api-openapi.yml
- filename: manhourplan-com-read-api-openapi.yml
  format: yaml
  label: ManHourPlan Read API
  slug: manhourplan-com-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-read-api-openapi.yml
- filename: manhourplan-com-site-audit-api-openapi.yml
  format: yaml
  label: ManHourPlan Site Audit API
  slug: manhourplan-com-site-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-site-audit-api-openapi.yml
- filename: manhourplan-com-sitedoctor-audit-api-openapi.yml
  format: yaml
  label: ManHourPlan Sitedoctor Audit API
  slug: manhourplan-com-sitedoctor-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-sitedoctor-audit-api-openapi.yml
- filename: manhourplan-com-status-api-openapi.yml
  format: yaml
  label: ManHourPlan Status API
  slug: manhourplan-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-status-api-openapi.yml
- filename: manhourplan-com-token-safety-api-openapi.yml
  format: yaml
  label: ManHourPlan Token Safety API
  slug: manhourplan-com-token-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-token-safety-api-openapi.yml
- filename: manhourplan-com-txtrace-api-openapi.yml
  format: yaml
  label: ManHourPlan Txtrace API
  slug: manhourplan-com-txtrace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-txtrace-api-openapi.yml
- filename: manhourplan-com-verify-email-api-openapi.yml
  format: yaml
  label: ManHourPlan Verify Email API
  slug: manhourplan-com-verify-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-verify-email-api-openapi.yml
consequence_counts:
  read: 16
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ManHourPlan Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'ManHourPlan exposes 17 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ManHourPlan
provider_slug: manhourplan-com
slug: manhourplan-com-agentic-access
source_filename: manhourplan-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/manhourplan-com-credits-openapi.yml, openapi/manhourplan-com-pagemd-openapi.yml,\n  openapi/manhourplan-com-wallet-doctor-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 16\n    acting: 1\n  by_consequence:\n    read: 16\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /checkout\n  method: get\n  operationId: startCreditCheckout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: checkoutStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/read\n  method: get\n  operationId: read_url\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/links\n  method: get\n  operationId: page_links\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domain\n  method: get\n  operationId: domain_intel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/headers\n  method: get\n  operationId: security_headers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/injection\n  method: get\n  operationId: prompt_injection_check\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/injection\n  method: post\n  operationId: prompt_injection_check_text\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/company_enrich\n  method: get\n  operationId: company_enrich\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/site_audit\n  method: get\n  operationId: site_audit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sitedoctor_audit\n  method: get\n  operationId: sitedoctor_audit\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify_email\n  method: get\n  operationId: verify_email\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/balance\n  method: get\n  operationId: v1_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/txtrace\n  method: get\n  operationId: v1_txtrace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/approvals\n  method: get\n  operationId: v1_approvals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/token_safety\n\
  \  method: get\n  operationId: v1_token_safety\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/drain_forensics\n  method: get\n  operationId: v1_drain_forensics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/manhourplan-com/agentic-access/manhourplan-com-agentic-access.yml
summary_line: 17 operations · 1 acting
tags:
- Helicopter MRO
- Man-Hour Planning
- MCP
- x402
- AI Agents
- Web Scraping
- Email Verification
- Solana
- Website Audit
---
