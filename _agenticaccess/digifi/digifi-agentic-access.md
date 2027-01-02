---
acting_count: 92
action_class_counts:
  acting: 92
  connected: 56
api_specs:
- filename: digifi-application-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Application API Methods API
  slug: digifi-application-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-application-api-methods-api-openapi.yml
- filename: digifi-application-communications-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Application Communications API Methods API
  slug: digifi-application-communications-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-application-communications-api-methods-api-openapi.yml
- filename: digifi-application-documents-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Application Documents API Methods API
  slug: digifi-application-documents-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-application-documents-api-methods-api-openapi.yml
- filename: digifi-application-notes-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Application Notes API Methods API
  slug: digifi-application-notes-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-application-notes-api-methods-api-openapi.yml
- filename: digifi-application-tasks-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Application Tasks API Methods API
  slug: digifi-application-tasks-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-application-tasks-api-methods-api-openapi.yml
- filename: digifi-borrower-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Borrower API Methods API
  slug: digifi-borrower-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-borrower-api-methods-api-openapi.yml
- filename: digifi-borrower-portal-authentication-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Borrower Portal Authentication API Methods API
  slug: digifi-borrower-portal-authentication-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-borrower-portal-authentication-api-methods-api-openapi.yml
- filename: digifi-decisioning-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Decisioning API Methods API
  slug: digifi-decisioning-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-decisioning-api-methods-api-openapi.yml
- filename: digifi-docusign-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Docusign API Methods API
  slug: digifi-docusign-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-docusign-api-methods-api-openapi.yml
- filename: digifi-general-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi General API Methods API
  slug: digifi-general-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-general-api-methods-api-openapi.yml
- filename: digifi-integrations-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Integrations API Methods API
  slug: digifi-integrations-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-integrations-api-methods-api-openapi.yml
- filename: digifi-intermediary-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Intermediary API Methods API
  slug: digifi-intermediary-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-intermediary-api-methods-api-openapi.yml
- filename: digifi-intermediary-portal-authentication-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Intermediary Portal Authentication API Methods API
  slug: digifi-intermediary-portal-authentication-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-intermediary-portal-authentication-api-methods-api-openapi.yml
- filename: digifi-labels-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Labels API Methods API
  slug: digifi-labels-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-labels-api-methods-api-openapi.yml
- filename: digifi-loan-product-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Loan Product API Methods API
  slug: digifi-loan-product-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-loan-product-api-methods-api-openapi.yml
- filename: digifi-task-ai-agent-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Task AI Agent API Methods API
  slug: digifi-task-ai-agent-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-task-ai-agent-api-methods-api-openapi.yml
- filename: digifi-task-comments-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Task Comments API Methods API
  slug: digifi-task-comments-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-task-comments-api-methods-api-openapi.yml
- filename: digifi-webhooks-api-openapi.yml
  format: yaml
  label: DigiFi Webhooks API
  slug: digifi-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-webhooks-api-openapi.yml
