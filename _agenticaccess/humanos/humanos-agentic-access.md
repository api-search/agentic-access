---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 18
api_specs:
- filename: humanos-actions-api-openapi.yml
  format: yaml
  label: Humanos Actions API
  slug: humanos-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-actions-api-openapi.yml
- filename: humanos-agents-api-openapi.yml
  format: yaml
  label: Humanos Agents API
  slug: humanos-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-agents-api-openapi.yml
- filename: humanos-approval-api-openapi.yml
  format: yaml
  label: Humanos Approval API
  slug: humanos-approval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-approval-api-openapi.yml
- filename: humanos-audit-trail-api-openapi.yml
  format: yaml
  label: Humanos Audit trail API
  slug: humanos-audit-trail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-audit-trail-api-openapi.yml
- filename: humanos-call-proof-api-openapi.yml
  format: yaml
  label: Humanos Call proof API
  slug: humanos-call-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-call-proof-api-openapi.yml
- filename: humanos-credentials-api-openapi.yml
  format: yaml
  label: Humanos Credentials API
  slug: humanos-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-credentials-api-openapi.yml
- filename: humanos-did-api-openapi.yml
  format: yaml
  label: Humanos DID API
  slug: humanos-did-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-did-api-openapi.yml
- filename: humanos-intelligence-api-openapi.yml
  format: yaml
  label: Humanos Intelligence API
  slug: humanos-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-intelligence-api-openapi.yml
- filename: humanos-requests-api-openapi.yml
  format: yaml
  label: Humanos Requests API
  slug: humanos-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-requests-api-openapi.yml
- filename: humanos-resource-api-openapi.yml
  format: yaml
  label: Humanos Resource API
  slug: humanos-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-resource-api-openapi.yml
- filename: humanos-user-api-openapi.yml
  format: yaml
  label: Humanos User API
  slug: humanos-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-user-api-openapi.yml
- filename: humanos-webhooks-api-openapi.yml
  format: yaml
  label: Humanos Webhooks API
  slug: humanos-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-webhooks-api-openapi.yml
consequence_counts:
  read: 18
  safety-critical: 1
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Humanos Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /credential/revoke/{credentialId}
operation_count: 30
overview: 'Humanos exposes 30 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 11 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Humanos
provider_slug: humanos
slug: humanos-agentic-access
source_filename: humanos-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/humanos-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 18\n    acting: 12\n  by_consequence:\n    read: 18\n    write: 11\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /agents\n  method: get\n  operationId: agents_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/tools/{did}\n  method: get\n  operationId: agents_tools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/policy/{did}\n\
  \  method: get\n  operationId: agents_policy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{did}\n  method: get\n  operationId: agents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /request\n  method: get\n  operationId: requests_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /request\n  method: post\n  operationId: requests_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /request/{requestId}\n  method: get\n\
  \  operationId: requests_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /request/{requestId}\n  method: delete\n  operationId: requests_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /request/resend/{requestId}\n  method: patch\n  operationId: requests_resendOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credential/evidence/{evidenceId}\n  method: get\n  operationId: credentials_evidence\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credential/{credentialId}\n  method: get\n  operationId: credentials_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credential/vp/{vcId}\n  method: post\n  operationId: credentials_issueVP\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credential/verify\n  method: post\n  operationId: credentials_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credential/revoke/{credentialId}\n  method: delete\n  operationId: credentials_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /approvals\n  method: get\n  operationId: approval_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /approvals/workflow\n  method: get\n  operationId: approval_workflows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user\n  method: get\n  operationId: user_detail\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user\n  method: post\n  operationId: user_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /actions\n  method: get\n  operationId: actions_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /actions/version/{id}\n  method: get\n  operationId: actions_versions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audit-trail/actors/{did}\n  method: get\n  operationId: audit_trail_getActor\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audit-trail/events/{id}\n  method: get\n  operationId: audit_trail_getEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/did.json\n  method: get\n  operationId: did_platformDidDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{kind}/{id}/did.json\n  method: get\n  operationId: did_didDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/via-configuration\n  method: get\n  operationId: call_proof_viaConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /call-proofs/redeem\n  method: post\n  operationId: call_proof_redeem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /_webhooks/credential\n  method: post\n  operationId: webhooks_credential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /_webhooks/identity\n  method: post\n  operationId: webhooks_identity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /_webhooks/otp-failed\n  method: post\n  operationId: webhooks_otp_failed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /_webhooks/test\n  method: post\n  operationId: webhooks_test\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/humanos/agentic-access/humanos-agentic-access.yml
summary_line: 30 operations · 12 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- AI Agents
- Risk Management
- Agent Governance
- Insurance
- Fintech
- Verifiable Credentials
---
