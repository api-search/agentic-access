---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 19
api_specs:
- filename: fourthline-aml-api-openapi.yml
  format: yaml
  label: AML API
  slug: aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-aml-api-openapi.yml
- filename: fourthline-webhooks-api-openapi.yml
  format: yaml
  label: Webhooks API
  slug: webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-webhooks-api-openapi.yml
- filename: fourthline-authentication-api-openapi.yml
  format: yaml
  label: Fourthline Authentication API
  slug: fourthline-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-authentication-api-openapi.yml
- filename: fourthline-client-data-documents-api-openapi.yml
  format: yaml
  label: Fourthline Client Data & Documents API
  slug: fourthline-client-data-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-client-data-documents-api-openapi.yml
- filename: fourthline-qualified-electronic-signature-api-openapi.yml
  format: yaml
  label: Fourthline Qualified Electronic Signature API
  slug: fourthline-qualified-electronic-signature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-qualified-electronic-signature-api-openapi.yml
- filename: fourthline-reports-api-openapi.yml
  format: yaml
  label: Fourthline Reports API
  slug: fourthline-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-reports-api-openapi.yml
- filename: fourthline-screening-monitoring-api-openapi.yml
  format: yaml
  label: Fourthline Screening & Monitoring API
  slug: fourthline-screening-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-screening-monitoring-api-openapi.yml
- filename: fourthline-sensitivity-list-api-openapi.yml
  format: yaml
  label: Fourthline Sensitivity List API
  slug: fourthline-sensitivity-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-sensitivity-list-api-openapi.yml
- filename: fourthline-statuses-api-openapi.yml
  format: yaml
  label: Fourthline Statuses API
  slug: fourthline-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-statuses-api-openapi.yml
- filename: fourthline-test-outcome-api-openapi.yml
  format: yaml
  label: Fourthline Test Outcome API
  slug: fourthline-test-outcome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-test-outcome-api-openapi.yml
- filename: fourthline-workflow-execution-api-openapi.yml
  format: yaml
  label: Fourthline Workflow Execution API
  slug: fourthline-workflow-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-workflow-execution-api-openapi.yml
- filename: fourthline-workflow-setup-api-openapi.yml
  format: yaml
  label: Fourthline Workflow Setup API
  slug: fourthline-workflow-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-workflow-setup-api-openapi.yml
consequence_counts:
  physical: 1
  read: 19
  safety-critical: 1
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Fourthline Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v2/workflows/{workflowId}/reset
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/workflows/{workflowId}/signatures/resendOtp
operation_count: 43
overview: 'Fourthline exposes 43 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 22 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fourthline
provider_slug: fourthline
slug: fourthline-agentic-access
source_filename: fourthline-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/fourthline-aml-api-openapi.yml, openapi/fourthline-apis-api-openapi.yml, openapi/fourthline-identity-verification-api-v2-api-openapi.yml,\n  openapi/fourthline-qes-api-openapi.yml, openapi/fourthline-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    acting: 24\n    connected: 19\n  by_consequence:\n    write: 22\n    read: 19\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/sensitivityList\n  method: post\n  operationId: add-sensitive-client\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sensitivityList\n  method: put\n  operationId: update-sensitive-client\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sensitivityList/\n  method: get\n  operationId: get-all-sensitive-clients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sensitivityList/{id}\n  method: get\n  operationId: get-sensitive-client\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sensitivityList/{id}\n  method:\
  \ delete\n  operationId: remove-sensitive-client\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/{verificationId}/getpdfresult\n  method: get\n  operationId: get-confirmed-hit-report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/WatchlistAutomation/StartSingleTimeMonitoring\n  method: post\n  operationId: start-screening\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/clients\n  method:\
  \ post\n  operationId: create-aml-client\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/clients/ProviderClientId/{providerClientId}\n  method: get\n  operationId: get-aml-client-your-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/clients/{id}\n  method: delete\n  operationId: deactivate-aml-client\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/clients/{id}\n  method: get\n  operationId: get-aml-client-our-id\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/clients/{id}\n  method: put\n  operationId: update-aml-client\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/WatchlistAutomation/GetClientHits/{clientId}\n  method: get\n  operationId: get-all-client-hits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/WatchlistAutomation/GetClientStatus/{clientId}\n  method: get\n  operationId: get-latest-client-hit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /v4/WatchlistAutomation/GetVerificationHits/{verificationId}\n  method: get\n  operationId: get-investigation-hits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/oauth2/token\n  method: post\n  operationId: create-access-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/testendpoint/workflows/{workflowId}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/workflows\n\
  \  method: post\n  operationId: create-workflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/workflows/{workflowId}/clients/{clientId}\n  method: patch\n  operationId: upload-client-data\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/workflows/{workflowId}/clients/{clientId}/data\n  method: post\n  operationId: upload-client-document\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/workflows/{workflowId}/clients/{clientId}/data/bulk\n  method: post\n  operationId: upload-client-documents-bulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/workflows/{workflowId}/clients/{clientId}/documents/{documentId}/metadata\n  method: post\n  operationId: upload-identity-document-metadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/workflows/{workflowId}/report/json\n  method: get\n  operationId:\
  \ get-report-json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/workflows/{workflowId}/report/pdf\n  method: get\n  operationId: get-report-pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/workflows/{workflowId}/report/xml\n  method: get\n  operationId: get-report-xml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/workflows/{workflowId}/report/zip\n  method: get\n  operationId: get-report-zipfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/workflows/{workflowId}/reset\n  method: put\n  operationId: remove-document-duplication-restriction\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/workflows/{workflowId}/start\n  method: post\n  operationId: start-workflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/workflows/{workflowId}/status\n  method: get\n  operationId: get-workflow-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/workflows/{workflowId}/validationcode\n  method: post\n  operationId:\
  \ create-sdk-session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signatures/{signatureId}/signedDocuments/{documentId}\n  method: get\n  operationId: get-signed-document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signatures/{workflowId}/otp\n  method: get\n  operationId: get-signature-otp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/signatures/{workflowId}/report\n  method: get\n  operationId: get-signature-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v2/workflows/{signatureId}/signatures/certificateInformation\n  method: get\n  operationId: get-certificate-metadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/workflows/{workflowId}/signatures/authorize\n  method: post\n  operationId: authorize-signature-documents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/workflows/{workflowId}/signatures/confirm\n  method: post\n  operationId: confirm-signature\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/workflows/{workflowId}/signatures/details\n  method: get\n  operationId: get-signature-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/workflows/{workflowId}/signatures/qtspAgreement\n  method: get\n  operationId: get-qtsp-agreement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/workflows/{workflowId}/signatures/resendOtp\n  method: post\n  operationId: resend-signature-otp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v2/workflows/{workflowId}/signatures/selfie\n  method: post\n  operationId: upload-signature-selfie\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /aml\n  method: post\n  operationId: aml-screening-webhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /aml/monitoring\n  method: post\n  operationId: aml-monitoring-webhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{workflowId}\n  method: post\n  operationId: workflows-webhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fourthline/agentic-access/fourthline-agentic-access.yml
summary_line: 43 operations · 24 acting · 1 human-in-the-loop
tags:
- Identity
- Verification
- KYC
- AML
- Fintech
---
