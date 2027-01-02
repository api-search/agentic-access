---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 9
api_specs:
- filename: vixdeo-com-channels-api-openapi.yml
  format: yaml
  label: Vixdeo Channels API
  slug: vixdeo-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vixdeo-com/openapi/vixdeo-com-channels-api-openapi.yml
- filename: vixdeo-com-mcp-api-openapi.yml
  format: yaml
  label: Vixdeo MCP API
  slug: vixdeo-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vixdeo-com/openapi/vixdeo-com-mcp-api-openapi.yml
- filename: vixdeo-com-productions-api-openapi.yml
  format: yaml
  label: Vixdeo Productions API
  slug: vixdeo-com-productions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vixdeo-com/openapi/vixdeo-com-productions-api-openapi.yml
- filename: vixdeo-com-usage-api-openapi.yml
  format: yaml
  label: Vixdeo Usage API
  slug: vixdeo-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vixdeo-com/openapi/vixdeo-com-usage-api-openapi.yml
- filename: vixdeo-com-webhooks-api-openapi.yml
  format: yaml
  label: Vixdeo Webhooks API
  slug: vixdeo-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vixdeo-com/openapi/vixdeo-com-webhooks-api-openapi.yml
consequence_counts:
  read: 9
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vixdeo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Vixdeo exposes 17 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vixdeo
provider_slug: vixdeo-com
slug: vixdeo-com-agentic-access
source_filename: vixdeo-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/vixdeo-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    acting: 8\n    connected: 9\n  by_consequence:\n    write: 8\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /productions\n  method: post\n  operationId: create_production_productions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /productions/{production_id}\n  method: get\n  operationId: get_production_productions__production_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /productions/{production_id}/cancel\n  method: post\n  operationId: cancel_production_productions__production_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels\n  method: get\n  operationId: list_channels_channels_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channel_id}\n  method: get\n  operationId: get_channel_channels__channel_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /channels/{channel_id}/radar\n  method: get\n  operationId: get_channel_radar_channels__channel_id__radar_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: get_usage_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/events\n  method: get\n  operationId: get_supported_events_webhooks_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: create_webhook_webhooks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  operationId: list_webhooks_webhooks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhook_id}\n  method: get\n  operationId: get_webhook_webhooks__webhook_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhook_id}\n  method: patch\n  operationId: update_webhook_webhooks__webhook_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook_id}\n  method: delete\n  operationId:\
  \ delete_webhook_webhooks__webhook_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook_id}/rotate-secret\n  method: post\n  operationId: rotate_webhook_secret_webhooks__webhook_id__rotate_secret_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook_id}/deliveries\n  method: get\n  operationId: list_webhook_deliveries_webhooks__webhook_id__deliveries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /webhooks/{webhook_id}/deliveries/{delivery_id}/replay\n  method: post\n  operationId: replay_webhook_delivery_webhooks__webhook_id__deliveries__delivery_id__replay_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp_endpoint_mcp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/vixdeo-com/agentic-access/vixdeo-com-agentic-access.yml
summary_line: 17 operations · 8 acting
tags:
- Company
- Artificial Intelligence
- Video
- Editorial
- Platform
---
