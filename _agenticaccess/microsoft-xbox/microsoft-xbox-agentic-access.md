---
acting_count: 496
action_class_counts:
  acting: 496
  connected: 266
consequence_counts:
  physical: 24
  read: 266
  safety-critical: 17
  write: 455
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 17
kind: agentic-access
layout: agentic-access
method: generated
name: Microsoft Xbox Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /Admin/DeleteTitleDataOverride
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /Admin/ResetCharacterStatistics
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /Admin/ResetPassword
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /Admin/ResetUserStatistics
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /Admin/RevokeAllBansForUser
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /Admin/RevokeBans
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /Admin/RevokeIPBan
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /Admin/RevokeInventoryItem
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /Admin/RevokeInventoryItems
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /Admin/SetMembershipOverride
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /Admin/SetTitleDataAndOverrides
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /Experimentation/StopExperiment
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /MultiplayerServer/ShutdownMultiplayerServer
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /Server/RevokeAllBansForUser
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /Server/RevokeBans
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /Server/RevokeInventoryItem
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /Server/RevokeInventoryItems
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /Admin/DeleteMembershipSubscription
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /Admin/RefundPurchase
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /Admin/ResolvePurchaseDispute
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /Admin/SendAccountRecoveryEmail
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /Client/AcceptTrade
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /Client/CancelTrade
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /Client/ConfirmPurchase
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /Client/GetPaymentToken
operation_count: 762
overview: 'Microsoft Xbox exposes 762 API operations that an AI agent could call, of which 496 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 266 read, 455 write, 24 physical, and 17 safety-critical.


  17 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Microsoft Xbox
