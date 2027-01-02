---
acting_count: 50
action_class_counts:
  acting: 50
  connected: 25
api_specs:
- filename: overview
  format: yaml
  label: Notabene Node API (v2.1)
  slug: notabene-node-api-v21
  spec_type: Postman
  url: https://www.postman.com/notabene/notabene-public-travel-rule-apis/overview
- filename: notabene-address-ownership-api-openapi.yml
  format: yaml
  label: Notabene Address Ownership API
  slug: notabene-address-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-address-ownership-api-openapi.yml
- filename: notabene-audit-log-api-openapi.yml
  format: yaml
  label: Notabene Audit Log API
  slug: notabene-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-audit-log-api-openapi.yml
- filename: notabene-baselinesecurity-api-openapi.yml
  format: yaml
  label: Notabene Baseline Security API
  slug: notabene-baselinesecurity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-baselinesecurity-api-openapi.yml
- filename: notabene-entities-api-openapi.yml
  format: yaml
  label: Notabene Entities API
  slug: notabene-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-entities-api-openapi.yml
- filename: notabene-entity-api-openapi.yml
  format: yaml
  label: Notabene Entity API
  slug: notabene-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-entity-api-openapi.yml
- filename: notabene-members-api-openapi.yml
  format: yaml
  label: Notabene Members API
  slug: notabene-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-members-api-openapi.yml
- filename: notabene-network-api-openapi.yml
  format: yaml
  label: Notabene Network API
  slug: notabene-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-network-api-openapi.yml
- filename: notabene-pii-api-openapi.yml
  format: yaml
  label: Notabene PII API
  slug: notabene-pii-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-pii-api-openapi.yml
- filename: notabene-relationships-api-openapi.yml
  format: yaml
  label: Notabene Relationships API
  slug: notabene-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-relationships-api-openapi.yml
- filename: notabene-transfer-checks-api-openapi.yml
  format: yaml
  label: Notabene Transfer Checks API
  slug: notabene-transfer-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-transfer-checks-api-openapi.yml
- filename: notabene-transfer-operations-api-openapi.yml
  format: yaml
  label: Notabene Transfer Operations API
  slug: notabene-transfer-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-transfer-operations-api-openapi.yml
- filename: notabene-transfers-api-openapi.yml
  format: yaml
  label: Notabene Transfers API
  slug: notabene-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-transfers-api-openapi.yml
