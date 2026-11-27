---
acting_count: 63
action_class_counts:
  acting: 63
  connected: 38
api_specs:
- filename: lathe-live-access-api-openapi.yml
  format: yaml
  label: Lathe Access API
  slug: lathe-live-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lathe-live/openapi/lathe-live-access-api-openapi.yml
- filename: lathe-live-account-api-openapi.yml
  format: yaml
  label: Lathe Account API
  slug: lathe-live-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lathe-live/openapi/lathe-live-account-api-openapi.yml
- filename: lathe-live-actions-api-openapi.yml
  format: yaml
  label: Lathe Actions API
  slug: lathe-live-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lathe-live/openapi/lathe-live-actions-api-openapi.yml
- filename: lathe-live-analytics-api-openapi.yml
  format: yaml
  label: Lathe Analytics API
  slug: lathe-live-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lathe-live/openapi/lathe-live-analytics-api-openapi.yml
- filename: lathe-live-apps-api-openapi.yml
  format: yaml
  label: Lathe Apps API
  slug: lathe-live-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lathe-live/openapi/lathe-live-apps-api-openapi.yml
- filename: lathe-live-catalogue-api-openapi.yml
  format: yaml
  label: Lathe Catalogue API
  slug: lathe-live-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lathe-live/openapi/lathe-live-catalogue-api-openapi.yml
- filename: lathe-live-engines-api-openapi.yml
  format: yaml
  label: Lathe Engines API
  slug: lathe-live-engines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lathe-live/openapi/lathe-live-engines-api-openapi.yml
- filename: lathe-live-instances-api-openapi.yml
  format: yaml
  label: Lathe Instances API
  slug: lathe-live-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lathe-live/openapi/lathe-live-instances-api-openapi.yml
- filename: lathe-live-jobs-api-openapi.yml
  format: yaml
  label: Lathe Jobs API
  slug: lathe-live-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lathe-live/openapi/lathe-live-jobs-api-openapi.yml
- filename: lathe-live-webhooks-api-openapi.yml
  format: yaml
  label: Lathe Webhooks API
  slug: lathe-live-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lathe-live/openapi/lathe-live-webhooks-api-openapi.yml
