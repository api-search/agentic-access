---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 13
api_specs:
- filename: soraban-advisors-api-openapi.yml
  format: yaml
  label: Soraban Advisors API
  slug: soraban-advisors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-advisors-api-openapi.yml
- filename: soraban-clients-api-openapi.yml
  format: yaml
  label: Soraban Clients API
  slug: soraban-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-clients-api-openapi.yml
- filename: soraban-documents-api-openapi.yml
  format: yaml
  label: Soraban Documents API
  slug: soraban-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-documents-api-openapi.yml
- filename: soraban-entities-api-openapi.yml
  format: yaml
  label: Soraban Entities API
  slug: soraban-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-entities-api-openapi.yml
- filename: soraban-entity-firm-roles-api-openapi.yml
  format: yaml
  label: Soraban Entity firm roles API
  slug: soraban-entity-firm-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-entity-firm-roles-api-openapi.yml
- filename: soraban-entity-tags-api-openapi.yml
  format: yaml
  label: Soraban Entity tags API
  slug: soraban-entity-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-entity-tags-api-openapi.yml
- filename: soraban-entity-users-api-openapi.yml
  format: yaml
  label: Soraban Entity users API
  slug: soraban-entity-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-entity-users-api-openapi.yml
- filename: soraban-firm-roles-api-openapi.yml
  format: yaml
  label: Soraban Firm roles API
  slug: soraban-firm-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-firm-roles-api-openapi.yml
- filename: soraban-questionnaires-api-openapi.yml
  format: yaml
  label: Soraban Questionnaires API
  slug: soraban-questionnaires-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-questionnaires-api-openapi.yml
- filename: soraban-tax-returns-api-openapi.yml
  format: yaml
  label: Soraban Tax returns API
  slug: soraban-tax-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-tax-returns-api-openapi.yml
- filename: soraban-webhooks-api-openapi.yml
  format: yaml
  label: Soraban Webhooks API
  slug: soraban-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 13
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Soraban Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /clients/{id}/send_login_info
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /questionnaires/send_questionnaire_api
operation_count: 29
overview: 'Soraban exposes 29 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 14 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Soraban
provider_slug: soraban
slug: soraban-agentic-access
source_filename: soraban-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/soraban-api-openapi.yml, openapi/soraban-private-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 13\n    acting: 16\n  by_consequence:\n    read: 13\n    write: 14\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /advisors\n  method: get\n  operationId: listAdvisors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients\n  method: get\n  operationId: listClients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /clients\n  method: post\n  operationId: createClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{id}\n  method: get\n  operationId: getClient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{id}\n  method: patch\n  operationId: updateClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{id}\n  method: delete\n  operationId: deleteClient\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{id}/send_login_info\n  method: post\n  operationId: sendClientLoginInfo\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/get_download_link\n  method: get\n  operationId: getDocumentDownloadLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities\n  method: get\n  operationId: listEntities\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities\n  method: post\n  operationId: createEntity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entity_id}/firm_role_assignments\n  method: get\n  operationId: listEntityFirmRoleAssignments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entity_id}/firm_role_assignments\n  method: post\n  operationId: createEntityFirmRoleAssignment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entity_id}/firm_role_assignments/{id}\n  method: delete\n  operationId: deleteEntityFirmRoleAssignment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entity_id}/tags\n  method: get\n  operationId: listEntityTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entity_id}/tags\n  method: post\n  operationId: createEntityTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entity_id}/tags/{id}\n  method: delete\n  operationId: deleteEntityTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entity_id}/users\n  method: post\n  operationId: createEntityUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{id}\n  method: get\n  operationId: getEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /entities/{id}\n  method: patch\n  operationId: updateEntity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /firm_roles\n  method: get\n  operationId: listFirmRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /questionnaires\n  method: get\n  operationId: listQuestionnaires\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /questionnaires/answer_question_public\n  method: post\n  operationId: answerQuestionnaireQuestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /questionnaires/send_questionnaire_api\n  method: post\n  operationId: sendQuestionnaire\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /questionnaires/{id}\n  method: get\n  operationId: getQuestionnaire\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tax_returns\n  method: get\n  operationId: listTaxReturns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /tax_returns\n  method: post\n  operationId: createTaxReturn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tax_returns/{id}\n  method: get\n  operationId: getTaxReturn\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tax_returns/{id}\n  method: delete\n  operationId: deleteTaxReturn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{id}/documents\n\
  \  method: post\n  operationId: post_entities-id-documents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/soraban/agentic-access/soraban-agentic-access.yml
summary_line: 29 operations · 16 acting
tags:
- Company
- Tax
- Accounting
- Tax Preparation
- Workflow Automation
- Webhook
- Artificial Intelligence
- Document Management
- Fintech
---
