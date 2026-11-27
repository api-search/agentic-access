---
acting_count: 38
action_class_counts:
  acting: 38
  connected: 33
api_specs:
- filename: ai2fin-com-ai-analysis-api-openapi.yml
  format: yaml
  label: AI2Fin AI Analysis API
  slug: ai2fin-com-ai-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai2fin-com/openapi/ai2fin-com-ai-analysis-api-openapi.yml
- filename: ai2fin-com-ai-assistant-api-openapi.yml
  format: yaml
  label: AI2Fin AI Assistant API
  slug: ai2fin-com-ai-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai2fin-com/openapi/ai2fin-com-ai-assistant-api-openapi.yml
- filename: ai2fin-com-ai-services-api-openapi.yml
  format: yaml
  label: AI2Fin AI Services API
  slug: ai2fin-com-ai-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai2fin-com/openapi/ai2fin-com-ai-services-api-openapi.yml
- filename: ai2fin-com-analytics-reports-api-openapi.yml
  format: yaml
  label: AI2Fin Analytics & Reports API
  slug: ai2fin-com-analytics-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai2fin-com/openapi/ai2fin-com-analytics-reports-api-openapi.yml
- filename: ai2fin-com-authentication-api-openapi.yml
  format: yaml
  label: AI2Fin Authentication API
  slug: ai2fin-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai2fin-com/openapi/ai2fin-com-authentication-api-openapi.yml
- filename: ai2fin-com-automation-api-openapi.yml
  format: yaml
  label: AI2Fin Automation API
  slug: ai2fin-com-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai2fin-com/openapi/ai2fin-com-automation-api-openapi.yml
- filename: ai2fin-com-bank-transactions-api-openapi.yml
  format: yaml
  label: AI2Fin Bank Transactions API
  slug: ai2fin-com-bank-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai2fin-com/openapi/ai2fin-com-bank-transactions-api-openapi.yml
- filename: ai2fin-com-bills-recurring-payments-api-openapi.yml
  format: yaml
  label: AI2Fin Bills & Recurring Payments API
  slug: ai2fin-com-bills-recurring-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai2fin-com/openapi/ai2fin-com-bills-recurring-payments-api-openapi.yml
- filename: ai2fin-com-categories-api-openapi.yml
  format: yaml
  label: AI2Fin Categories API
  slug: ai2fin-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai2fin-com/openapi/ai2fin-com-categories-api-openapi.yml
- filename: ai2fin-com-expenses-api-openapi.yml
  format: yaml
  label: AI2Fin Expenses API
  slug: ai2fin-com-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai2fin-com/openapi/ai2fin-com-expenses-api-openapi.yml
- filename: ai2fin-com-gst-tax-api-openapi.yml
  format: yaml
  label: AI2Fin GST & Tax API
  slug: ai2fin-com-gst-tax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai2fin-com/openapi/ai2fin-com-gst-tax-api-openapi.yml
- filename: ai2fin-com-mcp-server-api-openapi.yml
  format: yaml
  label: AI2Fin MCP Server API
  slug: ai2fin-com-mcp-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai2fin-com/openapi/ai2fin-com-mcp-server-api-openapi.yml
- filename: ai2fin-com-receipts-attachments-api-openapi.yml
  format: yaml
  label: AI2Fin Receipts & Attachments API
  slug: ai2fin-com-receipts-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai2fin-com/openapi/ai2fin-com-receipts-attachments-api-openapi.yml
- filename: ai2fin-com-search-api-openapi.yml
  format: yaml
  label: AI2Fin Search API
  slug: ai2fin-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai2fin-com/openapi/ai2fin-com-search-api-openapi.yml
- filename: ai2fin-com-smart-categories-api-openapi.yml
  format: yaml
  label: AI2Fin Smart Categories API
  slug: ai2fin-com-smart-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai2fin-com/openapi/ai2fin-com-smart-categories-api-openapi.yml
- filename: ai2fin-com-subscription-api-openapi.yml
  format: yaml
  label: AI2Fin Subscription API
  slug: ai2fin-com-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai2fin-com/openapi/ai2fin-com-subscription-api-openapi.yml
