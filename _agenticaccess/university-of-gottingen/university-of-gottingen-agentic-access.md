---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: university-of-gottingen-iiif-image-api-openapi.yml
  format: yaml
  label: University of Göttingen IIIF Image API
  slug: university-of-gottingen-iiif-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-gottingen/openapi/university-of-gottingen-iiif-image-api-openapi.yml
- filename: university-of-gottingen-iiif-presentation-api-openapi.yml
  format: yaml
  label: University of Göttingen IIIF Presentation API
  slug: university-of-gottingen-iiif-presentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-gottingen/openapi/university-of-gottingen-iiif-presentation-api-openapi.yml
- filename: university-of-gottingen-oai-pmh-api-openapi.yml
  format: yaml
  label: University of Göttingen oai pmh API
  slug: university-of-gottingen-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-gottingen/openapi/university-of-gottingen-oai-pmh-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: University of Göttingen Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'University of Göttingen exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: University of Göttingen
provider_slug: university-of-gottingen
slug: university-of-gottingen-agentic-access
source_filename: university-of-gottingen-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: generated\nsource: openapi/university-of-gottingen-iiif-image-api-openapi.yml, openapi/university-of-gottingen-iiif-presentation-api-openapi.yml,\n  openapi/university-of-gottingen-oai-pmh-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /iiif/image/{identifier}/info.json\n  method: get\n  operationId: iiifImageInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /iiif/image/{identifier}/{region}/{size}/{rotation}/{quality}.{format}\n  method: get\n  operationId: iiifImageRequest\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /iiif/presentation/{recordId}/manifest\n  method: get\n  operationId: iiifPresentationManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oai/request\n  method: get\n  operationId: edissOaiRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oai2/\n  method: get\n  operationId: oaiRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/university-of-gottingen/agentic-access/university-of-gottingen-agentic-access.yml
summary_line: 5 operations
tags:
- University
- Higher Education
- Education
- Germany
- German U15
- Public Research University
- Research Data
- Digital Library
- IIIF
- OAI-PMH
- Identity Federation
- Research Repository
---
