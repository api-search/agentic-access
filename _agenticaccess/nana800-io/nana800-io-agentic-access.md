---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 19
api_specs:
- filename: nana800-io-node-api-openapi.yml
  format: yaml
  label: nana800 Node API
  slug: nana800-io-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nana800-io/openapi/nana800-io-node-api-openapi.yml
- filename: nana800-io-node-process-api-openapi.yml
  format: yaml
  label: nana800 Node Process API
  slug: nana800-io-node-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nana800-io/openapi/nana800-io-node-process-api-openapi.yml
- filename: nana800-io-payment-account-api-openapi.yml
  format: yaml
  label: nana800 Payment Account API
  slug: nana800-io-payment-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nana800-io/openapi/nana800-io-payment-account-api-openapi.yml
- filename: nana800-io-project-api-openapi.yml
  format: yaml
  label: nana800 Project API
  slug: nana800-io-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nana800-io/openapi/nana800-io-project-api-openapi.yml
- filename: nana800-io-scheme-api-openapi.yml
  format: yaml
  label: nana800 Scheme API
  slug: nana800-io-scheme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nana800-io/openapi/nana800-io-scheme-api-openapi.yml
- filename: nana800-io-scheme-process-api-openapi.yml
  format: yaml
  label: nana800 Scheme Process API
  slug: nana800-io-scheme-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nana800-io/openapi/nana800-io-scheme-process-api-openapi.yml
consequence_counts:
  physical: 6
  read: 19
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: nana800 Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /payment_account/remove_payment_account/{user_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /payment_account/set_low_balance_threshold/{payment_account_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_account/update_auto_topup/{user_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_account/update_currency/{user_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_account/update_payment_account/{user_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_account/update_spending_cap/{user_id}
operation_count: 43
overview: 'nana800 exposes 43 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 18 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: nana800
provider_slug: nana800-io
slug: nana800-io-agentic-access
source_filename: nana800-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/nana800-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    acting: 24\n    connected: 19\n  by_consequence:\n    write: 18\n    read: 19\n    physical: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /project/create\n  method: post\n  operationId: ProjectController_createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /project/get/{project_id}\n  method: get\n  operationId: ProjectController_getProjectById\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /project/get_list_by_payment_account/{payment_account_id}\n  method: get\n  operationId: ProjectController_getProjectsListByPaymentAccountId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /project/update/{project_id}\n  method: put\n  operationId: ProjectController_updateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /project/delete/{project_id}\n  method: delete\n  operationId: ProjectController_deleteProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheme/create\n  method: post\n  operationId: SchemeController_createScheme\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheme/update/{scheme_id}\n  method: put\n  operationId: SchemeController_updateScheme\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheme/get/{scheme_id}\n  method: get\n  operationId:\
  \ SchemeController_getSchemeById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheme/project_list/{project_id}\n  method: get\n  operationId: SchemeController_getProjectSchemasList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheme/context_type/{scheme_id}\n  method: get\n  operationId: SchemeController_getSchemeContextType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheme/openapi/{scheme_id}\n  method: get\n  operationId: SchemeController_getSchemeOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheme/export/{scheme_id}\n  method: get\n  operationId:\
  \ SchemeController_exportScheme\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheme/import/{scheme_id}\n  method: post\n  operationId: SchemeController_importScheme\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheme/delete/{scheme_id}\n  method: delete\n  operationId: SchemeController_deleteScheme\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheme-process/get/{scheme_process_id}\n  method: get\n  operationId:\
  \ SchemeProcessController_getSchemeProcessById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheme-process/scheme_list_filtered\n  method: get\n  operationId: SchemeProcessController_getSchemeProcessByFilter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheme-process/delete/{scheme_process_id}\n  method: delete\n  operationId: SchemeProcessController_deleteSchemeProcessById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /node/create/trigger\n  method: post\n  operationId: NodeController_createTriggerNode\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /node/create/action\n  method: post\n  operationId: NodeController_createActionNode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /node/update/{node_id}\n  method: put\n  operationId: NodeController_updateNodeById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /node/connect_nodes\n\
  \  method: put\n  operationId: NodeController_connectNodeEdges\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /node/disconnect_nodes\n  method: put\n  operationId: NodeController_disconnectNodeEdges\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /node/find_existing_button_from/{node_id}\n  method: get\n  operationId: NodeController_findExistingButton\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /node/copy_node_create/{node_id}\n\
  \  method: post\n  operationId: NodeController_copyNodeCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /node/scheme_node_edges_list/{scheme_id}\n  method: get\n  operationId: NodeController_getSchemeNodeEdges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /node/get/{node_id}\n  method: get\n  operationId: NodeController_getNodeById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /node/update_config/{node_id}\n  method: put\n  operationId: NodeController_updateConfigById\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /node/update_positions\n  method: patch\n  operationId: NodeController_updateNodesPositions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /node/scheme_list/{scheme_id}\n  method: get\n  operationId: NodeController_getSchemeNodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /node/delete/{node_id}\n  method: delete\n  operationId: NodeController_deleteNodeById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /node-process/get/{node_process_id}\n  method: get\n  operationId: NodeProcessController_getNodeById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /node-process/scheme_list_filtered\n  method: get\n  operationId: NodeProcessController_getNodeProcessItemsByFilter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /node-process/delete/{node_process_id}\n  method: delete\n  operationId: NodeProcessController_deleteNodeById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_account/remove_payment_account/{user_id}\n  method: delete\n  operationId: PaymentAccountController_removePaymentAccountSavedPaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_account/update_payment_account/{user_id}\n  method: post\n  operationId: PaymentAccountController_updateUsersPaymentAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_account/get_user_payment_account/{user_id}\n  method: get\n  operationId: PaymentAccountController_getUserPaymentAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_account/get_project_payment_account/{project_id}\n  method: get\n  operationId: PaymentAccountController_getPaymentAccountByProjectId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_account/get_payment_account_transactions_history/{payment_account_id}\n  method: get\n  operationId: PaymentAccountController_getPaymentAccountTransactionsHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /payment_account/set_low_balance_threshold/{payment_account_id}\n  method: put\n  operationId: PaymentAccountController_setLowBalanceThreshold\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_account/get_payment_account_list_all\n  method: get\n  operationId: PaymentAccountController_getPaymentAccountListAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_account/update_spending_cap/{user_id}\n  method: post\n  operationId: PaymentAccountController_updateSpendingCap\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_account/update_auto_topup/{user_id}\n  method: post\n  operationId: PaymentAccountController_updateAutoTopup\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_account/update_currency/{user_id}\n  method: post\n  operationId: PaymentAccountController_updateCurrency\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nana800-io/agentic-access/nana800-io-agentic-access.yml
summary_line: 43 operations · 24 acting
tags:
- Company
- Automation
- No-Code
- Workflows
- Integration
- Analytics
- MCP
- Russia
---
