---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 12
api_specs:
- filename: cyclr-account-connector-custom-categories-api-openapi.yml
  format: yaml
  label: Cyclr Account Connector Custom Categories API
  slug: cyclr-account-connector-custom-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyclr/openapi/cyclr-account-connector-custom-categories-api-openapi.yml
- filename: cyclr-account-connector-properties-api-openapi.yml
  format: yaml
  label: Cyclr Account Connector Properties API
  slug: cyclr-account-connector-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyclr/openapi/cyclr-account-connector-properties-api-openapi.yml
- filename: cyclr-account-connectors-api-openapi.yml
  format: yaml
  label: Cyclr Account Connectors API
  slug: cyclr-account-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyclr/openapi/cyclr-account-connectors-api-openapi.yml
- filename: cyclr-account-custom-connectors-api-openapi.yml
  format: yaml
  label: Cyclr Account Custom Connectors API
  slug: cyclr-account-custom-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyclr/openapi/cyclr-account-custom-connectors-api-openapi.yml
- filename: cyclr-accounts-api-openapi.yml
  format: yaml
  label: Cyclr Accounts API
  slug: cyclr-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyclr/openapi/cyclr-accounts-api-openapi.yml
- filename: cyclr-authentication-api-openapi.yml
  format: yaml
  label: Cyclr Authentication API
  slug: cyclr-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyclr/openapi/cyclr-authentication-api-openapi.yml
- filename: cyclr-connectors-api-openapi.yml
  format: yaml
  label: Cyclr Connectors API
  slug: cyclr-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyclr/openapi/cyclr-connectors-api-openapi.yml
- filename: cyclr-custom-fields-api-openapi.yml
  format: yaml
  label: Cyclr Custom Fields API
  slug: cyclr-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyclr/openapi/cyclr-custom-fields-api-openapi.yml
- filename: cyclr-cycles-api-openapi.yml
  format: yaml
  label: Cyclr Cycles API
  slug: cyclr-cycles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyclr/openapi/cyclr-cycles-api-openapi.yml
- filename: cyclr-edges-api-openapi.yml
  format: yaml
  label: Cyclr Edges API
  slug: cyclr-edges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyclr/openapi/cyclr-edges-api-openapi.yml
- filename: cyclr-mcp-servers-api-openapi.yml
  format: yaml
  label: Cyclr MCP Servers API
  slug: cyclr-mcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyclr/openapi/cyclr-mcp-servers-api-openapi.yml
- filename: cyclr-methods-api-openapi.yml
  format: yaml
  label: Cyclr Methods API
  slug: cyclr-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyclr/openapi/cyclr-methods-api-openapi.yml
- filename: cyclr-steps-api-openapi.yml
  format: yaml
  label: Cyclr Steps API
  slug: cyclr-steps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyclr/openapi/cyclr-steps-api-openapi.yml
- filename: cyclr-templates-api-openapi.yml
  format: yaml
  label: Cyclr Templates API
  slug: cyclr-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyclr/openapi/cyclr-templates-api-openapi.yml
- filename: cyclr-transactions-api-openapi.yml
  format: yaml
  label: Cyclr Transactions API
  slug: cyclr-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyclr/openapi/cyclr-transactions-api-openapi.yml
- filename: cyclr-users-api-openapi.yml
  format: yaml
  label: Cyclr Users API
  slug: cyclr-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyclr/openapi/cyclr-users-api-openapi.yml
consequence_counts:
  physical: 2
  read: 12
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Cyclr Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /users/launch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /users/marketplace
operation_count: 28
overview: 'Cyclr exposes 28 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 14 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Cyclr
provider_slug: cyclr
slug: cyclr-agentic-access
source_filename: cyclr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/cyclr-cyclr-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    acting: 16\n    connected: 12\n  by_consequence:\n    write: 14\n    read: 12\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /oauth/token\n  method: post\n  operationId: getAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts\n  method: get\n  operationId: listAccounts\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts\n  method: post\n  operationId: createAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountId}\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{accountId}\n  method: put\n  operationId: updateAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /accounts/{accountId}\n  method: delete\n  operationId: deleteAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountId}/signintoken\n  method: post\n  operationId: getAccountSignInToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connectors\n  method: get\n  operationId: listConnectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connectors/{connectorId}\n  method:\
  \ get\n  operationId: getConnector\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connectors/{connectorId}/install\n  method: post\n  operationId: installConnector\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/connectors\n  method: get\n  operationId: listAccountConnectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/connectors/{installedConnectorId}\n  method: get\n  operationId: getAccountConnector\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /account/connectors/{installedConnectorId}\n  method: delete\n  operationId: deleteAccountConnector\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{templateId}\n  method: get\n  operationId: getTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{templateId}/install\n  method: post\n  operationId: installTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cycles\n  method: get\n  operationId: listCycles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cycles/{cycleId}\n  method: get\n  operationId: getCycle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cycles/{cycleId}\n  method: delete\n  operationId: deleteCycle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cycles/{cycleId}/activate\n\
  \  method: put\n  operationId: activateCycle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cycles/{cycleId}/deactivate\n  method: put\n  operationId: deactivateCycle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /steps/{stepId}/parameters\n  method: get\n  operationId: getStepParameters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /steps/{stepId}/parameters\n  method: put\n  operationId: updateStepParameters\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /steps/{stepId}/fieldmappings\n  method: get\n  operationId: getStepFieldMappings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /steps/{stepId}/fieldmappings\n  method: put\n  operationId: updateStepFieldMappings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/launch\n  method: post\n  operationId: deployLaunch\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/marketplace\n  method: post\n  operationId: deployMarketplace\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data\n  method: post\n  operationId: dataOnDemand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/cyclr/agentic-access/cyclr-agentic-access.yml
summary_line: 28 operations · 16 acting
tags:
- Connectors
- Custom Connectors
- Data Synchronization
- Embedded iPaaS
- Embedded SaaS Integration
- Embedded UI
- Integration Platform
- Integration
- Marketplace
- Authentication
- REST API
- Software-as-a-Service
- Templates
- Webhook
- White Label
- Workflows
---
