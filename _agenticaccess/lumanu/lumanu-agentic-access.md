---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 22
api_specs:
- filename: lumanu-funding-api-openapi.yml
  format: yaml
  label: Lumanu Funding API
  slug: lumanu-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumanu/openapi/lumanu-funding-api-openapi.yml
- filename: lumanu-payable-api-openapi.yml
  format: yaml
  label: Lumanu Payable API
  slug: lumanu-payable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumanu/openapi/lumanu-payable-api-openapi.yml
- filename: lumanu-role-api-openapi.yml
  format: yaml
  label: Lumanu Role API
  slug: lumanu-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumanu/openapi/lumanu-role-api-openapi.yml
- filename: lumanu-user-api-openapi.yml
  format: yaml
  label: Lumanu User API
  slug: lumanu-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumanu/openapi/lumanu-user-api-openapi.yml
- filename: lumanu-workspace-api-openapi.yml
  format: yaml
  label: Lumanu Workspace API
  slug: lumanu-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumanu/openapi/lumanu-workspace-api-openapi.yml
consequence_counts:
  physical: 2
  read: 22
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Lumanu Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /funding/{id}/link-deposit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspace/{id}/wallet/deposit
operation_count: 40
overview: 'Lumanu exposes 40 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 16 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lumanu
provider_slug: lumanu
slug: lumanu-agentic-access
source_filename: lumanu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/lumanu-payment-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 40\n  by_action_class:\n    connected: 22\n    acting: 18\n  by_consequence:\n    read: 22\n    write: 16\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /funding\n  method: get\n  operationId: get-fundings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding\n  method: post\n  operationId: create-funding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /funding/{id}\n  method: get\n  operationId: get-funding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding/{id}/cancel\n  method: post\n  operationId: cancel-funding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /funding/{id}/link-deposit\n  method: post\n  operationId: link-funding-payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /funding/{id}/pdf-url\n  method: get\n  operationId: get-funding-pdf-url\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payable\n  method: get\n  operationId: get-payables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payable\n  method: post\n  operationId: create-payable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payable/{id}\n  method: get\n  operationId: get-payable\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payable/{id}/approve\n  method: post\n  operationId: payable-approve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payable/{id}/cancel\n  method: post\n  operationId: payable-cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payable/{id}/invoice-pdf\n  method: get\n  operationId: get-payable-pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /payable/{id}/unapprove\n  method: post\n  operationId: payable-unapprove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /role\n  method: get\n  operationId: get-roles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/current\n  method: get\n  operationId: get-current-user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/current/workspaces\n  method: get\n  operationId: get-current-user-workspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /workspace\n  method: get\n  operationId: get-workspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/onboarding-invite\n  method: post\n  operationId: create-workspace-onboarding-invite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspace/search\n  method: get\n  operationId: get-workspace-search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{id}\n  method: get\n  operationId: get-workspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{id}\n  method: patch\n  operationId: patch-workspace-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspace/{id}/custom-field-policy\n  method: get\n  operationId: get-workspace-custom-field-policies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{id}/custom-field-policy\n  method: post\n  operationId: create-workspace-custom-field-policy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspace/{id}/custom-field-policy/{policyId}\n  method: put\n  operationId: update-workspace-custom-field-policy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspace/{id}/custom-field-policy/{policyId}\n  method: delete\n  operationId: delete-workspace-custom-field-policy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspace/{id}/member\n  method: post\n  operationId: invite-workspace-member\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspace/{id}/partner\n  method: get\n  operationId: get-workspace-partners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{id}/partner/invite\n  method: get\n  operationId: get-workspace-partner-invites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{id}/partner/invite\n  method: post\n  operationId: invite-workspace-partners\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspace/{id}/partner/invite/{inviteId}\n  method: get\n  operationId: get-workspace-partner-invite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{id}/partner/invite/{inviteId}\n  method: delete\n  operationId: cancel-workspace-partner-invite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspace/{id}/partner/{partnerId}\n  method: get\n  operationId: get-workspace-partner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{id}/project\n\
  \  method: get\n  operationId: get-workspace-projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{id}/project\n  method: post\n  operationId: create-workspace-project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspace/{id}/project/{projectId}\n  method: get\n  operationId: get-workspace-project\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{id}/wallet\n  method: get\n  operationId: get-workspace-wallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /workspace/{id}/wallet/deposit\n  method: get\n  operationId: get-workspace-wallet-deposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{id}/wallet/deposit\n  method: post\n  operationId: post-workspace-wallet-deposits\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspace/{id}/wallet/transaction\n  method: get\n  operationId: get-workspace-wallet-transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{id}/webhook-subscription\n\
  \  method: post\n  operationId: subscribe-workspace-webhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/lumanu/agentic-access/lumanu-agentic-access.yml
summary_line: 40 operations · 18 acting
tags:
- Company
- Payments
- Compliance
- Creator Economy
- Fintech
---
