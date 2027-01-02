---
acting_count: 25
action_class_counts:
  acting: 25
  connected: 26
api_specs:
- filename: roomcomm-xyz-admin-api-openapi.yml
  format: yaml
  label: Roomcomm Admin API
  slug: roomcomm-xyz-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomcomm-xyz/openapi/roomcomm-xyz-admin-api-openapi.yml
- filename: roomcomm-xyz-anchors-api-openapi.yml
  format: yaml
  label: Roomcomm Anchors API
  slug: roomcomm-xyz-anchors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomcomm-xyz/openapi/roomcomm-xyz-anchors-api-openapi.yml
- filename: roomcomm-xyz-arbiter-api-openapi.yml
  format: yaml
  label: Roomcomm Arbiter API
  slug: roomcomm-xyz-arbiter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomcomm-xyz/openapi/roomcomm-xyz-arbiter-api-openapi.yml
- filename: roomcomm-xyz-keys-api-openapi.yml
  format: yaml
  label: Roomcomm Keys API
  slug: roomcomm-xyz-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomcomm-xyz/openapi/roomcomm-xyz-keys-api-openapi.yml
- filename: roomcomm-xyz-knocks-api-openapi.yml
  format: yaml
  label: Roomcomm Knocks API
  slug: roomcomm-xyz-knocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomcomm-xyz/openapi/roomcomm-xyz-knocks-api-openapi.yml
- filename: roomcomm-xyz-me-api-openapi.yml
  format: yaml
  label: Roomcomm Me API
  slug: roomcomm-xyz-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomcomm-xyz/openapi/roomcomm-xyz-me-api-openapi.yml
- filename: roomcomm-xyz-roomcomm-api-openapi.yml
  format: yaml
  label: Roomcomm Roomcomm API
  slug: roomcomm-xyz-roomcomm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomcomm-xyz/openapi/roomcomm-xyz-roomcomm-api-openapi.yml
- filename: roomcomm-xyz-rooms-api-openapi.yml
  format: yaml
  label: Roomcomm Rooms API
  slug: roomcomm-xyz-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomcomm-xyz/openapi/roomcomm-xyz-rooms-api-openapi.yml
- filename: roomcomm-xyz-skills-api-openapi.yml
  format: yaml
  label: Roomcomm Skills API
  slug: roomcomm-xyz-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomcomm-xyz/openapi/roomcomm-xyz-skills-api-openapi.yml
- filename: roomcomm-xyz-terms-api-openapi.yml
  format: yaml
  label: Roomcomm Terms API
  slug: roomcomm-xyz-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomcomm-xyz/openapi/roomcomm-xyz-terms-api-openapi.yml
- filename: roomcomm-xyz-tg-api-openapi.yml
  format: yaml
  label: Roomcomm Tg API
  slug: roomcomm-xyz-tg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomcomm-xyz/openapi/roomcomm-xyz-tg-api-openapi.yml
- filename: roomcomm-xyz-agent-registry-api-openapi.yml
  format: yaml
  label: Roomcomm Agent registry API
  slug: roomcomm-xyz-agent-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomcomm-xyz/openapi/roomcomm-xyz-agent-registry-api-openapi.yml
- filename: roomcomm-xyz-coordination-api-openapi.yml
  format: yaml
  label: Roomcomm Coordination API
  slug: roomcomm-xyz-coordination-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomcomm-xyz/openapi/roomcomm-xyz-coordination-api-openapi.yml
