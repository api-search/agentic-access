---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 4
api_specs:
- filename: unmarkdown-com-convert-api-openapi.yml
  format: yaml
  label: Unmarkdown Convert API
  slug: unmarkdown-com-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmarkdown-com/openapi/unmarkdown-com-convert-api-openapi.yml
- filename: unmarkdown-com-demo-api-openapi.yml
  format: yaml
  label: Unmarkdown Demo API
  slug: unmarkdown-com-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmarkdown-com/openapi/unmarkdown-com-demo-api-openapi.yml
- filename: unmarkdown-com-documents-api-openapi.yml
  format: yaml
  label: Unmarkdown Documents API
  slug: unmarkdown-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmarkdown-com/openapi/unmarkdown-com-documents-api-openapi.yml
- filename: unmarkdown-com-templates-api-openapi.yml
  format: yaml
  label: Unmarkdown Templates API
  slug: unmarkdown-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmarkdown-com/openapi/unmarkdown-com-templates-api-openapi.yml
- filename: unmarkdown-com-usage-api-openapi.yml
  format: yaml
  label: Unmarkdown Usage API
  slug: unmarkdown-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmarkdown-com/openapi/unmarkdown-com-usage-api-openapi.yml
consequence_counts:
  read: 4
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Unmarkdown Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Unmarkdown exposes 13 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Unmarkdown
provider_slug: unmarkdown-com
slug: unmarkdown-com-agentic-access
source_filename: unmarkdown-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/unmarkdown-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 9\n    connected: 4\n  by_consequence:\n    write: 9\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /convert\n  method: post\n  operationId: convertMarkdown\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents\n  method: post\n  operationId: createDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents\n  method: get\n  operationId: listDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{id}\n  method: get\n  operationId: getDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{id}\n  method: patch\n  operationId: updateDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/{id}\n  method: delete\n  operationId: deleteDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/{id}/publish\n  method: post\n  operationId: publishDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/{id}/publish\n  method: delete\n  operationId: unpublishDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/publish\n  method: post\n  operationId: createAndPublishDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /demo/publish\n  method: post\n  operationId: demoPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /demo/claim\n  method: post\n  operationId: claimDemoDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/unmarkdown-com/agentic-access/unmarkdown-com-agentic-access.yml
summary_line: 13 operations · 9 acting
tags:
- Markdown
- Publishing
- Templates
- Developers
- Document Formatting
- Destination
---