consequence_counts:
  physical: 34
  read: 25
  safety-critical: 2
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Notabene Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /entities/{entityDID}/transfers/{transferId}/override
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /entities/{entityDID}/tx/{transferId}/override
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/transfers/{transferId}/agents
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/transfers/{transferId}/append
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/transfers/{transferId}/authorize
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/transfers/{transferId}/clear
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/transfers/{transferId}/flag
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/transfers/{transferId}/flags/ignore
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/transfers/{transferId}/freeze
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /entities/{entityDID}/transfers/{transferId}/policies
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/transfers/{transferId}/policies/{policyId}/presentation
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/transfers/{transferId}/reject
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/transfers/{transferId}/revert
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/transfers/{transferId}/settle
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/tx
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/tx/assess
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/tx/export
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /entities/{entityDID}/tx/export/{exportId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/tx/simple
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/tx/{transferId}/agents
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/tx/{transferId}/agents/remove
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/tx/{transferId}/agents/replace
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/tx/{transferId}/append
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/{entityDID}/tx/{transferId}/authorize
operation_count: 75
overview: 'Notabene exposes 75 API operations that an AI agent could call, of which 50 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 14 write, 34 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Notabene
provider_slug: notabene
slug: notabene-agentic-access
source_filename: notabene-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/notabene-transact-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 75\n  by_action_class:\n    acting: 50\n    connected: 25\n  by_consequence:\n    physical: 34\n    read: 25\n    safety-critical: 2\n    write: 14\n  human_in_the_loop_required: 2\noperations:\n- path: /entities/{entityDID}/transfers/{transferId}/policies/{policyId}/presentation\n  method: post\n  operationId: presentTransferPII\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/public-keys\n  method: get\n  operationId: getEntityPublicKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/tx\n  method: post\n  operationId: createTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx\n  method: get\n  operationId: listTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/transfers\n  method: post\n  operationId:\
  \ createTransferLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/transfers\n  method: get\n  operationId: listTransfersLegacy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/tx/{transferId}/authorize\n  method: post\n  operationId: authorizeTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /entities/{entityDID}/transfers/{transferId}/authorize\n  method: post\n  operationId: authorizeTransferLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx/{transferId}/settle\n  method: post\n  operationId: settleTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/transfers/{transferId}/settle\n  method: post\n  operationId:\
  \ settleTransferLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx/{transferId}/agents\n  method: post\n  operationId: addAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/transfers/{transferId}/agents\n  method: post\n  operationId: addAgentLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx/{transferId}\n  method: get\n  operationId: getTransfer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/transfers/{transferId}\n  method: get\n  operationId: getTransferLegacy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/tx/export\n  method: post\n  operationId: exportTransfers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx/export\n  method: get\n  operationId: listExports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/tx/export/{exportId}/download\n  method: get\n  operationId: getExportDownloadUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/tx/export/{exportId}\n  method: delete\n  operationId: deleteExport\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx/search\n  method: get\n  operationId: searchTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/transfers/search\n  method: get\n  operationId: searchTransfersLegacy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/tx/match\n  method: get\n  operationId: matchTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/transfers/match\n  method: get\n  operationId: matchTransfersLegacy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /entities/{entityDID}/tx/{transferId}/checks/beneficiary-name-matching\n  method: post\n  operationId: completeBeneficiaryNameMatching\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx/{transferId}/checks/internal-checks\n  method: post\n  operationId: completeInternalChecks\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx/{transferId}/reject\n  method:\
  \ post\n  operationId: rejectTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/transfers/{transferId}/reject\n  method: post\n  operationId: rejectTransferLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx/{transferId}/comments\n  method: post\n  operationId: addComment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx/{transferId}/agents/replace\n  method: post\n  operationId: replaceAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx/{transferId}/agents/remove\n  method: post\n  operationId: removeAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx/{transferId}/append\n  method: post\n  operationId: appendTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/transfers/{transferId}/append\n  method: post\n  operationId: appendTransferLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /entities/{entityDID}/tx/assess\n  method: post\n  operationId: assessTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx/simple\n  method: post\n  operationId: createSimpleTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx/{transferId}/override\n  method: post\n  operationId: overrideTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /entities/{entityDID}/transfers/{transferId}/override\n  method: post\n  operationId: overrideTransferLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /entities/{entityDID}/tx/{transferId}/revert\n  method: post\n  operationId: revertTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/transfers/{transferId}/revert\n  method: post\n  operationId: revertTransferLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx/{transferId}/freeze\n  method: post\n  operationId: freezeTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /entities/{entityDID}/transfers/{transferId}/freeze\n  method: post\n  operationId: freezeTransferLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx/{transferId}/clear\n  method: post\n  operationId: clearTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/transfers/{transferId}/clear\n  method: post\n  operationId: clearTransferLegacy\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx/{transferId}/flag\n  method: post\n  operationId: flagTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/transfers/{transferId}/flag\n  method: post\n  operationId: flagTransferLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx/{transferId}/policies\n  method: patch\n  operationId: setPolicies\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/transfers/{transferId}/policies\n  method: patch\n  operationId: setPoliciesLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/tx/{transferId}/tap-policies/{policyId}\n  method: get\n  operationId: getTapPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/transfers/{transferId}/tap-policies/{policyId}\n  method: get\n  operationId: getTapPolicyLegacy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/tx/{transferId}/tap-policies\n  method: get\n  operationId: listTapPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/transfers/{transferId}/tap-policies\n  method: get\n  operationId: listTapPoliciesLegacy\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/tx/{transferId}/flags/ignore\n  method: post\n  operationId: ignoreFlags\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/transfers/{transferId}/flags/ignore\n  method: post\n  operationId: ignoreFlagsLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /network/gleifSearch\n  method: get\n  operationId: gleifSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /network/{entityDID}\n  method: get\n  operationId: getVASP\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /network/vaspnetSearch\n  method: get\n  operationId: vaspnetSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /network\n  method: get\n  operationId: listEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/relationships\n  method: post\n  operationId: createRelationship\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/relationships\n  method: patch\n  operationId: confirmRelationship\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/relationships\n  method: delete\n  operationId: deleteRelationship\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/relationships\n\
  \  method: get\n  operationId: listRelationships\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/relationship\n  method: post\n  operationId: createRelationshipLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/relationship\n  method: patch\n  operationId: confirmRelationshipLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/relationship\n \
  \ method: delete\n  operationId: deleteRelationshipLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/relationship\n  method: get\n  operationId: listRelationshipsLegacy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/members\n  method: get\n  operationId: listMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/members\n  method: delete\n  operationId: deleteMembers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/members/invites\n  method: get\n  operationId: listInvites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entityDID}/members/invites\n  method: post\n  operationId: createInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/members/invites/{inviteId}\n  method: delete\n  operationId: cancelInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/members/{memberId}/roles\n  method: put\n  operationId: assignRoles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/members/{memberId}/roles\n  method: delete\n  operationId: deleteRoles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/delegateToken\n  method: post\n  operationId: createDelegateToken\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/address-ownership/discover\n  method: post\n  operationId: discoverAddressOwnership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entityDID}/audit-log\n  method: get\n  operationId: listAuditLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entity/{entityDID}/baseline-security\n  method: get\n  operationId: listBaselineCerts\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entity/{entityDID}/baseline-security\n  method: post\n  operationId: submitBaselineCert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/notabene/agentic-access/notabene-agentic-access.yml
summary_line: 75 operations · 50 acting · 2 human-in-the-loop
tags:
- Company
- Crypto Compliance
- Travel Rule
- Stablecoin Payments
- Transaction Authorization
- Digital Assets
- Blockchain
- Regulations
---
