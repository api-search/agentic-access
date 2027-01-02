---
acting_count: 1010
action_class_counts:
  acting: 1010
  connected: 540
api_specs:
- filename: playfab-client-swagger.yml
  format: yaml
  label: PlayFab Client API
  slug: playfab-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-client-swagger.yml
- filename: playfab-server-swagger.yml
  format: yaml
  label: PlayFab Server API
  slug: playfab-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-server-swagger.yml
- filename: playfab-admin-swagger.yml
  format: yaml
  label: PlayFab Admin API
  slug: playfab-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-admin-swagger.yml
- filename: playfab-authentication-swagger.yml
  format: yaml
  label: PlayFab Authentication API
  slug: playfab-entity-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-authentication-swagger.yml
- filename: playfab-cloudscript-swagger.yml
  format: yaml
  label: PlayFab CloudScript API
  slug: playfab-cloudscript-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-cloudscript-swagger.yml
- filename: playfab-multiplayer-swagger.yml
  format: yaml
  label: PlayFab Multiplayer API
  slug: playfab-multiplayer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-multiplayer-swagger.yml
- filename: playfab-economy-swagger.yml
  format: yaml
  label: PlayFab Economy (Catalog / Inventory) API
  slug: playfab-economy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-economy-swagger.yml
- filename: playfab-data-swagger.yml
  format: yaml
  label: PlayFab Data API
  slug: playfab-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-data-swagger.yml
- filename: playfab-groups-swagger.yml
  format: yaml
  label: PlayFab Groups API
  slug: playfab-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-groups-swagger.yml
- filename: playfab-profiles-swagger.yml
  format: yaml
  label: PlayFab Profiles API
  slug: playfab-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-profiles-swagger.yml
- filename: playfab-events-swagger.yml
  format: yaml
  label: PlayFab Events API
  slug: playfab-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-events-swagger.yml
- filename: playfab-insights-swagger.yml
  format: yaml
  label: PlayFab Insights API
  slug: playfab-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-insights-swagger.yml
- filename: playfab-localization-swagger.yml
  format: yaml
  label: PlayFab Localization API
  slug: playfab-localization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-localization-swagger.yml
- filename: playfab-addon-swagger.yml
  format: yaml
  label: PlayFab Addon API
  slug: playfab-addon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-addon-swagger.yml
- filename: playfab-experimentation-swagger.yml
  format: yaml
  label: PlayFab Experimentation API
  slug: playfab-experimentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-experimentation-swagger.yml
- filename: playfab-leaderboards-swagger.yml
  format: yaml
  label: PlayFab Leaderboards API
  slug: playfab-leaderboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-leaderboards-swagger.yml
- filename: playfab-progression-swagger.yml
  format: yaml
  label: PlayFab Progression API
  slug: playfab-progression-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playfab/openapi/playfab-progression-swagger.yml
consequence_counts:
  physical: 46
  read: 540
  safety-critical: 34
  write: 930
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 34
kind: agentic-access
layout: agentic-access
method: generated
name: PlayFab Agentic Access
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
  path: /Experimentation/StopExperiment
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /MultiplayerServer/ShutdownMultiplayerServer
operation_count: 1550
overview: 'PlayFab exposes 1550 API operations that an AI agent could call, of which 1010 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 540 read, 930 write, 46 physical, and 34 safety-critical.


  34 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PlayFab
