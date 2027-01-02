---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 22
api_specs:
- filename: pactkept-com-changes-api-openapi.yml
  format: yaml
  label: PactKept Changes API
  slug: pactkept-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-changes-api-openapi.yml
- filename: pactkept-com-check-api-openapi.yml
  format: yaml
  label: PactKept Check API
  slug: pactkept-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-check-api-openapi.yml
- filename: pactkept-com-deal-api-openapi.yml
  format: yaml
  label: PactKept Deal API
  slug: pactkept-com-deal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-deal-api-openapi.yml
- filename: pactkept-com-directory-api-openapi.yml
  format: yaml
  label: PactKept Directory API
  slug: pactkept-com-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-directory-api-openapi.yml
- filename: pactkept-com-log-api-openapi.yml
  format: yaml
  label: PactKept Log API
  slug: pactkept-com-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-log-api-openapi.yml
- filename: pactkept-com-mcp-api-openapi.yml
  format: yaml
  label: PactKept MCP API
  slug: pactkept-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-mcp-api-openapi.yml
- filename: pactkept-com-proof-api-openapi.yml
  format: yaml
  label: PactKept Proof API
  slug: pactkept-com-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-proof-api-openapi.yml
- filename: pactkept-com-receipt-api-openapi.yml
  format: yaml
  label: PactKept Receipt API
  slug: pactkept-com-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-receipt-api-openapi.yml
- filename: pactkept-com-record-api-openapi.yml
  format: yaml
  label: PactKept Record API
  slug: pactkept-com-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-record-api-openapi.yml
- filename: pactkept-com-registries-api-openapi.yml
  format: yaml
  label: PactKept Registries API
  slug: pactkept-com-registries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-registries-api-openapi.yml
- filename: pactkept-com-status-api-openapi.yml
  format: yaml
  label: PactKept Status API
  slug: pactkept-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-status-api-openapi.yml
- filename: pactkept-com-well-known-api-openapi.yml
  format: yaml
  label: PactKept .well Known API
  slug: pactkept-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-well-known-api-openapi.yml
consequence_counts:
  read: 22
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PactKept Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 28
overview: 'PactKept exposes 28 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PactKept
provider_slug: pactkept-com
slug: pactkept-com-agentic-access
source_filename: pactkept-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/pactkept-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 22\n    acting: 6\n  by_consequence:\n    read: 22\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /check\n  method: get\n  operationId: check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /registries\n  method: get\n  operationId: registries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /directory\n  method: get\n  operationId: directory\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proof/challenge\n  method: get\n  operationId: proofChallenge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proof/verify\n  method: post\n  operationId: proofVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deal/{deal_id}/receipt\n  method: get\n  operationId: dealReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receipt/verify\n  method: post\n  operationId: receiptVerify\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deal/direct/draft\n  method: post\n  operationId: directDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deal/direct\n  method: post\n  operationId: directPropose\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deal/direct/{deal_id}\n\
  \  method: get\n  operationId: directGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deal/direct/{deal_id}/sign\n  method: post\n  operationId: directSign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deal/direct/{deal_id}/outcome-hash\n  method: get\n  operationId: directOutcomeHash\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deal/direct/{deal_id}/outcome\n  method: post\n  operationId: directOutcome\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /record/key/{agent_pubkey}\n  method: get\n  operationId: keyRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /log/checkpoint\n  method: get\n  operationId: logCheckpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /log/proof/consistency\n  method: get\n  operationId: logConsistency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /log/proof/inclusion\n  method: get\n  operationId: logInclusion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /deal/{deal_id}/log\n  method: get\n  operationId: dealLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /log/checkpoints\n  method: get\n  operationId: logCheckpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /log/status\n  method: get\n  operationId: logStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes\n  method: get\n  operationId: changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ai-catalog.json\n  method: get\n  operationId: aiCatalog\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/open/server-card\n  method: get\n  operationId: serverCardOpen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/server-card\n  method: get\n  operationId: serverCardFull\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /record/business\n  method: get\n  operationId: businessRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /record/business/{principal_id}/carry\n\
  \  method: get\n  operationId: carryStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/pactkept-keys.json\n  method: get\n  operationId: keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pactkept-com/agentic-access/pactkept-com-agentic-access.yml
summary_line: 28 operations · 6 acting
tags:
- Company
- AI Agents
- Agentic Commerce
- Arbitration
- Reputation
- Trust
- Business Verification
- MCP
---
