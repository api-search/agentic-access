---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 10
api_specs:
- filename: sagaris-activities-api-openapi.yml
  format: yaml
  label: SAGARIS Activities API
  slug: sagaris-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-activities-api-openapi.yml
- filename: sagaris-calls-api-openapi.yml
  format: yaml
  label: SAGARIS Calls API
  slug: sagaris-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-calls-api-openapi.yml
- filename: sagaris-contacts-api-openapi.yml
  format: yaml
  label: SAGARIS Contacts API
  slug: sagaris-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-contacts-api-openapi.yml
- filename: sagaris-deals-api-openapi.yml
  format: yaml
  label: SAGARIS Deals API
  slug: sagaris-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-deals-api-openapi.yml
- filename: sagaris-sequences-api-openapi.yml
  format: yaml
  label: SAGARIS Sequences API
  slug: sagaris-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-sequences-api-openapi.yml
- filename: sagaris-social-checklist-api-openapi.yml
  format: yaml
  label: SAGARIS Social checklist API
  slug: sagaris-social-checklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-social-checklist-api-openapi.yml
- filename: sagaris-suppression-api-openapi.yml
  format: yaml
  label: SAGARIS Suppression API
  slug: sagaris-suppression-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-suppression-api-openapi.yml
- filename: sagaris-linked-in-api-openapi.yml
  format: yaml
  label: SAGARIS Linked In API
  slug: sagaris-linked-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-linked-in-api-openapi.yml
consequence_counts:
  read: 10
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SAGARIS Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'SAGARIS exposes 21 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SAGARIS
provider_slug: sagaris
slug: sagaris-agentic-access
source_filename: sagaris-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/sagaris-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 10\n    acting: 11\n  by_consequence:\n    read: 10\n    write: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /linkedin/actions\n  method: get\n  operationId: getLinkedinActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - linkedin.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /linkedin/actions\n  method: post\n  operationId: manageLinkedinExecution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - linkedin.execute\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts\n  method: get\n  operationId: listContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts\n  method: post\n  operationId: createContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/assert\n  method: put\n  operationId: assertContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts.write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/query\n  method: post\n  operationId: queryContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{id}\n  method: get\n  operationId: getContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{id}\n  method: patch\n  operationId: updateContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{id}/activities\n  method: post\n  operationId: logContactActivity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - activities.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{id}/tags\n  method: post\n  operationId: addContactTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deals\n  method: post\n  operationId: createDeal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - deals.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sequences\n  method: get\n  operationId: listSequences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sequences.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sequences/enroll\n  method: post\n  operationId: enrollInSequence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sequences.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calls\n  method: get\n  operationId: listCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - calls.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calls/{id}\n  method: get\n  operationId: getCall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - calls.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /suppression\n  method: post\n  operationId: addSuppression\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - suppression.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /social/checklist/items\n  method: get\n  operationId: listSocialChecklistItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - social_checklist.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /social/checklist/due\n\
  \  method: get\n  operationId: listDueSocialChecklistItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - social_checklist.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /social/checklist/items/{id}/context\n  method: get\n  operationId: getSocialChecklistItemContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - social_checklist.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /social/checklist/items/{id}/submissions\n  method: post\n  operationId: submitSocialChecklistItemOutput\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - social_checklist.submit\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /social/checklist/items/{id}/evidence\n\
  \  method: post\n  operationId: recordSocialChecklistItemEvidence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - social_checklist.record\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sagaris/agentic-access/sagaris-agentic-access.yml
summary_line: 21 operations · 11 acting
tags:
- CRM
- Sales
- Revenue Operations
- MCP
- AI Agents
---
