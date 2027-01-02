---
acting_count: 37
action_class_counts:
  acting: 37
  connected: 26
api_specs:
- filename: poacher-io-channels-api-openapi.yml
  format: yaml
  label: Poacher Channels API
  slug: poacher-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-channels-api-openapi.yml
- filename: poacher-io-discover-api-openapi.yml
  format: yaml
  label: Poacher Discover API
  slug: poacher-io-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-discover-api-openapi.yml
- filename: poacher-io-edit-alerts-api-openapi.yml
  format: yaml
  label: Poacher Edit alerts API
  slug: poacher-io-edit-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-edit-alerts-api-openapi.yml
- filename: poacher-io-monitoring-api-openapi.yml
  format: yaml
  label: Poacher Monitoring API
  slug: poacher-io-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-monitoring-api-openapi.yml
- filename: poacher-io-one-off-checks-api-openapi.yml
  format: yaml
  label: Poacher One-off checks API
  slug: poacher-io-one-off-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-one-off-checks-api-openapi.yml
- filename: poacher-io-previews-api-openapi.yml
  format: yaml
  label: Poacher Previews API
  slug: poacher-io-previews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-previews-api-openapi.yml
- filename: poacher-io-read-your-account-api-openapi.yml
  format: yaml
  label: Poacher Read your account API
  slug: poacher-io-read-your-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-read-your-account-api-openapi.yml
- filename: poacher-io-sharing-api-openapi.yml
  format: yaml
  label: Poacher Sharing API
  slug: poacher-io-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-sharing-api-openapi.yml
