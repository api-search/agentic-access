---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 8
api_specs:
- filename: fanaura-com-careers-api-openapi.yml
  format: yaml
  label: Fanaura Careers API
  slug: fanaura-com-careers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanaura-com/openapi/fanaura-com-careers-api-openapi.yml
- filename: fanaura-com-demo-api-openapi.yml
  format: yaml
  label: Fanaura Demo API
  slug: fanaura-com-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanaura-com/openapi/fanaura-com-demo-api-openapi.yml
- filename: fanaura-com-legal-api-openapi.yml
  format: yaml
  label: Fanaura Legal API
  slug: fanaura-com-legal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanaura-com/openapi/fanaura-com-legal-api-openapi.yml
- filename: fanaura-com-llms-full-txt-api-openapi.yml
  format: yaml
  label: Fanaura Llms Full.txt API
  slug: fanaura-com-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanaura-com/openapi/fanaura-com-llms-full-txt-api-openapi.yml
- filename: fanaura-com-llms-txt-api-openapi.yml
  format: yaml
  label: Fanaura Llms.txt API
  slug: fanaura-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanaura-com/openapi/fanaura-com-llms-txt-api-openapi.yml
- filename: fanaura-com-mcp-api-openapi.yml
  format: yaml
  label: Fanaura MCP API
  slug: fanaura-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanaura-com/openapi/fanaura-com-mcp-api-openapi.yml
- filename: fanaura-com-openapi-json-api-openapi.yml
  format: yaml
  label: Fanaura Openapi.json API
  slug: fanaura-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanaura-com/openapi/fanaura-com-openapi-json-api-openapi.yml
- filename: fanaura-com-privacy-policy-txt-api-openapi.yml
  format: yaml
  label: Fanaura Privacy Policy.txt API
  slug: fanaura-com-privacy-policy-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanaura-com/openapi/fanaura-com-privacy-policy-txt-api-openapi.yml
- filename: fanaura-com-revalidate-api-openapi.yml
  format: yaml
  label: Fanaura Revalidate API
  slug: fanaura-com-revalidate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanaura-com/openapi/fanaura-com-revalidate-api-openapi.yml
- filename: fanaura-com-sitemap-xml-api-openapi.yml
  format: yaml
  label: Fanaura Sitemap.xml API
  slug: fanaura-com-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanaura-com/openapi/fanaura-com-sitemap-xml-api-openapi.yml
- filename: fanaura-com-well-known-api-openapi.yml
  format: yaml
  label: Fanaura .well Known API
  slug: fanaura-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanaura-com/openapi/fanaura-com-well-known-api-openapi.yml
consequence_counts:
  read: 8
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fanaura Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Fanaura exposes 12 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fanaura
provider_slug: fanaura-com
slug: fanaura-com-agentic-access
source_filename: fanaura-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/fanaura-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 8\n    acting: 4\n  by_consequence:\n    read: 8\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: getLlmsFullTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n  method: get\n  operationId:\
  \ getSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /privacy-policy.txt\n  method: get\n  operationId: getPrivacyPolicyText\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: getProtectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/legal/terms\n  method: get\n  operationId: getTermsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/legal/privacy\n  method: get\n  operationId: getPrivacyJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/demo\n  method: post\n  operationId: submitDemoRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/careers\n  method: post\n  operationId: submitCareersApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/revalidate\n\
  \  method: post\n  operationId: revalidateContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: callFanauraMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - audience:read\n    - journeys:read\n    - journeys:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fanaura-com/agentic-access/fanaura-com-agentic-access.yml
summary_line: 12 operations · 4 acting
tags:
- Instagram DM automation
- Music marketing
- Release marketing
- Business marketing
---