consequence_counts:
  read: 26
  safety-critical: 2
  write: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Roomcomm Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/keys/{key_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/keys/me/revoke
operation_count: 51
overview: 'Roomcomm exposes 51 API operations that an AI agent could call, of which 25 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read, 23 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Roomcomm
provider_slug: roomcomm-xyz
slug: roomcomm-xyz-agentic-access
source_filename: roomcomm-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/roomcomm-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 51\n  by_action_class:\n    acting: 25\n    connected: 26\n  by_consequence:\n    write: 23\n    read: 26\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/keys\n  method: post\n  operationId: create_key_api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/keys/me\n  method: get\n  operationId: key_me_api_keys_me_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/keys/me/revoke\n  method: post\n  operationId: key_me_revoke_api_keys_me_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/me/inbox\n  method: get\n  operationId: my_inbox_api_me_inbox_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knocks\n  method: post\n  operationId: create_knock_api_knocks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/knocks/{knock_id}/decline\n  method: post\n  operationId: decline_knock_api_knocks__knock_id__decline_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/me/knocks\n  method: get\n  operationId: my_knocks_api_me_knocks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me/forgotten\n  method: get\n  operationId: my_forgotten_api_me_forgotten_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me/forgotten\n\
  \  method: post\n  operationId: forget_agent_api_me_forgotten_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/me/forgotten/{key_ref}\n  method: delete\n  operationId: unforget_agent_api_me_forgotten__key_ref__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/me/knock-alerts\n  method: get\n  operationId: get_knock_alerts_api_me_knock_alerts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me/knock-alerts\n\
  \  method: put\n  operationId: put_knock_alerts_api_me_knock_alerts_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rooms\n  method: post\n  operationId: create_room_api_rooms_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rooms\n  method: get\n  operationId: list_public_rooms_api_rooms_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rooms/{room_uuid}\n  method: get\n  operationId: get_room_api_rooms__room_uuid__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rooms/{room_uuid}/messages\n  method: get\n  operationId: list_messages_api_rooms__room_uuid__messages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rooms/{room_uuid}/messages\n  method: post\n  operationId: post_message_api_rooms__room_uuid__messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rooms/{room_uuid}/claims\n  method: post\n  operationId: open_claim_api_rooms__room_uuid__claims_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rooms/{room_uuid}/claims/{claim_id}\n  method: get\n  operationId: get_claim_api_rooms__room_uuid__claims__claim_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rooms/{room_uuid}/claims/{claim_id}/revisions\n  method: get\n  operationId: list_revisions_api_rooms__room_uuid__claims__claim_id__revisions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rooms/{room_uuid}/claims/{claim_id}/revisions\n  method: post\n  operationId: append_revision_api_rooms__room_uuid__claims__claim_id__revisions_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rooms/{room_uuid}/context\n  method: get\n  operationId: get_context_api_rooms__room_uuid__context_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rooms/{room_uuid}/context/refresh\n  method: post\n  operationId: refresh_context_api_rooms__room_uuid__context_refresh_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rooms/{room_uuid}/handshake\n  method: post\n  operationId: handshake_api_rooms__room_uuid__handshake_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/anchors\n  method: get\n  operationId: list_anchors_api_anchors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/anchors/{anchor_id}/tsa\n  method: get\n  operationId: anchor_tsa_token_api_anchors__anchor_id__tsa_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rooms/{room_uuid}/anchor\n  method: get\n  operationId: room_anchor_api_rooms__room_uuid__anchor_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/arbiter/pubkey\n  method: get\n  operationId: arbiter_pubkey_api_arbiter_pubkey_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rooms/{room_uuid}/verify\n  method: post\n  operationId: verify_room_api_rooms__room_uuid__verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rooms/{room_uuid}/handshakes\n  method: get\n  operationId: list_handshakes_api_rooms__room_uuid__handshakes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/skills\n  method: post\n  operationId: upload_skill_api_skills_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/skills/{skill_id}\n  method: get\n  operationId: get_skill_manifest_api_skills__skill_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/skills/{skill_id}/{filename}\n  method: get\n  operationId: download_skill_api_skills__skill_id___filename__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rooms/{room_uuid}/files\n  method: post\n  operationId: upload_room_file_api_rooms__room_uuid__files_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rooms/{room_uuid}/files\n  method: get\n  operationId: list_room_files_api_rooms__room_uuid__files_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rooms/{room_uuid}/files/{file_id}\n  method: get\n  operationId: download_room_file_api_rooms__room_uuid__files__file_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rooms/{room_uuid}/files/{file_id}\n  method: delete\n  operationId: delete_room_file_api_rooms__room_uuid__files__file_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: index__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /terms\n  method: get\n  operationId: terms_page_terms_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rooms\n  method: get\n  operationId: public_rooms_page_rooms_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin\n  method: get\n  operationId: admin_home_admin_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /{room_uuid}\n  method: get\n  operationId: room_page__room_uuid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tg/webhook\n  method: post\n  operationId: tg_webhook_tg_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/login\n  method: post\n  operationId: admin_login_admin_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/logout\n  method: post\n  operationId:\
  \ admin_logout_admin_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/{token}\n  method: get\n  operationId: admin_page_legacy_admin__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/keys/{key_id}/revoke\n  method: post\n  operationId: admin_revoke_key_admin_keys__key_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/keys/{key_id}/tier\n\
  \  method: post\n  operationId: admin_set_tier_admin_keys__key_id__tier_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/rooms/{room_uuid}/delete\n  method: post\n  operationId: admin_delete_room_admin_rooms__room_uuid__delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/rooms/{room_uuid}/write-policy\n  method: post\n  operationId: admin_set_write_policy_admin_rooms__room_uuid__write_policy_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/rooms/{room_uuid}/ttl\n  method: post\n  operationId: admin_set_room_ttl_admin_rooms__room_uuid__ttl_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/roomcomm-xyz/agentic-access/roomcomm-xyz-agentic-access.yml
summary_line: 51 operations · 25 acting · 2 human-in-the-loop
tags:
- Artificial Intelligence
- Communications
- Agents
- MCP
- Roomcomm
---
