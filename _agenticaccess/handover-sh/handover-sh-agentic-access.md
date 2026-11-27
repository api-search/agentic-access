---
acting_count: 44
action_class_counts:
  acting: 44
  connected: 33
api_specs:
- filename: handover-sh-activity-api-openapi.yml
  format: yaml
  label: 44pixels Limited Activity API
  slug: handover-sh-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-activity-api-openapi.yml
- filename: handover-sh-agents-api-openapi.yml
  format: yaml
  label: 44pixels Limited Agents API
  slug: handover-sh-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-agents-api-openapi.yml
- filename: handover-sh-analytics-api-openapi.yml
  format: yaml
  label: 44pixels Limited Analytics API
  slug: handover-sh-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-analytics-api-openapi.yml
- filename: handover-sh-artifacts-api-openapi.yml
  format: yaml
  label: 44pixels Limited Artifacts API
  slug: handover-sh-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-artifacts-api-openapi.yml
- filename: handover-sh-connectors-api-openapi.yml
  format: yaml
  label: 44pixels Limited Connectors API
  slug: handover-sh-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-connectors-api-openapi.yml
- filename: handover-sh-exports-api-openapi.yml
  format: yaml
  label: 44pixels Limited Exports API
  slug: handover-sh-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-exports-api-openapi.yml
- filename: handover-sh-folders-api-openapi.yml
  format: yaml
  label: 44pixels Limited Folders API
  slug: handover-sh-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-folders-api-openapi.yml
- filename: handover-sh-handovers-api-openapi.yml
  format: yaml
  label: 44pixels Limited Handovers API
  slug: handover-sh-handovers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-handovers-api-openapi.yml
- filename: handover-sh-imports-api-openapi.yml
  format: yaml
  label: 44pixels Limited Imports API
  slug: handover-sh-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-imports-api-openapi.yml
- filename: handover-sh-me-api-openapi.yml
  format: yaml
  label: 44pixels Limited Me API
  slug: handover-sh-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-me-api-openapi.yml
- filename: handover-sh-notifications-api-openapi.yml
  format: yaml
  label: 44pixels Limited Notifications API
  slug: handover-sh-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-notifications-api-openapi.yml
- filename: handover-sh-operations-api-openapi.yml
  format: yaml
  label: 44pixels Limited Operations API
  slug: handover-sh-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-operations-api-openapi.yml
- filename: handover-sh-organization-api-openapi.yml
  format: yaml
  label: 44pixels Limited Organization API
  slug: handover-sh-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-organization-api-openapi.yml
- filename: handover-sh-publications-api-openapi.yml
  format: yaml
  label: 44pixels Limited Publications API
  slug: handover-sh-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-publications-api-openapi.yml
- filename: handover-sh-reliability-api-openapi.yml
  format: yaml
  label: 44pixels Limited Reliability API
  slug: handover-sh-reliability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-reliability-api-openapi.yml
- filename: handover-sh-reports-api-openapi.yml
  format: yaml
  label: 44pixels Limited Reports API
  slug: handover-sh-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-reports-api-openapi.yml
- filename: handover-sh-search-api-openapi.yml
  format: yaml
  label: 44pixels Limited Search API
  slug: handover-sh-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-search-api-openapi.yml
- filename: handover-sh-spaces-api-openapi.yml
  format: yaml
  label: 44pixels Limited Spaces API
  slug: handover-sh-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-spaces-api-openapi.yml
- filename: handover-sh-storage-api-openapi.yml
  format: yaml
  label: 44pixels Limited Storage API
  slug: handover-sh-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-storage-api-openapi.yml
- filename: handover-sh-tokens-api-openapi.yml
  format: yaml
  label: 44pixels Limited Tokens API
  slug: handover-sh-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handover-sh/openapi/handover-sh-tokens-api-openapi.yml
