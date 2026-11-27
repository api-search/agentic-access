---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: foundationscounselingllc-com-availability-api-openapi.yml
  format: yaml
  label: Foundations Counseling LLC Availability API
  slug: foundationscounselingllc-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundationscounselingllc-com/openapi/foundationscounselingllc-com-availability-api-openapi.yml
- filename: foundationscounselingllc-com-counselors-api-openapi.yml
  format: yaml
  label: Foundations Counseling LLC Counselors API
  slug: foundationscounselingllc-com-counselors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundationscounselingllc-com/openapi/foundationscounselingllc-com-counselors-api-openapi.yml
- filename: foundationscounselingllc-com-fees-api-openapi.yml
  format: yaml
  label: Foundations Counseling LLC Fees API
  slug: foundationscounselingllc-com-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundationscounselingllc-com/openapi/foundationscounselingllc-com-fees-api-openapi.yml
- filename: foundationscounselingllc-com-how-to-start-api-openapi.yml
  format: yaml
  label: Foundations Counseling LLC How To Start API
  slug: foundationscounselingllc-com-how-to-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundationscounselingllc-com/openapi/foundationscounselingllc-com-how-to-start-api-openapi.yml
- filename: foundationscounselingllc-com-library-api-openapi.yml
  format: yaml
  label: Foundations Counseling LLC Library API
  slug: foundationscounselingllc-com-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundationscounselingllc-com/openapi/foundationscounselingllc-com-library-api-openapi.yml
- filename: foundationscounselingllc-com-locations-api-openapi.yml
  format: yaml
  label: Foundations Counseling LLC Locations API
  slug: foundationscounselingllc-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundationscounselingllc-com/openapi/foundationscounselingllc-com-locations-api-openapi.yml
- filename: foundationscounselingllc-com-practice-api-openapi.yml
  format: yaml
  label: Foundations Counseling LLC Practice API
  slug: foundationscounselingllc-com-practice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundationscounselingllc-com/openapi/foundationscounselingllc-com-practice-api-openapi.yml
- filename: foundationscounselingllc-com-services-api-openapi.yml
  format: yaml
  label: Foundations Counseling LLC Services API
  slug: foundationscounselingllc-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundationscounselingllc-com/openapi/foundationscounselingllc-com-services-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Foundations Counseling LLC Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Foundations Counseling LLC exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Foundations Counseling LLC
provider_slug: foundationscounselingllc-com
slug: foundationscounselingllc-com-agentic-access
source_filename: foundationscounselingllc-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-08'\nmethod: generated\nsource: openapi/foundationscounselingllc-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /practice\n  method: get\n  operationId: getPracticeInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /counselors\n  method: get\n  operationId: findCounselors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /counselors/{id}\n  method: get\n  operationId:\
  \ getCounselor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /services\n  method: get\n  operationId: listServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /services/{id}\n  method: get\n  operationId: getService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /locations\n  method: get\n  operationId: getLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fees\n  method: get\n  operationId: getFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /how-to-start\n  method: get\n  operationId: howToStart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /availability\n  method: get\n  operationId: checkAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library\n  method: get\n  operationId: searchLibrary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/foundationscounselingllc-com/agentic-access/foundationscounselingllc-com-agentic-access.yml
summary_line: 10 operations
tags:
- Counseling
- Mental Health
- Therapy
- Colorado
- Healthcare
---
