---
acting_count: 33
action_class_counts:
  acting: 33
  connected: 23
api_specs:
- filename: strac-anonymize-api-openapi.yml
  format: yaml
  label: Strac Anonymize API
  slug: strac-anonymize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-anonymize-api-openapi.yml
- filename: strac-audit-log-api-openapi.yml
  format: yaml
  label: Strac Audit log API
  slug: strac-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-audit-log-api-openapi.yml
- filename: strac-audits-api-openapi.yml
  format: yaml
  label: Strac Audits API
  slug: strac-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-audits-api-openapi.yml
- filename: strac-controls-api-openapi.yml
  format: yaml
  label: Strac Controls API
  slug: strac-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-controls-api-openapi.yml
- filename: strac-data-security-risk-api-openapi.yml
  format: yaml
  label: Strac Data Security Risk API
  slug: strac-data-security-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-data-security-risk-api-openapi.yml
- filename: strac-detect-api-openapi.yml
  format: yaml
  label: Strac Detect API
  slug: strac-detect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-detect-api-openapi.yml
- filename: strac-document-api-openapi.yml
  format: yaml
  label: Strac Document API
  slug: strac-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-document-api-openapi.yml
- filename: strac-documents-api-openapi.yml
  format: yaml
  label: Strac Documents API
  slug: strac-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-documents-api-openapi.yml
- filename: strac-frameworks-api-openapi.yml
  format: yaml
  label: Strac Frameworks API
  slug: strac-frameworks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-frameworks-api-openapi.yml
- filename: strac-personnel-api-openapi.yml
  format: yaml
  label: Strac Personnel API
  slug: strac-personnel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-personnel-api-openapi.yml
- filename: strac-policies-api-openapi.yml
  format: yaml
  label: Strac Policies API
  slug: strac-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-policies-api-openapi.yml
- filename: strac-proxy-api-openapi.yml
  format: yaml
  label: Strac Proxy API
  slug: strac-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-proxy-api-openapi.yml
- filename: strac-redact-api-openapi.yml
  format: yaml
  label: Strac Redact API
  slug: strac-redact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-redact-api-openapi.yml
- filename: strac-sftp-proxy-api-openapi.yml
  format: yaml
  label: Strac SFTP Proxy API
  slug: strac-sftp-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-sftp-proxy-api-openapi.yml
- filename: strac-tests-api-openapi.yml
  format: yaml
  label: Strac Tests API
  slug: strac-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-tests-api-openapi.yml
- filename: strac-token-api-openapi.yml
  format: yaml
  label: Strac Token API
  slug: strac-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-token-api-openapi.yml
- filename: strac-tokens-api-openapi.yml
  format: yaml
  label: Strac Tokens API
  slug: strac-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-tokens-api-openapi.yml
- filename: strac-trust-portal-api-openapi.yml
  format: yaml
  label: Strac Trust portal API
  slug: strac-trust-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-trust-portal-api-openapi.yml
