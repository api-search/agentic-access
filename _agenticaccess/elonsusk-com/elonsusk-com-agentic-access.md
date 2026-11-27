---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 17
api_specs:
- filename: elonsusk-com-a2a-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox A2a API
  slug: elonsusk-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-a2a-api-openapi.yml
- filename: elonsusk-com-a2a-autonomous-trader-agent-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox A2A Autonomous Trader Agent API
  slug: elonsusk-com-a2a-autonomous-trader-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-a2a-autonomous-trader-agent-api-openapi.yml
- filename: elonsusk-com-health-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox Health API
  slug: elonsusk-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-health-api-openapi.yml
- filename: elonsusk-com-healthz-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox Healthz API
  slug: elonsusk-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-healthz-api-openapi.yml
- filename: elonsusk-com-healthz-earn-superteam-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox Healthz.earn.superteam API
  slug: elonsusk-com-healthz-earn-superteam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-healthz-earn-superteam-api-openapi.yml
- filename: elonsusk-com-leads-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox Leads API
  slug: elonsusk-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-leads-api-openapi.yml
- filename: elonsusk-com-metrics-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox Metrics API
  slug: elonsusk-com-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-metrics-api-openapi.yml
- filename: elonsusk-com-payments-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox Payments API
  slug: elonsusk-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-payments-api-openapi.yml
- filename: elonsusk-com-showcase-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox Showcase API
  slug: elonsusk-com-showcase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-showcase-api-openapi.yml
- filename: elonsusk-com-tasks-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox Tasks API
  slug: elonsusk-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-tasks-api-openapi.yml
- filename: elonsusk-com-well-known-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox .well Known API
  slug: elonsusk-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-well-known-api-openapi.yml
- filename: elonsusk-com-x402-api-openapi.yml
  format: yaml
  label: Artem / A2A Sandbox X402 API
  slug: elonsusk-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elonsusk-com/openapi/elonsusk-com-x402-api-openapi.yml
consequence_counts:
  physical: 1
  read: 17
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Artem / A2A Sandbox Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments/webhook/{provider}
operation_count: 23
overview: 'Artem / A2A Sandbox exposes 23 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 5 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Artem / A2A Sandbox
provider_slug: elonsusk-com
slug: elonsusk-com-agentic-access
source_filename: elonsusk-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/elonsusk-com-a2a-api-openapi.yml, openapi/elonsusk-com-a2a-autonomous-trader-agent-api-openapi.yml,\n  openapi/elonsusk-com-health-api-openapi.yml, openapi/elonsusk-com-healthz-api-openapi.yml,\n  openapi/elonsusk-com-healthz-earn-superteam-api-openapi.yml, openapi/elonsusk-com-leads-api-openapi.yml,\n  openapi/elonsusk-com-metrics-api-openapi.yml, openapi/elonsusk-com-payments-api-openapi.yml,\n  openapi/elonsusk-com-showcase-api-openapi.yml, openapi/elonsusk-com-tasks-api-openapi.yml,\n  openapi/elonsusk-com-well-known-api-openapi.yml, openapi/elonsusk-com-x402-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    acting: 6\n    connected: 17\n\
  \  by_consequence:\n    write: 5\n    read: 17\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /a2a\n  method: post\n  operationId: jsonrpc_a2a_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz.earn.superteam\n  method: get\n  operationId: healthz_earn_superteam_healthz_earn_superteam_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leads\n  method: post\n  operationId: create_public_lead_v1_leads_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/metrics\n  method: get\n  operationId: metrics_v1_metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments/webhook/{provider}\n  method: post\n  operationId: payment_webhook_v1_payments_webhook__provider__post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /showcase/zeroclaw\n  method: get\n  operationId: zeroclaw_showcase_showcase_zeroclaw_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /showcase/zeroclaw/one-pager\n  method: get\n  operationId: zeroclaw_one_pager_showcase_zeroclaw_one_pager_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /showcase/zeroclaw/readme\n  method: get\n  operationId: zeroclaw_readme_showcase_zeroclaw_readme_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /showcase/zeroclaw/video-shot-list\n  method: get\n  operationId: zeroclaw_video_shot_list_showcase_zeroclaw_video_shot_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /showcase/zeroclaw/artifacts.zip\n  method: get\n  operationId: zeroclaw_artifacts_zip_showcase_zeroclaw_artifacts_zip_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks\n  method: post\n  operationId: create_task_v1_tasks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/tasks\n  method: get\n  operationId: list_tasks_v1_tasks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{task_id}\n  method: get\n  operationId: get_task_v1_tasks__task_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{task_id}/mark-paid\n  method: post\n  operationId: mark_paid_v1_tasks__task_id__mark_paid_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: agent_card__well_known_agent_card_json_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent.json\n  method: get\n  operationId: agent_card_alias__well_known_agent_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agents.json\n  method: get\n  operationId: agents_manifest__well_known_agents_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/402index-verify.txt\n  method: get\n  operationId: well_known_402index_verify__well_known_402index_verify_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402.json\n  method: get\n  operationId: x402_discovery__well_known_x402_json_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/{skill}\n  method: post\n  operationId: x402_pay_per_call_x402__skill__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/elonsusk-com/agentic-access/elonsusk-com-agentic-access.yml
summary_line: 23 operations · 6 acting
tags:
- Agents
- Agentic Commerce
- A2A
- x402
- Developer Tools
- Blockchain
- Solana
- Ethereum
- Security
- Code Review
- Code Generation
- Agent-Native
---
