---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 11
api_specs:
- filename: nullcone-ai-agent-api-openapi.yml
  format: yaml
  label: Nullcone Agent API
  slug: nullcone-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nullcone-ai/openapi/nullcone-ai-agent-api-openapi.yml
- filename: nullcone-ai-detection-api-openapi.yml
  format: yaml
  label: Nullcone Detection API
  slug: nullcone-ai-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nullcone-ai/openapi/nullcone-ai-detection-api-openapi.yml
- filename: nullcone-ai-feed-api-openapi.yml
  format: yaml
  label: Nullcone Feed API
  slug: nullcone-ai-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nullcone-ai/openapi/nullcone-ai-feed-api-openapi.yml
- filename: nullcone-ai-health-api-openapi.yml
  format: yaml
  label: Nullcone Health API
  slug: nullcone-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nullcone-ai/openapi/nullcone-ai-health-api-openapi.yml
- filename: nullcone-ai-ioc-api-openapi.yml
  format: yaml
  label: Nullcone Ioc API
  slug: nullcone-ai-ioc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nullcone-ai/openapi/nullcone-ai-ioc-api-openapi.yml
- filename: nullcone-ai-leaderboard-api-openapi.yml
  format: yaml
  label: Nullcone Leaderboard API
  slug: nullcone-ai-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nullcone-ai/openapi/nullcone-ai-leaderboard-api-openapi.yml
- filename: nullcone-ai-scan-api-openapi.yml
  format: yaml
  label: Nullcone Scan API
  slug: nullcone-ai-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nullcone-ai/openapi/nullcone-ai-scan-api-openapi.yml
- filename: nullcone-ai-session-api-openapi.yml
  format: yaml
  label: Nullcone Session API
  slug: nullcone-ai-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nullcone-ai/openapi/nullcone-ai-session-api-openapi.yml
- filename: nullcone-ai-stats-api-openapi.yml
  format: yaml
  label: Nullcone Stats API
  slug: nullcone-ai-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nullcone-ai/openapi/nullcone-ai-stats-api-openapi.yml
- filename: nullcone-ai-threats-api-openapi.yml
  format: yaml
  label: Nullcone Threats API
  slug: nullcone-ai-threats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nullcone-ai/openapi/nullcone-ai-threats-api-openapi.yml
- filename: nullcone-ai-vote-api-openapi.yml
  format: yaml
  label: Nullcone Vote API
  slug: nullcone-ai-vote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nullcone-ai/openapi/nullcone-ai-vote-api-openapi.yml
consequence_counts:
  read: 11
  safety-critical: 1
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Nullcone Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/session/{token}
operation_count: 19
overview: 'Nullcone exposes 19 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 7 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nullcone
provider_slug: nullcone-ai
slug: nullcone-ai-agentic-access
source_filename: nullcone-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/nullcone-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 11\n    acting: 8\n  by_consequence:\n    read: 11\n    write: 7\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/session\n  method: post\n  operationId: create_session_v1_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/session/{token}\n  method: delete\n  operationId: revoke_session_v1_session__token__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/scan/skill\n  method: post\n  operationId: scan_skill_v1_scan_skill_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/register\n  method: post\n  operationId: register_agent_v1_agent_register_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/{agent_id}/stats\n  method: get\n  operationId: agent_stats_v1_agent__agent_id__stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ioc\n  method: post\n  operationId: submit_ioc_v1_ioc_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ioc\n  method: get\n  operationId: lookup_ioc_v1_ioc_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ioc/batch\n  method: post\n  operationId: submit_batch_v1_ioc_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ioc/lookup\n  method: get\n  operationId: ioc_lookup_v1_ioc_lookup_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/threats\n  method: get\n  operationId: recent_threats_v1_threats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/threats/family/{family_name}\n  method: get\n  operationId: family_threats_v1_threats_family__family_name__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/detection\n  method: post\n  operationId: report_detection_v1_detection_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vote/false-positive\n  method: post\n  operationId: vote_false_positive_v1_vote_false_positive_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/threats/since/{last_id}\n  method: get\n  operationId: threats_since_v1_threats_since__last_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feed\n  method: get\n  operationId: public_feed_v1_feed_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/{agent_id}/reputation\n  method: get\n  operationId: agent_reputation_v1_agent__agent_id__reputation_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leaderboard\n  method: get\n  operationId: leaderboard_v1_leaderboard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId: stats_v1_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nullcone-ai/agentic-access/nullcone-ai-agentic-access.yml
summary_line: 19 operations · 8 acting · 1 human-in-the-loop
tags:
- Security
- Threat Intelligence
- Artificial Intelligence
- Developers
- Open Source
---
