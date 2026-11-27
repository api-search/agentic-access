---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 20
api_specs:
- filename: signdocs-com-br-authentication-api-openapi.yml
  format: yaml
  label: signdocs-com-br Authentication API
  slug: signdocs-com-br-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-authentication-api-openapi.yml
- filename: signdocs-com-br-documents-api-openapi.yml
  format: yaml
  label: signdocs-com-br Documents API
  slug: signdocs-com-br-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-documents-api-openapi.yml
- filename: signdocs-com-br-envelopes-api-openapi.yml
  format: yaml
  label: signdocs-com-br Envelopes API
  slug: signdocs-com-br-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-envelopes-api-openapi.yml
- filename: signdocs-com-br-evidence-api-openapi.yml
  format: yaml
  label: signdocs-com-br Evidence API
  slug: signdocs-com-br-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-evidence-api-openapi.yml
- filename: signdocs-com-br-health-api-openapi.yml
  format: yaml
  label: signdocs-com-br Health API
  slug: signdocs-com-br-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-health-api-openapi.yml
- filename: signdocs-com-br-signing-api-openapi.yml
  format: yaml
  label: signdocs-com-br Signing API
  slug: signdocs-com-br-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-signing-api-openapi.yml
- filename: signdocs-com-br-signingsessions-api-openapi.yml
  format: yaml
  label: signdocs-com-br Signing Sessions API
  slug: signdocs-com-br-signingsessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-signingsessions-api-openapi.yml
- filename: signdocs-com-br-steps-api-openapi.yml
  format: yaml
  label: signdocs-com-br Steps API
  slug: signdocs-com-br-steps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-steps-api-openapi.yml
- filename: signdocs-com-br-transactions-api-openapi.yml
  format: yaml
  label: signdocs-com-br Transactions API
  slug: signdocs-com-br-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-transactions-api-openapi.yml
- filename: signdocs-com-br-trustsessions-api-openapi.yml
  format: yaml
  label: signdocs-com-br Trust Sessions API
  slug: signdocs-com-br-trustsessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-trustsessions-api-openapi.yml
- filename: signdocs-com-br-users-api-openapi.yml
  format: yaml
  label: signdocs-com-br Users API
  slug: signdocs-com-br-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-users-api-openapi.yml
- filename: signdocs-com-br-verification-api-openapi.yml
  format: yaml
  label: signdocs-com-br Verification API
  slug: signdocs-com-br-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-verification-api-openapi.yml
- filename: signdocs-com-br-webhooks-api-openapi.yml
  format: yaml
  label: signdocs-com-br Webhooks API
  slug: signdocs-com-br-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-webhooks-api-openapi.yml
- filename: signdocs-com-br-document-groups-api-openapi.yml
  format: yaml
  label: signdocs-com-br Document Groups API
  slug: signdocs-com-br-document-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-document-groups-api-openapi.yml
