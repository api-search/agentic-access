---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 9
api_specs:
- filename: secureai-one-approvals-api-openapi.yml
  format: yaml
  label: Secure AI Approvals API
  slug: secureai-one-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-approvals-api-openapi.yml
- filename: secureai-one-audit-api-openapi.yml
  format: yaml
  label: Secure AI Audit API
  slug: secureai-one-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-audit-api-openapi.yml
- filename: secureai-one-feedback-api-openapi.yml
  format: yaml
  label: Secure AI Feedback API
  slug: secureai-one-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-feedback-api-openapi.yml
- filename: secureai-one-gateway-api-openapi.yml
  format: yaml
  label: Secure AI Gateway API
  slug: secureai-one-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-gateway-api-openapi.yml
- filename: secureai-one-inspect-api-openapi.yml
  format: yaml
  label: Secure AI Inspect API
  slug: secureai-one-inspect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-inspect-api-openapi.yml
- filename: secureai-one-policy-api-openapi.yml
  format: yaml
  label: Secure AI Policy API
  slug: secureai-one-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-policy-api-openapi.yml
- filename: secureai-one-proxy-api-openapi.yml
  format: yaml
  label: Secure AI Proxy API
  slug: secureai-one-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-proxy-api-openapi.yml
- filename: secureai-one-redact-api-openapi.yml
  format: yaml
  label: Secure AI Redact API
  slug: secureai-one-redact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-redact-api-openapi.yml
- filename: secureai-one-restore-api-openapi.yml
  format: yaml
  label: Secure AI Restore API
  slug: secureai-one-restore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-restore-api-openapi.yml
- filename: secureai-one-sealed-api-openapi.yml
  format: yaml
  label: Secure AI Sealed API
  slug: secureai-one-sealed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-sealed-api-openapi.yml
- filename: secureai-one-usage-api-openapi.yml
  format: yaml
  label: Secure AI Usage API
  slug: secureai-one-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-usage-api-openapi.yml
- filename: secureai-one-chat-completions-api-openapi.yml
  format: yaml
  label: Secure AI Chat Completions API
  slug: secureai-one-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-chat-completions-api-openapi.yml
consequence_counts:
  read: 9
  safety-critical: 1
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Secure AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /policy/allow
operation_count: 23
overview: 'Secure AI exposes 23 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 13 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Secure AI
provider_slug: secureai-one
slug: secureai-one-agentic-access
source_filename: secureai-one-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/secureai-one-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    acting: 14\n    connected: 9\n  by_consequence:\n    write: 13\n    read: 9\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /inspect\n  method: post\n  operationId: inspectAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /policy\n  method: get\n  operationId: getPolicy\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /policy\n  method: put\n  operationId: setPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /policy/allow\n  method: post\n  operationId: allowValue\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /feedback\n  method: post\n  operationId: reportFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audit\n  method: get\n  operationId: listAudit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audit/summary\n  method: get\n  operationId: auditSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /redact\n  method: post\n  operationId: redact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /restore\n  method: post\n  operationId: restore\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proxy/chat/completions\n  method: post\n  operationId: proxyChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat/completions\n  method: post\n  operationId: chatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usage\n  method: get\n  operationId: usage\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gateway/{destination}\n  method: post\n  operationId: gatewayForward\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gateway\n  method: post\n  operationId: gatewayForwardHeader\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audit/suggestions\n  method: get\n  operationId: listSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /audit/suggestions\n  method: post\n  operationId: applySuggestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /policy/templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /policy/templates\n  method: post\n  operationId: applyTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /approvals\n  method:\
  \ get\n  operationId: listApprovals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /approvals/{id}\n  method: get\n  operationId: getApproval\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /approvals/{id}\n  method: post\n  operationId: decideApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sealed\n  method: get\n  operationId: getSealed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sealed/chat\n  method: post\n  operationId:\
  \ sealedChat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/secureai-one/agentic-access/secureai-one-agentic-access.yml
summary_line: 23 operations · 14 acting · 1 human-in-the-loop
tags:
- Private Search
- Artificial Intelligence
- Privacy
- Encryption
- Search Engines
---
