---
acting_count: 54
action_class_counts:
  acting: 54
  connected: 35
api_specs:
- filename: managemy-actionlog-api-openapi.yml
  format: yaml
  label: Managemy Action Log API
  slug: managemy-actionlog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-actionlog-api-openapi.yml
- filename: managemy-agency-api-openapi.yml
  format: yaml
  label: Managemy Agency API
  slug: managemy-agency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-agency-api-openapi.yml
- filename: managemy-app-api-openapi.yml
  format: yaml
  label: Managemy App API
  slug: managemy-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-app-api-openapi.yml
- filename: managemy-claim-api-openapi.yml
  format: yaml
  label: Managemy Claim API
  slug: managemy-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-claim-api-openapi.yml
- filename: managemy-config-api-openapi.yml
  format: yaml
  label: Managemy Config API
  slug: managemy-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-config-api-openapi.yml
- filename: managemy-customer-api-openapi.yml
  format: yaml
  label: Managemy Customer API
  slug: managemy-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-customer-api-openapi.yml
- filename: managemy-customeramend-api-openapi.yml
  format: yaml
  label: Managemy Customer Amend API
  slug: managemy-customeramend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-customeramend-api-openapi.yml
- filename: managemy-document-api-openapi.yml
  format: yaml
  label: Managemy Document API
  slug: managemy-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-document-api-openapi.yml
- filename: managemy-file-api-openapi.yml
  format: yaml
  label: Managemy File API
  slug: managemy-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-file-api-openapi.yml
- filename: managemy-message-api-openapi.yml
  format: yaml
  label: Managemy Message API
  slug: managemy-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-message-api-openapi.yml
- filename: managemy-payment-api-openapi.yml
  format: yaml
  label: Managemy Payment API
  slug: managemy-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-payment-api-openapi.yml
- filename: managemy-policy-api-openapi.yml
  format: yaml
  label: Managemy Policy API
  slug: managemy-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-policy-api-openapi.yml
- filename: managemy-policyamend-api-openapi.yml
  format: yaml
  label: Managemy Policy Amend API
  slug: managemy-policyamend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-policyamend-api-openapi.yml
- filename: managemy-quote-api-openapi.yml
  format: yaml
  label: Managemy Quote API
  slug: managemy-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-quote-api-openapi.yml
- filename: managemy-task-api-openapi.yml
  format: yaml
  label: Managemy Task API
  slug: managemy-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-task-api-openapi.yml
- filename: managemy-workspaceuser-api-openapi.yml
  format: yaml
  label: Managemy Workspace User API
  slug: managemy-workspaceuser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-workspaceuser-api-openapi.yml
