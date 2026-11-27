---
acting_count: 45
action_class_counts:
  acting: 45
  connected: 34
api_specs:
- filename: end-close-bank-account-balances-api-openapi.yml
  format: yaml
  label: End Close Bank Account Balances API
  slug: end-close-bank-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-bank-account-balances-api-openapi.yml
- filename: end-close-bank-accounts-api-openapi.yml
  format: yaml
  label: End Close Bank Accounts API
  slug: end-close-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-bank-accounts-api-openapi.yml
- filename: end-close-bulk-requests-api-openapi.yml
  format: yaml
  label: End Close Bulk Requests API
  slug: end-close-bulk-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-bulk-requests-api-openapi.yml
- filename: end-close-data-stream-property-definitions-api-openapi.yml
  format: yaml
  label: End Close Data Stream Property Definitions API
  slug: end-close-data-stream-property-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-data-stream-property-definitions-api-openapi.yml
- filename: end-close-data-streams-api-openapi.yml
  format: yaml
  label: End Close Data Streams API
  slug: end-close-data-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-data-streams-api-openapi.yml
- filename: end-close-reconciliation-exceptions-api-openapi.yml
  format: yaml
  label: End Close Reconciliation Exceptions API
  slug: end-close-reconciliation-exceptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-reconciliation-exceptions-api-openapi.yml
- filename: end-close-reconciliation-matches-api-openapi.yml
  format: yaml
  label: End Close Reconciliation Matches API
  slug: end-close-reconciliation-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-reconciliation-matches-api-openapi.yml
- filename: end-close-reconciliation-rules-api-openapi.yml
  format: yaml
  label: End Close Reconciliation Rules API
  slug: end-close-reconciliation-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-reconciliation-rules-api-openapi.yml
- filename: end-close-reconciliation-stories-api-openapi.yml
  format: yaml
  label: End Close Reconciliation Stories API
  slug: end-close-reconciliation-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-reconciliation-stories-api-openapi.yml
- filename: end-close-reconciliations-api-openapi.yml
  format: yaml
  label: End Close Reconciliations API
  slug: end-close-reconciliations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-reconciliations-api-openapi.yml
- filename: end-close-records-api-openapi.yml
  format: yaml
  label: End Close Records API
  slug: end-close-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-records-api-openapi.yml
- filename: end-close-end-close-api-api-openapi.yml
  format: yaml
  label: End Close End Close API
  slug: end-close-end-close-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-end-close-api-api-openapi.yml
- filename: end-close-agents-api-openapi.yml
  format: yaml
  label: End Close Agents API
  slug: end-close-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-agents-api-openapi.yml
- filename: end-close-file-imports-api-openapi.yml
  format: yaml
  label: End Close File Imports API
  slug: end-close-file-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-file-imports-api-openapi.yml
- filename: end-close-relays-api-openapi.yml
  format: yaml
  label: End Close Relays API
  slug: end-close-relays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-relays-api-openapi.yml
