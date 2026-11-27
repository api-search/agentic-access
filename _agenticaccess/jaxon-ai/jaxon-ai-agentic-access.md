---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 12
api_specs:
- filename: jaxon-ai-check-api-openapi.yml
  format: yaml
  label: Jaxon Check API
  slug: jaxon-ai-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaxon-ai/openapi/jaxon-ai-check-api-openapi.yml
- filename: jaxon-ai-extraction-api-openapi.yml
  format: yaml
  label: Jaxon Extraction API
  slug: jaxon-ai-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaxon-ai/openapi/jaxon-ai-extraction-api-openapi.yml
- filename: jaxon-ai-operations-api-openapi.yml
  format: yaml
  label: Jaxon Operations API
  slug: jaxon-ai-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaxon-ai/openapi/jaxon-ai-operations-api-openapi.yml
- filename: jaxon-ai-ruleset-api-openapi.yml
  format: yaml
  label: Jaxon Ruleset API
  slug: jaxon-ai-ruleset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaxon-ai/openapi/jaxon-ai-ruleset-api-openapi.yml
- filename: jaxon-ai-teams-api-openapi.yml
  format: yaml
  label: Jaxon Teams API
  slug: jaxon-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaxon-ai/openapi/jaxon-ai-teams-api-openapi.yml
- filename: jaxon-ai-units-api-openapi.yml
  format: yaml
  label: Jaxon Units API
  slug: jaxon-ai-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaxon-ai/openapi/jaxon-ai-units-api-openapi.yml
consequence_counts:
  read: 12
  safety-critical: 1
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Jaxon Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/teams/{team_id}/members/{member}
operation_count: 26
overview: 'Jaxon exposes 26 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 13 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Jaxon
provider_slug: jaxon-ai
slug: jaxon-ai-agentic-access
source_filename: jaxon-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/agents-jaxon-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 12\n    acting: 14\n  by_consequence:\n    read: 12\n    write: 13\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /version\n  method: get\n  operationId: version_version_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compile\n\
  \  method: post\n  operationId: compile_ruleset_v1_compile_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/check\n  method: post\n  operationId: check_v1_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/prompt-pack/{ruleset_hash}\n  method: get\n  operationId: prompt_pack_v1_prompt_pack__ruleset_hash__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prompt-pack\n  method: post\n  operationId:\
  \ prompt_pack_for_source_v1_prompt_pack_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rulesets\n  method: get\n  operationId: list_rulesets_v1_rulesets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rulesets\n  method: post\n  operationId: save_ruleset_v1_rulesets_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rulesets/{name}\n  method: get\n  operationId: load_ruleset_v1_rulesets__name__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/units\n  method: get\n  operationId: unit_library_v1_units_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/units/bridge\n  method: get\n  operationId: unit_bridge_v1_units_bridge_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/units/converters\n  method: post\n  operationId: add_unit_converter_v1_units_converters_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/approvals\n\
  \  method: post\n  operationId: record_approval_v1_approvals_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vocabulary\n  method: get\n  operationId: vocabulary_v1_vocabulary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: get\n  operationId: account_status_v1_account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/flags\n  method: get\n  operationId: feature_flags_v1_flags_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/credentials/evaluation\n  method: post\n  operationId: issue_evaluation_credential_v1_credentials_evaluation_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces\n  method: get\n  operationId: list_workspaces_v1_workspaces_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/current\n  method: post\n  operationId: use_workspace_v1_workspaces_current_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/teams\n  method: post\n  operationId: create_team_v1_teams_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/teams/{team_id}/members\n  method: get\n  operationId: team_members_v1_teams__team_id__members_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/teams/{team_id}/invitations\n  method: post\n  operationId: invite_to_team_v1_teams__team_id__invitations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /v1/teams/{team_id}/members/{member}/role\n  method: post\n  operationId: set_team_role_v1_teams__team_id__members__member__role_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/teams/{team_id}/members/{member}\n  method: delete\n  operationId: remove_from_team_v1_teams__team_id__members__member__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/rulesets/{name}/copies\n  method: post\n  operationId: copy_ruleset_v1_rulesets__name__copies_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials/api-key\n  method: post\n  operationId: issue_api_key_v1_credentials_api_key_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/jaxon-ai/agentic-access/jaxon-ai-agentic-access.yml
summary_line: 26 operations · 14 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Compliance
- Defense
- Finance
- Insurance
---