consequence_counts:
  physical: 12
  read: 56
  safety-critical: 4
  write: 76
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: DigiFi Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /borrowers/reset-password
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /borrowers/reset-password/{resetPasswordToken}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /intermediaries/reset-password
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /intermediaries/reset-password/{resetPasswordToken}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /borrowers/accounts/email
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /borrowers/accounts/phone
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /borrowers/accounts/phone
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /borrowers/email-verification
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /borrowers/phone-verification
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /borrowers/sessions/{phone}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /intermediaries/accounts/email
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /intermediaries/accounts/phone
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /intermediaries/accounts/phone
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /intermediaries/email-verification
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /intermediaries/phone-verification
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /intermediaries/sessions/{phone}
operation_count: 148
overview: 'DigiFi exposes 148 API operations that an AI agent could call, of which 92 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 56 read, 76 write, 12 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DigiFi
provider_slug: digifi
slug: digifi-agentic-access
source_filename: digifi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: generated\nsource: openapi/digifi-api-documentation-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 148\n  by_action_class:\n    acting: 92\n    connected: 56\n  by_consequence:\n    write: 76\n    read: 56\n    physical: 12\n    safety-critical: 4\n  human_in_the_loop_required: 4\noperations:\n- path: /application-decision-processing\n  method: post\n  operationId: post-application-decision-processing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-document-configurations\n\
  \  method: get\n  operationId: get-application-document-configurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-documents\n  method: get\n  operationId: get-application-documents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-documents\n  method: post\n  operationId: post-application-documents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-documents-downloads\n  method: get\n  operationId: get-application-documents-downloads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-documents-downloads/{id}\n  method: get\n  operationId: get-application-documents-downloads-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-documents-preview/{id}\n  method: get\n  operationId: get-application-documents-preview-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-documents/batch\n  method: post\n  operationId: post-application-documents-batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-documents/document-folders\n\
  \  method: post\n  operationId: post-application-documents-document-folders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-documents/tasks-link\n  method: put\n  operationId: put-application-documents-tasks-link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-documents/tasks-unlink\n  method: put\n  operationId: put-application-documents-tasks-unlink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-documents/thumbnails\n  method: get\n  operationId: get-application-documents-thumbnails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-documents/{id}\n  method: get\n  operationId: get-application-documents-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-documents/{id}\n  method: put\n  operationId: put-application-documents-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /application-documents/{id}\n  method: delete\n  operationId: delete-application-documents-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-history\n  method: get\n  operationId: get-application-history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-integration-processing\n  method: post\n  operationId: post-application-integration-processing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /application-notes\n  method: get\n  operationId: get-application-notes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-notes\n  method: post\n  operationId: post-application-notes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-notes/{id}\n  method: get\n  operationId: get-application-notes-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-notes/{id}\n  method: put\n  operationId: put-application-notes-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-notes/{id}\n  method: delete\n  operationId: delete-application-notes-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-statuses\n  method: get\n  operationId: get-application-statuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications\n  method: get\n  operationId: get-applications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /applications\n  method: post\n  operationId: post-applications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/search\n  method: get\n  operationId: get-applications-search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{id}\n  method: get\n  operationId: get-applications-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{id}\n  method: put\n  operationId: put-applications-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{id}\n  method: delete\n  operationId: delete-applications-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{id}/coborrowers\n  method: put\n  operationId: put-applications-id-coborrowers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{id}/intermediary\n  method: put\n  operationId: put-applications-id-intermediary\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{id}/labels\n  method: post\n  operationId: post-applications-id-labels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{id}/run-automation\n  method: post\n  operationId: post-applications-id-run-automation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /applications/{id}/run-calculations\n  method: post\n  operationId: post-applications-id-run-calculations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{id}/team-members\n  method: post\n  operationId: post-applications-id-team-members\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{id}/variables\n  method: get\n  operationId: get-applications-id-variables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /borrowers\n  method: get\n  operationId: get-borrowers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /borrowers\n  method: post\n  operationId: post-borrowers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/accounts\n  method: get\n  operationId: get-borrowers-accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /borrowers/accounts\n  method: post\n  operationId: post-borrowers-accounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/accounts/delete-phone\n  method: put\n  operationId: put-borrowers-accounts-delete-phone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/accounts/email\n  method: put\n  operationId: put-borrowers-accounts-email\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /borrowers/accounts/email/{code}\n  method: put\n  operationId: put-borrowers-accounts-email-code\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/accounts/password\n  method: put\n  operationId: put-borrowers-accounts-password\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/accounts/password-validation-token\n  method: post\n  operationId: post-borrowers-accounts-password-validation-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/accounts/phone\n  method: post\n  operationId: post-borrowers-accounts-phone\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/accounts/phone\n  method: put\n  operationId: put-borrowers-accounts-phone\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /borrowers/accounts/phone/{code}\n  method: post\n  operationId: post-borrowers-accounts-phone-code\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/accounts/phone/{code}\n  method: put\n  operationId: put-borrowers-accounts-phone-code\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/accounts/search\n  method: get\n  operationId: get-borrowers-accounts-search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /borrowers/accounts/{email}\n  method: get\n  operationId: get-borrowers-accounts-email\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /borrowers/email-verification\n  method: post\n  operationId: post-borrowers-email-verification\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/email-verification/{code}\n  method: put\n  operationId: put-borrowers-email-verification-code\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/invites/{token}\n  method: get\n  operationId: get-borrowers-invites-token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /borrowers/invites/{token}\n  method: post\n  operationId: post-borrowers-invites-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/phone-verification\n  method: post\n  operationId: post-borrowers-phone-verification\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/phone-verification/{code}\n  method: put\n  operationId: put-borrowers-phone-verification-code\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/reset-password\n  method: post\n  operationId: post-borrowers-reset-password\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /borrowers/reset-password/{resetPasswordToken}\n\
  \  method: get\n  operationId: get-borrowers-reset-password-resetPasswordToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /borrowers/reset-password/{resetPasswordToken}\n  method: put\n  operationId: put-borrowers-reset-password-resetPasswordToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /borrowers/search\n  method: get\n  operationId: get-borrowers-search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /borrowers/sessions\n  method: post\n  operationId: post-borrowers-sessions\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/sessions\n  method: delete\n  operationId: delete-borrowers-sessions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/sessions/token-status\n  method: put\n  operationId: put-borrowers-sessions-token-status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /borrowers/sessions/{phone}\n  method: post\n  operationId: post-borrowers-sessions-phone\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/{id}\n  method: get\n  operationId: get-borrowers-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /borrowers/{id}\n  method: put\n  operationId: put-borrowers-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /borrowers/{id}\n  method: delete\n  operationId: delete-borrowers-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /branding\n  method: get\n  operationId: get-branding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /branding/favicon/{id}\n  method: get\n  operationId: get-branding-favicon-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /branding/logo/{id}\n  method: get\n  operationId: get-branding-logo-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /comments\n  method: get\n  operationId: get-comments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /comments\n  method: post\n  operationId: post-comments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /comments/{id}\n  method: put\n  operationId: put-comments-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /comments/{id}\n  method: delete\n  operationId: delete-comments-id\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /communications\n  method: post\n  operationId: post-communications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /communications/search\n  method: get\n  operationId: get-communications-search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /communications/{id}\n  method: get\n  operationId: get-communications-id\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /communications/{id}\n  method: put\n  operationId: put-communications-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /communications/{id}\n  method: delete\n  operationId: delete-communications-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /decision-processing\n  method: post\n  operationId: post-decision-processing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /decisions\n  method: get\n  operationId: get-decisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /decisions/{id}\n  method: get\n  operationId: get-decisions-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /decisions/{id}\n  method: delete\n  operationId: delete-decisions-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /docusign/embedded-signing-data\n\
  \  method: post\n  operationId: post-docusign-embedded-signing-data\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /docusign/envelopes/list\n  method: get\n  operationId: get-docusign-envelopes-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /docusign/envelopes/views/recipient\n  method: post\n  operationId: post-docusign-envelopes-views-recipient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration-file-download/{id}\n\
  \  method: get\n  operationId: get-integration-file-download-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integration-processing\n  method: post\n  operationId: post-integration-processing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration-processing/files\n  method: post\n  operationId: post-integration-processing-files\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration-result-files\n \
  \ method: get\n  operationId: get-integration-result-files\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integration-result-files\n  method: post\n  operationId: post-integration-result-files\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integration-results\n  method: get\n  operationId: get-integration-results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integration-results/{id}\n  method: get\n  operationId: get-integration-results-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /integration-results/{id}\n  method: delete\n  operationId: delete-integration-results-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intermediaries\n  method: get\n  operationId: get-intermediaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intermediaries\n  method: post\n  operationId: post-intermediaries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /intermediaries/accounts\n  method: get\n  operationId: get-intermediaries-accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intermediaries/accounts\n  method: post\n  operationId: post-intermediaries-accounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intermediaries/accounts/delete-phone\n  method: put\n  operationId: put-intermediaries-accounts-delete-phone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /intermediaries/accounts/email\n  method: put\n  operationId: put-intermediaries-accounts-email\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intermediaries/accounts/email/{code}\n  method: put\n  operationId: put-intermediaries-accounts-email-code\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (45 KB total) ---\n# Full source: https://artifacts.apis.io/digifi/agentic-access/digifi-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/digifi/agentic-access/digifi-agentic-access.yml
summary_line: 148 operations · 92 acting · 4 human-in-the-loop
tags:
- Loan Origination
- Account Opening
- Lending Platform
- No-Code Configuration
- Integration Marketplace
- AI Automation
- Security Compliance
---
