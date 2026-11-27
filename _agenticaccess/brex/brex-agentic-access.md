---
acting_count: 27
action_class_counts:
  acting: 27
  connected: 25
api_specs:
- filename: brex-budget-programs-api-openapi.yml
  format: yaml
  label: Brex Budget Programs API
  slug: brex-budget-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brex/openapi/brex-budget-programs-api-openapi.yml
- filename: brex-budgets-api-openapi.yml
  format: yaml
  label: Brex Budgets API
  slug: brex-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brex/openapi/brex-budgets-api-openapi.yml
- filename: brex-spend-limits-api-openapi.yml
  format: yaml
  label: Brex Spend Limits API
  slug: brex-spend-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brex/openapi/brex-spend-limits-api-openapi.yml
- filename: brex-cards-api-openapi.yml
  format: yaml
  label: Brex Cards API
  slug: brex-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brex/openapi/brex-cards-api-openapi.yml
- filename: brex-companies-api-openapi.yml
  format: yaml
  label: Brex Companies API
  slug: brex-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brex/openapi/brex-companies-api-openapi.yml
- filename: brex-cost-centers-api-openapi.yml
  format: yaml
  label: Brex Cost Centers API
  slug: brex-cost-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brex/openapi/brex-cost-centers-api-openapi.yml
- filename: brex-departments-api-openapi.yml
  format: yaml
  label: Brex Departments API
  slug: brex-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brex/openapi/brex-departments-api-openapi.yml
- filename: brex-legal-entities-api-openapi.yml
  format: yaml
  label: Brex Legal Entities API
  slug: brex-legal-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brex/openapi/brex-legal-entities-api-openapi.yml
- filename: brex-locations-api-openapi.yml
  format: yaml
  label: Brex Locations API
  slug: brex-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brex/openapi/brex-locations-api-openapi.yml
- filename: brex-titles-api-openapi.yml
  format: yaml
  label: Brex Titles API
  slug: brex-titles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brex/openapi/brex-titles-api-openapi.yml
- filename: brex-users-api-openapi.yml
  format: yaml
  label: Brex Users API
  slug: brex-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brex/openapi/brex-users-api-openapi.yml
consequence_counts:
  physical: 1
  read: 25
  safety-critical: 1
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Brex Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/cards/{id}/terminate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/cards/{id}/secure_email
operation_count: 52
overview: 'Brex exposes 52 API operations that an AI agent could call, of which 27 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 25 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Brex
provider_slug: brex
slug: brex-agentic-access
source_filename: brex-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/brex-budget-programs-api-openapi.yml, openapi/brex-budgets-api-openapi.yml,\n  openapi/brex-cards-api-openapi.yml, openapi/brex-companies-api-openapi.yml, openapi/brex-cost-centers-api-openapi.yml,\n  openapi/brex-departments-api-openapi.yml, openapi/brex-legal-entities-api-openapi.yml, openapi/brex-locations-api-openapi.yml,\n  openapi/brex-spend-limits-api-openapi.yml, openapi/brex-titles-api-openapi.yml, openapi/brex-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 52\n  by_action_class:\n    connected: 25\n    acting: 27\n  by_consequence:\n    read: 25\n    write: 25\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path:\
  \ /v1/budget_programs\n  method: get\n  operationId: listBudgetPrograms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/budget_programs/{id}\n  method: get\n  operationId: getBudgetProgram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/budgets\n  method: get\n  operationId: listV1Budgets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/budgets\n  method: post\n  operationId: createV1Budget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/budgets/{id}\n  method: get\n  operationId: getV1Budget\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/budgets/{id}\n  method: put\n  operationId: updateV1Budget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/budgets/{id}/archive\n  method: post\n  operationId: archiveV1Budget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/budgets\n  method: get\n  operationId: listV2Budgets\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/budgets\n  method: post\n  operationId: createV2Budget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/budgets/{id}\n  method: get\n  operationId: getV2Budget\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/budgets/{id}\n  method: put\n  operationId: updateV2Budget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /v2/budgets/{id}/archive\n  method: post\n  operationId: archiveV2Budget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/cards\n  method: get\n  operationId: listCardsByUserId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - cards\n    - cards.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/cards\n  method: post\n  operationId: createCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - cards\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v2/cards/{id}\n  method: get\n  operationId: getCardById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - cards\n    - cards.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/cards/{id}\n  method: put\n  operationId: updateCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - cards\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/cards/{id}/lock\n  method: post\n  operationId: lockCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - cards\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v2/cards/{id}/pan\n  method: get\n  operationId: getCardNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - cards.pan\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/cards/{id}/secure_email\n  method: post\n  operationId: emailCardNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - cards.pan\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/cards/{id}/terminate\n  method: post\n  operationId: terminateCard\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - cards\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n\
  \      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/cards/{id}/unlock\n  method: post\n  operationId: unlockCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - cards\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/company\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - companies.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/cost_centers\n  method: get\n  operationId: listCostCenters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - cost_centers\n    - cost_centers.readonly\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v2/cost_centers/{id}\n  method: get\n  operationId: getCostCenterById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - cost_centers\n    - cost_centers.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/departments\n  method: get\n  operationId: listDepartments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - departments\n    - departments.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/departments\n  method: post\n  operationId: createDepartment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - departments\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/departments/{id}\n\
  \  method: get\n  operationId: getDepartmentById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - departments\n    - departments.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/departments/{id}\n  method: put\n  operationId: updateDepartment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - departments\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/departments/{id}\n  method: delete\n  operationId: deleteDepartment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - departments\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v2/legal_entities\n  method: get\n  operationId: listLegalEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - legal_entities\n    - legal_entities.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/legal_entities/{id}\n  method: get\n  operationId: getLegalEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - legal_entities\n    - legal_entities.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/locations\n  method: get\n  operationId: listLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - locations\n    - locations.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/locations\n  method: post\n  operationId: createLocation\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - locations\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/locations/{id}\n  method: get\n  operationId: getLocationById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - locations\n    - locations.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/locations/{id}\n  method: put\n  operationId: updateLocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - locations\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/locations/{id}\n  method: delete\n  operationId: deleteLocation\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - locations\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/spend_limits\n  method: get\n  operationId: listV2SpendLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/spend_limits\n  method: post\n  operationId: createV2SpendLimit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/spend_limits/{id}\n  method: get\n  operationId: getV2SpendLimit\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/spend_limits/{id}\n  method: put\n  operationId: updateV2SpendLimit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/spend_limits/{id}/archive\n  method: post\n  operationId: archiveV2SpendLimit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/titles\n  method: get\n  operationId: listTitles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - titles\n    - titles.readonly\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/titles\n  method: post\n  operationId: createTitle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - titles\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/titles/{id}\n  method: get\n  operationId: getTitleById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - titles\n    - titles.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/titles/{id}\n  method: put\n  operationId: updateTitle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - titles\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /v2/titles/{id}\n  method: delete\n  operationId: deleteTitle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - titles\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - users\n    - users.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users\n  method: post\n  operationId: createUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - users\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v2/users/create\n  method: post\n  operationId: addUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - users\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - users\n    - users.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{id}\n  method: get\n  operationId: getUserById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - users\n    - users.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{id}\n  method: put\n  operationId: updateUser\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - users\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/brex/agentic-access/brex-agentic-access.yml
summary_line: 52 operations · 27 acting · 1 human-in-the-loop
tags:
- Bill Pay
- Corporate Cards
- Expenses
- Reimbursement
- Spending
- Accounting
- Expense Management
---
