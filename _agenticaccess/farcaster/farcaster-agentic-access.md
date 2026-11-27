---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 25
api_specs:
- filename: farcaster-casts-api-openapi.yml
  format: yaml
  label: Farcaster Casts API
  slug: farcaster-casts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-casts-api-openapi.yml
- filename: farcaster-events-api-openapi.yml
  format: yaml
  label: Farcaster Events API
  slug: farcaster-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-events-api-openapi.yml
- filename: farcaster-info-api-openapi.yml
  format: yaml
  label: Farcaster Info API
  slug: farcaster-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-info-api-openapi.yml
- filename: farcaster-links-api-openapi.yml
  format: yaml
  label: Farcaster Links API
  slug: farcaster-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-links-api-openapi.yml
- filename: farcaster-reactions-api-openapi.yml
  format: yaml
  label: Farcaster Reactions API
  slug: farcaster-reactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-reactions-api-openapi.yml
- filename: farcaster-submit-api-openapi.yml
  format: yaml
  label: Farcaster Submit API
  slug: farcaster-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-submit-api-openapi.yml
- filename: farcaster-verifications-api-openapi.yml
  format: yaml
  label: Farcaster Verifications API
  slug: farcaster-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-verifications-api-openapi.yml
- filename: farcaster-on-chain-api-openapi.yml
  format: yaml
  label: Farcaster On Chain API
  slug: farcaster-on-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-on-chain-api-openapi.yml
- filename: farcaster-user-data-api-openapi.yml
  format: yaml
  label: Farcaster User Data API
  slug: farcaster-user-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-user-data-api-openapi.yml
consequence_counts:
  read: 25
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Farcaster Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 27
overview: 'Farcaster exposes 27 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Farcaster
provider_slug: farcaster
slug: farcaster-agentic-access
source_filename: farcaster-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/farcaster-casts-api-openapi.yml, openapi/farcaster-events-api-openapi.yml, openapi/farcaster-info-api-openapi.yml,\n  openapi/farcaster-links-api-openapi.yml, openapi/farcaster-on-chain-api-openapi.yml, openapi/farcaster-reactions-api-openapi.yml,\n  openapi/farcaster-submit-api-openapi.yml, openapi/farcaster-user-data-api-openapi.yml, openapi/farcaster-verifications-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 25\n    acting: 2\n  by_consequence:\n    read: 25\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/castById\n  method: get\n  operationId: getV1CastById\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/castsByFid\n  method: get\n  operationId: getV1CastsByFid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/castsByParent\n  method: get\n  operationId: getV1CastsByParent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/castsByMention\n  method: get\n  operationId: getV1CastsByMention\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: getV1Events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eventById\n\
  \  method: get\n  operationId: getV1EventById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/info\n  method: get\n  operationId: getV1Info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fids\n  method: get\n  operationId: getV1Fids\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/linkById\n  method: get\n  operationId: getV1LinkById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/linksByFid\n  method: get\n  operationId: getV1LinksByFid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /v1/linksByTargetFid\n  method: get\n  operationId: getV1LinksByTargetFid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/onChainSignersByFid\n  method: get\n  operationId: getV1OnChainSignersByFid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/onChainEventsByFid\n  method: get\n  operationId: getV1OnChainEventsByFid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/onChainIdRegistryEventByAddress\n  method: get\n  operationId: getV1OnChainIdRegistryEventByAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fidAddressType\n\
  \  method: get\n  operationId: getV1FidAddressType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reactionById\n  method: get\n  operationId: getV1ReactionById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reactionsByFid\n  method: get\n  operationId: getV1ReactionsByFid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reactionsByCast\n  method: get\n  operationId: getV1ReactionsByCast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reactionsByTarget\n  method: get\n  operationId: getV1ReactionsByTarget\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/submitMessage\n  method: post\n  operationId: postV1SubmitMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/submitBulkMessages\n  method: post\n  operationId: postV1SubmitBulkMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/validateMessage\n  method: post\n  operationId: postV1ValidateMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/userDataByFid\n  method: get\n  operationId: getV1UserDataByFid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/storageLimitsByFid\n  method: get\n  operationId: getV1StorageLimitsByFid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/userNameProofByName\n  method: get\n  operationId: getV1UserNameProofByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/userNameProofsByFid\n  method: get\n  operationId: getV1UserNameProofsByFid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verificationsByFid\n\
  \  method: get\n  operationId: getV1VerificationsByFid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/farcaster/agentic-access/farcaster-agentic-access.yml
summary_line: 27 operations · 2 acting
tags:
- Farcaster
- Social
- Decentralized
- Protocol
- Mini Apps
- Frames
- Authentication
- Web3
- SDK
---
