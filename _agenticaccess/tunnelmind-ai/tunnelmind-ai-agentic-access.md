---
acting_count: 29
action_class_counts:
  acting: 29
  connected: 88
api_specs:
- filename: tunnelmind-ai-data-api-openapi.yml
  format: yaml
  label: TunnelMind Data API
  slug: tunnelmind-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-data-api-openapi.yml
- filename: tunnelmind-ai-agents-api-openapi.yml
  format: yaml
  label: TunnelMind Agents API
  slug: tunnelmind-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-agents-api-openapi.yml
- filename: tunnelmind-ai-audit-api-openapi.yml
  format: yaml
  label: TunnelMind Audit API
  slug: tunnelmind-ai-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-audit-api-openapi.yml
- filename: tunnelmind-ai-bgp-api-openapi.yml
  format: yaml
  label: TunnelMind BGP API
  slug: tunnelmind-ai-bgp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-bgp-api-openapi.yml
- filename: tunnelmind-ai-compliance-api-openapi.yml
  format: yaml
  label: TunnelMind Compliance API
  slug: tunnelmind-ai-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-compliance-api-openapi.yml
- filename: tunnelmind-ai-cross-lens-api-openapi.yml
  format: yaml
  label: TunnelMind Cross Lens API
  slug: tunnelmind-ai-cross-lens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-cross-lens-api-openapi.yml
- filename: tunnelmind-ai-domain-intelligence-api-openapi.yml
  format: yaml
  label: TunnelMind Domain Intelligence API
  slug: tunnelmind-ai-domain-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-domain-intelligence-api-openapi.yml
- filename: tunnelmind-ai-ghostroute-api-openapi.yml
  format: yaml
  label: TunnelMind Ghost Route API
  slug: tunnelmind-ai-ghostroute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-ghostroute-api-openapi.yml
- filename: tunnelmind-ai-key-management-api-openapi.yml
  format: yaml
  label: TunnelMind Key Management API
  slug: tunnelmind-ai-key-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-key-management-api-openapi.yml
- filename: tunnelmind-ai-keys-api-openapi.yml
  format: yaml
  label: TunnelMind Keys API
  slug: tunnelmind-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-keys-api-openapi.yml
- filename: tunnelmind-ai-meta-api-openapi.yml
  format: yaml
  label: TunnelMind Meta API
  slug: tunnelmind-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-meta-api-openapi.yml
- filename: tunnelmind-ai-receipts-api-openapi.yml
  format: yaml
  label: TunnelMind Receipts API
  slug: tunnelmind-ai-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-receipts-api-openapi.yml
- filename: tunnelmind-ai-sigil-api-openapi.yml
  format: yaml
  label: TunnelMind Sigil API
  slug: tunnelmind-ai-sigil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-sigil-api-openapi.yml
- filename: tunnelmind-ai-status-api-openapi.yml
  format: yaml
  label: TunnelMind Status API
  slug: tunnelmind-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-status-api-openapi.yml
- filename: tunnelmind-ai-tasks-api-openapi.yml
  format: yaml
  label: TunnelMind Tasks API
  slug: tunnelmind-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-tasks-api-openapi.yml
- filename: tunnelmind-ai-tracker-data-api-openapi.yml
  format: yaml
  label: TunnelMind Tracker Data API
  slug: tunnelmind-ai-tracker-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-tracker-data-api-openapi.yml
- filename: tunnelmind-ai-verification-api-openapi.yml
  format: yaml
  label: TunnelMind Verification API
  slug: tunnelmind-ai-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-verification-api-openapi.yml
- filename: tunnelmind-ai-verify-api-openapi.yml
  format: yaml
  label: TunnelMind Verify API
  slug: tunnelmind-ai-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-verify-api-openapi.yml
