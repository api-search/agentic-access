---
acting_count: 46
action_class_counts:
  acting: 46
  connected: 43
api_specs:
- filename: climateai-platform-swagger.json
  format: json
  label: ClimateAI Platform API
  slug: platform
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/_original/climateai-platform-swagger.json
- filename: climateai-account-api-openapi.yml
  format: yaml
  label: ClimateAI Account API
  slug: climateai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-account-api-openapi.yml
- filename: climateai-account-config-api-openapi.yml
  format: yaml
  label: ClimateAI Account Config API
  slug: climateai-account-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-account-config-api-openapi.yml
- filename: climateai-auth-api-openapi.yml
  format: yaml
  label: ClimateAI Auth API
  slug: climateai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-auth-api-openapi.yml
- filename: climateai-current-v2-api-openapi.yml
  format: yaml
  label: ClimateAI Current (v2) API
  slug: climateai-current-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-current-v2-api-openapi.yml
- filename: climateai-device-api-openapi.yml
  format: yaml
  label: ClimateAI Device API
  slug: climateai-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-device-api-openapi.yml
- filename: climateai-email-api-openapi.yml
  format: yaml
  label: ClimateAI Email API
  slug: climateai-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-email-api-openapi.yml
- filename: climateai-legacy-v1-api-openapi.yml
  format: yaml
  label: ClimateAI Legacy (v1) API
  slug: climateai-legacy-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-legacy-v1-api-openapi.yml
- filename: climateai-permission-api-openapi.yml
  format: yaml
  label: ClimateAI Permission API
  slug: climateai-permission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-permission-api-openapi.yml
- filename: climateai-platform-api-openapi.yml
  format: yaml
  label: ClimateAI Platform API
  slug: climateai-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-platform-api-openapi.yml
- filename: climateai-product-api-openapi.yml
  format: yaml
  label: ClimateAI Product API
  slug: climateai-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-product-api-openapi.yml
- filename: climateai-report-api-openapi.yml
  format: yaml
  label: ClimateAI Report API
  slug: climateai-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-report-api-openapi.yml
- filename: climateai-role-api-openapi.yml
  format: yaml
  label: ClimateAI Role API
  slug: climateai-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-role-api-openapi.yml
- filename: climateai-routing-api-openapi.yml
  format: yaml
  label: ClimateAI Routing API
  slug: climateai-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-routing-api-openapi.yml
- filename: climateai-user-api-openapi.yml
  format: yaml
  label: ClimateAI User API
  slug: climateai-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-user-api-openapi.yml