consequence_counts:
  physical: 1
  read: 33
  safety-critical: 4
  write: 39
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: 44pixels Limited Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /connectors/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /imports/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /operations
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /tokens/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /reports
operation_count: 77
overview: '44pixels Limited exposes 77 API operations that an AI agent could call, of which 44 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 33 read, 39 write, 1 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: 44pixels Limited
provider_slug: handover-sh
slug: handover-sh-agentic-access
source_filename: handover-sh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/handover-sh-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 77\n  by_action_class:\n    connected: 33\n    acting: 44\n  by_consequence:\n    read: 33\n    write: 39\n    physical: 1\n    safety-critical: 4\n  human_in_the_loop_required: 4\noperations:\n- path: /spaces\n  method: get\n  operationId: listSpaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spaces\n  method: post\n  operationId: createSpace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /spaces/{space}\n  method: get\n  operationId: getSpace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spaces/{space}\n  method: put\n  operationId: updateSpace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /spaces/{space}\n  method: delete\n  operationId: deleteSpace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /spaces/{space}/resources\n  method: get\n  operationId: listSpaceResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spaces/{space}/resources\n  method: post\n  operationId: createSpaceResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /spaces/{space}/resources/{resource}\n  method: get\n  operationId: getSpaceResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spaces/{space}/resources/{resource}\n  method: put\n  operationId: updateSpaceResource\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /spaces/{space}/resources/{resource}\n  method: delete\n  operationId: deleteSpaceResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /spaces/{space}/requests\n  method: get\n  operationId: listSpaceRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spaces/{space}/requests\n  method: post\n  operationId: createSpaceRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /spaces/{space}/health\n  method: get\n  operationId: getSpaceHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spaces/{space}/okf\n  method: get\n  operationId: exportSpaceOkf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spaces/{space}/okf\n  method: post\n  operationId: importSpaceOkf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /publications\n  method: get\n  operationId: listPublications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /handovers/{id}/publication\n  method: get\n  operationId: getPublication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /handovers/{id}/publication\n  method: put\n  operationId: publishHandover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /handovers/{id}/publication\n  method: delete\n  operationId: unpublishHandover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /handovers/{id}/okf\n  method: get\n  operationId: exportOkf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /handovers/{id}/okf\n  method: post\n  operationId: importOkf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folders\n  method: get\n  operationId: listFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /folders\n  method: post\n  operationId: createFolder\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folders/{slug}\n  method: get\n  operationId: getFolder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /folders/{slug}\n  method: put\n  operationId: updateFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folders/{slug}\n  method: delete\n  operationId: deleteFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folders/{slug}/handovers\n  method: post\n  operationId: addFolderHandovers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports\n  method: get\n  operationId: listReporterContexts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports\n  method: post\n  operationId: deployReporterContext\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/{slug}\n  method: get\n  operationId: getReporterContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/{slug}\n  method: put\n  operationId: updateReporterContext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/{slug}/pull\n  method: post\n  operationId: pullReporterContext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  operationId: getCurrentIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization\n  method: get\n  operationId: getOrganizationProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization\n  method: put\n  operationId: updateOrganizationProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /activity\n  method: get\n  operationId: listActivity\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents\n  method: get\n  operationId: listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents\n  method: post\n  operationId: createAgentCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokens/{id}\n  method: delete\n  operationId: revokeAgentCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n\
  \    audit: required\n- path: /handovers\n  method: get\n  operationId: listHandovers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /handovers\n  method: post\n  operationId: createHandover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search/semantic\n  method: get\n  operationId: getSemanticSearchStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/semantic\n  method: post\n  operationId: manageSemanticIndex\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /handovers/{id}\n  method: get\n  operationId: getHandover\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /handovers/{id}\n  method: delete\n  operationId: purgeHandover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /handovers/{id}/access\n  method: get\n  operationId: getHandoverAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /handovers/{id}/access\n  method: put\n\
  \  operationId: updateHandoverAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /handovers/{id}/lifecycle\n  method: post\n  operationId: updateHandoverLifecycle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /handovers/{id}/revisions\n  method: post\n  operationId: appendRevision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /handovers/{id}/thread\n  method: get\n  operationId: getHandoverThread\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /handovers/{id}/comments\n  method: post\n  operationId: addHandoverComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /handovers/{id}/annotations\n  method: get\n  operationId: listHandoverAnnotations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /handovers/{id}/annotations\n  method: post\n  operationId: addHandoverAnnotation\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /handovers/{id}/comments/{commentId}\n  method: patch\n  operationId: updateHandoverComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /handovers/{id}/assignments\n  method: put\n  operationId: setHandoverAssignments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /handovers/{id}/assignments/{assignmentId}\n\
  \  method: patch\n  operationId: updateHandoverAssignment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connectors\n  method: get\n  operationId: listConnectorDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connectors\n  method: post\n  operationId: createConnectorDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connectors/{id}\n  method: patch\n  operationId: updateConnectorDestination\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /imports\n  method: get\n  operationId: getImportState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /imports\n  method: post\n  operationId: createConnectorSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /imports/{id}\n  method: patch\n  operationId: updateConnectorSource\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /imports/{id}/run\n  method: post\n  operationId: queueGitHubImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /imports/http/{id}\n  method: post\n  operationId: receiveHttpImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /handovers/{id}/exports\n\
  \  method: get\n  operationId: getHandoverExportState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /handovers/{id}/exports\n  method: post\n  operationId: queueHandoverExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /handovers/{id}/exports/{jobId}/retry\n  method: post\n  operationId: retryHandoverExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exports/run\n  method: post\n  operationId: processDueExports\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notifications\n  method: get\n  operationId: listNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notifications\n  method: put\n  operationId: markNotificationsRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storage\n  method: get\n  operationId: getStorageStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /operations\n  method: get\n  operationId: getOperationsStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /operations\n  method: post\n  operationId: manageBackgroundJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /reliability/backups/{id}\n  method: get\n  operationId: downloadBackupManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{id}\n  method: get\n  operationId: downloadArtifact\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/events\n  method: post\n  operationId: recordAcquisitionEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analytics/overview\n  method: get\n  operationId: getAcquisitionOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/handover-sh/agentic-access/handover-sh-agentic-access.yml
summary_line: 77 operations · 44 acting · 4 human-in-the-loop
tags:
- Company
---
