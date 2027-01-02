---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 19
api_specs:
- filename: heylinked-io-campaigns-api-openapi.yml
  format: yaml
  label: HeyLinked Campaigns API
  slug: heylinked-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-campaigns-api-openapi.yml
- filename: heylinked-io-companies-api-openapi.yml
  format: yaml
  label: HeyLinked Companies API
  slug: heylinked-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-companies-api-openapi.yml
- filename: heylinked-io-crm-api-openapi.yml
  format: yaml
  label: HeyLinked CRM API
  slug: heylinked-io-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-crm-api-openapi.yml
- filename: heylinked-io-inquiries-api-openapi.yml
  format: yaml
  label: HeyLinked Inquiries API
  slug: heylinked-io-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-inquiries-api-openapi.yml
- filename: heylinked-io-lists-api-openapi.yml
  format: yaml
  label: HeyLinked Lists API
  slug: heylinked-io-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-lists-api-openapi.yml
- filename: heylinked-io-me-api-openapi.yml
  format: yaml
  label: HeyLinked Me API
  slug: heylinked-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-me-api-openapi.yml
- filename: heylinked-io-options-api-openapi.yml
  format: yaml
  label: HeyLinked Options API
  slug: heylinked-io-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-options-api-openapi.yml
- filename: heylinked-io-people-api-openapi.yml
  format: yaml
  label: HeyLinked People API
  slug: heylinked-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-people-api-openapi.yml
- filename: heylinked-io-replies-api-openapi.yml
  format: yaml
  label: HeyLinked Replies API
  slug: heylinked-io-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-replies-api-openapi.yml
- filename: heylinked-io-saved-searches-api-openapi.yml
  format: yaml
  label: HeyLinked Saved Searches API
  slug: heylinked-io-saved-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-saved-searches-api-openapi.yml
- filename: heylinked-io-signals-api-openapi.yml
  format: yaml
  label: HeyLinked Signals API
  slug: heylinked-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-signals-api-openapi.yml
- filename: heylinked-io-unlocks-api-openapi.yml
  format: yaml
  label: HeyLinked Unlocks API
  slug: heylinked-io-unlocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-unlocks-api-openapi.yml
- filename: heylinked-io-webhooks-api-openapi.yml
  format: yaml
  label: HeyLinked Webhooks API
  slug: heylinked-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-webhooks-api-openapi.yml
consequence_counts:
  read: 19
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HeyLinked Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 30
overview: 'HeyLinked exposes 30 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HeyLinked
provider_slug: heylinked-io
slug: heylinked-io-agentic-access
source_filename: heylinked-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/heylinked-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 19\n    acting: 11\n  by_consequence:\n    read: 19\n    write: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/companies\n  method: get\n  operationId: companiesSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{uid}\n  method: get\n  operationId: companiesGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/companies/{uid}/unlock\n  method: post\n  operationId: companiesUnlock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - unlock\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/people\n  method: get\n  operationId: peopleSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/people/{id}\n  method: get\n  operationId: peopleGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/people/{id}/unlock\n  method: post\n  operationId: peopleUnlock\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - unlock\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/unlocks\n  method: get\n  operationId: unlocksList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/options\n  method: get\n  operationId: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: get\n  operationId: me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns\n\
  \  method: get\n  operationId: campaignsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns\n  method: post\n  operationId: campaignsCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - campaigns\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{id}\n  method: get\n  operationId: campaignsGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{id}/status\n  method: post\n  operationId: campaignsStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - campaigns\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{id}/recipients\n  method: post\n  operationId: campaignsEnroll\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - campaigns\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/replies\n  method: get\n  operationId: repliesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/replies\n  method: post\n  operationId: repliesMark\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - campaigns\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lists\n  method: get\n  operationId: listsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/saved-searches\n  method: get\n  operationId: searchesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/signals\n  method: get\n  operationId: signalsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/signals\n  method: post\n\
  \  operationId: signalsCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - signals\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/crm/ping\n  method: get\n  operationId: crmPing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - campaigns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/crm/contacts\n  method: post\n  operationId: crmContacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - campaigns\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/inquiries\n  method: get\n  operationId:\
  \ inquiriesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/inquiries/{id}\n  method: get\n  operationId: inquiriesGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/inquiries/{id}\n  method: patch\n  operationId: inquiriesUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - campaigns\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lists/{id}\n  method: get\n  operationId: listsGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n   \
  \ - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lists/{id}/members\n  method: get\n  operationId: listsMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: get\n  operationId: webhooksList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: webhooksCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - campaigns\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}\n  method: delete\n  operationId: webhooksDelete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - campaigns\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/heylinked-io/agentic-access/heylinked-io-agentic-access.yml
summary_line: 30 operations · 11 acting
tags:
- Company
- Lead Generation
- Sales
- Outbound
- Email Marketing
- B2B Data
- MCP
- Switzerland
---