consequence_counts:
  physical: 11
  read: 38
  safety-critical: 11
  write: 41
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 11
kind: agentic-access
layout: agentic-access
method: generated
name: Lathe Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /access/{lease_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /github/installations/{installation_id}/repos
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /instances/{instance_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /instances/{instance_id}/actions/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /instances/{instance_id}/actions/rotate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /instances/{instance_id}/apps/{name}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /instances/{instance_id}/auth/users/actions/send-link
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /instances/{instance_id}/engines
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /instances/{instance_id}/engines/{engine}/actions/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /instances/{instance_id}/postgres/databases/{name}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /webhooks/{webhook_id}/enable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /instances
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /instances/{instance_id}/actions/resize
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /instances/{instance_id}/apps/import
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /instances/{instance_id}/apps/{name}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /instances/{instance_id}/apps/{name}/actions/deploy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /instances/{instance_id}/apps/{name}/github/actions/deploy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /instances/{instance_id}/apps/{name}/github/actions/retry
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /instances/{instance_id}/apps/{name}/github/actions/rollback
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /instances/{instance_id}/auth/users/actions/invite
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /instances/{instance_id}/engines/{engine}/settings
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /instances/{instance_id}/engines/{engine}/settings
operation_count: 101
overview: 'Lathe exposes 101 API operations that an AI agent could call, of which 63 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 38 read, 41 write, 11 physical, and 11 safety-critical.


  11 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lathe
provider_slug: lathe-live
slug: lathe-live-agentic-access
source_filename: lathe-live-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/lathe-live-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 101\n  by_action_class:\n    connected: 38\n    acting: 63\n  by_consequence:\n    read: 38\n    write: 41\n    physical: 11\n    safety-critical: 11\n  human_in_the_loop_required: 11\noperations:\n- path: /me\n  method: get\n  operationId: me_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: patch\n  operationId: me_patch_me_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing\n  method: get\n  operationId: billing_billing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plans\n  method: get\n  operationId: plans_plans_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /locations\n  method: get\n  operationId: locations_locations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances\n  method: get\n  operationId: list_instances_instances_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances\n\
  \  method: post\n  operationId: create_instance_instances_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}\n  method: get\n  operationId: get_instance_instances__instance_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}\n  method: patch\n  operationId: patch_instance_instances__instance_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /instances/{instance_id}\n  method: delete\n  operationId: delete_instance_instances__instance_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /instances/{instance_id}/connection\n  method: get\n  operationId: connection_instances__instance_id__connection_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/access\n  method: post\n  operationId: access_issue_instances__instance_id__access_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /access\n  method: get\n  operationId: access_list_access_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /access/{lease_id}/refresh\n  method: post\n  operationId: access_refresh_access__lease_id__refresh_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /access/{lease_id}\n  method: delete\n  operationId: access_revoke_access__lease_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n\
  \      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /instances/{instance_id}/backups\n  method: get\n  operationId: backups_instances__instance_id__backups_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/allowlist\n  method: put\n  operationId: allowlist_instances__instance_id__allowlist_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/engines\n  method: put\n  operationId: engines_instances__instance_id__engines_put\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /instances/{instance_id}/reallocation\n  method: put\n  operationId: reallocation_instances__instance_id__reallocation_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/actions/reallocate\n  method: post\n  operationId: reallocate_instances__instance_id__actions_reallocate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/engines/{engine}/settings\n  method: put\n  operationId: engine_settings_instances__instance_id__engines__engine__settings_put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/engines/{engine}/settings\n  method: get\n  operationId: engine_settings_get_instances__instance_id__engines__engine__settings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/engines/{engine}/settings\n  method: patch\n  operationId: engine_settings_patch_instances__instance_id__engines__engine__settings_patch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/engines/{engine}/actions/restart\n  method: post\n  operationId: engine_restart_instances__instance_id__engines__engine__actions_restart_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/engines/{engine}/actions/reset\n  method: post\n  operationId: engine_reset_instances__instance_id__engines__engine__actions_reset_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /instances/{instance_id}/postgres/databases\n  method: get\n  operationId: pg_databases_instances__instance_id__postgres_databases_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/postgres/databases\n  method: post\n  operationId: pg_create_database_instances__instance_id__postgres_databases_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/postgres/databases/{name}\n\
  \  method: delete\n  operationId: pg_drop_database_instances__instance_id__postgres_databases__name__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /instances/{instance_id}/postgres/databases/{name}/extensions\n  method: get\n  operationId: pg_extensions_instances__instance_id__postgres_databases__name__extensions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/postgres/databases/{name}/extensions/{extension}\n  method: put\n  operationId: pg_add_extension_instances__instance_id__postgres_databases__name__extensions__extension__put\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/postgres/databases/{name}/extensions/{extension}\n  method: delete\n  operationId: pg_drop_extension_instances__instance_id__postgres_databases__name__extensions__extension__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/redis/console\n  method: put\n  operationId: redis_console_instances__instance_id__redis_console_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/redis/keys\n  method: get\n  operationId: redis_keys_instances__instance_id__redis_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/redis/keys/{name}\n  method: get\n  operationId: redis_key_instances__instance_id__redis_keys__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/redis/command\n  method: post\n  operationId: redis_command_instances__instance_id__redis_command_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/couchdb/databases\n  method: get\n  operationId: couch_databases_instances__instance_id__couchdb_databases_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/couchdb/databases\n  method: post\n  operationId: couch_create_database_instances__instance_id__couchdb_databases_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/couchdb/databases/{name}\n  method: delete\n  operationId: couch_delete_database_instances__instance_id__couchdb_databases__name__delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/nats/streams\n  method: get\n  operationId: nats_streams_instances__instance_id__nats_streams_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/nats/streams\n  method: post\n  operationId: nats_create_stream_instances__instance_id__nats_streams_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/nats/streams/{name}/actions/purge\n\
  \  method: post\n  operationId: nats_purge_stream_instances__instance_id__nats_streams__name__actions_purge_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/nats/streams/{name}\n  method: delete\n  operationId: nats_delete_stream_instances__instance_id__nats_streams__name__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/s3/buckets\n  method: get\n  operationId: s3_buckets_instances__instance_id__s3_buckets_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/s3/buckets\n  method: post\n  operationId: s3_create_bucket_instances__instance_id__s3_buckets_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/s3/buckets/{name}\n  method: delete\n  operationId: s3_delete_bucket_instances__instance_id__s3_buckets__name__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/auth/users\n  method: get\n  operationId:\
  \ auth_users_instances__instance_id__auth_users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/auth/users\n  method: post\n  operationId: auth_create_user_instances__instance_id__auth_users_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/auth/users/actions/invite\n  method: post\n  operationId: auth_invite_user_instances__instance_id__auth_users_actions_invite_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/auth/users/actions/send-link\n  method: post\n  operationId: auth_send_link_instances__instance_id__auth_users_actions_send_link_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /instances/{instance_id}/auth/users/{user_id}/ban\n  method: put\n  operationId: auth_set_ban_instances__instance_id__auth_users__user_id__ban_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /instances/{instance_id}/auth/users/{user_id}\n  method: delete\n  operationId: auth_delete_user_instances__instance_id__auth_users__user_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/sql-console\n  method: put\n  operationId: sql_console_instances__instance_id__sql_console_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/actions/rotate\n  method: post\n  operationId: rotate_instances__instance_id__actions_rotate_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /instances/{instance_id}/actions/resize\n  method: post\n  operationId: resize_instances__instance_id__actions_resize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/actions/downsize\n  method: post\n  operationId: downsize_instances__instance_id__actions_downsize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/actions/sleep\n  method: post\n  operationId: sleep_instances__instance_id__actions_sleep_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/actions/wake\n  method: post\n  operationId: wake_instances__instance_id__actions_wake_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/actions/reset\n\
  \  method: post\n  operationId: reset_instances__instance_id__actions_reset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /instances/{instance_id}/actions/restore\n  method: post\n  operationId: restore_instances__instance_id__actions_restore_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/engines/postgres/query\n  method: post\n  operationId: pg_query_instances__instance_id__engines_postgres_query_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/engines/postgres/connections\n  method: get\n  operationId: pg_connections_instances__instance_id__engines_postgres_connections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/apps\n  method: get\n  operationId: apps_instances__instance_id__apps_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/apps\n  method: patch\n  operationId: set_app_memory_instances__instance_id__apps_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/apps/{name}\n  method: put\n  operationId: set_app_instances__instance_id__apps__name__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/apps/{name}\n  method: patch\n  operationId: update_app_instances__instance_id__apps__name__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/apps/{name}\n  method: delete\n  operationId: remove_app_instances__instance_id__apps__name__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /instances/{instance_id}/apps/import\n  method: post\n  operationId: import_app_instances__instance_id__apps_import_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/apps/{name}/env\n\
  \  method: put\n  operationId: set_app_env_instances__instance_id__apps__name__env_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/apps/{name}/env\n  method: patch\n  operationId: update_app_env_instances__instance_id__apps__name__env_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/apps/{name}/logs\n  method: get\n  operationId: app_logs_instances__instance_id__apps__name__logs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/apps/{name}/analytics\n  method: get\n  operationId: app_analytics_instances__instance_id__apps__name__analytics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/apps/{name}/analytics/health\n  method: get\n  operationId: app_health_instances__instance_id__apps__name__analytics_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/analytics/health\n  method: get\n  operationId: apps_health_instances__instance_id__analytics_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/apps/{name}/analytics/changes\n\
  \  method: get\n  operationId: app_changes_instances__instance_id__apps__name__analytics_changes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/apps/{name}/analytics/events\n  method: get\n  operationId: app_events_instances__instance_id__apps__name__analytics_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/apps/{name}/analytics/ask\n  method: post\n  operationId: ask_app_analytics_instances__instance_id__apps__name__analytics_ask_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /instances/{instance_id}/disk\n  method: get\n  operationId: disk_breakdown_instances__instance_id__disk_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/registry\n  method: put\n  operationId: set_registry_instances__instance_id__registry_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/apps/{name}/actions/deploy\n  method: post\n  operationId: app_deploy_instances__instance_id__apps__name__actions_deploy_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n   \
  \   purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/apps/{name}/actions/restart\n  method: post\n  operationId: app_restart_instances__instance_id__apps__name__actions_restart_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /guides/apps\n  method: get\n  operationId: app_guide_guides_apps_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /github/installations\n  method: get\n  operationId: github_installations_github_installations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /github/installations/{installation_id}/repos\n  method: put\n  operationId: github_narrow_repos_github_installations__installation_id__repos_put\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /github/repos\n  method: get\n  operationId: github_repos_github_repos_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /github/repos/{owner}/{name}\n  method: get\n  operationId: github_repo_github_repos__owner___name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/apps/{name}/github\n  method: get\n  operationId: github_binding_instances__instance_id__apps__name__github_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/apps/{name}/github\n  method: put\n  operationId: set_github_binding_instances__instance_id__apps__name__github_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instance_id}/apps/{name}/github\n  method: delete\n  operationId: remove_github_binding_instances__instance_id__apps__name__github_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /builds\n  method: get\n  operationId: builds_builds_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instances/{instance_id}/apps/{name}/builds\n  method: get\n  operationId: app_builds_instances__instance_id__apps__name__builds_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (35 KB total) ---\n# Full source: https://artifacts.apis.io/lathe-live/agentic-access/lathe-live-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/lathe-live/agentic-access/lathe-live-agentic-access.yml
summary_line: 101 operations · 63 acting · 11 human-in-the-loop
tags:
- Authentication
- PostgreSQL
- Redis
- NATS
- SeaweedFS
- Application
- Dedicated machine
- Flat-rate Pricing
---