provider_slug: microsoft-xbox
slug: microsoft-xbox-agentic-access
source_filename: microsoft-xbox-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/microsoft-xbox-playfab-addon-openapi.yml, openapi/microsoft-xbox-playfab-admin-openapi.yml,\n  openapi/microsoft-xbox-playfab-authentication-openapi.yml, openapi/microsoft-xbox-playfab-client-openapi.yml,\n  openapi/microsoft-xbox-playfab-cloudscript-openapi.yml, openapi/microsoft-xbox-playfab-data-openapi.yml,\n  openapi/microsoft-xbox-playfab-economy-openapi.yml, openapi/microsoft-xbox-playfab-events-openapi.yml,\n  openapi/microsoft-xbox-playfab-experimentation-openapi.yml, openapi/microsoft-xbox-playfab-groups-openapi.yml,\n  openapi/microsoft-xbox-playfab-insights-openapi.yml, openapi/microsoft-xbox-playfab-leaderboards-openapi.yml,\n  openapi/microsoft-xbox-playfab-localization-openapi.yml, openapi/microsoft-xbox-playfab-multiplayer-openapi.yml,\n  openapi/microsoft-xbox-playfab-profiles-openapi.yml, openapi/microsoft-xbox-playfab-progression-openapi.yml,\n  openapi/microsoft-xbox-playfab-server-openapi.yml\n\
  description: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 762\n  by_action_class:\n    acting: 496\n    connected: 266\n  by_consequence:\n    write: 455\n    read: 266\n    physical: 24\n    safety-critical: 17\n  human_in_the_loop_required: 17\noperations:\n- path: /Addon/ConfigurePSNEventStreams\n  method: post\n  operationId: ConfigurePSNEventStreams\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateApple\n  method: post\n  operationId: CreateOrUpdateApple\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateFacebook\n  method: post\n  operationId: CreateOrUpdateFacebook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateFacebookInstantGames\n  method: post\n  operationId: CreateOrUpdateFacebookInstantGames\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /Addon/CreateOrUpdateGoogle\n  method: post\n  operationId: CreateOrUpdateGoogle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateKongregate\n  method: post\n  operationId: CreateOrUpdateKongregate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateNintendo\n  method: post\n  operationId: CreateOrUpdateNintendo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdatePSN\n  method: post\n  operationId: CreateOrUpdatePSN\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateSteam\n  method: post\n  operationId: CreateOrUpdateSteam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateToxMod\n  method: post\n  operationId: CreateOrUpdateToxMod\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateTwitch\n  method: post\n  operationId: CreateOrUpdateTwitch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteApple\n  method: post\n  operationId: DeleteApple\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteFacebook\n  method: post\n  operationId: DeleteFacebook\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteFacebookInstantGames\n  method: post\n  operationId: DeleteFacebookInstantGames\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteGoogle\n  method: post\n  operationId: DeleteGoogle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteKongregate\n\
  \  method: post\n  operationId: DeleteKongregate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteNintendo\n  method: post\n  operationId: DeleteNintendo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeletePSN\n  method: post\n  operationId: DeletePSN\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /Addon/DeleteSteam\n  method: post\n  operationId: DeleteSteam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteToxMod\n  method: post\n  operationId: DeleteToxMod\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteTwitch\n  method: post\n  operationId: DeleteTwitch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/GetApple\n  method: post\n  operationId: GetApple\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetFacebook\n  method: post\n  operationId: GetFacebook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetFacebookInstantGames\n  method: post\n  operationId: GetFacebookInstantGames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetGoogle\n  method: post\n  operationId: GetGoogle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetKongregate\n  method:\
  \ post\n  operationId: GetKongregate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetNintendo\n  method: post\n  operationId: GetNintendo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetPSN\n  method: post\n  operationId: GetPSN\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetSteam\n  method: post\n  operationId: GetSteam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetToxMod\n  method: post\n  operationId: GetToxMod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /Addon/GetTwitch\n  method: post\n  operationId: GetTwitch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/AbortTaskInstance\n  method: post\n  operationId: AbortTaskInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/AddLocalizedNews\n  method: post\n  operationId: AddLocalizedNews\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/AddNews\n  method:\
  \ post\n  operationId: AddNews\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/AddPlayerTag\n  method: post\n  operationId: AddPlayerTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/AddUserVirtualCurrency\n  method: post\n  operationId: AddUserVirtualCurrency\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /Admin/AddVirtualCurrencyTypes\n  method: post\n  operationId: AddVirtualCurrencyTypes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/BanUsers\n  method: post\n  operationId: BanUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/CheckLimitedEditionItemAvailability\n  method: post\n  operationId: CheckLimitedEditionItemAvailability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/CreateActionsOnPlayersInSegmentTask\n  method: post\n  operationId: CreateActionsOnPlayersInSegmentTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/CreateCloudScriptTask\n  method: post\n  operationId: CreateCloudScriptTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/CreateInsightsScheduledScalingTask\n  method: post\n  operationId: CreateInsightsScheduledScalingTask\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/CreateIPBan\n  method: post\n  operationId: CreateIPBan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/CreateOpenIdConnection\n  method: post\n  operationId: CreateOpenIdConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /Admin/CreatePlayerSharedSecret\n  method: post\n  operationId: CreatePlayerSharedSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/CreatePlayerStatisticDefinition\n  method: post\n  operationId: CreatePlayerStatisticDefinition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/CreateSegment\n  method: post\n  operationId: CreateSegment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteContent\n  method: post\n  operationId: DeleteContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteMasterPlayerAccount\n  method: post\n  operationId: DeleteMasterPlayerAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteMasterPlayerEventData\n  method: post\n  operationId: DeleteMasterPlayerEventData\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteMembershipSubscription\n  method: post\n  operationId: DeleteMembershipSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteOpenIdConnection\n  method: post\n  operationId: DeleteOpenIdConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /Admin/DeletePlayer\n  method: post\n  operationId: DeletePlayer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeletePlayerCustomProperties\n  method: post\n  operationId: DeletePlayerCustomProperties\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeletePlayerSharedSecret\n  method: post\n  operationId: DeletePlayerSharedSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteSegment\n  method: post\n  operationId: DeleteSegment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteStore\n  method: post\n  operationId: DeleteStore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteTask\n  method: post\n  operationId: DeleteTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteTitle\n  method: post\n  operationId: DeleteTitle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteTitleDataOverride\n  method: post\n  operationId: DeleteTitleDataOverride\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /Admin/ExportMasterPlayerData\n  method:\
  \ post\n  operationId: ExportMasterPlayerData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/ExportPlayersInSegment\n  method: post\n  operationId: ExportPlayersInSegment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/GetActionsOnPlayersInSegmentTaskInstance\n  method: post\n  operationId: GetActionsOnPlayersInSegmentTaskInstance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetAllSegments\n\
  \  method: post\n  operationId: GetAllSegments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetCatalogItems\n  method: post\n  operationId: GetCatalogItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetCloudScriptRevision\n  method: post\n  operationId: GetCloudScriptRevision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetCloudScriptTaskInstance\n  method: post\n  operationId: GetCloudScriptTaskInstance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetCloudScriptVersions\n  method: post\n  operationId: GetCloudScriptVersions\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetContentList\n  method: post\n  operationId: GetContentList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetContentUploadUrl\n  method: post\n  operationId: GetContentUploadUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/GetDataReport\n  method: post\n  operationId: GetDataReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetIPBansForIP\n  method: post\n\
  \  operationId: GetIPBansForIP\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetIPBansForTitle\n  method: post\n  operationId: GetIPBansForTitle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetPlayedTitleList\n  method: post\n  operationId: GetPlayedTitleList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetPlayerCustomProperty\n  method: post\n  operationId: GetPlayerCustomProperty\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetPlayerIdFromAuthToken\n  method: post\n  operationId: GetPlayerIdFromAuthToken\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/GetPlayerProfile\n  method: post\n  operationId: GetPlayerProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetPlayerSegments\n  method: post\n  operationId: GetPlayerSegments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetPlayerSharedSecrets\n  method: post\n  operationId: GetPlayerSharedSecrets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetPlayerStatisticDefinitions\n\
  \  method: post\n  operationId: GetPlayerStatisticDefinitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetPlayerStatisticVersions\n  method: post\n  operationId: GetPlayerStatisticVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetPlayerTags\n  method: post\n  operationId: GetPlayerTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetPolicy\n  method: post\n  operationId: GetPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetPublisherData\n  method: post\n  operationId: GetPublisherData\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetRandomResultTables\n  method: post\n  operationId: GetRandomResultTables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetSegmentExport\n  method: post\n  operationId: GetSegmentExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetSegmentPlayerCount\n  method: post\n  operationId: GetSegmentPlayerCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetSegments\n  method: post\n  operationId: GetSegments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /Admin/GetStoreItems\n  method: post\n  operationId: GetStoreItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetTaskInstances\n  method: post\n  operationId: GetTaskInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetTasks\n  method: post\n  operationId: GetTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetTitleData\n  method: post\n  operationId: GetTitleData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetTitleInternalData\n  method: post\n  operationId: GetTitleInternalData\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetUserAccountInfo\n  method: post\n  operationId: GetUserAccountInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetUserBans\n  method: post\n  operationId: GetUserBans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetUserData\n  method: post\n  operationId: GetUserData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetUserInternalData\n  method: post\n  operationId: GetUserInternalData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetUserInventory\n  method: post\n  operationId: GetUserInventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetUserPublisherData\n  method: post\n  operationId: GetUserPublisherData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetUserPublisherInternalData\n  method: post\n  operationId: GetUserPublisherInternalData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GetUserPublisherReadOnlyData\n  method: post\n  operationId: GetUserPublisherReadOnlyData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /Admin/GetUserReadOnlyData\n  method: post\n  operationId: GetUserReadOnlyData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/GrantItemsToUsers\n  method: post\n  operationId: GrantItemsToUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/IncrementLimitedEditionItemAvailability\n  method: post\n  operationId: IncrementLimitedEditionItemAvailability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /Admin/IncrementPlayerStatisticVersion\n  method: post\n  operationId: IncrementPlayerStatisticVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/ListOpenIdConnection\n  method: post\n  operationId: ListOpenIdConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/ListPlayerCustomProperties\n  method: post\n  operationId: ListPlayerCustomProperties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/ListVirtualCurrencyTypes\n  method: post\n  operationId: ListVirtualCurrencyTypes\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (233 KB total) ---\n# Full source: https://artifacts.apis.io/microsoft-xbox/agentic-access/microsoft-xbox-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/microsoft-xbox/agentic-access/microsoft-xbox-agentic-access.yml
summary_line: 762 operations · 496 acting · 17 human-in-the-loop
tags:
- Gaming
- Microsoft
- PlayFab
- Xbox
- Xbox Live
- Video Games
---
