---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 7
api_specs:
- filename: rirlift-com-exercises-api-openapi.yml
  format: yaml
  label: RIRLift Exercises API
  slug: rirlift-com-exercises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-exercises-api-openapi.yml
- filename: rirlift-com-program-drafts-api-openapi.yml
  format: yaml
  label: RIRLift Program Drafts API
  slug: rirlift-com-program-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-program-drafts-api-openapi.yml
- filename: rirlift-com-program-format-api-openapi.yml
  format: yaml
  label: RIRLift Program Format API
  slug: rirlift-com-program-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-program-format-api-openapi.yml
- filename: rirlift-com-rir-accuracy-api-openapi.yml
  format: yaml
  label: RIRLift Rir Accuracy API
  slug: rirlift-com-rir-accuracy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-rir-accuracy-api-openapi.yml
- filename: rirlift-com-training-api-openapi.yml
  format: yaml
  label: RIRLift Training API
  slug: rirlift-com-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-training-api-openapi.yml
- filename: rirlift-com-volume-recovery-api-openapi.yml
  format: yaml
  label: RIRLift Volume Recovery API
  slug: rirlift-com-volume-recovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-volume-recovery-api-openapi.yml
- filename: rirlift-com-workouts-api-openapi.yml
  format: yaml
  label: RIRLift Workouts API
  slug: rirlift-com-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-workouts-api-openapi.yml
consequence_counts:
  physical: 1
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RIRLift Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/program-drafts
operation_count: 8
overview: 'RIRLift exposes 8 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RIRLift
provider_slug: rirlift-com
slug: rirlift-com-agentic-access
source_filename: rirlift-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rirlift-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 7\n    acting: 1\n  by_consequence:\n    read: 7\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/training/overview\n  method: get\n  operationId: getTrainingOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - rirlift.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workouts/recent\n  method: get\n  operationId: getRecentWorkouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - rirlift.read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exercises\n  method: get\n  operationId: getExercises\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - rirlift.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exercises/{exercise}/progress\n  method: get\n  operationId: getExerciseProgress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - rirlift.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/volume-recovery\n  method: get\n  operationId: getVolumeAndRecovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - rirlift.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rir-accuracy\n  method: get\n  operationId: getRIRAccuracy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n\
  \    - rirlift.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/program-format\n  method: get\n  operationId: getProgramFormat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - rirlift.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/program-drafts\n  method: post\n  operationId: stageProgramDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - rirlift.read\n    - rirlift.write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/rirlift-com/agentic-access/rirlift-com-agentic-access.yml
summary_line: 8 operations · 1 acting
tags:
- Workout Tracker
- Weightlifting
---
