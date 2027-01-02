---
acting_count: 272
action_class_counts:
  acting: 272
  connected: 163
api_specs:
- filename: google-ad-manager-networks-api-openapi.yml
  format: yaml
  label: Google Ad Manager Networks API
  slug: google-ad-manager-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-ad-manager/openapi/google-ad-manager-networks-api-openapi.yml
- filename: google-ad-manager-operations-api-openapi.yml
  format: yaml
  label: Google Ad Manager Operations API
  slug: google-ad-manager-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-ad-manager/openapi/google-ad-manager-operations-api-openapi.yml
consequence_counts:
  physical: 21
  read: 163
  safety-critical: 1
  write: 250
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Google Ad Manager Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/networks/{networksId}/proposals:batchTerminate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/childPublishers:batchWithdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/orders:batchApprove
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/orders:batchApproveAndOverbook
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/orders:batchApproveWithoutReservation
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/orders:batchArchive
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/orders:batchCreate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/orders:batchDelete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/orders:batchDisapprove
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/orders:batchDisapproveWithoutReservationChanges
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/orders:batchPause
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/orders:batchResume
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/orders:batchResumeAndOverbook
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/orders:batchRetract
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/orders:batchRetractWithoutReservationChanges
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/orders:batchSubmitForApproval
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/orders:batchSubmitForApprovalAndOverbook
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/orders:batchSubmitForApprovalWithoutReservationChanges
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/orders:batchUnarchive
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/orders:batchUpdate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks/{networksId}/proposals:batchPushToOrder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/networks:provisionTestNetwork
operation_count: 435
overview: 'Google Ad Manager exposes 435 API operations that an AI agent could call, of which 272 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 163 read, 250 write, 21 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Ad Manager
provider_slug: google-ad-manager
slug: google-ad-manager-agentic-access
source_filename: google-ad-manager-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/google-ad-manager-networks-api-openapi.yml, openapi/google-ad-manager-operations-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 435\n  by_action_class:\n    acting: 272\n    connected: 163\n  by_consequence:\n    physical: 21\n    read: 163\n    write: 250\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/networks:provisionTestNetwork\n  method: post\n  operationId: admanager.networks.provisionTestNetwork\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks\n  method: get\n  operationId: admanager.networks.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}:runAvailabilityForecast\n  method: post\n  operationId: admanager.networks.runAvailabilityForecast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /v1/networks/{networksId}:runDeliveryForecast\n  method: post\n  operationId: admanager.networks.runDeliveryForecast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/defaultThirdPartyDataDeclaration\n  method: get\n  operationId: admanager.networks.getDefaultThirdPartyDataDeclaration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}\n\
  \  method: get\n  operationId: admanager.networks.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}\n  method: patch\n  operationId: admanager.networks.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}:runTrafficData\n  method: post\n  operationId: admanager.networks.runTrafficData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n\
  \    - https://www.googleapis.com/auth/admanager.readonly\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/liveStreamEventsByCustomAssetKey/{liveStreamEventsByCustomAssetKeyId}/adBreaks\n  method: get\n  operationId: admanager.networks.liveStreamEventsByCustomAssetKey.adBreaks.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}/liveStreamEventsByCustomAssetKey/{liveStreamEventsByCustomAssetKeyId}/adBreaks\n  method: post\n  operationId: admanager.networks.liveStreamEventsByCustomAssetKey.adBreaks.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/liveStreamEventsByCustomAssetKey/{liveStreamEventsByCustomAssetKeyId}/adBreaks/{adBreaksId}\n  method: get\n  operationId: admanager.networks.liveStreamEventsByCustomAssetKey.adBreaks.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}/lineItems:batchUpdate\n  method: post\n  operationId: admanager.networks.lineItems.batchUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems:batchPause\n  method: post\n  operationId: admanager.networks.lineItems.batchPause\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems\n  method: get\n  operationId: admanager.networks.lineItems.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/networks/{networksId}/lineItems\n  method: post\n  operationId: admanager.networks.lineItems.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems:batchCreate\n  method: post\n  operationId: admanager.networks.lineItems.batchCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems:batchActivate\n\
  \  method: post\n  operationId: admanager.networks.lineItems.batchActivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems/{lineItemsId}\n  method: patch\n  operationId: admanager.networks.lineItems.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems/{lineItemsId}\n  method: get\n  operationId: admanager.networks.lineItems.get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}/lineItems:batchUnarchive\n  method: post\n  operationId: admanager.networks.lineItems.batchUnarchive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems:batchReserve\n  method: post\n  operationId: admanager.networks.lineItems.batchReserve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems:batchDelete\n  method: post\n  operationId: admanager.networks.lineItems.batchDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems:batchRelease\n  method: post\n  operationId: admanager.networks.lineItems.batchRelease\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems:batchResume\n  method: post\n  operationId: admanager.networks.lineItems.batchResume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems:batchReserveAndOverbook\n  method: post\n  operationId: admanager.networks.lineItems.batchReserveAndOverbook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems:batchResumeAndOverbook\n  method: post\n  operationId: admanager.networks.lineItems.batchResumeAndOverbook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems:batchArchive\n  method: post\n  operationId: admanager.networks.lineItems.batchArchive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems/{lineItemsId}/creatives:batchDelete\n  method: post\n  operationId: admanager.networks.lineItems.creatives.batchDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems/{lineItemsId}/creatives\n  method: get\n  operationId: admanager.networks.lineItems.creatives.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}/lineItems/{lineItemsId}/creatives\n\
  \  method: post\n  operationId: admanager.networks.lineItems.creatives.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems/{lineItemsId}/creatives:batchCreate\n  method: post\n  operationId: admanager.networks.lineItems.creatives.batchCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems/{lineItemsId}/creatives/{creativesId}\n\
  \  method: get\n  operationId: admanager.networks.lineItems.creatives.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}/lineItems/{lineItemsId}/creatives/{creativesId}\n  method: patch\n  operationId: admanager.networks.lineItems.creatives.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems/{lineItemsId}/creatives:batchUpdate\n  method: post\n  operationId: admanager.networks.lineItems.creatives.batchUpdate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems/{lineItemsId}/creatives/{creativesId}:preview\n  method: post\n  operationId: admanager.networks.lineItems.creatives.preview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems/{lineItemsId}/creatives:batchDeactivate\n  method:\
  \ post\n  operationId: admanager.networks.lineItems.creatives.batchDeactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/lineItems/{lineItemsId}/creatives:batchActivate\n  method: post\n  operationId: admanager.networks.lineItems.creatives.batchActivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/sites:batchCreate\n  method: post\n  operationId:\
  \ admanager.networks.sites.batchCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/sites:batchSubmitForApproval\n  method: post\n  operationId: admanager.networks.sites.batchSubmitForApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/sites:batchUpdate\n  method: post\n  operationId: admanager.networks.sites.batchUpdate\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/sites/{sitesId}\n  method: get\n  operationId: admanager.networks.sites.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}/sites/{sitesId}\n  method: patch\n  operationId: admanager.networks.sites.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/sites\n  method: post\n  operationId: admanager.networks.sites.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/sites\n  method: get\n  operationId: admanager.networks.sites.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}/sites:batchDeactivate\n\
  \  method: post\n  operationId: admanager.networks.sites.batchDeactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/entitySignalsMappings/{entitySignalsMappingsId}\n  method: get\n  operationId: admanager.networks.entitySignalsMappings.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}/entitySignalsMappings/{entitySignalsMappingsId}\n  method: patch\n  operationId: admanager.networks.entitySignalsMappings.patch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/entitySignalsMappings\n  method: get\n  operationId: admanager.networks.entitySignalsMappings.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}/entitySignalsMappings\n  method: post\n  operationId: admanager.networks.entitySignalsMappings.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/entitySignalsMappings:batchCreate\n  method: post\n  operationId: admanager.networks.entitySignalsMappings.batchCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/entitySignalsMappings:batchUpdate\n  method: post\n  operationId: admanager.networks.entitySignalsMappings.batchUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/cdnConfigs/{cdnConfigsId}\n  method: patch\n  operationId: admanager.networks.cdnConfigs.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/cdnConfigs/{cdnConfigsId}\n  method: get\n  operationId: admanager.networks.cdnConfigs.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/networks/{networksId}/cdnConfigs\n  method: get\n  operationId: admanager.networks.cdnConfigs.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}/cdnConfigs\n  method: post\n  operationId: admanager.networks.cdnConfigs.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/cdnConfigs:batchArchive\n  method: post\n  operationId: admanager.networks.cdnConfigs.batchArchive\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/cdnConfigs:batchActivate\n  method: post\n  operationId: admanager.networks.cdnConfigs.batchActivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/cdnConfigs:batchCreate\n  method: post\n  operationId: admanager.networks.cdnConfigs.batchCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/cdnConfigs:batchUpdate\n  method: post\n  operationId: admanager.networks.cdnConfigs.batchUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/mobileDevices\n  method: get\n  operationId: admanager.networks.mobileDevices.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n\
  \    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}/mobileDevices/{mobileDevicesId}\n  method: get\n  operationId: admanager.networks.mobileDevices.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}/customTargetingKeys:batchUpdate\n  method: post\n  operationId: admanager.networks.customTargetingKeys.batchUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/networks/{networksId}/customTargetingKeys:batchDeactivate\n  method: post\n  operationId: admanager.networks.customTargetingKeys.batchDeactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/customTargetingKeys:batchCreate\n  method: post\n  operationId: admanager.networks.customTargetingKeys.batchCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/customTargetingKeys/{customTargetingKeysId}\n\
  \  method: get\n  operationId: admanager.networks.customTargetingKeys.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}/customTargetingKeys/{customTargetingKeysId}\n  method: patch\n  operationId: admanager.networks.customTargetingKeys.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/customTargetingKeys\n  method: get\n  operationId: admanager.networks.customTargetingKeys.list\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}/customTargetingKeys\n  method: post\n  operationId: admanager.networks.customTargetingKeys.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/customTargetingKeys:batchActivate\n  method: post\n  operationId: admanager.networks.customTargetingKeys.batchActivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admanager\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/networks/{networksId}/customTargetingKeys/{customTargetingKeysId}/customTargetingValues\n  method: get\n  operationId: admanager.networks.customTargetingKeys.customTargetingValues.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}/customTargetingKeys/{customTargetingKeysId}/customTargetingValues/{customTargetingValuesId}\n  method: get\n  operationId: admanager.networks.customTargetingKeys.customTargetingValues.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n\
  \    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networks/{networksId}/geoTargets\n  method: get\n  operationId: admanager.networks.geoTargets.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admanager\n    - https://www.googleapis.com/auth/admanager.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (184 KB total) ---\n# Full source: https://artifacts.apis.io/google-ad-manager/agentic-access/google-ad-manager-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/google-ad-manager/agentic-access/google-ad-manager-agentic-access.yml
summary_line: 435 operations · 272 acting · 1 human-in-the-loop
tags:
- Ad Manager
- Ad Operations
- Ad Serving
- Creative
- Line Items
- Order
- Publishers
- Targeting
---