consequence_counts:
  read: 23
  safety-critical: 3
  write: 30
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Strac Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/companies/{companyId}/pats/{patId}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/companies/{companyId}/controls/{controlId}/mark-na
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/companies/{companyId}/controls/{controlId}/restore
operation_count: 56
overview: 'Strac exposes 56 API operations that an AI agent could call, of which 33 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 30 write, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Strac
provider_slug: strac
slug: strac-agentic-access
source_filename: strac-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/strac-comply-openapi.yml, openapi/strac-dlp-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 56\n  by_action_class:\n    acting: 33\n    connected: 23\n  by_consequence:\n    write: 30\n    read: 23\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /api/companies/{companyId}/pats\n  method: post\n  operationId: patMint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/companies/{companyId}/pats\n  method: get\n\
  \  operationId: patList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/companies/{companyId}/pats/{patId}/revoke\n  method: post\n  operationId: patRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/frameworks\n  method: get\n  operationId: frameworksList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{companyId}/controls\n  method: get\n  operationId: controlsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{companyId}/controls/{controlId}\n  method: get\n  operationId: controlDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{companyId}/controls/summary\n  method: get\n  operationId: controlsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{companyId}/controls/{controlId}/mark-na\n  method: post\n  operationId: controlMarkNa\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/companies/{companyId}/controls/{controlId}/restore\n\
  \  method: post\n  operationId: controlRestore\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/companies/{companyId}/policies\n  method: get\n  operationId: policiesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{companyId}/policies/{policyId}\n  method: get\n  operationId: policyDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{companyId}/policies/{policyId}/versions\n  method: post\n  operationId: policyUploadVersion\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/companies/{companyId}/policies/{policyId}/versions/{versionId}/approve\n  method: post\n  operationId: policyApprove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/companies/{companyId}/documents\n  method: get\n  operationId: documentsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{companyId}/documents/{documentId}\n  method: get\n  operationId: documentDetail\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{companyId}/documents/{documentId}/versions/{versionId}/download-url\n  method: get\n  operationId: documentDownloadUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{companyId}/documents/{documentId}/versions/upload\n  method: post\n  operationId: documentUploadVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/companies/{companyId}/documents/{documentId}/versions/{versionId}/publish\n  method: post\n  operationId: documentPublish\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/companies/{companyId}/audits\n  method: get\n  operationId: auditsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{companyId}/audits/{auditId}\n  method: get\n  operationId: auditDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{companyId}/tests/results\n  method: get\n  operationId: testsResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{companyId}/employees\n\
  \  method: get\n  operationId: employeesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{companyId}/audit-log\n  method: get\n  operationId: auditLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{companyId}/trust-portal\n  method: get\n  operationId: trustPortalRead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{companyId}/trust-portal\n  method: post\n  operationId: trustPortalDecide\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /documents\n  method: post\n  operationId: uploadDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /detect\n  method: post\n  operationId: detectDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /redact\n  method: post\n  operationId: redactDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: '/redact '\n  method: post\n  operationId: redactTextDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/{documentId}\n  method: get\n  operationId: getDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{documentId}\n  method: delete\n  operationId: deleteDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /redacted-documents/{documentId}\n  method: get\n  operationId: getRedactedDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /redacted-documents/{documentId}/tokens\n  method: get\n  operationId: getRedactedDocumentTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens\n  method: post\n  operationId: createToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokens-modify/{tokenId}\n  method: delete\n  operationId: deleteToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokens-modify/{tokenId}\n  method: put\n  operationId: updateToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokens/batch\n  method: post\n  operationId: createTokensBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokens-search/data\n  method: post\n  operationId: searchTokensByData\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokens-search/tag\n  method: post\n  operationId: searchTokensByTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokens-info\n  method: post\n  operationId: tokenInfo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokens-detokenize/batch\n  method: post\n  operationId:\
  \ detokenizeTokensBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /anonymize-gsheets\n  method: post\n  operationId: anonymizeGoogleSheets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /anonymize-gsheets/reverse\n  method: post\n  operationId: deanonymizeGoogleSheets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /anonymize-gsheets/jobs\n  method: get\n  operationId: getAnonymizeGoogleSheetsJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proxy\n  method: post\n  operationId: outboundProxy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proxy-redact\n  method: post\n  operationId: outboundProxyRedact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: '/proxy-detokenize '\n  method: post\n \
  \ operationId: inboundDetokenizeProxy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proxy-webhook/{webhookId}\n  method: post\n  operationId: webhookProxy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proxy-function\n  method: post\n  operationId: outboundProxyFunction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /proxy-sftp\n  method: post\n  operationId: sftpProxy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data-security/risk\n  method: get\n  operationId: listDataSecurityRisks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-security/risk/false-positive\n  method: post\n  operationId: markFalsePositive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data-security/risk/action\n  method:\
  \ post\n  operationId: runRiskAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data-security/risk/bulk-action\n  method: post\n  operationId: startRiskBulkAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data-security/risk/bulk-action\n  method: get\n  operationId: getRiskBulkAction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-security/audit-event\n  method: get\n  operationId: listAuditEvents\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/strac/agentic-access/strac-agentic-access.yml
summary_line: 56 operations · 33 acting · 3 human-in-the-loop
tags:
- Company
- Data Loss Prevention
- Data Security
- Tokenization
- Redaction
- PII
- Compliance
- SOC 2
- AI Security
- MCP
---
