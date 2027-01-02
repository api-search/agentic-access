---
acting_count: 27
action_class_counts:
  acting: 27
  connected: 33
api_specs:
- filename: nibb-io-captures-api-openapi.yml
  format: yaml
  label: Nibb Captures API
  slug: nibb-io-captures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-captures-api-openapi.yml
- filename: nibb-io-chat-api-openapi.yml
  format: yaml
  label: Nibb Chat API
  slug: nibb-io-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-chat-api-openapi.yml
- filename: nibb-io-connections-api-openapi.yml
  format: yaml
  label: Nibb Connections API
  slug: nibb-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-connections-api-openapi.yml
- filename: nibb-io-demo-api-openapi.yml
  format: yaml
  label: Nibb Demo API
  slug: nibb-io-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-demo-api-openapi.yml
- filename: nibb-io-export-api-openapi.yml
  format: yaml
  label: Nibb Export API
  slug: nibb-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-export-api-openapi.yml
- filename: nibb-io-foods-api-openapi.yml
  format: yaml
  label: Nibb Foods API
  slug: nibb-io-foods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-foods-api-openapi.yml
- filename: nibb-io-health-api-openapi.yml
  format: yaml
  label: Nibb Health API
  slug: nibb-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-health-api-openapi.yml
- filename: nibb-io-journal-context-api-openapi.yml
  format: yaml
  label: Nibb Journal Context API
  slug: nibb-io-journal-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-journal-context-api-openapi.yml
- filename: nibb-io-mcp-guide-api-openapi.yml
  format: yaml
  label: Nibb MCP Guide API
  slug: nibb-io-mcp-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-mcp-guide-api-openapi.yml
- filename: nibb-io-meal-variants-api-openapi.yml
  format: yaml
  label: Nibb Meal Variants API
  slug: nibb-io-meal-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-meal-variants-api-openapi.yml
- filename: nibb-io-meals-api-openapi.yml
  format: yaml
  label: Nibb Meals API
  slug: nibb-io-meals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-meals-api-openapi.yml
- filename: nibb-io-nutrition-api-openapi.yml
  format: yaml
  label: Nibb Nutrition API
  slug: nibb-io-nutrition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-nutrition-api-openapi.yml
- filename: nibb-io-photos-api-openapi.yml
  format: yaml
  label: Nibb Photos API
  slug: nibb-io-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-photos-api-openapi.yml
- filename: nibb-io-progress-report-api-openapi.yml
  format: yaml
  label: Nibb Progress Report API
  slug: nibb-io-progress-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-progress-report-api-openapi.yml
- filename: nibb-io-saved-meals-api-openapi.yml
  format: yaml
  label: Nibb Saved Meals API
  slug: nibb-io-saved-meals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-saved-meals-api-openapi.yml
- filename: nibb-io-settings-api-openapi.yml
  format: yaml
  label: Nibb Settings API
  slug: nibb-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-settings-api-openapi.yml
- filename: nibb-io-status-api-openapi.yml
  format: yaml
  label: Nibb Status API
  slug: nibb-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-status-api-openapi.yml
- filename: nibb-io-summary-api-openapi.yml
  format: yaml
  label: Nibb Summary API
  slug: nibb-io-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-summary-api-openapi.yml
- filename: nibb-io-sync-api-openapi.yml
  format: yaml
  label: Nibb Sync API
  slug: nibb-io-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-sync-api-openapi.yml
- filename: nibb-io-weights-api-openapi.yml
  format: yaml
  label: Nibb Weights API
  slug: nibb-io-weights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-weights-api-openapi.yml
