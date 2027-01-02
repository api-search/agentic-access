---
acting_count: 48
action_class_counts:
  acting: 48
  connected: 28
api_specs:
- filename: accountingkit-dev-attachments-api-openapi.yml
  format: yaml
  label: AccountingKit Attachments API
  slug: accountingkit-dev-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-attachments-api-openapi.yml
- filename: accountingkit-dev-authentication-api-openapi.yml
  format: yaml
  label: AccountingKit Authentication API
  slug: accountingkit-dev-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-authentication-api-openapi.yml
- filename: accountingkit-dev-automations-api-openapi.yml
  format: yaml
  label: AccountingKit Automations API
  slug: accountingkit-dev-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-automations-api-openapi.yml
- filename: accountingkit-dev-connections-api-openapi.yml
  format: yaml
  label: AccountingKit Connections API
  slug: accountingkit-dev-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-connections-api-openapi.yml
- filename: accountingkit-dev-health-api-openapi.yml
  format: yaml
  label: AccountingKit Health API
  slug: accountingkit-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-health-api-openapi.yml
- filename: accountingkit-dev-mcp-api-openapi.yml
  format: yaml
  label: AccountingKit MCP API
  slug: accountingkit-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-mcp-api-openapi.yml
- filename: accountingkit-dev-operations-api-openapi.yml
  format: yaml
  label: AccountingKit Operations API
  slug: accountingkit-dev-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-operations-api-openapi.yml
- filename: accountingkit-dev-provider-actions-api-openapi.yml
  format: yaml
  label: AccountingKit Provider Actions API
  slug: accountingkit-dev-provider-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-provider-actions-api-openapi.yml
- filename: accountingkit-dev-reports-api-openapi.yml
  format: yaml
  label: AccountingKit Reports API
  slug: accountingkit-dev-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-reports-api-openapi.yml
- filename: accountingkit-dev-resources-api-openapi.yml
  format: yaml
  label: AccountingKit Resources API
  slug: accountingkit-dev-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-resources-api-openapi.yml
- filename: accountingkit-dev-webhooks-api-openapi.yml
  format: yaml
  label: AccountingKit Webhooks API
  slug: accountingkit-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-webhooks-api-openapi.yml