consequence_counts:
  read: 34
  safety-critical: 1
  write: 44
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: End Close Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /data_streams/{key}/reset
operation_count: 79
overview: 'End Close exposes 79 API operations that an AI agent could call, of which 45 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 34 read, 44 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: End Close
provider_slug: end-close
slug: end-close-agentic-access
source_filename: end-close-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/end-close-agents-api-openapi.yml, openapi/end-close-bank-account-balances-api-openapi.yml,\n  openapi/end-close-bank-accounts-api-openapi.yml, openapi/end-close-bulk-requests-api-openapi.yml,\n  openapi/end-close-data-stream-property-definitions-api-openapi.yml, openapi/end-close-data-streams-api-openapi.yml,\n  openapi/end-close-file-imports-api-openapi.yml, openapi/end-close-reconciliation-exceptions-api-openapi.yml,\n  openapi/end-close-reconciliation-matches-api-openapi.yml, openapi/end-close-reconciliation-rules-api-openapi.yml,\n  openapi/end-close-reconciliation-stories-api-openapi.yml, openapi/end-close-reconciliations-api-openapi.yml,\n  openapi/end-close-records-api-openapi.yml, openapi/end-close-relays-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n\
  \  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 79\n  by_action_class:\n    connected: 34\n    acting: 45\n  by_consequence:\n    read: 34\n    write: 44\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /agents\n  method: get\n  operationId: getAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents\n  method: post\n  operationId: postAgents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{id}\n  method: get\n  operationId: getAgentsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /agents/{id}\n  method: patch\n  operationId: patchAgentsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{id}\n  method: delete\n  operationId: deleteAgentsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{id}/runs\n  method: get\n  operationId: getAgentsByIdRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{id}/runs\n  method: post\n  operationId:\
  \ postAgentsByIdRuns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{id}/runs/{run_id}\n  method: get\n  operationId: getAgentsByIdRunsByRunId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{id}/files\n  method: post\n  operationId: postAgentsByIdFiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{id}/files/{file_id}\n  method: get\n  operationId: getAgentsByIdFilesByFileId\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{id}/files/{file_id}\n  method: delete\n  operationId: deleteAgentsByIdFilesByFileId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bank_account_balances\n  method: get\n  operationId: getBankAccountBalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bank_account_balances\n  method: post\n  operationId: postBankAccountBalances\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bank_account_balances/bulk\n  method: post\n  operationId: postBankAccountBalancesBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bank_accounts\n  method: get\n  operationId: getBankAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bank_accounts\n  method: post\n  operationId: postBankAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /bank_accounts/{id}\n  method: get\n  operationId: getBankAccountsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bank_accounts/{id}\n  method: patch\n  operationId: patchBankAccountsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bank_accounts/{id}\n  method: delete\n  operationId: deleteBankAccountsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk_requests/{id}\n\
  \  method: get\n  operationId: getBulkRequestsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk_requests/{id}/cancel\n  method: post\n  operationId: postBulkRequestsByIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk_requests/{id}/retry\n  method: post\n  operationId: postBulkRequestsByIdRetry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data_stream_property_definitions\n  method: get\n \
  \ operationId: getDataStreamPropertyDefinitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data_stream_property_definitions\n  method: post\n  operationId: postDataStreamPropertyDefinitions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data_stream_property_definitions/{id}\n  method: get\n  operationId: getDataStreamPropertyDefinitionsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data_stream_property_definitions/{id}\n  method: patch\n  operationId: patchDataStreamPropertyDefinitionsById\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data_stream_property_definitions/{id}\n  method: delete\n  operationId: deleteDataStreamPropertyDefinitionsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data_streams\n  method: get\n  operationId: getDataStreams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data_streams\n  method: post\n  operationId: postDataStreams\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data_streams/{key}\n  method: get\n  operationId: getDataStreamsByKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data_streams/{key}\n  method: patch\n  operationId: patchDataStreamsByKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data_streams/{key}\n  method: delete\n  operationId: deleteDataStreamsByKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data_streams/{key}/reset\n  method: post\n  operationId: postDataStreamsByKeyReset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /data_streams/{key}/health\n  method: get\n  operationId: getDataStreamsByKeyHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data_streams/{key}/operations/{id}\n  method: get\n  operationId: getDataStreamsByKeyOperationsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /data_streams/{key}/file_imports\n  method: get\n  operationId: getDataStreamsByKeyFileImports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /file_imports\n  method: get\n  operationId: getFileImports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /file_imports/{id}\n  method: get\n  operationId: getFileImportsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /file_imports/{id}/records\n  method: get\n  operationId: getFileImportsByIdRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /file_imports/{id}/cancel\n\
  \  method: post\n  operationId: postFileImportsByIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /file_imports/{id}/retry\n  method: post\n  operationId: postFileImportsByIdRetry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reconciliation_exceptions\n  method: get\n  operationId: getReconciliationExceptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reconciliation_exceptions\n  method: post\n  operationId:\
  \ postReconciliationExceptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reconciliation_exceptions/{id}\n  method: get\n  operationId: getReconciliationExceptionsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reconciliation_exceptions/{id}\n  method: patch\n  operationId: patchReconciliationExceptionsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reconciliation_exceptions/{id}\n  method: delete\n\
  \  operationId: deleteReconciliationExceptionsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reconciliation_exceptions/{id}/findings\n  method: put\n  operationId: putReconciliationExceptionsByIdFindings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reconciliation_exceptions/{id}/review\n  method: get\n  operationId: getReconciliationExceptionsByIdReview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reconciliation_matches\n\
  \  method: get\n  operationId: getReconciliationMatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reconciliation_matches\n  method: post\n  operationId: postReconciliationMatches\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reconciliation_matches/{id}\n  method: get\n  operationId: getReconciliationMatchesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reconciliation_matches/{id}\n  method: delete\n  operationId: deleteReconciliationMatchesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reconciliation_rules\n  method: get\n  operationId: getReconciliationRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reconciliation_rules\n  method: post\n  operationId: postReconciliationRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reconciliation_rules/{id}\n  method: get\n  operationId: getReconciliationRulesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /reconciliation_rules/{id}\n  method: patch\n  operationId: patchReconciliationRulesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reconciliation_rules/{id}\n  method: delete\n  operationId: deleteReconciliationRulesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reconciliation_stories\n  method: get\n  operationId: getReconciliationStories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /reconciliation_stories\n  method: post\n  operationId: postReconciliationStories\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reconciliation_stories/{id}\n  method: get\n  operationId: getReconciliationStoriesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reconciliation_stories/{id}\n  method: patch\n  operationId: patchReconciliationStoriesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /reconciliation_stories/{id}\n  method: delete\n  operationId: deleteReconciliationStoriesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reconciliations/{reconciliation_id}/records/{record_id}/mark_overdue\n  method: post\n  operationId: postReconciliationsByReconciliationIdRecordsByRecordIdMarkOverdue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reconciliations\n  method: get\n  operationId: getReconciliations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /reconciliations\n  method: post\n  operationId: postReconciliations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reconciliations/{id}\n  method: get\n  operationId: getReconciliationsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reconciliations/{id}\n  method: patch\n  operationId: patchReconciliationsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /reconciliations/{id}\n  method: delete\n  operationId: deleteReconciliationsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reconciliations/{id}/agent_status\n  method: get\n  operationId: getReconciliationsByIdAgentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reconciliations/{reconciliation_id}/data_streams/{data_stream_id}/findings\n  method: put\n  operationId: putReconciliationsByReconciliationIdDataStreamsByDataStreamIdFindings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /records\n  method: get\n  operationId: getRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /records\n  method: post\n  operationId: postRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /records/bulk\n  method: post\n  operationId: postRecordsBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /records/{id}\n  method:\
  \ get\n  operationId: getRecordsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /records/{id}\n  method: patch\n  operationId: patchRecordsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /records/{id}\n  method: delete\n  operationId: deleteRecordsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /relays/config\n  method: get\n  operationId: getRelaysConfig\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /relays/events\n  method: post\n  operationId: postRelaysEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /relays/instances/{instance_id}\n  method: put\n  operationId: putRelaysInstancesByInstanceId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/end-close/agentic-access/end-close-agentic-access.yml
summary_line: 79 operations · 45 acting · 1 human-in-the-loop
tags:
- Company
- Reconciliation
- Payments
- Financial Operations
- Accounting
- Banking
- Data Integration
- Webhook
- Fintech
---
