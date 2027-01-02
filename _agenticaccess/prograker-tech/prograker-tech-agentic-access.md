---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 17
api_specs:
- filename: prograker-tech-account-api-openapi.yml
  format: yaml
  label: Hooman Account API
  slug: prograker-tech-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-account-api-openapi.yml
- filename: prograker-tech-catalog-api-openapi.yml
  format: yaml
  label: Hooman Catalog API
  slug: prograker-tech-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-catalog-api-openapi.yml
- filename: prograker-tech-clay-company-enrichment-api-openapi.yml
  format: yaml
  label: Hooman Clay Company Enrichment API
  slug: prograker-tech-clay-company-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-clay-company-enrichment-api-openapi.yml
- filename: prograker-tech-exec-api-openapi.yml
  format: yaml
  label: Hooman Exec API
  slug: prograker-tech-exec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-exec-api-openapi.yml
- filename: prograker-tech-orders-api-openapi.yml
  format: yaml
  label: Hooman Orders API
  slug: prograker-tech-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-orders-api-openapi.yml
- filename: prograker-tech-signal-sourcing-api-openapi.yml
  format: yaml
  label: Hooman Signal Sourcing API
  slug: prograker-tech-signal-sourcing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-signal-sourcing-api-openapi.yml
- filename: prograker-tech-snapshots-api-openapi.yml
  format: yaml
  label: Hooman Snapshots API
  slug: prograker-tech-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-snapshots-api-openapi.yml
- filename: prograker-tech-ssh-keys-api-openapi.yml
  format: yaml
  label: Hooman ssh keys API
  slug: prograker-tech-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-ssh-keys-api-openapi.yml
- filename: prograker-tech-system-api-openapi.yml
  format: yaml
  label: Hooman System API
  slug: prograker-tech-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-system-api-openapi.yml
- filename: prograker-tech-vps-api-openapi.yml
  format: yaml
  label: Hooman Vps API
  slug: prograker-tech-vps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-vps-api-openapi.yml
- filename: prograker-tech-webhooks-api-openapi.yml
  format: yaml
  label: Hooman Webhooks API
  slug: prograker-tech-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 17
  safety-critical: 2
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Hooman Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /vps/{vps_id}/apply-keys
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /vps/{vps_id}/power
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /vps/{vps_id}
operation_count: 30
overview: 'Hooman exposes 30 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 9 write, 2 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hooman
provider_slug: prograker-tech
slug: prograker-tech-agentic-access
source_filename: prograker-tech-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: generated\nsource: openapi/api-prograker-tech-openapi.json, openapi/my-prograker-tech-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 17\n    acting: 13\n  by_consequence:\n    read: 17\n    write: 9\n    physical: 2\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/enrich/company\n  method: get\n  operationId: enrich_company_v1_enrich_company_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/search\n  method: get\n  operationId: search_signals_v1_signals_search_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plans\n  method: get\n  operationId: plans_plans_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates\n  method: get\n  operationId: list_templates_templates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: account_account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ssh-keys\n  method: get\n\
  \  operationId: list_keys_ssh_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ssh-keys\n  method: post\n  operationId: add_key_ssh_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ssh-keys/{key_id}\n  method: delete\n  operationId: delete_key_ssh_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vps\n  method: get\n  operationId: list_vps_vps_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vps/{vps_id}\n  method: get\n  operationId: get_vps_vps__vps_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vps/{vps_id}\n  method: delete\n  operationId: remove_vps_vps__vps_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vps/{vps_id}/power\n  method: post\n  operationId: power_vps__vps_id__power_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n\
  \      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /vps/{vps_id}/apply-keys\n  method: post\n  operationId: apply_keys_vps__vps_id__apply_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /orders\n  method: get\n  operationId: list_orders_orders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: post\n  operationId: create_order_orders_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{order_id}\n  method: get\n  operationId: get_order_orders__order_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoices\n  method: get\n  operationId: list_invoices_invoices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vps/{vps_id}/exec\n  method: post\n  operationId: exec_command_vps__vps_id__exec_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /vps/{vps_id}/exec/{pid}\n  method: get\n  operationId: exec_poll_vps__vps_id__exec__pid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vps/{vps_id}/file\n  method: get\n  operationId: read_file_vps__vps_id__file_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vps/{vps_id}/file\n  method: put\n  operationId: write_file_vps__vps_id__file_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vps/{vps_id}/snapshots\n  method: get\n  operationId: list_snapshots_vps__vps_id__snapshots_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vps/{vps_id}/snapshots\n  method: post\n  operationId: create_snapshot_vps__vps_id__snapshots_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vps/{vps_id}/snapshots/{name}/restore\n  method: post\n  operationId: restore_snapshot_vps__vps_id__snapshots__name__restore_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vps/{vps_id}/snapshots/{name}\n  method:\
  \ delete\n  operationId: delete_snapshot_vps__vps_id__snapshots__name__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  operationId: list_webhooks_webhooks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: create_webhook_webhooks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{hook_id}\n  method: delete\n  operationId: delete_webhook_webhooks__hook_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /status\n  method: get\n  operationId: service_status_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/prograker-tech/agentic-access/prograker-tech-agentic-access.yml
summary_line: 30 operations · 13 acting · 2 human-in-the-loop
tags:
- Company
- VPS
- CloudHosting
- SouthAfrica
- AIIntegration
---