consequence_counts:
  read: 33
  safety-critical: 1
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Nibb Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/connections/{id}
operation_count: 60
overview: 'Nibb exposes 60 API operations that an AI agent could call, of which 27 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 33 read, 26 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nibb
provider_slug: nibb-io
slug: nibb-io-agentic-access
source_filename: nibb-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/nibb-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 60\n  by_action_class:\n    connected: 33\n    acting: 27\n  by_consequence:\n    read: 33\n    write: 26\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/chat/messages\n  method: get\n  operationId: get_v1_chat_messages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/messages\n  method: post\n  operationId: post_v1_chat_messages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/messages/{id}\n  method: get\n  operationId: get_v1_chat_messages__id_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/messages/{id}\n  method: patch\n  operationId: patch_v1_chat_messages__id_\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/messages/{id}/photo\n  method: get\n  operationId: get_v1_chat_messages__id__photo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health/export\n\
  \  method: get\n  operationId: get_v1_health_export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health/export\n  method: post\n  operationId: post_v1_health_export\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/health/weights\n  method: post\n  operationId: post_v1_health_weights\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/health/activity\n  method: get\n  operationId: get_v1_health_activity\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health/activity\n  method: post\n  operationId: post_v1_health_activity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings\n  method: get\n  operationId: get_v1_settings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settings\n  method: put\n  operationId: put_v1_settings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings\n  method: patch\n  operationId: patch_v1_settings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sync\n  method: get\n  operationId: get_v1_sync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settings/state\n  method: get\n  operationId: get_v1_settings_state\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settings/history\n  method: get\n  operationId: get_v1_settings_history\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nutrition/research\n  method: get\n  operationId: get_v1_nutrition_research\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nutrition/recommendation\n  method: post\n  operationId: post_v1_nutrition_recommendation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nutrition/apply\n  method: post\n  operationId: post_v1_nutrition_apply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/progress-report\n  method: get\n  operationId: get_v1_progress_report\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/journal-context\n  method: get\n  operationId: get_v1_journal_context\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mcp-guide\n  method: get\n  operationId: get_v1_mcp_guide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meals/search\n  method: get\n  operationId: get_v1_meals_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meal-variants/preview\n  method: post\n  operationId: post_v1_meal_variants_preview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meal-variants\n  method: post\n  operationId: post_v1_meal_variants\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/captures/{id}/resolve-entries\n  method: post\n  operationId: post_v1_captures__id__resolve_entries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/captures/{id}/resolve\n  method: post\n  operationId: post_v1_captures__id__resolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/foods/portion\n  method: get\n  operationId: get_v1_foods_portion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: get_v1_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meals\n  method: get\n  operationId: get_v1_meals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meals\n  method: post\n  operationId: post_v1_meals\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/meals/{id}\n  method: get\n  operationId: get_v1_meals__id_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meals/{id}\n  method: patch\n  operationId: patch_v1_meals__id_\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/meals/{id}\n  method: delete\n  operationId: delete_v1_meals__id_\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/meals/{id}/history\n  method: get\n  operationId: get_v1_meals__id__history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/captures\n  method: post\n  operationId: post_v1_captures\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/captures\n  method: get\n  operationId: get_v1_captures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/captures/{id}\n  method: get\n  operationId: get_v1_captures__id_\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/captures/{id}\n  method: delete\n  operationId: delete_v1_captures__id_\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/captures/{id}/retry\n  method: post\n  operationId: post_v1_captures__id__retry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/summary\n  method: get\n  operationId: get_v1_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/saved-meals\n  method: get\n  operationId: get_v1_saved_meals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/saved-meals\n  method: post\n  operationId: post_v1_saved_meals\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/saved-meals/{id}/log\n  method: post\n  operationId: post_v1_saved_meals__id__log\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/saved-meals/{id}\n\
  \  method: put\n  operationId: put_v1_saved_meals__id_\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/saved-meals/{id}\n  method: delete\n  operationId: delete_v1_saved_meals__id_\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/weights\n  method: get\n  operationId: get_v1_weights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weights\n  method: post\n  operationId: post_v1_weights\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/weights/{id}\n  method: delete\n  operationId: delete_v1_weights__id_\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/photos\n  method: get\n  operationId: get_v1_photos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/photos\n  method: post\n  operationId: post_v1_photos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/photos/{id}/image\n  method: get\n  operationId: get_v1_photos__id__image\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/photos/{id}\n  method: delete\n  operationId: delete_v1_photos__id_\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/foods/search\n  method: get\n  operationId: get_v1_foods_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/foods\n\
  \  method: get\n  operationId: get_v1_foods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/foods/barcode/{code}\n  method: get\n  operationId: get_v1_foods_barcode__code_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections\n  method: get\n  operationId: get_v1_connections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{id}\n  method: delete\n  operationId: delete_v1_connections__id_\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n\
  \      human-in-the-loop: required\n    audit: required\n- path: /v1/export\n  method: get\n  operationId: get_v1_export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/demo\n  method: delete\n  operationId: delete_v1_demo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nibb-io/agentic-access/nibb-io-agentic-access.yml
summary_line: 60 operations · 27 acting · 1 human-in-the-loop
tags:
- Company
- Nutrition
- Food Logging
- Calorie Tracking
- Health
- MCP
- Consumer App
---