consequence_counts:
  read: 20
  write: 32
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: signdocs-com-br Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 52
overview: 'signdocs-com-br exposes 52 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read and 32 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: signdocs-com-br
provider_slug: signdocs-com-br
slug: signdocs-com-br-agentic-access
source_filename: signdocs-com-br-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/signdocs-com-br-authentication-api-openapi.yml, openapi/signdocs-com-br-document-groups-api-openapi.yml,\n  openapi/signdocs-com-br-documents-api-openapi.yml, openapi/signdocs-com-br-envelopes-api-openapi.yml,\n  openapi/signdocs-com-br-evidence-api-openapi.yml, openapi/signdocs-com-br-health-api-openapi.yml,\n  openapi/signdocs-com-br-signing-api-openapi.yml, openapi/signdocs-com-br-signingsessions-api-openapi.yml,\n  openapi/signdocs-com-br-steps-api-openapi.yml, openapi/signdocs-com-br-transactions-api-openapi.yml,\n  openapi/signdocs-com-br-trustsessions-api-openapi.yml, openapi/signdocs-com-br-users-api-openapi.yml,\n  openapi/signdocs-com-br-verification-api-openapi.yml, openapi/signdocs-com-br-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n\
  \  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 52\n  by_action_class:\n    acting: 32\n    connected: 20\n  by_consequence:\n    write: 32\n    read: 20\n  human_in_the_loop_required: 0\noperations:\n- path: /oauth2/token\n  method: post\n  operationId: createToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/document-groups/{groupId}/combined-stamp\n  method: post\n  operationId: generateCombinedStamp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transactions/{transactionId}/document\n\
  \  method: post\n  operationId: uploadDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transactions/{transactionId}/document/presign\n  method: post\n  operationId: presignDocumentUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transactions/{transactionId}/document/confirm\n  method: post\n  operationId: confirmDocumentUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transactions/{transactionId}/download\n  method: get\n  operationId: downloadDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/envelopes\n  method: post\n  operationId: createEnvelope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/envelopes/{envelopeId}\n  method: get\n  operationId: getEnvelope\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/envelopes/{envelopeId}/sessions\n  method: post\n  operationId: addEnvelopeSession\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/envelopes/{envelopeId}/combined-stamp\n  method: post\n  operationId: getEnvelopeCombinedStamp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/envelopes/{envelopeId}/cancel\n  method: post\n  operationId: cancelEnvelope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transactions/{transactionId}/evidence\n  method: get\n  operationId: getEvidence\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: checkHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/history\n  method: get\n  operationId: getHealthHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions/{transactionId}/signing/prepare\n  method: post\n  operationId: prepareSigning\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transactions/{transactionId}/signing/complete\n  method:\
  \ post\n  operationId: completeSigning\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signing-sessions\n  method: post\n  operationId: createSigningSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signing-sessions\n  method: get\n  operationId: listSigningSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signing-sessions/{sessionId}\n  method: get\n  operationId: getSigningSession\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signing-sessions/{sessionId}/advance\n  method: post\n  operationId: advanceSigningSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signing-sessions/{sessionId}/status\n  method: get\n  operationId: getSigningSessionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signing-sessions/{sessionId}/cancel\n  method: post\n  operationId: cancelSigningSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signing-sessions/{sessionId}/resend-invite\n  method: post\n  operationId: resendSigningSessionInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signing-sessions/{sessionId}/link\n  method: post\n  operationId: mintSigningSessionLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signing-sessions/{sessionId}/resend-otp\n  method: post\n  operationId: resendSigningSessionOtp\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transactions/{transactionId}/steps\n  method: get\n  operationId: listSteps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions/{transactionId}/steps/{stepId}/start\n  method: post\n  operationId: startStep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transactions/{transactionId}/steps/{stepId}/complete\n  method: post\n  operationId: completeStep\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transactions\n  method: post\n  operationId: createTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transactions\n  method: get\n  operationId: listTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions/{transactionId}\n  method: get\n  operationId: getTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions/{transactionId}\n  method: delete\n  operationId: cancelTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transactions/{transactionId}/finalize\n  method: post\n  operationId: finalizeTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trust-sessions\n  method: post\n  operationId: createTrustSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trust-sessions\n  method: get\n  operationId: listTrustSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trust-sessions/{sessionId}\n  method: get\n  operationId: getTrustSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trust-sessions/{sessionId}/advance\n  method: post\n  operationId: advanceTrustSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /v1/trust-sessions/{sessionId}/status\n  method: get\n  operationId: getTrustSessionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trust-sessions/{sessionId}/cancel\n  method: post\n  operationId: cancelTrustSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trust-sessions/{sessionId}/resend-otp\n  method: post\n  operationId: resendTrustSessionOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/users/enrollments\n  method: post\n  operationId: enrollUsersBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/{userExternalId}/enrollment\n  method: get\n  operationId: getEnrollment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/{userExternalId}/enrollment\n  method: delete\n  operationId: deleteEnrollment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/users/{userExternalId}/enrollment\n  method: put\n  operationId: enrollUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify/document\n  method: post\n  operationId: verifyDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify/envelope/{envelopeId}\n  method: get\n  operationId: verifyEnvelope\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify/{evidenceId}\n  method: get\n  operationId:\
  \ verifyEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify/{evidenceId}/downloads\n  method: get\n  operationId: getVerificationDownloads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: registerWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{webhookId}\n\
  \  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhookId}/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/signdocs-com-br/agentic-access/signdocs-com-br-agentic-access.yml
summary_line: 52 operations · 32 acting
tags:
- Company
- Digital Signature
- Brazil
- Document Management
---
