---
acting_count: 42
action_class_counts:
  acting: 42
  connected: 41
api_specs:
- filename: nohead-io-assets-api-openapi.yml
  format: yaml
  label: Nohead Assets API
  slug: nohead-io-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-assets-api-openapi.yml
- filename: nohead-io-audit-api-openapi.yml
  format: yaml
  label: Nohead Audit API
  slug: nohead-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-audit-api-openapi.yml
- filename: nohead-io-collections-api-openapi.yml
  format: yaml
  label: Nohead Collections API
  slug: nohead-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-collections-api-openapi.yml
- filename: nohead-io-deliveries-api-openapi.yml
  format: yaml
  label: Nohead Deliveries API
  slug: nohead-io-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-deliveries-api-openapi.yml
- filename: nohead-io-drafts-api-openapi.yml
  format: yaml
  label: Nohead Drafts API
  slug: nohead-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-drafts-api-openapi.yml
- filename: nohead-io-fields-api-openapi.yml
  format: yaml
  label: Nohead Fields API
  slug: nohead-io-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-fields-api-openapi.yml
- filename: nohead-io-migrations-api-openapi.yml
  format: yaml
  label: Nohead Migrations API
  slug: nohead-io-migrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-migrations-api-openapi.yml
- filename: nohead-io-organizations-api-openapi.yml
  format: yaml
  label: Nohead Organizations API
  slug: nohead-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-organizations-api-openapi.yml
- filename: nohead-io-projects-api-openapi.yml
  format: yaml
  label: Nohead Projects API
  slug: nohead-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-projects-api-openapi.yml
- filename: nohead-io-publishing-api-openapi.yml
  format: yaml
  label: Nohead Publishing API
  slug: nohead-io-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-publishing-api-openapi.yml
- filename: nohead-io-records-api-openapi.yml
  format: yaml
  label: Nohead Records API
  slug: nohead-io-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-records-api-openapi.yml
- filename: nohead-io-revisions-api-openapi.yml
  format: yaml
  label: Nohead Revisions API
  slug: nohead-io-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-revisions-api-openapi.yml
- filename: nohead-io-schema-changes-api-openapi.yml
  format: yaml
  label: Nohead Schema Changes API
  slug: nohead-io-schema-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-schema-changes-api-openapi.yml
- filename: nohead-io-search-api-openapi.yml
  format: yaml
  label: Nohead Search API
  slug: nohead-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-search-api-openapi.yml
- filename: nohead-io-system-api-openapi.yml
  format: yaml
  label: Nohead System API
  slug: nohead-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-system-api-openapi.yml
