---
acting_count: 69
action_class_counts:
  acting: 69
  connected: 46
api_specs:
- filename: mailtea-app-api-keys-api-openapi.yml
  format: yaml
  label: Mailtea API keys API
  slug: mailtea-app-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-api-keys-api-openapi.yml
- filename: mailtea-app-assets-api-openapi.yml
  format: yaml
  label: Mailtea Assets API
  slug: mailtea-app-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-assets-api-openapi.yml
- filename: mailtea-app-automation-runs-api-openapi.yml
  format: yaml
  label: Mailtea Automation Runs API
  slug: mailtea-app-automation-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-automation-runs-api-openapi.yml
- filename: mailtea-app-automations-api-openapi.yml
  format: yaml
  label: Mailtea Automations API
  slug: mailtea-app-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-automations-api-openapi.yml
- filename: mailtea-app-contact-properties-api-openapi.yml
  format: yaml
  label: Mailtea Contact properties API
  slug: mailtea-app-contact-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-contact-properties-api-openapi.yml
- filename: mailtea-app-contacts-api-openapi.yml
  format: yaml
  label: Mailtea Contacts API
  slug: mailtea-app-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-contacts-api-openapi.yml
- filename: mailtea-app-domains-api-openapi.yml
  format: yaml
  label: Mailtea Domains API
  slug: mailtea-app-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-domains-api-openapi.yml
- filename: mailtea-app-emails-api-openapi.yml
  format: yaml
  label: Mailtea Emails API
  slug: mailtea-app-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-emails-api-openapi.yml
- filename: mailtea-app-events-api-openapi.yml
  format: yaml
  label: Mailtea Events API
  slug: mailtea-app-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-events-api-openapi.yml
- filename: mailtea-app-inbound-email-api-openapi.yml
  format: yaml
  label: Mailtea Inbound email API
  slug: mailtea-app-inbound-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-inbound-email-api-openapi.yml
- filename: mailtea-app-posts-api-openapi.yml
  format: yaml
  label: Mailtea Posts API
  slug: mailtea-app-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-posts-api-openapi.yml
- filename: mailtea-app-segments-api-openapi.yml
  format: yaml
  label: Mailtea Segments API
  slug: mailtea-app-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-segments-api-openapi.yml
- filename: mailtea-app-senders-api-openapi.yml
  format: yaml
  label: Mailtea Senders API
  slug: mailtea-app-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-senders-api-openapi.yml
- filename: mailtea-app-subscribe-api-openapi.yml
  format: yaml
  label: Mailtea Subscribe API
  slug: mailtea-app-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-subscribe-api-openapi.yml
- filename: mailtea-app-suppressions-api-openapi.yml
  format: yaml
  label: Mailtea Suppressions API
  slug: mailtea-app-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-suppressions-api-openapi.yml
- filename: mailtea-app-templates-api-openapi.yml
  format: yaml
  label: Mailtea Templates API
  slug: mailtea-app-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-templates-api-openapi.yml
- filename: mailtea-app-topics-api-openapi.yml
  format: yaml
  label: Mailtea Topics API
  slug: mailtea-app-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-topics-api-openapi.yml
- filename: mailtea-app-unsubscribe-api-openapi.yml
  format: yaml
  label: Mailtea Unsubscribe API
  slug: mailtea-app-unsubscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-unsubscribe-api-openapi.yml
- filename: mailtea-app-webhooks-api-openapi.yml
  format: yaml
  label: Mailtea Webhooks API
  slug: mailtea-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtea-app/openapi/mailtea-app-webhooks-api-openapi.yml
