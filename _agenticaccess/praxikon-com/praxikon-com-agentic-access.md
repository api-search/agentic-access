---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 19
api_specs:
- filename: praxikon-com-assessment-api-openapi.yml
  format: yaml
  label: Praxikon Assessment API
  slug: praxikon-com-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-assessment-api-openapi.yml
- filename: praxikon-com-changes-api-openapi.yml
  format: yaml
  label: Praxikon Changes API
  slug: praxikon-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-changes-api-openapi.yml
- filename: praxikon-com-corrections-api-openapi.yml
  format: yaml
  label: Praxikon Corrections API
  slug: praxikon-com-corrections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-corrections-api-openapi.yml
- filename: praxikon-com-dataset-api-openapi.yml
  format: yaml
  label: Praxikon Dataset API
  slug: praxikon-com-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-dataset-api-openapi.yml
- filename: praxikon-com-diff-api-openapi.yml
  format: yaml
  label: Praxikon Diff API
  slug: praxikon-com-diff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-diff-api-openapi.yml
- filename: praxikon-com-enforcement-api-openapi.yml
  format: yaml
  label: Praxikon Enforcement API
  slug: praxikon-com-enforcement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-enforcement-api-openapi.yml
- filename: praxikon-com-entities-api-openapi.yml
  format: yaml
  label: Praxikon Entities API
  slug: praxikon-com-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-entities-api-openapi.yml
- filename: praxikon-com-impact-api-openapi.yml
  format: yaml
  label: Praxikon Impact API
  slug: praxikon-com-impact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-impact-api-openapi.yml
- filename: praxikon-com-manifest-api-openapi.yml
  format: yaml
  label: Praxikon Manifest API
  slug: praxikon-com-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-manifest-api-openapi.yml
- filename: praxikon-com-obligations-api-openapi.yml
  format: yaml
  label: Praxikon Obligations API
  slug: praxikon-com-obligations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-obligations-api-openapi.yml
- filename: praxikon-com-search-api-openapi.yml
  format: yaml
  label: Praxikon Search API
  slug: praxikon-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxikon-com/openapi/praxikon-com-search-api-openapi.yml
consequence_counts:
  read: 19
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Praxikon Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'Praxikon exposes 22 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Praxikon
provider_slug: praxikon-com
slug: praxikon-com-agentic-access
source_filename: praxikon-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/praxikon-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 19\n    acting: 3\n  by_consequence:\n    read: 19\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/obligations\n  method: get\n  operationId: listObligations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changes\n  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entities\n  method:\
  \ get\n  operationId: listEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/answer\n  method: get\n  operationId: answerQuestion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/enforcement\n  method: get\n  operationId: listEnforcement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataset\n  method: get\n  operationId: describeDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/openapi\n  method: get\n  operationId: getOpenApiDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changelog.json\n  method: get\n  operationId: getChangelog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/corrections\n  method: get\n  operationId: listCorrections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/naleving-index\n  method: get\n  operationId: getNalevingIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/diff\n  method: get\n  operationId: diffKnowledgeLayer\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/diff\n  method: options\n  operationId: diffOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: searchGraph\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/implementation-map\n  method: post\n  operationId: buildImplementationMap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/implementation-map\n  method: options\n  operationId: implementationMapOptions\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/manifest\n  method: post\n  operationId: buildRegulatoryManifest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/manifest\n  method: options\n  operationId: manifestOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/manifest/validate\n  method: post\n  operationId: validateRegulatoryManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/manifest/validate\n\
  \  method: options\n  operationId: manifestValidationOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/impact\n  method: post\n  operationId: assessManifestImpact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/impact\n  method: options\n  operationId: impactOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/praxikon-com/agentic-access/praxikon-com-agentic-access.yml
summary_line: 22 operations · 3 acting
tags:
- Company
- Artificial Intelligence
- Privacy
- Compliance
- Consulting
- Netherlands
---
