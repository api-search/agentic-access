---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 14
api_specs:
- filename: ostrov-center-access-md-api-openapi.yml
  format: yaml
  label: Ретритный центр «Остров» Access.md API
  slug: ostrov-center-access-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrov-center/openapi/ostrov-center-access-md-api-openapi.yml
- filename: ostrov-center-applications-api-openapi.yml
  format: yaml
  label: Ретритный центр «Остров» Applications API
  slug: ostrov-center-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrov-center/openapi/ostrov-center-applications-api-openapi.yml
- filename: ostrov-center-calendar-api-openapi.yml
  format: yaml
  label: Ретритный центр «Остров» Calendar API
  slug: ostrov-center-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrov-center/openapi/ostrov-center-calendar-api-openapi.yml
- filename: ostrov-center-catalog-api-openapi.yml
  format: yaml
  label: Ретритный центр «Остров» Catalog API
  slug: ostrov-center-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrov-center/openapi/ostrov-center-catalog-api-openapi.yml
- filename: ostrov-center-center-api-openapi.yml
  format: yaml
  label: Ретритный центр «Остров» Center API
  slug: ostrov-center-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrov-center/openapi/ostrov-center-center-api-openapi.yml
- filename: ostrov-center-estimates-api-openapi.yml
  format: yaml
  label: Ретритный центр «Остров» Estimates API
  slug: ostrov-center-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrov-center/openapi/ostrov-center-estimates-api-openapi.yml
- filename: ostrov-center-events-api-openapi.yml
  format: yaml
  label: Ретритный центр «Остров» Events API
  slug: ostrov-center-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrov-center/openapi/ostrov-center-events-api-openapi.yml
- filename: ostrov-center-examples-api-openapi.yml
  format: yaml
  label: Ретритный центр «Остров» Examples API
  slug: ostrov-center-examples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrov-center/openapi/ostrov-center-examples-api-openapi.yml
- filename: ostrov-center-objects-api-openapi.yml
  format: yaml
  label: Ретритный центр «Остров» Objects API
  slug: ostrov-center-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrov-center/openapi/ostrov-center-objects-api-openapi.yml
- filename: ostrov-center-openapi-json-api-openapi.yml
  format: yaml
  label: Ретритный центр «Остров» Openapi.json API
  slug: ostrov-center-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrov-center/openapi/ostrov-center-openapi-json-api-openapi.yml
- filename: ostrov-center-quickstart-md-api-openapi.yml
  format: yaml
  label: Ретритный центр «Остров» Quickstart.md API
  slug: ostrov-center-quickstart-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrov-center/openapi/ostrov-center-quickstart-md-api-openapi.yml
- filename: ostrov-center-quotes-api-openapi.yml
  format: yaml
  label: Ретритный центр «Остров» Quotes API
  slug: ostrov-center-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrov-center/openapi/ostrov-center-quotes-api-openapi.yml
- filename: ostrov-center-readme-md-api-openapi.yml
  format: yaml
  label: Ретритный центр «Остров» Readme.md API
  slug: ostrov-center-readme-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrov-center/openapi/ostrov-center-readme-md-api-openapi.yml
- filename: ostrov-center-sessions-api-openapi.yml
  format: yaml
  label: Ретритный центр «Остров» Sessions API
  slug: ostrov-center-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrov-center/openapi/ostrov-center-sessions-api-openapi.yml
- filename: ostrov-center-skill-md-api-openapi.yml
  format: yaml
  label: Ретритный центр «Остров» Skill.md API
  slug: ostrov-center-skill-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrov-center/openapi/ostrov-center-skill-md-api-openapi.yml
- filename: ostrov-center-suggestions-api-openapi.yml
  format: yaml
  label: Ретритный центр «Остров» Suggestions API
  slug: ostrov-center-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrov-center/openapi/ostrov-center-suggestions-api-openapi.yml
consequence_counts:
  read: 14
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Ретритный центр «Остров» Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /sessions/revoke
operation_count: 20
overview: 'Ретритный центр «Остров» exposes 20 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 5 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ретритный центр «Остров»
provider_slug: ostrov-center
slug: ostrov-center-agentic-access
source_filename: ostrov-center-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/ostrov-center-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 14\n    acting: 6\n  by_consequence:\n    read: 14\n    write: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /center\n  method: get\n  operationId: get_center\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog\n  method: get\n  operationId: get_catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /objects\n  method: get\n\
  \  operationId: get_objects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calendar\n  method: get\n  operationId: get_calendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: get_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /examples\n  method: get\n  operationId: examples\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /skill.md\n  method: get\n  operationId: get_skill_document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quickstart.md\n  method: get\n  operationId: get_quickstart_document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /access.md\n  method: get\n  operationId: get_access_document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readme.md\n  method: get\n  operationId: get_readme_document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes\n  method: post\n  operationId: calculate_quote\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /suggestions\n  method: post\n  operationId: suggest_group\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions\n  method: post\n  operationId: open_session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions/revoke\n  method: post\n  operationId: revoke_session\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n   \
  \   exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /estimates\n  method: post\n  operationId: save_estimate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /estimates/{estimateId}\n  method: get\n  operationId: get_estimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /estimates/{estimateId}/edit\n  method: post\n  operationId: edit_estimate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /estimates/{estimateId}/applications\n  method: post\n  operationId: submit_application\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{applicationId}\n  method: get\n  operationId: get_application\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ostrov-center/agentic-access/ostrov-center-agentic-access.yml
summary_line: 20 operations · 6 acting · 1 human-in-the-loop
tags:
- Retreat
- Yoga
- Wellness
- Russia
- Karjala
---