consequence_counts:
  physical: 1
  read: 43
  safety-critical: 4
  write: 41
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: ClimateAI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /account/{account_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /report/{report_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /user/reset_password
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /user/reset_password
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /email/send
operation_count: 89
overview: 'ClimateAI exposes 89 API operations that an AI agent could call, of which 46 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 43 read, 41 write, 1 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ClimateAI
provider_slug: climateai
slug: climateai-agentic-access
source_filename: climateai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/climateai-account-api-openapi.yml, openapi/climateai-account-config-api-openapi.yml,\n  openapi/climateai-auth-api-openapi.yml, openapi/climateai-current-v2-api-openapi.yml, openapi/climateai-device-api-openapi.yml,\n  openapi/climateai-email-api-openapi.yml, openapi/climateai-legacy-v1-api-openapi.yml, openapi/climateai-permission-api-openapi.yml,\n  openapi/climateai-platform-api-openapi.yml, openapi/climateai-product-api-openapi.yml, openapi/climateai-report-api-openapi.yml,\n  openapi/climateai-role-api-openapi.yml, openapi/climateai-routing-api-openapi.yml, openapi/climateai-user-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 89\n  by_action_class:\n    acting:\
  \ 46\n    connected: 43\n  by_consequence:\n    write: 41\n    read: 43\n    safety-critical: 4\n    physical: 1\n  human_in_the_loop_required: 4\noperations:\n- path: /account/\n  method: post\n  operationId: CreateAnAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/\n  method: get\n  operationId: RetrieveAllAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/search\n  method: post\n  operationId: SearchAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/{account_id}\n  method: put\n  operationId: UpdateInformationAboutASpecificAccount\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/{account_id}\n  method: delete\n  operationId: DisableAccountById\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /account/{account_id}\n  method: get\n  operationId: RetrieveAccountById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/{account_id}/is_onboarded\n  method: post\n  operationId: UpdateAnAccountIs_onboarded\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/{account_id}/platform\n  method: get\n  operationId: GetsAPlatformBasedOnTheAccount_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/{account_id}/user/{user_id}/relation\n  method: post\n  operationId: AddANewAccount-userRelationship\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/{account_id}/user/{user_id}/relation\n  method: put\n  operationId:\
  \ ModifyAnExistingAccount-userRelationship\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/{account_id}/user/{user_id}/relation\n  method: delete\n  operationId: DeleteAnAccount-userRelation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/{account_id}/user/{user_id}/relation\n  method: get\n  operationId: GetARelationBetweenTheAccount/user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/{account_id}/user/{user_id}/relation/activate\n\
  \  method: post\n  operationId: ActivateAnAccount-userRelationship\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account_config/\n  method: post\n  operationId: CreateAccountConfigurations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account_config/\n  method: get\n  operationId: GetAllAccountConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account_config/account/{account_id}\n  method: delete\n\
  \  operationId: deleteConfigurationForAnAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account_config/account/{account_id}\n  method: get\n  operationId: fetchAllConfigurationForAnAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account_config/delete\n  method: post\n  operationId: DeleteAccountConfigurationsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account_config/{account_config_id}\n\
  \  method: put\n  operationId: updateAnAccountConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account_config/{account_config_id}\n  method: delete\n  operationId: deleteAnAccountConfigById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account_config/{account_config_id}\n  method: get\n  operationId: fetchAnAccountConfigObject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/login\n  method: post\n\
  \  operationId: userLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/logout\n  method: post\n  operationId: logoutAUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/refresh\n  method: post\n  operationId: refreshAJwtToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /auth/status\n  method: get\n  operationId: testRequestToCheckStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/sudo/{user_id}\n  method: post\n  operationId: generatesAJwtTokenWithTheGivenUser_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/switch_account/{account_id}\n  method: post\n  operationId: switchAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/verify_token\n  method: get\n\
  \  operationId: VerifyCredentialsForReverseProxy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/history\n  method: get\n  operationId: getHistoryGrid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/forecast\n  method: get\n  operationId: getStitchedForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/forecast/statistics\n  method: get\n  operationId: getStitchedForecastStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /device/\n  method: get\n  operationId: GetAllDevices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /device/account/{account_id}\n  method: post\n  operationId: registerANewDeviceForAccountById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /device/account/{account_id}\n  method: get\n  operationId: GetAllDevicesForAccountById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /device/api_trial\n  method: post\n  operationId: getApiTrial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /device/{device_id}\n  method: put\n  operationId: updateADevice\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /device/{device_id}\n  method: delete\n  operationId: deleteADevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /device/{device_id}\n  method: get\n  operationId: fetchADevice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/send\n  method: post\n  operationId: sendEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/climatology\n  method: get\n  operationId: getClimatology\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/climatology/location/{id}\n  method: get\n  operationId: getClimatologyByLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/history\n  method: get\n  operationId: getHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/history/location/{id}\n  method: get\n  operationId: getHistoryByLocation\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forecast/short-term\n  method: get\n  operationId: getShortTermForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forecast/subseasonal\n  method: get\n  operationId: getSubseasonalForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forecast/seasonal\n  method: get\n  operationId: getSeasonalForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forecast/short-term/location/{id}\n  method: get\n  operationId: getShortTermForecastByLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forecast/subseasonal/location/{id}\n  method: get\n  operationId: getSubseasonalForecastByLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forecast/seasonal/location/{id}\n  method: get\n  operationId: getSeasonalForecastByLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /permission/\n  method: post\n  operationId: createANewPermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /permission/\n  method: get\n  operationId: GetAllPermissions\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /permission/{permission_id}\n  method: put\n  operationId: updateAPermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /permission/{permission_id}\n  method: delete\n  operationId: deleteAPermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /permission/{permission_id}\n  method: get\n  operationId: fetchAPermission\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/\n  method: post\n  operationId: CreateANewPlatform\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/\n  method: get\n  operationId: GetAllPlatformInformation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/skins\n  method: get\n  operationId: fetchPlatformSkins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/{platform_id}\n  method: put\n  operationId: updateAPlatform\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/{platform_id}\n  method: get\n  operationId: fetchAPlatform\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product/\n  method: post\n  operationId: CreateANewProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /product/\n  method: get\n  operationId: GetAllAvailableProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /product/{product_id}\n  method: put\n  operationId: UpdatesInformationAboutASpecificProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /product/{product_id}\n  method: delete\n  operationId: DeletesProductByID\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /product/{product_id}\n  method: get\n  operationId: RetrievesAProductByItsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /report/\n  method: post\n  operationId: CreateCustomReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /report/\n  method: get\n  operationId: RetrieveAllCustomReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /report/{report_id}\n  method: delete\n  operationId: DeleteReportById\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /report/{report_id}\n\
  \  method: get\n  operationId: RetrieveReportById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /role/\n  method: post\n  operationId: createANewRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /role/\n  method: get\n  operationId: GetAllRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /role/{role_id}\n  method: put\n  operationId: updateARole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /role/{role_id}\n  method: delete\n  operationId: deleteARole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /role/{role_id}\n  method: get\n  operationId: fetchARole\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /role/{role_id}/permission/{permission_id}\n  method: post\n  operationId: addAPermissionToARole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /role/{role_id}/permission/{permission_id}\n  method: delete\n  operationId: removeAPermissionFromARole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{path}\n  method: post\n  operationId: postToAnEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{path}\n  method: put\n  operationId: updateAResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{path}\n  method: delete\n  operationId: deleteAResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{path}\n  method: get\n  operationId: getAResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/\n  method: post\n  operationId: createANewUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/\n \
  \ method: get\n  operationId: listAllRegisteredUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/change_password\n  method: post\n  operationId: ChangesTheUser'sPassword\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/reset_password\n  method: post\n  operationId: returnsResetPasswordToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /user/reset_password\n  method:\
  \ put\n  operationId: performsPasswordResetOperation\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /user/search\n  method: post\n  operationId: SearchUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/{user_id}/\n  method: put\n  operationId: updateAUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/{user_id}/\n  method: delete\n  operationId: deleteAUser\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/{user_id}/\n  method: get\n  operationId: fetchAUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/{user_id}/account/relation\n  method: get\n  operationId: GetsAccountRelationsAssociatedWithTheUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/climateai/agentic-access/climateai-agentic-access.yml
summary_line: 89 operations · 46 acting · 4 human-in-the-loop
tags:
- Company
- Weather
- Climate
- Climate Intelligence
- Forecasting
- Agriculture
- Data
- Supply Chain
- Risk Management
- Sustainability
---