- filename: ai2fin-com-travel-vehicles-api-openapi.yml
  format: yaml
  label: AI2Fin Travel & Vehicles API
  slug: ai2fin-com-travel-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai2fin-com/openapi/ai2fin-com-travel-vehicles-api-openapi.yml
consequence_counts:
  physical: 3
  read: 33
  write: 35
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AI2Fin Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/bills
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/bills/patterns
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/chat/message
operation_count: 71
overview: 'AI2Fin exposes 71 API operations that an AI agent could call, of which 38 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 33 read, 35 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AI2Fin
provider_slug: ai2fin-com
slug: ai2fin-com-agentic-access
source_filename: ai2fin-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/ai2fin-com-ai-analysis-api-openapi.yml, openapi/ai2fin-com-ai-assistant-api-openapi.yml,\n  openapi/ai2fin-com-ai-services-api-openapi.yml, openapi/ai2fin-com-analytics-reports-api-openapi.yml,\n  openapi/ai2fin-com-authentication-api-openapi.yml, openapi/ai2fin-com-automation-api-openapi.yml,\n  openapi/ai2fin-com-bank-transactions-api-openapi.yml, openapi/ai2fin-com-bills-recurring-payments-api-openapi.yml,\n  openapi/ai2fin-com-categories-api-openapi.yml, openapi/ai2fin-com-expenses-api-openapi.yml,\n  openapi/ai2fin-com-gst-tax-api-openapi.yml, openapi/ai2fin-com-mcp-server-api-openapi.yml,\n  openapi/ai2fin-com-receipts-attachments-api-openapi.yml, openapi/ai2fin-com-search-api-openapi.yml,\n  openapi/ai2fin-com-smart-categories-api-openapi.yml, openapi/ai2fin-com-subscription-api-openapi.yml,\n  openapi/ai2fin-com-travel-vehicles-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts,\
  \ classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 71\n  by_action_class:\n    acting: 38\n    connected: 33\n  by_consequence:\n    write: 35\n    read: 33\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/intelligent-categorization/unified/categorize\n  method: post\n  operationId: postApiIntelligentCategorizationUnifiedCategorize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/intelligent-categorization/unified/tax\n  method: post\n  operationId: postApiIntelligentCategorizationUnifiedTax\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/intelligent-tax-deduction/analyze-transaction\n  method: post\n  operationId: postApiIntelligentTaxDeductionAnalyzeTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/intelligent-tax-deduction/apply-results\n  method: post\n  operationId: postApiIntelligentTaxDeductionApplyResults\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /api/chat/conversations\n  method: get\n  operationId: getApiChatConversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/chat/conversations\n  method: post\n  operationId: postApiChatConversations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/chat/conversations/{id}\n  method: get\n  operationId: getApiChatConversationsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/chat/message\n  method: post\n  operationId: postApiChatMessage\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/chat/upload\n  method: post\n  operationId: postApiChatUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/chat/stream\n  method: post\n  operationId: postApiChatStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/chat/stream-test\n  method: get\n  operationId: getApiChatStreamTest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/chat/files/{userId}/{fileName}\n  method: get\n  operationId: getApiChatFilesByUserIdByFileName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai/classify-transaction\n  method: get\n  operationId: getApiAiClassifyTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/analytics/summary\n  method: get\n  operationId: getApiAnalyticsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/export/ato\n  method: post\n\
  \  operationId: postApiExportAto\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/enterprise-auth/register\n  method: post\n  operationId: postApiEnterpriseAuthRegister\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/enterprise-auth/login\n  method: post\n  operationId: postApiEnterpriseAuthLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/me\n  method: get\n  operationId: getApiAuthMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/api-keys\n  method: post\n  operationId: postApiApiKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/api-keys\n  method: get\n  operationId: getApiApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/api-keys\n  method: post\n  operationId: postApiAdminApiKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/api-keys\n  method: get\n  operationId: getApiAdminApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/custom-rules\n  method: get\n  operationId: getApiCustomRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/custom-rules\n  method: post\n  operationId: postApiCustomRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/custom-rules/{id}/execute\n\
  \  method: post\n  operationId: postApiCustomRulesByIdExecute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/bank/transactions\n  method: get\n  operationId: getApiBankTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bank/transactions\n  method: post\n  operationId: postApiBankTransactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/bank/transactions/{id}\n  method: get\n  operationId:\
  \ getApiBankTransactionsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bank/transactions/{id}\n  method: put\n  operationId: putApiBankTransactionsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/bank/transactions/{id}\n  method: delete\n  operationId: deleteApiBankTransactionsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/bank/upload\n  method: post\n  operationId: postApiBankUpload\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/bills\n  method: get\n  operationId: getApiBills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bills\n  method: post\n  operationId: postApiBills\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/bills/patterns\n  method: get\n  operationId: getApiBillsPatterns\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bills/patterns\n  method: post\n  operationId: postApiBillsPatterns\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/categories\n  method: get\n  operationId: getApiCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/categories\n  method: post\n  operationId: postApiCategories\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/expenses\n  method: get\n  operationId: getApiExpenses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tax/country-rates\n  method: get\n  operationId: getApiTaxCountryRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tax/rates/{countryCode}\n  method: get\n  operationId: getApiTaxRatesByCountryCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tax/calculate\n  method: post\n  operationId: postApiTaxCalculate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /mcp\n  method: post\n  operationId: postMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/inspector\n  method: post\n  operationId: postMcpInspector\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/inspector\n  method: get\n  operationId: getMcpInspector\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/receipts/analyze\n  method: post\n  operationId: postApiReceiptsAnalyze\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/receipts/commit\n  method: post\n  operationId: postApiReceiptsCommit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/search\n  method: get\n  operationId: getApiSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/category-sets\n  method: get\n  operationId: getApiCategorySets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/category-sets\n  method: post\n  operationId: postApiCategorySets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/category-sets/active\n  method: get\n  operationId: getApiCategorySetsActive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/category-sets/{id}\n  method: get\n  operationId: getApiCategorySetsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/category-sets/{id}\n  method: put\n  operationId: putApiCategorySetsById\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/category-sets/{id}\n  method: delete\n  operationId: deleteApiCategorySetsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/category-sets/{id}/activate\n  method: post\n  operationId: postApiCategorySetsByIdActivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/category-sets/{id}/duplicate\n  method: post\n  operationId: postApiCategorySetsByIdDuplicate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/category-sets/move-category\n  method: post\n  operationId: postApiCategorySetsMoveCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/category-sets/categories/from-sets\n  method: get\n  operationId: getApiCategorySetsCategoriesFromSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/transaction-categories/batch\n  method: post\n  operationId: postApiTransactionCategoriesBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transaction-categories/{transactionId}\n  method: get\n  operationId: getApiTransactionCategoriesByTransactionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transaction-categories/{transactionId}\n  method: post\n  operationId: postApiTransactionCategoriesByTransactionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/transaction-categories/{transactionId}\n\
  \  method: put\n  operationId: putApiTransactionCategoriesByTransactionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/transaction-categories/{transactionId}/multiple\n  method: post\n  operationId: postApiTransactionCategoriesByTransactionIdMultiple\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/transaction-categories/{transactionId}/{categoryId}\n  method: delete\n  operationId: deleteApiTransactionCategoriesByTransactionIdByCategoryId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/transaction-history/{entityType}/{entityId}\n  method: get\n  operationId: getApiTransactionHistoryByEntityTypeByEntityId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transaction-history/{entityType}/{entityId}/{fieldName}\n  method: get\n  operationId: getApiTransactionHistoryByEntityTypeByEntityIdByFieldName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transaction-history/recent\n  method: get\n  operationId: getApiTransactionHistoryRecent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/subscription/status\n  method: get\n  operationId: getApiSubscriptionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vehicles\n  method: get\n  operationId: getApiVehicles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vehicles\n  method: post\n  operationId: postApiVehicles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/trips\n  method: get\n  operationId: getApiTrips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trips\n  method: post\n  operationId: postApiTrips\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ai2fin-com/agentic-access/ai2fin-com-agentic-access.yml
summary_line: 71 operations · 38 acting
tags:
- Finance
- Tax
- Personal Finance
- Software-as-a-Service
- Employee Benefits
---
