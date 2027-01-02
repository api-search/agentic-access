---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 12
api_specs:
- filename: copper-webhooks-api-openapi.yml
  format: yaml
  label: Copper Webhooks API
  slug: copper-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-webhooks-api-openapi.yml
- filename: copper-account-api-openapi.yml
  format: yaml
  label: Copper Account API
  slug: copper-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-account-api-openapi.yml
- filename: copper-custom-fields-api-openapi.yml
  format: yaml
  label: Copper Custom Fields API
  slug: copper-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-custom-fields-api-openapi.yml
- filename: copper-field-layouts-api-openapi.yml
  format: yaml
  label: Copper Field Layouts API
  slug: copper-field-layouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-field-layouts-api-openapi.yml
- filename: copper-related-items-api-openapi.yml
  format: yaml
  label: Copper Related Items API
  slug: copper-related-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-related-items-api-openapi.yml
- filename: copper-tags-api-openapi.yml
  format: yaml
  label: Copper Tags API
  slug: copper-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-tags-api-openapi.yml
- filename: copper-activities-api-openapi.yml
  format: yaml
  label: Copper Activities API
  slug: copper-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-activities-api-openapi.yml
- filename: copper-companies-api-openapi.yml
  format: yaml
  label: Copper Companies API
  slug: copper-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-companies-api-openapi.yml
- filename: copper-leads-api-openapi.yml
  format: yaml
  label: Copper Leads API
  slug: copper-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-leads-api-openapi.yml
- filename: copper-opportunities-api-openapi.yml
  format: yaml
  label: Copper Opportunities API
  slug: copper-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-opportunities-api-openapi.yml
- filename: copper-people-api-openapi.yml
  format: yaml
  label: Copper People API
  slug: copper-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-people-api-openapi.yml
- filename: copper-tasks-api-openapi.yml
  format: yaml
  label: Copper Tasks API
  slug: copper-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-tasks-api-openapi.yml
consequence_counts:
  read: 12
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Copper Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 31
overview: 'Copper exposes 31 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 19 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Copper
provider_slug: copper
slug: copper-agentic-access
source_filename: copper-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-09-23'\nmethod: generated\nsource: openapi/copper-activities-api-openapi.yml, openapi/copper-companies-api-openapi.yml,\n  openapi/copper-leads-api-openapi.yml, openapi/copper-opportunities-api-openapi.yml, openapi/copper-people-api-openapi.yml,\n  openapi/copper-tasks-api-openapi.yml, openapi/copper-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    acting: 19\n    connected: 12\n  by_consequence:\n    write: 19\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /activities\n  method: post\n  operationId: createActivity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /activities/search\n  method: post\n  operationId: searchActivities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/search\n  method: post\n  operationId: searchCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies\n  method: post\n  operationId: createCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/{id}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{id}\n  method: put\n  operationId: updateCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/{id}\n  method: delete\n  operationId: deleteCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /leads/search\n  method: post\n  operationId: searchLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /leads\n  method: post\n  operationId: createLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /leads/{id}\n  method: get\n  operationId: getLead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leads/{id}\n  method: put\n  operationId: updateLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /leads/{id}\n  method: delete\n  operationId: deleteLead\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /leads/{id}/convert\n  method: post\n  operationId: convertLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /opportunities/search\n  method: post\n  operationId: searchOpportunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /opportunities\n  method: post\n  operationId: createOpportunity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /opportunities/{id}\n  method: get\n  operationId: getOpportunity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /opportunities/{id}\n  method: put\n  operationId: updateOpportunity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /opportunities/{id}\n  method: delete\n  operationId: deleteOpportunity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people/search\n  method: post\n  operationId: searchPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people\n  method: post\n  operationId: createPerson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people/{id}\n  method: get\n  operationId: getPerson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{id}\n  method: put\n  operationId: updatePerson\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people/{id}\n  method: delete\n  operationId: deletePerson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/search\n  method: post\n  operationId: searchTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks\n  method: post\n  operationId: createTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{id}\n  method: put\n  operationId: updateTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}\n  method: delete\n  operationId: deleteTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/copper/agentic-access/copper-agentic-access.yml
summary_line: 31 operations · 19 acting
tags:
- Activities
- Companies
- Contact Relationship Management
- Contacts
- CRM
- Google Workspace
- Leads
- Opportunities
- People
- Project
- Sales
- Task
- Software-as-a-Service
- Marketing
---