consequence_counts:
  physical: 6
  read: 28
  safety-critical: 4
  write: 38
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: AccountingKit Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/connections/{connection_id}/mcp-tokens/{mcp_token_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/connections/{connection_id}/rillet/webhook
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/connections/{connection_id}/zoho-books/webhook
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/webhook-endpoints/{webhook_endpoint_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/connections/sandbox
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/connections/{connection_id}/campfire/write
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/connections/{connection_id}/credit_notes/{resource_id}/allocations
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/connections/{connection_id}/invoices/by-provider-id/{provider_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/connections/{connection_id}/invoices/{resource_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/connections/{connection_id}/{resource_type}/{resource_id}/attachments
operation_count: 76
overview: 'AccountingKit exposes 76 API operations that an AI agent could call, of which 48 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read, 38 write, 6 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AccountingKit
provider_slug: accountingkit-dev
slug: accountingkit-dev-agentic-access
source_filename: accountingkit-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/accountingkit-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 76\n  by_action_class:\n    connected: 28\n    acting: 48\n  by_consequence:\n    read: 28\n    write: 38\n    physical: 6\n    safety-critical: 4\n  human_in_the_loop_required: 4\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers\n\
  \  method: get\n  operationId: listProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connect-sessions\n  method: post\n  operationId: createConnectSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connect-sessions/sevdesk\n  method: post\n  operationId: authorizeSevdesk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections\n  method: get\n  operationId: listConnections\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/sandbox\n  method: post\n  operationId: createSandboxConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}\n  method: delete\n  operationId: disconnectConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/pennylane/actions\n  method: get\n  operationId:\
  \ getPennylaneActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/pennylane/read\n  method: post\n  operationId: readPennylane\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/pennylane/write\n  method: post\n  operationId: writePennylane\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/zoho-books/actions\n  method: get\n\
  \  operationId: getZohoBooksActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/zoho-books/read\n  method: post\n  operationId: readZohoBooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/zoho-books/write\n  method: post\n  operationId: writeZohoBooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/zoho-books/webhook\n\
  \  method: get\n  operationId: getZohoBooksWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/zoho-books/webhook\n  method: post\n  operationId: createZohoBooksWebhookSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/zoho-books/webhook\n  method: delete\n  operationId: deleteZohoBooksWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n\
  \    audit: required\n- path: /v1/connections/{connection_id}/rillet/webhook\n  method: get\n  operationId: getRilletWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/rillet/webhook\n  method: put\n  operationId: saveRilletWebhookToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/rillet/webhook\n  method: delete\n  operationId: deleteRilletWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/connections/{connection_id}/pennylane/changes\n  method: get\n  operationId: listPennylaneChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/sage-accounting/changes\n  method: get\n  operationId: listSageAccountingChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/sage-accounting/read\n  method: post\n  operationId: readSageAccounting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/connections/{connection_id}/sage-accounting/write\n  method: post\n  operationId: writeSageAccounting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/sage-intacct/read\n  method: post\n  operationId: readSageIntacct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/sage-intacct/write\n  method: post\n  operationId: writeSageIntacct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/odoo/read\n  method: post\n  operationId: readOdoo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/odoo/write\n  method: post\n  operationId: writeOdoo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/holded/read\n  method: post\n  operationId: readHolded\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/holded/write\n  method: post\n  operationId: writeHolded\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/sevdesk/read\n  method: post\n  operationId: readSevdesk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/connections/{connection_id}/sevdesk/write\n  method: post\n  operationId: writeSevdesk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/netsuite/read\n  method: post\n  operationId: readNetSuite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/netsuite/write\n  method: post\n  operationId: writeNetSuite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/acumatica/read\n  method: post\n  operationId: readAcumatica\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/acumatica/write\n  method: post\n  operationId: writeAcumatica\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/campfire/write\n  method: post\n  operationId: writeCampfire\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/campfire/writes/{operation_id}\n  method: get\n  operationId: getCampfireWrite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/fortnox/read\n  method: post\n  operationId: readFortnox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/moneybird/read\n\
  \  method: post\n  operationId: readMoneybird\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/fortnox/write\n  method: post\n  operationId: writeFortnox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/moneybird/write\n  method: post\n  operationId: writeMoneybird\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/capabilities\n  method: get\n  operationId: getConnectionCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/sync\n  method: post\n  operationId: syncConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/{resource_type}\n  method: get\n  operationId: listResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/{resource_type}\n\
  \  method: post\n  operationId: createResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/{resource_type}/search\n  method: post\n  operationId: searchResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/{resource_type}/{resource_id}\n  method: get\n  operationId: getResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/{resource_type}/{resource_id}\n  method: patch\n  operationId: updateResource\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/{resource_type}/{resource_id}\n  method: delete\n  operationId: deleteResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/{resource_type}/by-provider-id/{provider_id}\n  method: get\n  operationId: getResourceByProviderId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/invoices/{resource_id}/cancel\n  method:\
  \ post\n  operationId: cancelInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/invoices/by-provider-id/{provider_id}/cancel\n  method: post\n  operationId: cancelInvoiceByProviderId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/credit_notes/{resource_id}/allocations\n  method: post\n  operationId: allocateCreditNote\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/credit_notes/{resource_id}/allocations/{allocation_id}\n  method: delete\n  operationId: deleteCreditNoteAllocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/{resource_type}/{resource_id}/attachments\n  method: get\n  operationId: listAttachments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/connections/{connection_id}/{resource_type}/{resource_id}/attachments\n  method: post\n  operationId: uploadAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/{resource_type}/{resource_id}/attachments/{attachment_id}\n  method: get\n  operationId: downloadAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/provider-actions/{action}\n  method: post\n  operationId: executeProviderAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/reports/profit-and-loss\n  method: get\n  operationId: getProfitAndLossReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/reports/balance-sheet\n  method: get\n  operationId: getBalanceSheetReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/reports/cash-flow\n  method: get\n  operationId: getCashFlowReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/reports/trial-balance\n\
  \  method: get\n  operationId: getTrialBalanceReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/reports/aged-receivables\n  method: get\n  operationId: getAgedReceivablesReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/reports/aged-payables\n  method: get\n  operationId: getAgedPayablesReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/mcp-tokens\n  method: get\n  operationId: listConnectionMcpTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connection_id}/mcp-tokens\n\
  \  method: post\n  operationId: createConnectionMcpToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connection_id}/mcp-tokens/{mcp_token_id}\n  method: delete\n  operationId: revokeConnectionMcpToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/automations\n  method: post\n  operationId: createAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/{operation_id}\n  method: get\n  operationId: getOperation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/{operation_id}/replay\n  method: post\n  operationId: replayOperation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints\n  method: get\n  operationId: listWebhookEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-endpoints\n  method: post\n  operationId:\
  \ createWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints/{webhook_endpoint_id}\n  method: delete\n  operationId: disableWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/webhook-deliveries\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-deliveries/{delivery_id}/replay\n\
  \  method: post\n  operationId: replayWebhookDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/accountingkit-dev/agentic-access/accountingkit-dev-agentic-access.yml
summary_line: 76 operations · 48 acting · 4 human-in-the-loop
tags:
- Company
- Accounting
- Unified API
- Invoicing
- MCP
- Financial Data
- Integration
- Software-as-a-Service
---