consequence_counts:
  physical: 1
  read: 88
  safety-critical: 1
  write: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: TunnelMind Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/keys/me
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/x402/echo
operation_count: 117
overview: 'TunnelMind exposes 117 API operations that an AI agent could call, of which 29 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 88 read, 27 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TunnelMind
provider_slug: tunnelmind-ai
slug: tunnelmind-ai-agentic-access
source_filename: tunnelmind-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/tunnelmind-ai-data-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 117\n  by_action_class:\n    connected: 88\n    acting: 29\n  by_consequence:\n    read: 88\n    write: 27\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/health\n  method: get\n  operationId: health_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains/{domain}\n  method: get\n  operationId: get_domain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /v1/domains\n  method: get\n  operationId: list_domains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{slug}\n  method: get\n  operationId: get_entity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities\n  method: get\n  operationId: list_entities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intel/http\n  method: get\n  operationId: intel_http\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intel/stack\n  method: get\n  operationId: intel_stack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intel/robots\n  method: get\n  operationId: intel_robots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intel/agent\n  method: get\n  operationId: intel_agent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intel/inject\n  method: get\n  operationId: intel_inject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intel/optout\n  method: get\n  operationId: intel_optout\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify/{receipt_id}\n  method: get\n  operationId: get_receipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify\n  method: post\n  operationId: verify_receipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/free\n  method: post\n  operationId: create_free_key\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/me\n  method: get\n  operationId: get_api_key\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/me\n  method: delete\n  operationId: revoke_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/tasks/{task_id}\n  method: get\n  operationId: get_task\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{task_id}/cancel\n  method: post\n  operationId: cancel_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{task_id}/stream\n  method: get\n  operationId: stream_task\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audit/export\n  method: get\n  operationId: audit_export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/receipt/generate\n  method: post\n  operationId: generate_receipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sigil/verify/ads_txt\n  method: post\n  operationId: sigil_verify_ads_txt\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sigil/verify/ads_txt/batch\n  method: post\n  operationId: sigil_verify_ads_txt_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/traction\n  method: get\n  operationId: traction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fareseal/stats\n  method: get\n  operationId: fareseal_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/fareseal/export\n  method: get\n  operationId: fareseal_export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fareseal/sites\n  method: get\n  operationId: fareseal_sites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fareseal/agents\n  method: get\n  operationId: fareseal_agents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fareseal/agents/{key}\n  method: get\n  operationId: agent_record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents\n  method: get\n  operationId: agents_issuer_list\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{kid}\n  method: get\n  operationId: agents_issuer_record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tollbooth/stats\n  method: get\n  operationId: tollbooth_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tollbooth/export\n  method: get\n  operationId: tollbooth_export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tollbooth/sites\n  method: get\n  operationId: tollbooth_sites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/tollbooth/agents\n  method: get\n  operationId: tollbooth_agents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tollbooth/agents/{key}\n  method: get\n  operationId: tollbooth_agent_record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/snapshots/{date}\n  method: get\n  operationId: snapshot_manifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/snapshots/{date}/data\n  method: get\n  operationId: snapshot_data\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/snapshots/{date}/diff\n  method: get\n\
  \  operationId: snapshot_diff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status/history\n  method: get\n  operationId: status_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/self\n  method: get\n  operationId: get_self_view\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/registries/{subject}\n  method: get\n  operationId: agent_registries_lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify/agent/{ip}\n  method: get\n  operationId: verify_agent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify/agent/signature\n  method: post\n  operationId: verify_agent_signature\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscriptions\n  method: post\n  operationId: create_subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscriptions\n  method: get\n  operationId: list_subscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/subscriptions/{id}\n  method: get\n  operationId: get_subscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions/{id}\n  method: delete\n  operationId: delete_subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/receipts/log/sth\n  method: get\n  operationId: receipt_log_sth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/receipts/log/proof\n  method: get\n  operationId: receipt_log_inclusion_proof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/receipts/log/consistency\n  method: get\n  operationId: receipt_log_consistency_proof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/receipts/{id}\n  method: get\n  operationId: receipt_lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/receipts/{id}/proof\n  method: get\n  operationId: receipt_with_proof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attributes/{node}\n  method: get\n  operationId: attributes_lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tracker/verify/{node}\n\
  \  method: get\n  operationId: tracker_verify\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sigil/verify/domain\n  method: get\n  operationId: sigil_verify_domain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sigil/verify/ip_type\n  method: get\n  operationId: sigil_verify_ip_type\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sigil/verify/adscert\n  method: get\n  operationId: sigil_verify_adscert\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sigil/verify/app_bundle\n  method: post\n  operationId: sigil_verify_app_bundle\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify/{node}\n  method: post\n  operationId: cross_lens_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/entity/{node}\n  method: get\n  operationId: cross_lens_lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verdict/{key}\n  method: get\n  operationId: verdict_lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/preflight\n  method: post\n  operationId: preflight_should_i_act\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/explain/{node}\n  method: post\n  operationId: explain_verdict\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profile\n  method: post\n  operationId: profile_entity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signals/tracker-density/{entity_slug}\n  method: get\n  operationId: signal_tracker_density\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/dark-pool-risk/{domain}\n  method: get\n  operationId: signal_dark_pool_risk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/halo-score/{entity_slug}\n  method: get\n  operationId: signal_halo_score\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/team-signal/{entity_slug}\n  method: get\n  operationId: signal_team_signal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sigil/verify/supply_path\n  method: post\n  operationId: sigil_verify_supply_path\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sigil/verify/token/{token}\n  method: get\n  operationId: sigil_verify_token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sigil/verify/supply_chain\n  method: post\n  operationId: sigil_verify_supply_chain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /v1/sigil/traverse\n  method: get\n  operationId: sigil_traverse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId: get_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/website/history/{domain}\n  method: get\n  operationId: get_website_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/freshness\n  method: get\n  operationId: get_freshness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/registry\n  method: get\n  operationId: get_tool_registry\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pricing\n  method: get\n  operationId: get_pricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/demand\n  method: get\n  operationId: get_demand_aggregate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changes\n  method: post\n  operationId: post_change\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/changes\n  method: get\n  operationId: get_changes\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ledger\n  method: get\n  operationId: ledger_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/station/{icao}/health\n  method: get\n  operationId: station_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/referrals/log\n  method: get\n  operationId: get_referral_log\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/referrals/{capability}\n  method: get\n  operationId: get_referral\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/ghostroute/check/{entity}\n  method: get\n  operationId: ghostroute_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ghostroute/verify/{receipt_id}\n  method: get\n  operationId: ghostroute_verify\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ghostroute/asn/{asn}\n  method: get\n  operationId: ghostroute_asn_lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ghostroute/cert/{domain}\n  method: get\n  operationId: ghostroute_cert_lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ghostroute/batch\n  method:\
  \ post\n  operationId: ghostroute_batch_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ghostroute/ai/{entity}\n  method: get\n  operationId: ghostroute_ai_lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ghostroute/witness\n  method: get\n  operationId: ghostroute_ct_witness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ghostroute/proofs\n  method: get\n  operationId: ghostroute_ct_proofs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/ghostroute/alerts\n  method: get\n  operationId: ghostroute_ct_alerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bgp/events\n  method: get\n  operationId: get_bgp_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sigil/publisher/{domain}/ads_txt/history\n  method: get\n  operationId: sigil_ads_txt_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sigil/score/weights\n  method: get\n  operationId: sigil_score_weights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sigil/score/{entity_id}\n  method: get\n \
  \ operationId: sigil_score_entity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sigil/score/batch\n  method: post\n  operationId: sigil_score_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sigil/atap/ait\n  method: post\n  operationId: sigil_atap_register_ait\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sigil/atap/witness\n  method: post\n  operationId: sigil_atap_witness\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sigil/atap/block\n  method: post\n  operationId: sigil_atap_roll_block\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sigil/atap/ait/{id}\n  method: get\n  operationId: sigil_atap_ait_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sigil/receipt/generate\n  method: post\n  operationId: sigil_receipt_generate\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/compliance/profile\n  method: get\n  operationId: compliance_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compliance/profile\n  method: put\n  operationId: compliance_configure\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/compliance/ledger\n  method: get\n  operationId: compliance_ledger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/compliance/export\n  method: post\n  operationId: compliance_export\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/compliance/verify\n  method: get\n  operationId: compliance_verify\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/analyst\n  method: get\n  operationId: get_analyst_config\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/receipt/revoked\n  method: get\n  operationId: check_receipt_revoked\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scan/injection\n  method: post\n  operationId: scan_injection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scan/mcp\n  method: post\n  operationId: scan_mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/feedback\n  method: post\n  operationId: submit_feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/feedback/{node}\n  method: get\n  operationId: get_feedback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/x402/echo\n  method: post\n  operationId: x402_echo\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tunnelmind-ai/agentic-access/tunnelmind-ai-agentic-access.yml
summary_line: 117 operations · 29 acting · 1 human-in-the-loop
tags:
- Company
- Threat Intelligence
- AdTech
- Privacy
- MCP
- x402
- Agent Trust
- Data API
---
