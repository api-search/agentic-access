---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 25
api_specs:
- filename: inboxapp-account-links-api-openapi.yml
  format: yaml
  label: Inboxapp Account Links API
  slug: inboxapp-account-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-account-links-api-openapi.yml
- filename: inboxapp-colors-api-openapi.yml
  format: yaml
  label: Inboxapp Colors API
  slug: inboxapp-colors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-colors-api-openapi.yml
- filename: inboxapp-contacts-api-openapi.yml
  format: yaml
  label: Inboxapp Contacts API
  slug: inboxapp-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-contacts-api-openapi.yml
- filename: inboxapp-events-api-openapi.yml
  format: yaml
  label: Inboxapp Events API
  slug: inboxapp-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-events-api-openapi.yml
- filename: inboxapp-members-api-openapi.yml
  format: yaml
  label: Inboxapp Members API
  slug: inboxapp-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-members-api-openapi.yml
- filename: inboxapp-messages-api-openapi.yml
  format: yaml
  label: Inboxapp Messages API
  slug: inboxapp-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-messages-api-openapi.yml
- filename: inboxapp-people-api-openapi.yml
  format: yaml
  label: Inboxapp People API
  slug: inboxapp-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-people-api-openapi.yml
- filename: inboxapp-platforms-api-openapi.yml
  format: yaml
  label: Inboxapp Platforms API
  slug: inboxapp-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-platforms-api-openapi.yml
- filename: inboxapp-relationships-api-openapi.yml
  format: yaml
  label: Inboxapp Relationships API
  slug: inboxapp-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-relationships-api-openapi.yml
- filename: inboxapp-statuses-api-openapi.yml
  format: yaml
  label: Inboxapp Statuses API
  slug: inboxapp-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-statuses-api-openapi.yml
- filename: inboxapp-tags-api-openapi.yml
  format: yaml
  label: Inboxapp Tags API
  slug: inboxapp-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-tags-api-openapi.yml
- filename: inboxapp-team-api-openapi.yml
  format: yaml
  label: Inboxapp Team API
  slug: inboxapp-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-team-api-openapi.yml
- filename: inboxapp-threads-api-openapi.yml
  format: yaml
  label: Inboxapp Threads API
  slug: inboxapp-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-threads-api-openapi.yml
- filename: inboxapp-views-api-openapi.yml
  format: yaml
  label: Inboxapp Views API
  slug: inboxapp-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-views-api-openapi.yml
consequence_counts:
  physical: 3
  read: 25
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Inboxapp Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /connection-requests
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /threads/{threadId}/typing
operation_count: 47
overview: 'Inboxapp exposes 47 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 19 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Inboxapp
provider_slug: inboxapp
slug: inboxapp-agentic-access
source_filename: inboxapp-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: generated\nsource: openapi/inboxapp-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 47\n  by_action_class:\n    connected: 25\n    acting: 22\n  by_consequence:\n    read: 25\n    write: 19\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /platforms\n  method: get\n  operationId: platforms.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team\n  method: get\n  operationId: team.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /members\n  method: get\n  operationId:\
  \ team.listMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /members/{memberId}\n  method: get\n  operationId: team.getMember\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account-links\n  method: get\n  operationId: accountLinks.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account-links/{accountLinkId}\n  method: get\n  operationId: accountLinks.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts\n  method: get\n  operationId: contacts.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/suggestions\n  method: get\n  operationId: contacts.listSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/suggestions/decide\n  method: post\n  operationId: contacts.decideSuggestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{contactId}\n  method: get\n  operationId: contacts.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{contactId}\n  method: patch\n  operationId: contacts.update\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{contactId}/merge\n  method: post\n  operationId: contacts.merge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{contactId}/profiles\n  method: post\n  operationId: contacts.linkProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{contactId}/profiles/{profileId}\n\
  \  method: delete\n  operationId: contacts.unlinkProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{contactId}/tags/{tagRef}\n  method: put\n  operationId: contacts.addTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{contactId}/tags/{tagRef}\n  method: delete\n  operationId: contacts.removeTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people\n  method: get\n  operationId: people.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threads\n  method: get\n  operationId: threads.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threads/search\n  method: get\n  operationId: threads.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threads/count\n  method: get\n  operationId: threads.count\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threads/{threadId}\n  method: get\n  operationId: threads.get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threads/{threadId}\n  method: patch\n  operationId: threads.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threads/{threadId}\n  method: delete\n  operationId: threads.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threads/{threadId}/typing\n  method: post\n  operationId: threads.typing\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /views\n  method: get\n  operationId: views.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threads/{threadId}/messages\n  method: get\n  operationId: messages.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages/{messageId}\n  method: get\n  operationId: messages.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages/{messageId}\n  method: patch\n  operationId: messages.edit\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/{messageId}\n  method: delete\n  operationId: messages.unsend\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages\n  method: post\n  operationId: messages.send\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /messages/{messageId}/history\n  method: get\n  operationId: messages.history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages/{messageId}/reactions\n  method: post\n  operationId: messages.react\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/{messageId}/reactions\n  method: delete\n  operationId: messages.unreact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/{messageId}/attachments/{index}\n\
  \  method: get\n  operationId: messages.attachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connection-requests\n  method: post\n  operationId: relationships.connect\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags\n  method: get\n  operationId: tags.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags\n  method: post\n  operationId: tags.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{tagRef}\n  method: get\n  operationId: tags.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{tagRef}\n  method: patch\n  operationId: tags.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{tagRef}\n  method: delete\n  operationId: tags.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /statuses\n  method: get\n  operationId: statuses.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statuses\n  method: post\n  operationId: statuses.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /statuses/{statusRef}\n  method: get\n  operationId: statuses.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statuses/{statusRef}\n  method: patch\n  operationId: statuses.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /statuses/{statusRef}\n  method: delete\n  operationId: statuses.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /colors\n  method: get\n  operationId: colors.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: events.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/inboxapp/agentic-access/inboxapp-agentic-access.yml
summary_line: 47 operations · 22 acting
tags:
- Company
- CRM
- Messaging
- Sales
- Collaboration
---