consequence_counts:
  physical: 5
  read: 35
  write: 49
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Managemy Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /message/templates/trigger
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment/create/batch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment/delete/batch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /payment/update/batch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /ws-user/send-invite/batch
operation_count: 89
overview: 'Managemy exposes 89 API operations that an AI agent could call, of which 54 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 35 read, 49 write, and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Managemy
provider_slug: managemy
slug: managemy-agentic-access
source_filename: managemy-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/managemy-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 89\n  by_action_class:\n    acting: 54\n    connected: 35\n  by_consequence:\n    write: 49\n    read: 35\n    physical: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /customer/change-state\n  method: post\n  operationId: customer_changeACustomersStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/create/batch\n  method: post\n  operationId: customer_createCustomers\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/delete/batch\n  method: post\n  operationId: customer_deleteCustomers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/invite\n  method: post\n  operationId: customer_inviteCustomersToRegister\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /customer/read\n  method: get\n  operationId: customer_getACustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/read/list\n  method: get\n  operationId: customer_listCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/read/list\n  method: post\n  operationId: customer_listCustomersWithAllFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/reassign-agencies/batch\n  method: post\n  operationId: customer_reassignCustomersAgencies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/update/batch\n  method: put\n  operationId: customer_updateCustomers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /policy/add-agent-role/batch\n  method: post\n  operationId: policy_giveAgentsRolesOnPolicies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /policy/create/batch\n  method: post\n  operationId: policy_createPolicies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /policy/delete/batch\n  method: post\n  operationId: policy_deletePolicies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /policy/read\n  method: get\n  operationId: policy_getAPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /policy/read/list\n  method: get\n  operationId: policy_listPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /policy/remove-agent-role/batch\n  method: post\n  operationId: policy_removeAgentsRolesOnPolicies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /policy/update/batch\n  method: put\n  operationId: policy_updatePolicies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /docs/{entityType}/download/batch\n  method: get\n  operationId: document_downloadAllOfAnEntitysDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /docs/{entityType}/list\n  method: get\n  operationId: document_listAnEntitysDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /docs/delete/batch\n  method: post\n  operationId: document_deleteAnEntitysDocuments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /docs/download\n  method: get\n  operationId: document_downloadADocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /docs/update/batch\n  method: post\n  operationId: document_changeDocumentsFileLinks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /docs/upload/batch\n  method: post\n  operationId: document_addDocumentsToAnEntityFromFileLinks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /docs/upload/cloudfront/confirm/batch\n  method: post\n  operationId: document_confirmDirectUploadsAsEntityDocuments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /docs/upload/cloudfront/document-repository/confirm/batch\n  method: post\n  operationId: document_confirmDirectUploadsAsDocumentRepositoryFiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /docs/upload/cloudfront/url/batch\n  method: post\n  operationId: document_getUploadLinks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /file/url/batch\n  method: post\n  operationId: file_getDownloadLinksForFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /claim/create/batch\n  method: post\n  operationId: claim_createClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claim/delete/batch\n  method: post\n  operationId: claim_deleteClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claim/read\n  method: get\n  operationId: claim_getAClaim\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claim/read/list\n  method:\
  \ get\n  operationId: claim_listClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claim/update/batch\n  method: post\n  operationId: claim_updateClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quote/create/batch\n  method: post\n  operationId: quote_createQuotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quote/delete/batch\n  method: post\n  operationId: quote_deleteQuotes\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quote/read\n  method: get\n  operationId: quote_getAQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quote/read/list\n  method: get\n  operationId: quote_listQuotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quote/update/batch\n  method: post\n  operationId: quote_updateQuotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /policy-amend/create/batch\n  method: post\n  operationId: policyAmend_createPolicyAmendments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /policy-amend/delete/batch\n  method: post\n  operationId: policyAmend_deletePolicyAmendments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /policy-amend/read\n  method: get\n  operationId: policyAmend_getAPolicyAmendment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /policy-amend/read/list\n  method: get\n  operationId: policyAmend_listPolicyAmendments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /policy-amend/update/batch\n  method: put\n  operationId: policyAmend_updatePolicyAmendments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer-amend/create/batch\n  method: post\n  operationId: customerAmend_createCustomerAmendments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /customer-amend/delete/batch\n  method: post\n  operationId: customerAmend_deleteCustomerAmendments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer-amend/read\n  method: get\n  operationId: customerAmend_getACustomerAmendment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer-amend/read/list\n  method: get\n  operationId: customerAmend_listCustomerAmendments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer-amend/update/batch\n  method: put\n  operationId: customerAmend_updateCustomerAmendments\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment/{entityType}/list\n  method: get\n  operationId: payment_listAnEntitysPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment/create/batch\n  method: post\n  operationId: payment_createPayments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment/delete/batch\n  method: post\n  operationId:\
  \ payment_deletePayments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment/read\n  method: get\n  operationId: payment_getAPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment/update/batch\n  method: put\n  operationId: payment_updatePayments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /message/campaigns/create\n  method: post\n  operationId: message_scheduleACampaignMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /message/campaigns/delete\n  method: post\n  operationId: message_cancelACampaignMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /message/campaigns/read/list\n  method: get\n  operationId: message_listCampaignMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /message/campaigns/update\n\
  \  method: post\n  operationId: message_changeACampaignMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /message/templates/read/list\n  method: get\n  operationId: message_listMessageTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /message/templates/trigger\n  method: post\n  operationId: message_sendATemplatesMessageNow\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /task/create/batch\n  method: post\n  operationId: task_createTasks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /task/delete/batch\n  method: post\n  operationId: task_deleteTasks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /task/list\n  method: get\n  operationId: task_listTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /task/read\n  method: get\n  operationId: task_getATask\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /task/update/batch\n  method: put\n  operationId: task_updateTasks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agency/add-agents-relationship/batch\n  method: post\n  operationId: agency_addAgentRelationshipsWithinAgencies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agency/add-child-agency/batch\n  method: post\n  operationId: agency_addChildAgencies\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agency/agents-hierarchy\n  method: get\n  operationId: agency_getAnAgencysAgentHierarchy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agency/assign-agents/batch\n  method: post\n  operationId: agency_assignAgentsToAgencies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agency/create/batch\n  method: post\n  operationId: agency_createAgencies\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agency/delete/batch\n  method: post\n  operationId: agency_deleteAgencies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agency/read\n  method: get\n  operationId: agency_getAnAgency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agency/read/list\n  method: get\n  operationId: agency_listAgencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /agency/remove-agents-relationship/batch\n  method: post\n  operationId: agency_removeAgentRelationshipsWithinAgencies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agency/remove-agents/batch\n  method: post\n  operationId: agency_removeAgentsFromAgencies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agency/remove-child-agency/batch\n  method: post\n  operationId: agency_removeChildAgencies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agency/update/batch\n  method: put\n  operationId: agency_updateAgencies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ws-user/change-status/batch\n  method: post\n  operationId: workspaceUser_changeWorkspaceUsersStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ws-user/create/batch\n  method: post\n  operationId:\
  \ workspaceUser_createWorkspaceUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ws-user/delete/batch\n  method: post\n  operationId: workspaceUser_deleteWorkspaceUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ws-user/read\n  method: get\n  operationId: workspaceUser_getAWorkspaceUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ws-user/read/list\n  method: get\n  operationId: workspaceUser_listWorkspaceUsers\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ws-user/send-invite/batch\n  method: post\n  operationId: workspaceUser_inviteWorkspaceUsersToRegister\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ws-user/update/batch\n  method: put\n  operationId: workspaceUser_updateWorkspaceUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /config/form/{publicId}\n\
  \  method: get\n  operationId: config_getAForm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /config/product/{publicId}/workflows\n  method: get\n  operationId: config_listAProductsWorkflows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /config/products\n  method: get\n  operationId: config_listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /config/refs\n  method: get\n  operationId: config_getReferenceValues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /config/theme-packages\n  method: get\n  operationId: config_listThemePackages\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /log/read/list\n  method: get\n  operationId: actionLog_listActionLogEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clear-redis-cache\n  method: post\n  operationId: app_clearTheCache\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ping\n  method: get\n  operationId: app_checkTheApiIsUp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/managemy/agentic-access/managemy-agentic-access.yml
summary_line: 89 operations · 54 acting
tags:
- Insurance
- Carrier
- Software-as-a-Service
- Analytics
- Marketing
- Customer Experience
---
