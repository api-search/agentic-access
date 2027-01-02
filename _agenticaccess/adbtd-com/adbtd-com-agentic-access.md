---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 7
api_specs:
- filename: adbtd-com-account-api-openapi.yml
  format: yaml
  label: adbtd Account API
  slug: adbtd-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-account-api-openapi.yml
- filename: adbtd-com-check-api-openapi.yml
  format: yaml
  label: adbtd Check API
  slug: adbtd-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-check-api-openapi.yml
- filename: adbtd-com-deliverability-api-openapi.yml
  format: yaml
  label: adbtd Deliverability API
  slug: adbtd-com-deliverability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-deliverability-api-openapi.yml
- filename: adbtd-com-domains-api-openapi.yml
  format: yaml
  label: adbtd Domains API
  slug: adbtd-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-domains-api-openapi.yml
- filename: adbtd-com-ips-api-openapi.yml
  format: yaml
  label: adbtd Ips API
  slug: adbtd-com-ips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-ips-api-openapi.yml
- filename: adbtd-com-mailboxes-api-openapi.yml
  format: yaml
  label: adbtd Mailboxes API
  slug: adbtd-com-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-mailboxes-api-openapi.yml
- filename: adbtd-com-me-api-openapi.yml
  format: yaml
  label: adbtd Me API
  slug: adbtd-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-me-api-openapi.yml
- filename: adbtd-com-messages-api-openapi.yml
  format: yaml
  label: adbtd Messages API
  slug: adbtd-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-messages-api-openapi.yml
consequence_counts:
  physical: 1
  read: 7
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: adbtd Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mailboxes/{id}/send
operation_count: 17
overview: 'adbtd exposes 17 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: adbtd
provider_slug: adbtd-com
slug: adbtd-com-agentic-access
source_filename: adbtd-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/adbtd-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 7\n    acting: 10\n  by_consequence:\n    read: 7\n    write: 9\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - workspace\n- path: /domains\n  method: get\n  operationId: listDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - workspace\n\
  - path: /domains\n  method: post\n  operationId: createDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - workspace\n- path: /domains/assign-ip\n  method: post\n  operationId: assignDomainIps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - workspace\n- path: /domains/{id}\n  method: delete\n  operationId: deleteDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - workspace\n- path: /ips\n  method: get\n  operationId: listIps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - workspace\n- path: /ips\n  method: post\n  operationId: createIps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - workspace\n- path: /ips/{id}\n  method: patch\n  operationId: updateIp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n    scope:\n    - workspace\n- path: /ips/{id}\n  method: delete\n  operationId: releaseIp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - workspace\n- path: /mailboxes\n  method: get\n  operationId: listMailboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - workspace\n- path: /mailboxes\n  method: post\n  operationId: createMailboxes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n    scope:\n    - workspace\n- path: /mailboxes/{id}\n  method: get\n  operationId: getMailbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - workspace\n- path: /mailboxes/{id}\n  method: delete\n  operationId: deleteMailbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - workspace\n- path: /mailboxes/{id}/messages\n  method: get\n  operationId: listMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - workspace\n- path: /mailboxes/{id}/messages/{uid}\n  method: get\n  operationId: getMessage\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - workspace\n- path: /mailboxes/{id}/send\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - workspace\n- path: /check\n  method: post\n  operationId: checkEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - workspace\n"
source_yaml_url: https://artifacts.apis.io/adbtd-com/agentic-access/adbtd-com-agentic-access.yml
summary_line: 17 operations · 10 acting
tags:
- Email Infrastructure
- SMTP
- IMAP
- Dedicated IP
- Deliverability
- Webhook
- MCP
---
