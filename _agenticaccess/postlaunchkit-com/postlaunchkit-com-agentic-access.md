---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 6
api_specs:
- filename: postlaunchkit-com-audit-api-openapi.yml
  format: yaml
  label: PostLaunchKit Audit API
  slug: postlaunchkit-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlaunchkit-com/openapi/postlaunchkit-com-audit-api-openapi.yml
- filename: postlaunchkit-com-categories-api-openapi.yml
  format: yaml
  label: PostLaunchKit Categories API
  slug: postlaunchkit-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlaunchkit-com/openapi/postlaunchkit-com-categories-api-openapi.yml
- filename: postlaunchkit-com-launch-directories-api-openapi.yml
  format: yaml
  label: PostLaunchKit Launch Directories API
  slug: postlaunchkit-com-launch-directories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlaunchkit-com/openapi/postlaunchkit-com-launch-directories-api-openapi.yml
- filename: postlaunchkit-com-projects-api-openapi.yml
  format: yaml
  label: PostLaunchKit Projects API
  slug: postlaunchkit-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlaunchkit-com/openapi/postlaunchkit-com-projects-api-openapi.yml
- filename: postlaunchkit-com-submissions-api-openapi.yml
  format: yaml
  label: PostLaunchKit Submissions API
  slug: postlaunchkit-com-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlaunchkit-com/openapi/postlaunchkit-com-submissions-api-openapi.yml
- filename: postlaunchkit-com-submit-api-openapi.yml
  format: yaml
  label: PostLaunchKit Submit API
  slug: postlaunchkit-com-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlaunchkit-com/openapi/postlaunchkit-com-submit-api-openapi.yml
consequence_counts:
  read: 6
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PostLaunchKit Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'PostLaunchKit exposes 7 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PostLaunchKit
provider_slug: postlaunchkit-com
slug: postlaunchkit-com-agentic-access
source_filename: postlaunchkit-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/postlaunchkit-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 6\n    acting: 1\n  by_consequence:\n    read: 6\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/projects\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/submit\n  method: post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/submissions/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/launch-directories\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/audit\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/categories\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/postlaunchkit-com/agentic-access/postlaunchkit-com-agentic-access.yml
summary_line: 7 operations · 1 acting
tags:
- Directory
- Tools
- Artificial Intelligence
- Launches
- Free
---
