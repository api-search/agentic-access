---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 7
api_specs:
- filename: frontsail-app-describe-api-openapi.yml
  format: yaml
  label: FrontSail Describe API
  slug: frontsail-app-describe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frontsail-app/openapi/frontsail-app-describe-api-openapi.yml
- filename: frontsail-app-describe-doc-api-openapi.yml
  format: yaml
  label: FrontSail Describe Doc API
  slug: frontsail-app-describe-doc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frontsail-app/openapi/frontsail-app-describe-doc-api-openapi.yml
- filename: frontsail-app-describe-pdf-api-openapi.yml
  format: yaml
  label: FrontSail Describe Pdf API
  slug: frontsail-app-describe-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frontsail-app/openapi/frontsail-app-describe-pdf-api-openapi.yml
- filename: frontsail-app-health-api-openapi.yml
  format: yaml
  label: FrontSail Health API
  slug: frontsail-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frontsail-app/openapi/frontsail-app-health-api-openapi.yml
- filename: frontsail-app-render-api-openapi.yml
  format: yaml
  label: FrontSail Render API
  slug: frontsail-app-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frontsail-app/openapi/frontsail-app-render-api-openapi.yml
- filename: frontsail-app-render-doc-api-openapi.yml
  format: yaml
  label: FrontSail Render Doc API
  slug: frontsail-app-render-doc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frontsail-app/openapi/frontsail-app-render-doc-api-openapi.yml
- filename: frontsail-app-render-pdf-api-openapi.yml
  format: yaml
  label: FrontSail Render Pdf API
  slug: frontsail-app-render-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frontsail-app/openapi/frontsail-app-render-pdf-api-openapi.yml
consequence_counts:
  read: 7
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FrontSail Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'FrontSail exposes 13 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FrontSail
provider_slug: frontsail-app
slug: frontsail-app-agentic-access
source_filename: frontsail-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-08'\nmethod: generated\nsource: openapi/aspicio-api-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 7\n    acting: 6\n  by_consequence:\n    read: 7\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /describe\n  method: get\n  operationId: describeDxf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /describe\n  method: post\n  operationId: describeDxfUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /render\n  method: get\n  operationId: renderDxf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /render\n  method: post\n  operationId: renderDxfUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /describe-pdf\n  method: get\n  operationId: describePdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /describe-pdf\n  method: post\n  operationId: describePdfUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /render-pdf\n  method: get\n  operationId: renderPdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /render-pdf\n  method: post\n  operationId: renderPdfUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /describe-doc\n  method: get\n  operationId: describeDoc\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /describe-doc\n  method: post\n  operationId: describeDocUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /render-doc\n  method: get\n  operationId: renderDoc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /render-doc\n  method: post\n  operationId: renderDocUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/frontsail-app/agentic-access/frontsail-app-agentic-access.yml
summary_line: 13 operations · 6 acting
tags:
- Front Sail
- Artificial Intelligence
- Application
- Sites
- Waterloo
---
