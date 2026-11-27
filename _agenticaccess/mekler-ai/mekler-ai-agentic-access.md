---
acting_count: 96
action_class_counts:
  acting: 96
  connected: 52
api_specs:
- filename: mekler-ai-api-monitoring-api-openapi.yml
  format: yaml
  label: Mekler AI API monitoring API
  slug: mekler-ai-api-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mekler-ai/openapi/mekler-ai-api-monitoring-api-openapi.yml
- filename: mekler-ai-compute-api-openapi.yml
  format: yaml
  label: Mekler AI Compute API
  slug: mekler-ai-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mekler-ai/openapi/mekler-ai-compute-api-openapi.yml
- filename: mekler-ai-csv-api-openapi.yml
  format: yaml
  label: Mekler AI CSV API
  slug: mekler-ai-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mekler-ai/openapi/mekler-ai-csv-api-openapi.yml
- filename: mekler-ai-data-api-openapi.yml
  format: yaml
  label: Mekler AI Data API
  slug: mekler-ai-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mekler-ai/openapi/mekler-ai-data-api-openapi.yml
- filename: mekler-ai-directory-api-openapi.yml
  format: yaml
  label: Mekler AI Directory API
  slug: mekler-ai-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mekler-ai/openapi/mekler-ai-directory-api-openapi.yml
- filename: mekler-ai-email-api-openapi.yml
  format: yaml
  label: Mekler AI Email API
  slug: mekler-ai-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mekler-ai/openapi/mekler-ai-email-api-openapi.yml
- filename: mekler-ai-finance-api-openapi.yml
  format: yaml
  label: Mekler AI Finance API
  slug: mekler-ai-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mekler-ai/openapi/mekler-ai-finance-api-openapi.yml
- filename: mekler-ai-images-api-openapi.yml
  format: yaml
  label: Mekler AI Images API
  slug: mekler-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mekler-ai/openapi/mekler-ai-images-api-openapi.yml
- filename: mekler-ai-inference-api-openapi.yml
  format: yaml
  label: Mekler AI Inference API
  slug: mekler-ai-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mekler-ai/openapi/mekler-ai-inference-api-openapi.yml
- filename: mekler-ai-listing-monitoring-api-openapi.yml
  format: yaml
  label: Mekler AI listing monitoring API
  slug: mekler-ai-listing-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mekler-ai/openapi/mekler-ai-listing-monitoring-api-openapi.yml
- filename: mekler-ai-messaging-api-openapi.yml
  format: yaml
  label: Mekler AI Messaging API
  slug: mekler-ai-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mekler-ai/openapi/mekler-ai-messaging-api-openapi.yml
- filename: mekler-ai-news-api-openapi.yml
  format: yaml
  label: Mekler AI News API
  slug: mekler-ai-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mekler-ai/openapi/mekler-ai-news-api-openapi.yml
- filename: mekler-ai-research-api-openapi.yml
  format: yaml
  label: Mekler AI Research API
  slug: mekler-ai-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mekler-ai/openapi/mekler-ai-research-api-openapi.yml
- filename: mekler-ai-sanctions-api-openapi.yml
  format: yaml
  label: Mekler AI Sanctions API
  slug: mekler-ai-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mekler-ai/openapi/mekler-ai-sanctions-api-openapi.yml
- filename: mekler-ai-services-api-openapi.yml
  format: yaml
  label: Mekler AI Services API
  slug: mekler-ai-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mekler-ai/openapi/mekler-ai-services-api-openapi.yml
- filename: mekler-ai-web-api-openapi.yml
  format: yaml
  label: Mekler AI Web API
  slug: mekler-ai-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mekler-ai/openapi/mekler-ai-web-api-openapi.yml
- filename: mekler-ai-x402-api-openapi.yml
  format: yaml
  label: Mekler AI X402 API
  slug: mekler-ai-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mekler-ai/openapi/mekler-ai-x402-api-openapi.yml
