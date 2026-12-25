---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 15
api_specs:
- filename: mxgate-io-account-api-openapi.yml
  format: yaml
  label: mxgate Account API
  slug: mxgate-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-account-api-openapi.yml
- filename: mxgate-io-aliases-api-openapi.yml
  format: yaml
  label: mxgate Aliases API
  slug: mxgate-io-aliases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-aliases-api-openapi.yml
- filename: mxgate-io-billing-api-openapi.yml
  format: yaml
  label: mxgate Billing API
  slug: mxgate-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-billing-api-openapi.yml
- filename: mxgate-io-connected-apps-api-openapi.yml
  format: yaml
  label: mxgate Connected apps API
  slug: mxgate-io-connected-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-connected-apps-api-openapi.yml
- filename: mxgate-io-destinations-api-openapi.yml
  format: yaml
  label: mxgate Destinations API
  slug: mxgate-io-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-destinations-api-openapi.yml
- filename: mxgate-io-domains-api-openapi.yml
  format: yaml
  label: mxgate Domains API
  slug: mxgate-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-domains-api-openapi.yml
- filename: mxgate-io-keys-api-openapi.yml
  format: yaml
  label: mxgate Keys API
  slug: mxgate-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-keys-api-openapi.yml
- filename: mxgate-io-logs-api-openapi.yml
  format: yaml
  label: mxgate Logs API
  slug: mxgate-io-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-logs-api-openapi.yml
- filename: mxgate-io-notifications-api-openapi.yml
  format: yaml
  label: mxgate Notifications API
  slug: mxgate-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-notifications-api-openapi.yml
- filename: mxgate-io-send-api-openapi.yml
  format: yaml
  label: mxgate Send API
  slug: mxgate-io-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-send-api-openapi.yml
- filename: mxgate-io-send-as-api-openapi.yml
  format: yaml
  label: mxgate Send As API
  slug: mxgate-io-send-as-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-send-as-api-openapi.yml
- filename: mxgate-io-sign-in-api-openapi.yml
  format: yaml
  label: mxgate Sign In API
  slug: mxgate-io-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-sign-in-api-openapi.yml
- filename: mxgate-io-status-api-openapi.yml
  format: yaml
  label: mxgate Status API
  slug: mxgate-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-status-api-openapi.yml
consequence_counts:
  physical: 5
  read: 15
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: mxgate Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/domains/{domain}/smtp
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/domains/{domain}/smtp/{username}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/login/grant
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/notifications/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/send
operation_count: 35
overview: 'mxgate exposes 35 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 15 write, and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: mxgate
provider_slug: mxgate-io
slug: mxgate-io-agentic-access
source_filename: mxgate-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/mxgate-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 15\n    acting: 20\n  by_consequence:\n    read: 15\n    write: 15\n    physical: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signup\n  method: post\n  operationId:\
  \ signUp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/login\n  method: post\n  operationId: requestLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/login/confirm\n  method: post\n  operationId: confirmLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/logout\n  method: post\n  operationId: logout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys\n  method: get\n  operationId: listKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/recover\n  method: post\n  operationId: recoverKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/recover/confirm\n  method: post\n  operationId: confirmKeyRecovery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/rotate\n  method: post\n  operationId: rotateKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/checkout\n  method: post\n  operationId: createCheckout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/billing/portal\n  method: post\n  operationId: createPortalLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains\n  method: get\n  operationId: listDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains\n  method: post\n  operationId: addDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/{domain}\n  method: get\n  operationId: getDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains/{domain}\n\
  \  method: delete\n  operationId: deleteDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/{domain}/verify\n  method: post\n  operationId: verifyDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/{domain}/aliases\n  method: get\n  operationId: listAliases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains/{domain}/aliases/{alias}\n  method: put\n  operationId: setAlias\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/{domain}/aliases/{alias}\n  method: delete\n  operationId: deleteAlias\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/{domain}/smtp\n  method: get\n  operationId: getSendAs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains/{domain}/smtp\n  method: post\n  operationId: createSmtpCredential\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/{domain}/smtp/{username}\n  method: delete\n  operationId: deleteSmtpCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/send\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/logs\n  method: get\n  operationId: listLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notifications\n  method: get\n  operationId: getNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notifications\n  method: put\n  operationId: setNotifications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notifications/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/destinations\n  method: get\n  operationId: listDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/destinations\n  method: post\n  operationId: addDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/login/google\n  method: get\n  operationId: startGoogleLogin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/login/grant\n  method: post\n  operationId: confirmLoginGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oauth/apps\n  method: get\n  operationId: listConnectedApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/oauth/apps/{id}\n  method: delete\n  operationId: removeConnectedApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/mxgate-io/agentic-access/mxgate-io-agentic-access.yml
summary_line: 35 operations · 20 acting
tags:
- Company
- Email
- Email Forwarding
- DNS
- Transactional Email
- MCP
- AI Agents
- Developer Tools
---