- filename: nohead-io-webhooks-api-openapi.yml
  format: yaml
  label: Nohead Webhooks API
  slug: nohead-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 41
  safety-critical: 1
  write: 39
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Nohead Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/fields/{field_id}/aliases/{alias}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/collections/{collection_id}/field-order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhooks/{webhook_id}/test
operation_count: 83
overview: 'Nohead exposes 83 API operations that an AI agent could call, of which 42 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 41 read, 39 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nohead
provider_slug: nohead-io
slug: nohead-io-agentic-access
source_filename: nohead-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/nohead-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 83\n  by_action_class:\n    connected: 41\n    acting: 42\n  by_consequence:\n    read: 41\n    write: 39\n    physical: 2\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/collections/{collection_id}/records\n  method: get\n  operationId: records_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{collection_id}/records\n  method: post\n  operationId: records_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/records/{record_id}\n  method: get\n  operationId: records_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/records/{record_id}\n  method: patch\n  operationId: records_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/records/{record_id}\n  method: delete\n  operationId: records_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{collection_id}/records/count\n  method: get\n  operationId: records_count\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{collection_id}/record-batches\n  method: post\n  operationId: records_bulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/records/{record_id}/restore\n  method: post\n  operationId: records_restore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/records/{record_id}/publication\n  method: get\n  operationId: records_get_publication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/records/{record_id}/publication\n  method: post\n  operationId: records_publish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/records/{record_id}/publication\n  method: delete\n  operationId: records_unpublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/records/{record_id}/schedule\n  method: get\n  operationId: records_get_schedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/records/{record_id}/schedule\n  method: put\n  operationId: records_schedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/records/{record_id}/schedule\n  method: delete\n  operationId: records_unschedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{collection_id}/scheduled-changes\n  method: get\n  operationId: scheduled_changes_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/records/{record_id}/revisions\n  method: get\n  operationId: record_revisions_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/records/{record_id}/revisions/{revision}\n  method: get\n  operationId: record_revisions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/revisions/{revision_id}\n  method: get\n  operationId: revisions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/records/{record_id}/revisions/{revision}/revert\n  method: post\n  operationId: record_revisions_revert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/records/{record_id}/diff\n  method: get\n  operationId: records_diff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/records/{record_id}/drafts\n  method: get\n  operationId: record_drafts_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/records/{record_id}/drafts\n  method: post\n  operationId: drafts_create\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{collection_id}/drafts\n  method: get\n  operationId: drafts_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/drafts/{draft_id}\n  method: get\n  operationId: drafts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/drafts/{draft_id}\n  method: patch\n  operationId: drafts_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/drafts/{draft_id}\n  method: delete\n  operationId: drafts_discard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/drafts/{draft_id}/merge\n  method: post\n  operationId: drafts_merge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/drafts/{draft_id}/schedule\n  method: put\n  operationId: drafts_schedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/drafts/{draft_id}/schedule\n  method: delete\n  operationId: drafts_unschedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/collections\n  method: get\n  operationId: collections_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/collections\n  method: post\n  operationId: collections_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{collection_id}\n  method: get\n  operationId: collections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{collection_id}\n  method: patch\n  operationId: collections_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{collection_id}\n  method: delete\n  operationId: collections_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{collection_id}/restore\n  method: post\n  operationId: collections_restore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{collection_id}/schema\n  method: get\n  operationId: collections_get_schema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{collection_id}/schema-changes\n  method: get\n  operationId: schema_changes_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schema-changes/{schema_change_id}\n\
  \  method: get\n  operationId: schema_changes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{collection_id}/fields\n  method: get\n  operationId: fields_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{collection_id}/fields\n  method: post\n  operationId: fields_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fields/{field_id}\n  method: get\n  operationId: fields_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/fields/{field_id}\n  method: patch\n  operationId: fields_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fields/{field_id}\n  method: delete\n  operationId: fields_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{collection_id}/field-order\n  method: get\n  operationId: fields_get_order\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{collection_id}/field-order\n\
  \  method: put\n  operationId: fields_reorder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fields/{field_id}/aliases/{alias}\n  method: delete\n  operationId: fields_remove_alias\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/fields/{field_id}/restore\n  method: post\n  operationId: fields_restore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{collection_id}/migrations\n  method: get\n  operationId: migrations_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{collection_id}/migrations\n  method: post\n  operationId: migrations_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/migrations/{migration_id}\n  method: get\n  operationId: migrations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/migrations/{migration_id}/cancel\n  method: post\n  operationId: migrations_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/assets\n  method: get\n  operationId: assets_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/assets\n  method: post\n  operationId: assets_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/{asset_id}/complete\n\
  \  method: post\n  operationId: assets_complete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/{asset_id}\n  method: get\n  operationId: assets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets/{asset_id}\n  method: patch\n  operationId: assets_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/{asset_id}\n  method: delete\n  operationId: assets_delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/{asset_id}/usage\n  method: get\n  operationId: assets_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets/{asset_id}/restore\n  method: post\n  operationId: assets_restore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/{asset_id}/purge\n  method: post\n  operationId: assets_purge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{collection_id}/search\n  method: get\n  operationId: collections_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/search\n  method: get\n  operationId: projects_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{collection_id}/search-index\n  method: get\n  operationId: search_index_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{collection_id}/search-index/rebuild\n  method:\
  \ post\n  operationId: search_index_rebuild\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/webhooks\n  method: get\n  operationId: webhooks_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/webhooks\n  method: post\n  operationId: webhooks_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhook_id}\n  method: get\n  operationId: webhooks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/webhooks/{webhook_id}\n  method: patch\n  operationId: webhooks_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhook_id}\n  method: delete\n  operationId: webhooks_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhook_id}/test\n  method: post\n  operationId: webhooks_test\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n \
  \     purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhook_id}/secrets\n  method: get\n  operationId: webhook_secrets_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{webhook_id}/secrets\n  method: post\n  operationId: webhooks_rotate_secret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-secrets/{secret_id}\n  method: delete\n  operationId: webhook_secrets_retire\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhook_id}/restore\n  method: post\n  operationId: webhooks_restore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhook_id}/deliveries\n  method: get\n  operationId: webhook_deliveries_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-deliveries/{delivery_id}\n  method: get\n  operationId: webhook_deliveries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /v1/webhook-deliveries/{delivery_id}/retry\n  method: post\n  operationId: webhook_deliveries_retry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/audit-events\n  method: get\n  operationId: audit_events_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: health_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feature-flags\n  method: get\n  operationId: feature_flags_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: get\n  operationId: projects_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations\n  method: get\n  operationId: organizations_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nohead-io/agentic-access/nohead-io-agentic-access.yml
summary_line: 83 operations · 42 acting · 1 human-in-the-loop
tags:
- Company
- Headless CMS
- Content Management
- Structured Data
- MCP
- AI Agents
- Search
- Webhook
---