consequence_counts:
  physical: 11
  read: 26
  safety-critical: 9
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 9
kind: agentic-access
layout: agentic-access
method: generated
name: Poacher Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /alert-creations/{id}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /alert-updates/{id}/approve
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /alert-updates/{id}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /channels/{id}/resend
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /checks/{id}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /monitoring/{id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /previews/{id}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /shared/{share_id}/destinations/{destination_id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /shares/{share_id}/stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /alert-creations
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /alert-creations/{id}/approve
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /alert-updates
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /alerts/{id}/channels
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /alerts/{id}/delivery
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /alerts/{id}/shares
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checks
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /previews/{id}/answers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /previews/{id}/approve
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /previews/{id}/revise
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shared/{share_id}/destinations
operation_count: 63
overview: 'Poacher exposes 63 API operations that an AI agent could call, of which 37 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read, 17 write, 11 physical, and 9 safety-critical.


  9 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Poacher
provider_slug: poacher-io
slug: poacher-io-agentic-access
source_filename: poacher-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/poacher-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 63\n  by_action_class:\n    connected: 26\n    acting: 37\n  by_consequence:\n    read: 26\n    write: 17\n    physical: 11\n    safety-critical: 9\n  human_in_the_loop_required: 9\noperations:\n- path: /billing\n  method: get\n  operationId: readBilling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - account:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/statements/{period}\n  method: get\n  operationId: readStatement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n\
  \    - account:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/payments/{id}\n  method: get\n  operationId: readPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - account:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels\n  method: get\n  operationId: listChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - channels:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels\n  method: post\n  operationId: addChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - channels:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{id}\n  method: get\n  operationId: getChannel\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - channels:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{id}\n  method: patch\n  operationId: setChannelEnabled\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - channels:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{id}\n  method: delete\n  operationId: removeChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - channels:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channel-defaults\n  method: get\n  operationId:\
  \ getChannelDefaults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - channels:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channel-defaults\n  method: put\n  operationId: setChannelDefaults\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - channels:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /alerts/{id}/delivery\n  method: get\n  operationId: getAlertDelivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - channels:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts/{id}/delivery\n  method: put\n  operationId: setAlertDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    scope:\n    - channels:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{id}/confirm\n  method: post\n  operationId: confirmChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - channels:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{id}/resend\n  method: post\n  operationId: resendChannelCode\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - channels:manage\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /alerts/{id}/channels\n  method: put\n  operationId: setAlertChannels\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - channels:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notification-connections\n  method: get\n  operationId: listNotificationConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - monitoring:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alert-updates\n  method: post\n  operationId: quoteAlertUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    scope:\n    - monitoring:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /alert-updates/{id}\n  method: get\n  operationId: getAlertUpdate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - monitoring:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alert-updates/{id}/approve\n  method: post\n  operationId: approveAlertUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - monitoring:manage\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /alert-updates/{id}/cancel\n\
  \  method: post\n  operationId: cancelAlertUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - monitoring:manage\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /alert-creations\n  method: post\n  operationId: quoteAlertCreation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - monitoring:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /alert-creations/{id}\n  method: get\n  operationId: getAlertCreation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    scope:\n    - monitoring:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alert-creations/{id}/approve\n  method: post\n  operationId: approveAlertCreation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - monitoring:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /alert-creations/{id}/cancel\n  method: post\n  operationId: cancelAlertCreation\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - monitoring:manage\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit:\
  \ required\n- path: /monitoring\n  method: post\n  operationId: quoteMonitoring\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - monitoring:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitoring/{id}\n  method: get\n  operationId: getMonitoring\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - monitoring:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitoring/{id}/approve\n  method: post\n  operationId: approveMonitoring\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - monitoring:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /monitoring/{id}/revoke\n  method: post\n  operationId: revokeMonitoring\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - monitoring:manage\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /previews\n  method: post\n  operationId: quotePreview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - work:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /previews/{id}\n  method: get\n  operationId: getPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - work:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /previews/{id}/approve\n  method: post\n  operationId: approvePreview\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - work:execute\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /previews/{id}/revise\n  method: post\n  operationId: revisePreview\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - work:execute\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /previews/{id}/answers\n\
  \  method: post\n  operationId: answerPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - work:execute\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /previews/{id}/cancel\n  method: post\n  operationId: cancelPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - work:execute\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /checks\n  method: post\n  operationId: quoteCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n\
  \    - work:execute\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checks/{id}\n  method: get\n  operationId: getCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - work:execute\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checks/{id}/approve\n  method: post\n  operationId: approveCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - work:execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checks/{id}/cancel\n  method: post\n  operationId: cancelCheck\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: safety-critical\n    subject: required\n    scope:\n    - work:execute\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /sources\n  method: get\n  operationId: listSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capabilities\n  method: get\n  operationId: getCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: readAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - account:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts\n  method: get\n  operationId:\
  \ listAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - alerts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts/{id}\n  method: get\n  operationId: getAlert\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - alerts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts/{id}\n  method: patch\n  operationId: editAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - alerts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /alerts/{id}/shares\n  method: get\n  operationId: listShares\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - alerts:read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts/{id}/shares\n  method: post\n  operationId: shareAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - alerts:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shares/{share_id}/stop\n  method: post\n  operationId: stopSharing\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - alerts:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /shared\n  method: get\n  operationId: listSharedWithMe\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - alerts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shared/{share_id}\n  method: get\n  operationId: getSharedAlert\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - alerts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invitations\n  method: post\n  operationId: answerInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - alerts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shared/{share_id}/destinations\n  method: post\n  operationId: chooseSharedChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - channels:manage\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shared/{share_id}/destinations/{destination_id}/confirm\n  method: post\n  operationId: confirmSharedChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - channels:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shared/{share_id}/destinations/{destination_id}/stop\n  method: post\n  operationId: stopSharedChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - channels:manage\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /shared/{share_id}/destinations/{destination_id}\n  method: put\n  operationId: setSharedDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - channels:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /alerts/{id}/repairs\n  method: get\n  operationId: listRepairs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - alerts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts/{id}/repairs/{repair_id}\n  method: post\n  operationId: decideRepair\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - monitoring:manage\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /alerts/{id}/resume\n  method: get\n  operationId: quoteResume\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - monitoring:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts/{id}/resume\n  method: post\n  operationId: resumeAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - monitoring:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /alerts/{id}/configuration\n  method: get\n  operationId: getAlertConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - alerts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts/{id}/results\n  method: get\n  operationId: listResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - results:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /results/{id}/rating\n  method: post\n  operationId: rateResult\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - alerts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /results/seen\n  method: post\n  operationId: markResultsSeen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - alerts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /results/{id}\n  method: get\n  operationId: getResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - results:read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/poacher-io/agentic-access/poacher-io-agentic-access.yml
summary_line: 63 operations · 37 acting · 9 human-in-the-loop
tags:
- Company
- Alerts
- Monitoring
- Notification
- Listings
- Marketplace
- MCP
- Web Scraping
---
