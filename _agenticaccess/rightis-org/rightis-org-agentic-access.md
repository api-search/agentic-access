---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 18
api_specs:
- filename: rightis-org-console-api-openapi.yml
  format: yaml
  label: Rightis Console API
  slug: rightis-org-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-console-api-openapi.yml
- filename: rightis-org-datasets-api-openapi.yml
  format: yaml
  label: Rightis Datasets API
  slug: rightis-org-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-datasets-api-openapi.yml
- filename: rightis-org-ip-assets-api-openapi.yml
  format: yaml
  label: Rightis Ip Assets API
  slug: rightis-org-ip-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-ip-assets-api-openapi.yml
- filename: rightis-org-licenses-api-openapi.yml
  format: yaml
  label: Rightis Licenses API
  slug: rightis-org-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-licenses-api-openapi.yml
- filename: rightis-org-persona-licenses-api-openapi.yml
  format: yaml
  label: Rightis Persona Licenses API
  slug: rightis-org-persona-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-persona-licenses-api-openapi.yml
- filename: rightis-org-proposals-api-openapi.yml
  format: yaml
  label: Rightis Proposals API
  slug: rightis-org-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-proposals-api-openapi.yml
- filename: rightis-org-provenance-api-openapi.yml
  format: yaml
  label: Rightis Provenance API
  slug: rightis-org-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-provenance-api-openapi.yml
- filename: rightis-org-public-api-openapi.yml
  format: yaml
  label: Rightis Public API
  slug: rightis-org-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-public-api-openapi.yml
- filename: rightis-org-rights-api-openapi.yml
  format: yaml
  label: Rightis Rights API
  slug: rightis-org-rights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-rights-api-openapi.yml
- filename: rightis-org-rights-holders-api-openapi.yml
  format: yaml
  label: Rightis Rights Holders API
  slug: rightis-org-rights-holders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-rights-holders-api-openapi.yml
- filename: rightis-org-sandbox-api-openapi.yml
  format: yaml
  label: Rightis Sandbox API
  slug: rightis-org-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-sandbox-api-openapi.yml
- filename: rightis-org-settlements-api-openapi.yml
  format: yaml
  label: Rightis Settlements API
  slug: rightis-org-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-settlements-api-openapi.yml
- filename: rightis-org-usage-api-openapi.yml
  format: yaml
  label: Rightis Usage API
  slug: rightis-org-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-usage-api-openapi.yml
consequence_counts:
  read: 18
  safety-critical: 1
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Rightis Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/console/keys/{id}
operation_count: 36
overview: 'Rightis exposes 36 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 17 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rightis
provider_slug: rightis-org
slug: rightis-org-agentic-access
source_filename: rightis-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rightis-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 18\n    acting: 18\n  by_consequence:\n    read: 18\n    write: 17\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/public/v1/rights/lookup\n  method: get\n  operationId: lookupPublicRights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/rights/resolve\n  method: post\n  operationId: resolveRights\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/rights/search\n  method: get\n  operationId: searchPublicRights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rights/check\n  method: post\n  operationId: checkRights\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sandbox/people\n  method: get\n  operationId: listSandboxPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/console\n  method: get\n\
  \  operationId: getConsole\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - console:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/console/setup\n  method: post\n  operationId: setupConsole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - console:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/console/keys\n  method: post\n  operationId: issueConsoleKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - console:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/console/keys/{id}\n\
  \  method: delete\n  operationId: revokeConsoleKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - console:manage\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/rights/search\n  method: get\n  operationId: searchRights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/licenses/requests\n  method: post\n  operationId: createLicenseRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/licenses/requests/{id}\n\
  \  method: get\n  operationId: getLicenseRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/licenses/requests/{id}/confirm\n  method: post\n  operationId: confirmLicenseRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/persona-licenses/requests\n  method: post\n  operationId: createPersonaLicenseRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/persona-licenses/requests/{id}\n\
  \  method: get\n  operationId: getPersonaLicenseRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/persona-licenses/requests/{id}/confirm\n  method: post\n  operationId: confirmPersonaLicenseRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/proposals\n  method: get\n  operationId: listProposals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/proposals/{id}/respond\n  method: post\n  operationId: respondToProposal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/requests\n  method: post\n  operationId: createDatasetRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/requests/{id}\n  method: get\n  operationId: getDatasetRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/requests/{id}/confirm\n  method: post\n  operationId: confirmDatasetRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{code}/manifest\n  method: get\n  operationId: getDatasetManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/licenses/verify\n  method: post\n  operationId: verifyLicense\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/licenses/{code}/snapshot\n  method: get\n  operationId: getLicenseSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/licenses/{code}/assets\n  method: get\n  operationId: getLicensedAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/persona-licenses/{code}/policy\n  method: get\n  operationId: getPersonaPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: post\n  operationId: logUsage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rights-holders\n  method: post\n  operationId: registerRightsHolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rights-holders/{rightsId}\n  method: get\n  operationId: getRegisteredRightsHolder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ip-assets\n  method: post\n  operationId: registerIpAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rights-holders/{rightsId}/assets/face\n  method: post\n  operationId: uploadFaceAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/provenance/manifests\n  method: post\n  operationId: issueProvenanceManifest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/provenance/manifests\n  method: get\n  operationId: listProvenanceManifests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/provenance/manifests/{code}\n  method: get\n  operationId: getProvenanceManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/public/v1/provenance/verify\n  method: get\n  operationId: verifyProvenance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/settlements\n  method: get\n  operationId: listSettlements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rightis-org/agentic-access/rightis-org-agentic-access.yml
summary_line: 36 operations · 18 acting · 1 human-in-the-loop
tags:
- Identity
- Rights
- Artificial Intelligence
- Registry
- Privacy
---
