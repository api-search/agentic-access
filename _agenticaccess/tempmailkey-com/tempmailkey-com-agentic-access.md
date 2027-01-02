---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 12
api_specs:
- filename: tempmailkey-com-domains-api-openapi.yml
  format: yaml
  label: Tempmailkey Domains API
  slug: tempmailkey-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-domains-api-openapi.yml
- filename: tempmailkey-com-health-api-openapi.yml
  format: yaml
  label: Tempmailkey Health API
  slug: tempmailkey-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-health-api-openapi.yml
- filename: tempmailkey-com-inbox-api-openapi.yml
  format: yaml
  label: Tempmailkey Inbox API
  slug: tempmailkey-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-inbox-api-openapi.yml
- filename: tempmailkey-com-limits-api-openapi.yml
  format: yaml
  label: Tempmailkey Limits API
  slug: tempmailkey-com-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-limits-api-openapi.yml
- filename: tempmailkey-com-messages-api-openapi.yml
  format: yaml
  label: Tempmailkey Messages API
  slug: tempmailkey-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-messages-api-openapi.yml
- filename: tempmailkey-com-openapi-json-api-openapi.yml
  format: yaml
  label: Tempmailkey Openapi.json API
  slug: tempmailkey-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-openapi-json-api-openapi.yml
- filename: tempmailkey-com-paid-api-api-openapi.yml
  format: yaml
  label: Tempmailkey Paid API
  slug: tempmailkey-com-paid-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-paid-api-api-openapi.yml
- filename: tempmailkey-com-tempmailkey-api-api-openapi.yml
  format: yaml
  label: Tempmailkey Tempmailkey API
  slug: tempmailkey-com-tempmailkey-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-tempmailkey-api-api-openapi.yml
consequence_counts:
  read: 12
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tempmailkey Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'Tempmailkey exposes 20 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tempmailkey
provider_slug: tempmailkey-com
slug: tempmailkey-com-agentic-access
source_filename: tempmailkey-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: generated\nsource: openapi/tempmailkey-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 12\n    acting: 8\n  by_consequence:\n    read: 12\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1\n  method: get\n  operationId: apiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/inbox\n  method: post\n  operationId: createInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/inbox\n  method: get\n  operationId: getInbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/inbox\n  method: delete\n  operationId: deleteInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/inbox/wait\n  method: get\n  operationId: waitForMail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/inbox/switch\n  method: post\n  operationId: switchDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/inbox/extend\n  method: post\n  operationId: extendInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/messages/{id}\n  method: get\n  operationId: getMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domains\n  method: get\n  operationId: listDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/limits\n\
  \  method: get\n  operationId: getLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/paid\n  method: get\n  operationId: paidInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/paid/inbox\n  method: post\n  operationId: createPaidInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/paid/packs/50\n  method: post\n  operationId: buyPack50\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/paid/packs/1000\n  method: post\n  operationId: buyPack1000\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/paid/balance\n  method: get\n  operationId: paidBalance\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/paid/domains\n  method: get\n  operationId: paidDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/paid/inbox/reopen\n  method: get\n  operationId: checkReopen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/paid/inbox/reopen\n  method: post\n  operationId: reopenPaidInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tempmailkey-com/agentic-access/tempmailkey-com-agentic-access.yml
summary_line: 20 operations · 8 acting
tags:
- Email
- Temporary
- Privacy
- API
- Free
---