consequence_counts:
  physical: 6
  read: 46
  safety-critical: 1
  write: 62
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Mailtea Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/api-keys/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/emails
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/emails/batch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/events
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/posts/{id}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/posts/{id}/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/templates/{id}/test
operation_count: 115
overview: 'Mailtea exposes 115 API operations that an AI agent could call, of which 69 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 46 read, 62 write, 6 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mailtea
provider_slug: mailtea-app
slug: mailtea-app-agentic-access
source_filename: mailtea-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/mailtea-app-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 115\n  by_action_class:\n    connected: 46\n    acting: 69\n  by_consequence:\n    read: 46\n    write: 62\n    safety-critical: 1\n    physical: 6\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/api-keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - settings:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    -\
  \ settings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys/{id}\n  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - settings:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/api-keys/current\n  method: get\n  operationId: currentApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets\n  method: get\n  operationId: listAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets\n  method: post\n  operationId: uploadAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - site:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/{id}\n  method: delete\n  operationId: deleteAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - site:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/automations\n  method: get\n  operationId: listAutomations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - automations:read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/automations\n  method: post\n  operationId: createAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - automations:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/automations/{id}\n  method: delete\n  operationId: deleteAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - automations:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/automations/{id}\n  method: get\n  operationId: retrieveAutomation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - automations:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/automations/{id}\n  method: patch\n  operationId: updateAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - automations:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/automations/{id}/activate\n  method: post\n  operationId: activateAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - automations:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/automations/{id}/archive\n  method: post\n  operationId: archiveAutomation\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - automations:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/automations/{id}/metrics\n  method: get\n  operationId: retrieveAutomationMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - automations:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/automations/{id}/pause\n  method: post\n  operationId: pauseAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - automations:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/automations/{id}/runs\n\
  \  method: get\n  operationId: listAutomationRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - automations:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/automations/{id}/runs/{runId}\n  method: get\n  operationId: retrieveAutomationRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - automations:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/automations/{id}/runs/{runId}/cancel\n  method: post\n  operationId: cancelAutomationRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - automations:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/automations/{id}/test\n  method: post\n  operationId: testAutomation\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - automations:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/automations/{id}/versions\n  method: get\n  operationId: listAutomationVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - automations:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/automations/{id}/versions/{version}\n  method: get\n  operationId: retrieveAutomationVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - automations:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/automations/preview-step\n  method: post\n  operationId: previewStep\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - automations:read\n    - contacts:read\n    - templates:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/automations/validate\n  method: post\n  operationId: validateAutomation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - automations:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contact-properties\n  method: get\n  operationId: listContactProperties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contact-properties\n  method: post\n  operationId: createContactProperty\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contact-properties/{id}\n  method: delete\n  operationId: deleteContactProperty\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contact-properties/{id}\n  method: patch\n  operationId: updateContactProperty\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts\n  method: get\n  operationId: listContacts\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts\n  method: post\n  operationId: createContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{id}\n  method: delete\n  operationId: deleteContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{id}\n  method: get\n  operationId: retrieveContact\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{id}\n  method: patch\n  operationId: updateContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{id}/properties\n  method: get\n  operationId: getContactProperties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{id}/properties\n  method: put\n  operationId: setContactProperties\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains\n  method: get\n  operationId: listDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - domains:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains\n  method: post\n  operationId: createDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - domains:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/{domainId}/tracking-domains\n  method: get\n  operationId: listTrackingDomains\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - domains:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains/{domainId}/tracking-domains\n  method: post\n  operationId: createTrackingDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - domains:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/{domainId}/tracking-domains/{trackingDomainId}\n  method: delete\n  operationId: deleteTrackingDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - domains:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/{domainId}/tracking-domains/{trackingDomainId}/verify\n\
  \  method: post\n  operationId: verifyTrackingDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - domains:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/{id}\n  method: delete\n  operationId: deleteDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - domains:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/{id}\n  method: get\n  operationId: retrieveDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - domains:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/domains/{id}\n  method: patch\n  operationId: updateDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - domains:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/{id}/verify\n  method: post\n  operationId: verifyDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - domains:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/claim\n  method: post\n  operationId: claimDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - domains:write\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/claims/{id}\n  method: delete\n  operationId: cancelDomainClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - domains:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/claims/{id}\n  method: get\n  operationId: retrieveDomainClaim\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - domains:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains/claims/{id}/verify\n  method: post\n  operationId: verifyDomainClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - domains:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/emails\n  method: get\n  operationId: listEmails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    - issues:read\n    - issues:send\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/emails\n  method: post\n  operationId: sendEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - issues:send\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/emails/{id}\n  method: get\n  operationId: retrieveEmail\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    - issues:read\n    - issues:send\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/emails/{id}\n  method: patch\n  operationId: updateEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - issues:send\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/emails/{id}/cancel\n  method: post\n  operationId: cancelEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - issues:send\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/emails/analytics\n  method: get\n\
  \  operationId: emailAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/emails/batch\n  method: post\n  operationId: sendBatchEmails\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - issues:send\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/emails/inbound\n  method: get\n  operationId: inboundListEmails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    - issues:read\n    - issues:send\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/emails/inbound/{id}\n  method: get\n  operationId: inboundRetrieveEmail\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    - issues:read\n    - issues:send\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/emails/inbound/{id}/attachments\n  method: get\n  operationId: listAttachments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    - issues:read\n    - issues:send\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/emails/inbound/{id}/attachments/{attachmentId}\n  method: get\n  operationId: getAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    - issues:read\n    - issues:send\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/emails/inbound/{id}/reply\n  method: post\n  operationId: reply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - issues:send\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/event-definitions\n  method: get\n  operationId: listEventDefinitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/event-definitions\n  method: post\n  operationId: createEventDefinition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - events:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/event-definitions/{id}\n  method: delete\n  operationId: deleteEventDefinition\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - events:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/event-definitions/{id}\n  method: get\n  operationId: retrieveEventDefinition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/event-definitions/{id}\n  method: patch\n  operationId: updateEventDefinition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - events:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events\n  method: get\n  operationId: listEvents\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: post\n  operationId: sendEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - events:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts\n  method: get\n  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - issues:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts\n  method: post\n  operationId: createPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  scope:\n    - issues:send\n    - issues:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}\n  method: delete\n  operationId: deletePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - issues:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}\n  method: get\n  operationId: retrievePost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - issues:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/{id}\n  method: patch\n  operationId: updatePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - issues:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}/send\n  method: post\n  operationId: sendPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - issues:send\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}/test\n  method: post\n  operationId: sendTestPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - issues:send\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/public/subscribe\n  method: post\n  operationId: subscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/public/subscribe/confirm\n  method: post\n  operationId: confirmSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/public/unsubscribe/{token}\n  method: get\n  operationId: getUnsubscribePage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/public/unsubscribe/{token}\n  method: post\n  operationId: updateUnsubscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/segments\n  method: get\n  operationId: listSegments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    - issues:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/segments\n  method: post\n  operationId: createSegment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/segments/{id}\n  method: delete\n  operationId: deleteSegment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/segments/{id}\n  method: get\n  operationId: retrieveSegment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    - issues:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/segments/{id}\n  method: patch\n  operationId: updateSegment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/senders\n  method: get\n  operationId: listSenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - senders:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/senders\n  method: post\n  operationId: createSender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - senders:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/senders/{id}\n  method: delete\n  operationId: deleteSender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - senders:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/senders/{id}\n  method: get\n  operationId: retrieveSender\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - senders:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/senders/{id}\n  method: patch\n  operationId: updateSender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - senders:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/suppressions\n  method: delete\n  operationId: removeSuppressions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - suppressions:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/suppressions\n  method: get\n  operationId: listSuppressions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - suppressions:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/suppressions\n  method: post\n  operationId: addSuppressions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - suppressions:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/suppressions/export\n  method: get\n  operationId: exportSuppressions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - suppressions:read\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - templates:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/templates\n  method: post\n  operationId: createTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - templates:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/templates/{id}\n  method: delete\n  operationId: deleteTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - templates:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /v1/templates/{id}\n  method: get\n  operationId: retrieveTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - templates:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/templates/{id}\n  method: patch\n  operationId: updateTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - templates:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/templates/{id}/duplicate\n  method: post\n  operationId: duplicateTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - templates:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (37 KB total) ---\n# Full source: https://artifacts.apis.io/mailtea-app/agentic-access/mailtea-app-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/mailtea-app/agentic-access/mailtea-app-agentic-access.yml
summary_line: 115 operations · 69 acting · 1 human-in-the-loop
tags:
- Email
- Artificial Intelligence
- Platform
- Developer Tools
- Marketing
---
