---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 19
api_specs:
- filename: zindex-ai-account-api-openapi.yml
  format: yaml
  label: Zindex Account API
  slug: zindex-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zindex-ai/openapi/zindex-ai-account-api-openapi.yml
- filename: zindex-ai-auth-api-openapi.yml
  format: yaml
  label: Zindex Auth API
  slug: zindex-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zindex-ai/openapi/zindex-ai-auth-api-openapi.yml
- filename: zindex-ai-diagrams-api-openapi.yml
  format: yaml
  label: Zindex Diagrams API
  slug: zindex-ai-diagrams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zindex-ai/openapi/zindex-ai-diagrams-api-openapi.yml
- filename: zindex-ai-feedback-api-openapi.yml
  format: yaml
  label: Zindex Feedback API
  slug: zindex-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zindex-ai/openapi/zindex-ai-feedback-api-openapi.yml
- filename: zindex-ai-published-diagrams-api-openapi.yml
  format: yaml
  label: Zindex Published diagrams API
  slug: zindex-ai-published-diagrams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zindex-ai/openapi/zindex-ai-published-diagrams-api-openapi.yml
- filename: zindex-ai-system-api-openapi.yml
  format: yaml
  label: Zindex System API
  slug: zindex-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zindex-ai/openapi/zindex-ai-system-api-openapi.yml
consequence_counts:
  physical: 2
  read: 19
  safety-critical: 2
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Zindex Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/auth/keys/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/diagrams/{id}/links/{linkId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/diagrams/{id}/reports/{reportId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/feedback
operation_count: 34
overview: 'Zindex exposes 34 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 11 write, 2 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Zindex
provider_slug: zindex-ai
slug: zindex-ai-agentic-access
source_filename: zindex-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/zindex-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    acting: 15\n    connected: 19\n  by_consequence:\n    write: 11\n    safety-critical: 2\n    read: 19\n    physical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/auth/keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/keys/{id}\n  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/diagrams\n  method: post\n  operationId: createDiagram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/diagrams\n  method: get\n  operationId: findDiagrams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/diagrams/{id}\n  method: get\n  operationId: getDiagram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/diagrams/{id}\n  method: delete\n  operationId: deleteDiagram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/diagrams/{id}/revisions\n  method: post\n  operationId: editDiagram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/diagrams/{id}/revisions\n\
  \  method: get\n  operationId: getDiagramHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/diagrams/{id}/compare\n  method: get\n  operationId: compareVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/diagrams/{id}/render\n  method: get\n  operationId: renderDiagram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/diagrams/{id}/export\n  method: get\n  operationId: exportDiagram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/diagrams/{id}/undelete\n  method: post\n  operationId: undeleteDiagram\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/diagrams/{id}/sharing\n  method: put\n  operationId: setDiagramVisibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/diagrams/{id}/star\n  method: put\n  operationId: starDiagram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/diagrams/{id}/star\n  method: delete\n  operationId:\
  \ unstarDiagram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/diagrams/{id}/links\n  method: post\n  operationId: createShareLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/diagrams/{id}/links\n  method: get\n  operationId: listShareLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/diagrams/{id}/links/{linkId}\n  method: delete\n  operationId: revokeShareLink\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/diagrams/{id}/reports\n  method: post\n  operationId: reportProblem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/diagrams/{id}/reports\n  method: get\n  operationId: listReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/diagrams/{id}/reports/preview\n  method: post\n  operationId: previewReport\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/diagrams/{id}/reports/{reportId}\n  method: get\n  operationId: getReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/diagrams/{id}/reports/{reportId}\n  method: delete\n  operationId: withdrawReport\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/feedback\n  method: post\n  operationId: sendFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n     \
  \ purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/feedback\n  method: get\n  operationId: listFeedback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/diagrams/validate\n  method: post\n  operationId: validateDiagram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/diagrams/preview\n  method: post\n  operationId: previewDiagram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/images/{file}\n  method: get\n  operationId: getVersionImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/public/diagrams/{ref}\n  method: get\n  operationId: readVersionLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/diagrams/{ref}/changes\n  method: get\n  operationId: countVersionLinkChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/diagrams/{ref}/report\n  method: post\n  operationId: reportDiagram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspace/export\n  method: get\n  operationId: exportWorkspace\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/export\n  method: get\n  operationId: exportAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/zindex-ai/agentic-access/zindex-ai-agentic-access.yml
summary_line: 34 operations · 15 acting · 2 human-in-the-loop
tags:
- Artificial Intelligence
- Diagramming
- Immutable
- Platform
- Storage
---
