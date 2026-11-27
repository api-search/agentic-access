---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 13
api_specs:
- filename: genmb-com-6f1c2a9e4b7d40e3a5c8f2b19d0e7a64-txt-api-openapi.yml
  format: yaml
  label: GenMB 6f1c2a9e4b7d40e3a5c8f2b19d0e7a64.txt API
  slug: genmb-com-6f1c2a9e4b7d40e3a5c8f2b19d0e7a64-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmb-com/openapi/genmb-com-6f1c2a9e4b7d40e3a5c8f2b19d0e7a64-txt-api-openapi.yml
- filename: genmb-com-default-api-openapi.yml
  format: yaml
  label: GenMB Com Default API
  slug: genmb-com-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmb-com/openapi/genmb-com-default-api-openapi.yml
- filename: genmb-com-genmb-deploy-service-api-openapi.yml
  format: yaml
  label: GenMB GenMB Deploy Service API
  slug: genmb-com-genmb-deploy-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmb-com/openapi/genmb-com-genmb-deploy-service-api-openapi.yml
- filename: genmb-com-health-api-openapi.yml
  format: yaml
  label: GenMB Health API
  slug: genmb-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmb-com/openapi/genmb-com-health-api-openapi.yml
- filename: genmb-com-llms-full-txt-api-openapi.yml
  format: yaml
  label: GenMB Llms Full.txt API
  slug: genmb-com-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmb-com/openapi/genmb-com-llms-full-txt-api-openapi.yml
- filename: genmb-com-llms-txt-api-openapi.yml
  format: yaml
  label: GenMB Llms.txt API
  slug: genmb-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmb-com/openapi/genmb-com-llms-txt-api-openapi.yml
- filename: genmb-com-robots-txt-api-openapi.yml
  format: yaml
  label: GenMB Robots.txt API
  slug: genmb-com-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmb-com/openapi/genmb-com-robots-txt-api-openapi.yml
- filename: genmb-com-sitemap-xml-api-openapi.yml
  format: yaml
  label: GenMB Sitemap.xml API
  slug: genmb-com-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmb-com/openapi/genmb-com-sitemap-xml-api-openapi.yml
consequence_counts:
  physical: 8
  read: 13
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GenMB Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /{path}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /{path}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /{path}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /{path}
operation_count: 22
overview: 'GenMB exposes 22 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 1 write, and 8 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GenMB
provider_slug: genmb-com
slug: genmb-com-agentic-access
source_filename: genmb-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/genmb-com-6f1c2a9e4b7d40e3a5c8f2b19d0e7a64-txt-api-openapi.yml, openapi/genmb-com-default-api-openapi.yml,\n  openapi/genmb-com-genmb-deploy-service-api-openapi.yml, openapi/genmb-com-health-api-openapi.yml,\n  openapi/genmb-com-llms-full-txt-api-openapi.yml, openapi/genmb-com-llms-txt-api-openapi.yml,\n  openapi/genmb-com-robots-txt-api-openapi.yml, openapi/genmb-com-sitemap-xml-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 13\n    acting: 9\n  by_consequence:\n    read: 13\n    write: 1\n    physical: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /6f1c2a9e4b7d40e3a5c8f2b19d0e7a64.txt\n  method: get\n  operationId:\
  \ serve_indexnow_key_6f1c2a9e4b7d40e3a5c8f2b19d0e7a64_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /_/cache/clear\n  method: get\n  operationId: clear_cache___cache_clear_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /_/cache/invalidate\n  method: post\n  operationId: invalidate_cache___cache_invalidate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: delete\n  operationId: serve_app__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: getRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: post\n  operationId: postRoot\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: put\n  operationId: putRoot\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n    \
  \  exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: options\n  operationId: optionsRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: head\n  operationId: headRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: patch\n  operationId: patchRoot\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{path}\n  method: delete\n\
  \  operationId: serve_app__path__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{path}\n  method: get\n  operationId: getByPath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{path}\n  method: post\n  operationId: postByPath\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{path}\n  method: put\n\
  \  operationId: putByPath\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{path}\n  method: options\n  operationId: optionsByPath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{path}\n  method: head\n  operationId: headByPath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{path}\n  method: patch\n  operationId: patchByPath\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: serve_llms_full_txt_llms_full_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: serve_llms_txt_llms_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /robots.txt\n  method: get\n  operationId: serve_robots_robots_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n  method: get\n  operationId: serve_sitemap_sitemap_xml_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/genmb-com/agentic-access/genmb-com-agentic-access.yml
summary_line: 22 operations · 9 acting
tags:
- Company
- Technology
- Development
- Placeholder
---
