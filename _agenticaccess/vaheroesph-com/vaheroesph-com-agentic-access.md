---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: vaheroesph-com-applications-api-openapi.yml
  format: yaml
  label: VA Heroes PH Applications API
  slug: vaheroesph-com-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaheroesph-com/openapi/vaheroesph-com-applications-api-openapi.yml
- filename: vaheroesph-com-community-api-openapi.yml
  format: yaml
  label: VA Heroes PH Community API
  slug: vaheroesph-com-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaheroesph-com/openapi/vaheroesph-com-community-api-openapi.yml
- filename: vaheroesph-com-contact-api-openapi.yml
  format: yaml
  label: VA Heroes PH Contact API
  slug: vaheroesph-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaheroesph-com/openapi/vaheroesph-com-contact-api-openapi.yml
- filename: vaheroesph-com-faqs-api-openapi.yml
  format: yaml
  label: VA Heroes PH FAQs API
  slug: vaheroesph-com-faqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaheroesph-com/openapi/vaheroesph-com-faqs-api-openapi.yml
- filename: vaheroesph-com-hero-paths-api-openapi.yml
  format: yaml
  label: VA Heroes PH Hero Paths API
  slug: vaheroesph-com-hero-paths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaheroesph-com/openapi/vaheroesph-com-hero-paths-api-openapi.yml
- filename: vaheroesph-com-system-api-openapi.yml
  format: yaml
  label: VA Heroes PH System API
  slug: vaheroesph-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaheroesph-com/openapi/vaheroesph-com-system-api-openapi.yml
consequence_counts:
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: VA Heroes PH Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'VA Heroes PH exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VA Heroes PH
provider_slug: vaheroesph-com
slug: vaheroesph-com-agentic-access
source_filename: vaheroesph-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/vaheroesph-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 9\n    acting: 2\n  by_consequence:\n    read: 9\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/v1/hero-paths\n  method: get\n  operationId: getHeroPaths\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/hero-paths/{slug}\n  method: get\n  operationId: getHeroPath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/hero-stories\n\
  \  method: get\n  operationId: getHeroStories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/impact-stats\n  method: get\n  operationId: getImpactStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/organization\n  method: get\n  operationId: getOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/openapi\n  method: get\n  operationId: getOpenApiSpec\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/faqs\n  method: get\n  operationId: searchFaqs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/applications\n  method: post\n  operationId: submitApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/contact\n  method: post\n  operationId: submitContactRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /api/public/v1/schemas\n  method: get\n  operationId: getJsonSchemas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vaheroesph-com/agentic-access/vaheroesph-com-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Company
- Virtual Assistant
- Training
- Philippines
- Remote Work
---