provider_slug: playfab
slug: playfab-agentic-access
source_filename: playfab-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/playfab-account-api-openapi.yml, openapi/playfab-addon-openapi.yml, openapi/playfab-addon-swagger.yml,\n  openapi/playfab-admin-openapi.yml, openapi/playfab-admin-swagger.yml, openapi/playfab-authentication-api-openapi.yml,\n  openapi/playfab-authentication-openapi.yml, openapi/playfab-authentication-swagger.yml, openapi/playfab-client-openapi.yml,\n  openapi/playfab-client-swagger.yml, openapi/playfab-cloudscript-openapi.yml, openapi/playfab-cloudscript-swagger.yml,\n  openapi/playfab-data-openapi.yml, openapi/playfab-data-swagger.yml, openapi/playfab-economy-openapi.yml,\n  openapi/playfab-economy-swagger.yml, openapi/playfab-events-openapi.yml, openapi/playfab-events-swagger.yml,\n  openapi/playfab-experimentation-openapi.yml, openapi/playfab-experimentation-swagger.yml,\n  openapi/playfab-groups-openapi.yml, openapi/playfab-groups-swagger.yml, openapi/playfab-insights-openapi.yml,\n  openapi/playfab-insights-swagger.yml,\
  \ openapi/playfab-leaderboards-openapi.yml, openapi/playfab-leaderboards-swagger.yml,\n  openapi/playfab-localization-openapi.yml, openapi/playfab-localization-swagger.yml, openapi/playfab-multiplayer-openapi.yml,\n  openapi/playfab-multiplayer-swagger.yml, openapi/playfab-openapi.yml, openapi/playfab-profiles-openapi.yml,\n  openapi/playfab-profiles-swagger.yml, openapi/playfab-progression-openapi.yml, openapi/playfab-progression-swagger.yml,\n  openapi/playfab-server-openapi.yml, openapi/playfab-server-swagger.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 1550\n  by_action_class:\n    acting: 1010\n    connected: 540\n  by_consequence:\n    write: 930\n    read: 540\n    safety-critical: 34\n    physical: 46\n  human_in_the_loop_required: 34\noperations:\n\
  - path: /Client/GetTitlePublicKey\n  method: post\n  operationId: postClientGetTitlePublicKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Client/GetPhotonAuthenticationToken\n  method: post\n  operationId: postClientGetPhotonAuthenticationToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Client/SetPlayerSecret\n  method: post\n  operationId: postClientSetPlayerSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/ConfigurePSNEventStreams\n  method: post\n  operationId: ConfigurePSNEventStreams\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateApple\n  method: post\n  operationId: CreateOrUpdateApple\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateFacebook\n  method: post\n  operationId: CreateOrUpdateFacebook\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateFacebookInstantGames\n  method: post\n  operationId: CreateOrUpdateFacebookInstantGames\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateGoogle\n  method: post\n  operationId: CreateOrUpdateGoogle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /Addon/CreateOrUpdateKongregate\n  method: post\n  operationId: CreateOrUpdateKongregate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateNintendo\n  method: post\n  operationId: CreateOrUpdateNintendo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdatePSN\n  method: post\n  operationId: CreateOrUpdatePSN\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateSteam\n  method: post\n  operationId: CreateOrUpdateSteam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateToxMod\n  method: post\n  operationId: CreateOrUpdateToxMod\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateTwitch\n  method: post\n  operationId: CreateOrUpdateTwitch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteApple\n  method: post\n  operationId: DeleteApple\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteFacebook\n  method: post\n  operationId: DeleteFacebook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteFacebookInstantGames\n  method: post\n  operationId: DeleteFacebookInstantGames\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteGoogle\n  method: post\n  operationId: DeleteGoogle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteKongregate\n  method: post\n  operationId: DeleteKongregate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteNintendo\n \
  \ method: post\n  operationId: DeleteNintendo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeletePSN\n  method: post\n  operationId: DeletePSN\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteSteam\n  method: post\n  operationId: DeleteSteam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /Addon/DeleteToxMod\n  method: post\n  operationId: DeleteToxMod\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteTwitch\n  method: post\n  operationId: DeleteTwitch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/GetApple\n  method: post\n  operationId: GetApple\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetFacebook\n  method: post\n  operationId: GetFacebook\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetFacebookInstantGames\n  method: post\n  operationId: GetFacebookInstantGames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetGoogle\n  method: post\n  operationId: GetGoogle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetKongregate\n  method: post\n  operationId: GetKongregate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetNintendo\n  method: post\n  operationId: GetNintendo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /Addon/GetPSN\n  method: post\n  operationId: GetPSN\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetSteam\n  method: post\n  operationId: GetSteam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetToxMod\n  method: post\n  operationId: GetToxMod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetTwitch\n  method: post\n  operationId: GetTwitch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/ConfigurePSNEventStreams\n  method: post\n  operationId: ConfigurePSNEventStreams\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateApple\n  method: post\n  operationId: CreateOrUpdateApple\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateFacebook\n  method: post\n  operationId: CreateOrUpdateFacebook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /Addon/CreateOrUpdateFacebookInstantGames\n  method: post\n  operationId: CreateOrUpdateFacebookInstantGames\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateGoogle\n  method: post\n  operationId: CreateOrUpdateGoogle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateKongregate\n  method: post\n  operationId: CreateOrUpdateKongregate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateNintendo\n  method: post\n  operationId: CreateOrUpdateNintendo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdatePSN\n  method: post\n  operationId: CreateOrUpdatePSN\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateSteam\n  method: post\n  operationId: CreateOrUpdateSteam\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateToxMod\n  method: post\n  operationId: CreateOrUpdateToxMod\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/CreateOrUpdateTwitch\n  method: post\n  operationId: CreateOrUpdateTwitch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteApple\n  method:\
  \ post\n  operationId: DeleteApple\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteFacebook\n  method: post\n  operationId: DeleteFacebook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteFacebookInstantGames\n  method: post\n  operationId: DeleteFacebookInstantGames\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /Addon/DeleteGoogle\n  method: post\n  operationId: DeleteGoogle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteKongregate\n  method: post\n  operationId: DeleteKongregate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteNintendo\n  method: post\n  operationId: DeleteNintendo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeletePSN\n  method: post\n  operationId: DeletePSN\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteSteam\n  method: post\n  operationId: DeleteSteam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteToxMod\n  method: post\n  operationId: DeleteToxMod\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/DeleteTwitch\n  method: post\n  operationId: DeleteTwitch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Addon/GetApple\n  method: post\n  operationId: GetApple\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetFacebook\n  method: post\n  operationId: GetFacebook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetFacebookInstantGames\n  method: post\n  operationId: GetFacebookInstantGames\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetGoogle\n  method: post\n  operationId: GetGoogle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetKongregate\n  method: post\n  operationId: GetKongregate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetNintendo\n  method: post\n  operationId: GetNintendo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetPSN\n  method: post\n  operationId: GetPSN\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /Addon/GetSteam\n  method: post\n  operationId: GetSteam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetToxMod\n  method: post\n  operationId: GetToxMod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Addon/GetTwitch\n  method: post\n  operationId: GetTwitch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Admin/AbortTaskInstance\n  method: post\n  operationId: AbortTaskInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /Admin/AddLocalizedNews\n  method: post\n  operationId: AddLocalizedNews\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/AddNews\n  method: post\n  operationId: AddNews\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/AddPlayerTag\n  method: post\n  operationId: AddPlayerTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /Admin/AddUserVirtualCurrency\n  method: post\n  operationId: AddUserVirtualCurrency\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/AddVirtualCurrencyTypes\n  method: post\n  operationId: AddVirtualCurrencyTypes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/BanUsers\n  method: post\n  operationId: BanUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/CheckLimitedEditionItemAvailability\n  method: post\n  operationId: CheckLimitedEditionItemAvailability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/CreateActionsOnPlayersInSegmentTask\n  method: post\n  operationId: CreateActionsOnPlayersInSegmentTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/CreateCloudScriptTask\n  method: post\n  operationId:\
  \ CreateCloudScriptTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/CreateInsightsScheduledScalingTask\n  method: post\n  operationId: CreateInsightsScheduledScalingTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/CreateIPBan\n  method: post\n  operationId: CreateIPBan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /Admin/CreateOpenIdConnection\n  method: post\n  operationId: CreateOpenIdConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/CreatePlayerSharedSecret\n  method: post\n  operationId: CreatePlayerSharedSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/CreatePlayerStatisticDefinition\n  method: post\n  operationId: CreatePlayerStatisticDefinition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/CreateSegment\n  method: post\n  operationId: CreateSegment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteContent\n  method: post\n  operationId: DeleteContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteMasterPlayerAccount\n  method: post\n  operationId: DeleteMasterPlayerAccount\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteMasterPlayerEventData\n  method: post\n  operationId: DeleteMasterPlayerEventData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteMembershipSubscription\n  method: post\n  operationId: DeleteMembershipSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /Admin/DeleteOpenIdConnection\n  method: post\n  operationId: DeleteOpenIdConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeletePlayer\n  method: post\n  operationId: DeletePlayer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeletePlayerCustomProperties\n  method: post\n  operationId: DeletePlayerCustomProperties\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeletePlayerSharedSecret\n  method: post\n  operationId: DeletePlayerSharedSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteSegment\n  method: post\n  operationId: DeleteSegment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteStore\n  method: post\n  operationId: DeleteStore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteTask\n  method: post\n  operationId: DeleteTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteTitle\n  method: post\n  operationId: DeleteTitle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/DeleteTitleDataOverride\n  method: post\n  operationId: DeleteTitleDataOverride\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /Admin/ExportMasterPlayerData\n  method: post\n  operationId: ExportMasterPlayerData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Admin/ExportPlayersInSegment\n  method: post\n  operationId: ExportPlayersInSegment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n \
  \     - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (474 KB total) ---\n# Full source: https://artifacts.apis.io/playfab/agentic-access/playfab-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/playfab/agentic-access/playfab-agentic-access.yml
summary_line: 1550 operations · 1010 acting · 34 human-in-the-loop
tags:
- Authentication
- Microsoft Azure
- Backend
- Backend-as-a-Service
- Cloud Script
- Economy
- Game Backend
- Game Development
- Games
- Leaderboards
- Matchmaking
- Microsoft
- Multiplayer
- PlayFab
- REST
---
