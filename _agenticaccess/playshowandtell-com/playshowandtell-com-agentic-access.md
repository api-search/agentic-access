---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 1
api_specs:
- filename: playshowandtell-com-challenge-api-openapi.yml
  format: yaml
  label: Show & Tell Challenge API
  slug: playshowandtell-com-challenge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playshowandtell-com/openapi/playshowandtell-com-challenge-api-openapi.yml
- filename: playshowandtell-com-foul-api-openapi.yml
  format: yaml
  label: Show & Tell Foul API
  slug: playshowandtell-com-foul-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playshowandtell-com/openapi/playshowandtell-com-foul-api-openapi.yml
- filename: playshowandtell-com-guess-api-openapi.yml
  format: yaml
  label: Show & Tell Guess API
  slug: playshowandtell-com-guess-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playshowandtell-com/openapi/playshowandtell-com-guess-api-openapi.yml
- filename: playshowandtell-com-lifeline-api-openapi.yml
  format: yaml
  label: Show & Tell Lifeline API
  slug: playshowandtell-com-lifeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playshowandtell-com/openapi/playshowandtell-com-lifeline-api-openapi.yml
- filename: playshowandtell-com-start-api-openapi.yml
  format: yaml
  label: Show & Tell Start API
  slug: playshowandtell-com-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playshowandtell-com/openapi/playshowandtell-com-start-api-openapi.yml
- filename: playshowandtell-com-status-api-openapi.yml
  format: yaml
  label: Show & Tell Status API
  slug: playshowandtell-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playshowandtell-com/openapi/playshowandtell-com-status-api-openapi.yml
consequence_counts:
  read: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Show & Tell Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Show & Tell exposes 6 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Show & Tell
provider_slug: playshowandtell-com
slug: playshowandtell-com-agentic-access
source_filename: playshowandtell-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/playshowandtell-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 5\n    connected: 1\n  by_consequence:\n    write: 5\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/start\n  method: post\n  operationId: startRound\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/challenge\n  method: post\n  operationId: startChallenge\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/guess\n  method: post\n  operationId: submitGuess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/foul\n  method: post\n  operationId: callFoul\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lifeline\n  method: post\n  operationId: useLifeline\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/playshowandtell-com/agentic-access/playshowandtell-com-agentic-access.yml
summary_line: 6 operations · 5 acting
tags:
- Photo Game
- AI Interaction
- Social Gaming
- Daily Challenges
- Community
---
