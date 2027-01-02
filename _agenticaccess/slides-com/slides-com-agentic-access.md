---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 10
api_specs:
- filename: slides-com-account-api-openapi.yml
  format: yaml
  label: Slides Account API
  slug: slides-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-account-api-openapi.yml
- filename: slides-com-browse-decks-api-openapi.yml
  format: yaml
  label: Slides Browse decks API
  slug: slides-com-browse-decks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-browse-decks-api-openapi.yml
- filename: slides-com-exports-api-openapi.yml
  format: yaml
  label: Slides Exports API
  slug: slides-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-exports-api-openapi.yml
- filename: slides-com-manage-decks-api-openapi.yml
  format: yaml
  label: Slides Manage decks API
  slug: slides-com-manage-decks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-manage-decks-api-openapi.yml
- filename: slides-com-sharing-api-openapi.yml
  format: yaml
  label: Slides Sharing API
  slug: slides-com-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-sharing-api-openapi.yml
- filename: slides-com-slides-api-openapi.yml
  format: yaml
  label: Slides Slides API
  slug: slides-com-slides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-slides-api-openapi.yml
- filename: slides-com-team-api-openapi.yml
  format: yaml
  label: Slides Team API
  slug: slides-com-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-team-api-openapi.yml
consequence_counts:
  read: 10
  safety-critical: 1
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Slides Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/decks/{deck_id}/share/{id}
operation_count: 21
overview: 'Slides exposes 21 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 10 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Slides
provider_slug: slides-com
slug: slides-com-agentic-access
source_filename: slides-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/slides-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 10\n    acting: 11\n  by_consequence:\n    read: 10\n    write: 10\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/user\n  method: get\n  operationId: users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decks\n  method: get\n  operationId: list_decks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/decks\n  method: post\n  operationId: create_deck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decks/trashed\n  method: get\n  operationId: list_trashed_decks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decks/{id}\n  method: get\n  operationId: get_deck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decks/{id}\n  method: patch\n  operationId: update_deck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decks/{id}/trash\n  method: post\n  operationId: trash_deck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decks/{id}/recover\n  method: post\n  operationId: recover_deck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decks/{deck_id}/slides\n\
  \  method: get\n  operationId: list_slides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decks/{deck_id}/slides\n  method: post\n  operationId: add_slide\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decks/{deck_id}/slides\n  method: delete\n  operationId: remove_slides\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decks/{deck_id}/slides/{slide_id}\n\
  \  method: get\n  operationId: get_slide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decks/{deck_id}/slides/{slide_id}\n  method: patch\n  operationId: update_slide\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decks/{deck_id}/slides/move\n  method: patch\n  operationId: move_slides\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/decks/{deck_id}/share\n  method: get\n  operationId: list_deck_shares\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decks/{deck_id}/share\n  method: post\n  operationId: create_deck_share\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decks/{deck_id}/share/{id}\n  method: delete\n  operationId: revoke_deck_share\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n\
  \      human-in-the-loop: required\n    audit: required\n- path: /v1/decks/{deck_id}/exports\n  method: post\n  operationId: create_deck_export\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decks/{deck_id}/exports/{id}\n  method: get\n  operationId: get_deck_export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/team/decks\n  method: get\n  operationId: list_team_decks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/team/decks/{id}\n  method: get\n  operationId:\
  \ get_team_deck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/slides-com/agentic-access/slides-com-agentic-access.yml
summary_line: 21 operations · 11 acting · 1 human-in-the-loop
tags:
- Presentation
- Collaboration
- Artificial Intelligence
- Software-as-a-Service
- Slides
---