consequence_counts:
  physical: 8
  read: 52
  safety-critical: 4
  write: 84
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Mekler AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/messaging/mailboxes/revoke-access-grant
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/messaging/mailboxes/revoke-access-grant
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/services/listings/reissue-owner-token
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/services/listings/reissue-owner-token
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/finance/receipts/export-payment-ledger
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/finance/receipts/export-payment-ledger
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/images/qr/generate-code
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/images/qr/generate-code
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/messaging/mailboxes/receive-callback
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/messaging/mailboxes/receive-callback
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/messaging/mailboxes/send-message
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/messaging/mailboxes/send-message
operation_count: 148
overview: 'Mekler AI exposes 148 API operations that an AI agent could call, of which 96 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 52 read, 84 write, 8 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mekler AI
provider_slug: mekler-ai
slug: mekler-ai-agentic-access
source_filename: mekler-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mekler-ai-openapi.json, openapi/openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 148\n  by_action_class:\n    acting: 96\n    connected: 52\n  by_consequence:\n    write: 84\n    physical: 8\n    read: 52\n    safety-critical: 4\n  human_in_the_loop_required: 4\noperations:\n- path: /v1/messaging/mailboxes/create-mailbox\n  method: post\n  operationId: createDurableMailbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email/inboxes/create-private-inbox\n\
  \  method: post\n  operationId: createPrivateInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/compute/inference/generate-completions\n  method: post\n  operationId: generateModelCompletions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/finance/receipts/export-payment-ledger\n  method: post\n  operationId: exportPaymentReceipts\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/services/offers/compare-request-quotes\n  method: post\n  operationId: compareApiQuotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data/sanctions/check-list-matches\n  method: post\n  operationId: checkSanctionsMatches\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data/packages/check-version-vulnerabilities\n  method: post\n  operationId: checkPackageVulnerabilities\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data/responses/check-response-contract\n  method: post\n  operationId: checkResponseContract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data/schedules/calculate-cron-runs\n  method: post\n  operationId: calculateCronRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/web/tls/inspect-certificate\n  method: post\n  operationId: inspectTlsCertificate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data/json/repair-or-convert-document\n  method: post\n  operationId: repairConvertJson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data/packages/check-registry-identity\n  method: post\n  operationId: checkPackageIdentity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /v1/data/feeds/inspect-record-mapping\n  method: post\n  operationId: inspectFeedMapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/research/papers/find-research-papers\n  method: post\n  operationId: findResearchPapers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email/inboxes/list-messages\n  method: post\n  operationId: listInboxMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email/inboxes/retrieve-message\n  method: post\n  operationId: retrieveInboxMessage\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email/inboxes/delete-inbox\n  method: post\n  operationId: deletePrivateInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/research/news/find-topic-news\n  method: post\n  operationId: findTopicNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data/csv/validate-data\n  method: post\n  operationId: validateCsvDelivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data/csv/validate-column-spec\n\
  \  method: post\n  operationId: validateAcceptanceSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/citations/check-source-overlap\n  method: post\n  operationId: checkSources\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/web/pages/extract-static-content\n  method: post\n  operationId: extractPage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/finance/companies/retrieve-annual-facts\n  method:\
  \ post\n  operationId: retrieveAnnualFinancialFacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/web/pages/extract-rendered-content\n  method: post\n  operationId: extractRenderedPage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email/domains/check-mail-configuration\n  method: post\n  operationId: checkMailConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/services/conformance/retrieve-scan-status\n\
  \  method: get\n  operationId: retrieveScanStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/services/conformance/retrieve-scan-report\n  method: get\n  operationId: retrieveScanReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/services/conformance/list-conformance-checks\n  method: get\n  operationId: listConformanceChecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/services/conformance/scan-origin\n  method: post\n  operationId: scanOrigin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/services/listings/search-listings\n  method: get\n  operationId: searchListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/services/listings/retrieve-listing\n  method: get\n  operationId: retrieveListing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/services/listings/start-ownership-proof\n  method: post\n  operationId: startOwnershipProof\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/services/listings/confirm-ownership-proof\n  method:\
  \ post\n  operationId: confirmOwnershipProof\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/services/listings/update-listing-preferences\n  method: post\n  operationId: updateListingPreferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/services/listings/export-listings\n  method: post\n  operationId: exportListings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/services/listings/list-grade-changes\n  method: post\n  operationId: listGradeChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/services/listings/list-categories\n  method: get\n  operationId: listListingCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/services/listings/list-networks\n  method: get\n  operationId: listListingNetworks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/services/listings/list-offer-changes\n  method: get\n  operationId: listOfferChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/services/health/retrieve-listing-history\n  method: get\n  operationId: retrieveListingHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/services/health/retrieve-health-checks\n  method: get\n  operationId: retrieveHealthChecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/services/health/summarize-directory-status\n  method: get\n  operationId: summarizeDirectoryStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/services/listings/request-listing-update\n  method: post\n  operationId: requestListingUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/services/listings/reissue-owner-token\n  method: post\n  operationId: reissueOwnerToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/compute/inference/retrieve-result\n  method: get\n  operationId: retrieveInferenceResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/services/listings/check-listing-visibility\n  method: post\n  operationId: checkListingVisibility\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/finance/filings/find-company-filings\n  method: post\n  operationId: findCompanyFilings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/web/urls/check-reachability\n  method: post\n  operationId: checkUrlReachability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/images/qr/generate-code\n  method: post\n  operationId: generateQrCode\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data/digests/generate-digest\n  method: post\n  operationId: generateContentDigest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/web/pages/extract-metadata\n  method: post\n  operationId: extractPageMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/web/seo/check-page\n  method: post\n  operationId: checkTechnicalSeo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/finance/currencies/convert-reference-amount\n  method: post\n  operationId: convertReferenceCurrency\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data/vehicles/check-vin\n  method: post\n  operationId: decodeVehicleVin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/web/headers/check-security-policy\n  method: post\n  operationId: checkHttpSecurity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/web/links/extract-inventory\n  method: post\n  operationId: extractLinkInventory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messaging/mailboxes/renew-mailbox\n  method: post\n  operationId: renewDurableMailbox\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messaging/mailboxes/retrieve-mailbox\n  method: post\n  operationId: retrieveDurableMailbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messaging/mailboxes/configure-mailbox\n  method: post\n  operationId: configureDurableMailbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messaging/mailboxes/create-access-grant\n  method: post\n  operationId: createMailboxAccessGrant\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messaging/mailboxes/revoke-access-grant\n  method: post\n  operationId: revokeMailboxAccessGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/messaging/mailboxes/send-message\n  method: post\n  operationId: sendMailboxMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messaging/mailboxes/list-messages\n  method: post\n  operationId: listMailboxMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messaging/mailboxes/retrieve-message\n  method: post\n  operationId: retrieveMailboxMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messaging/mailboxes/update-message-processing\n  method: post\n  operationId: updateMailboxMessageProcessing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/messaging/mailboxes/delete-message\n  method: post\n  operationId: deleteMailboxMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messaging/mailboxes/export-messages\n  method: post\n  operationId: exportMailboxMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messaging/mailboxes/forward-message\n  method: post\n  operationId: forwardMailboxMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messaging/mailboxes/create-connection-ticket\n  method: post\n  operationId: createMailboxConnectionTicket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messaging/mailboxes/receive-callback\n  method: post\n  operationId: receiveMailboxCallback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/services/schema-monitors/create-monitor\n\
  \  method: post\n  operationId: createSchemaMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/services/schema-monitors/retrieve-monitor\n  method: post\n  operationId: retrieveSchemaMonitor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/services/schema-monitors/delete-monitor\n  method: post\n  operationId: deleteSchemaMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/web/pages/capture-screenshot\n\
  \  method: post\n  operationId: captureWebsiteScreenshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messaging/mailboxes/create-mailbox\n  method: post\n  operationId: createDurableMailbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email/inboxes/create-private-inbox\n  method: post\n  operationId: createPrivateInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/compute/inference/generate-completions\n  method: post\n  operationId: generateModelCompletions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/finance/receipts/export-payment-ledger\n  method: post\n  operationId: exportPaymentReceipts\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/services/offers/compare-request-quotes\n  method: post\n  operationId: compareApiQuotes\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data/sanctions/check-list-matches\n  method: post\n  operationId: checkSanctionsMatches\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data/packages/check-version-vulnerabilities\n  method: post\n  operationId: checkPackageVulnerabilities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/data/responses/check-response-contract\n  method: post\n  operationId: checkResponseContract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data/schedules/calculate-cron-runs\n  method: post\n  operationId: calculateCronRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/web/tls/inspect-certificate\n  method: post\n  operationId: inspectTlsCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/data/json/repair-or-convert-document\n  method: post\n  operationId: repairConvertJson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data/packages/check-registry-identity\n  method: post\n  operationId: checkPackageIdentity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data/feeds/inspect-record-mapping\n  method: post\n  operationId: inspectFeedMapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/research/papers/find-research-papers\n  method: post\n  operationId: findResearchPapers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email/inboxes/list-messages\n  method: post\n  operationId: listInboxMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email/inboxes/retrieve-message\n  method: post\n  operationId: retrieveInboxMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email/inboxes/delete-inbox\n  method: post\n  operationId: deletePrivateInbox\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/research/news/find-topic-news\n  method: post\n  operationId: findTopicNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data/csv/validate-data\n  method: post\n  operationId: validateCsvDelivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data/csv/validate-column-spec\n  method: post\n  operationId: validateAcceptanceSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/citations/check-source-overlap\n\
  \  method: post\n  operationId: checkSources\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/web/pages/extract-static-content\n  method: post\n  operationId: extractPage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/finance/companies/retrieve-annual-facts\n  method: post\n  operationId: retrieveAnnualFinancialFacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/web/pages/extract-rendered-content\n \
  \ method: post\n  operationId: extractRenderedPage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email/domains/check-mail-configuration\n  method: post\n  operationId: checkMailConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/services/conformance/retrieve-scan-status\n  method: get\n  operationId: retrieveScanStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (47 KB\
  \ total) ---\n# Full source: https://artifacts.apis.io/mekler-ai/agentic-access/mekler-ai-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/mekler-ai/agentic-access/mekler-ai-agentic-access.yml
summary_line: 148 operations · 96 acting · 4 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Assistant
- Services
- Automation
---
