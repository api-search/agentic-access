---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 28
api_specs:
- filename: google-business-profile-businessprofileperformance-locations-api-openapi.yml
  format: yaml
  label: Google Business Profile Business Profile Businessprofileperformance Locations API
  slug: google-business-profile-businessprofileperformance-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-business-profile/openapi/google-business-profile-businessprofileperformance-locations-api-openapi.yml
- filename: google-business-profile-mybusinessaccountmanagement-accounts-api-openapi.yml
  format: yaml
  label: Google Business Profile Business Profile Mybusinessaccountmanagement Accounts API
  slug: google-business-profile-mybusinessaccountmanagement-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-business-profile/openapi/google-business-profile-mybusinessaccountmanagement-accounts-api-openapi.yml
- filename: google-business-profile-mybusinessaccountmanagement-locations-api-openapi.yml
  format: yaml
  label: Google Business Profile Business Profile Mybusinessaccountmanagement Locations API
  slug: google-business-profile-mybusinessaccountmanagement-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-business-profile/openapi/google-business-profile-mybusinessaccountmanagement-locations-api-openapi.yml
- filename: google-business-profile-mybusinessbusinessinformation-accounts-api-openapi.yml
  format: yaml
  label: Google Business Profile Business Profile Mybusinessbusinessinformation Accounts API
  slug: google-business-profile-mybusinessbusinessinformation-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-business-profile/openapi/google-business-profile-mybusinessbusinessinformation-accounts-api-openapi.yml
- filename: google-business-profile-mybusinessbusinessinformation-attributes-api-openapi.yml
  format: yaml
  label: Google Business Profile Business Profile Mybusinessbusinessinformation Attributes API
  slug: google-business-profile-mybusinessbusinessinformation-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-business-profile/openapi/google-business-profile-mybusinessbusinessinformation-attributes-api-openapi.yml
- filename: google-business-profile-mybusinessbusinessinformation-categories-api-openapi.yml
  format: yaml
  label: Google Business Profile Business Profile Mybusinessbusinessinformation Categories API
  slug: google-business-profile-mybusinessbusinessinformation-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-business-profile/openapi/google-business-profile-mybusinessbusinessinformation-categories-api-openapi.yml
- filename: google-business-profile-mybusinessbusinessinformation-chains-api-openapi.yml
  format: yaml
  label: Google Business Profile Business Profile Mybusinessbusinessinformation Chains API
  slug: google-business-profile-mybusinessbusinessinformation-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-business-profile/openapi/google-business-profile-mybusinessbusinessinformation-chains-api-openapi.yml
- filename: google-business-profile-mybusinessbusinessinformation-google-locations-api-openapi.yml
  format: yaml
  label: Google Business Profile Business Profile Mybusinessbusinessinformation Google Locations API
  slug: google-business-profile-mybusinessbusinessinformation-google-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-business-profile/openapi/google-business-profile-mybusinessbusinessinformation-google-locations-api-openapi.yml
- filename: google-business-profile-mybusinessbusinessinformation-locations-api-openapi.yml
  format: yaml
  label: Google Business Profile Business Profile Mybusinessbusinessinformation Locations API
  slug: google-business-profile-mybusinessbusinessinformation-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-business-profile/openapi/google-business-profile-mybusinessbusinessinformation-locations-api-openapi.yml
- filename: google-business-profile-mybusinesslodging-locations-api-openapi.yml
  format: yaml
  label: Google Business Profile Business Profile Mybusinesslodging Locations API
  slug: google-business-profile-mybusinesslodging-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-business-profile/openapi/google-business-profile-mybusinesslodging-locations-api-openapi.yml
- filename: google-business-profile-mybusinessnotifications-accounts-api-openapi.yml
  format: yaml
  label: Google Business Profile Business Profile Mybusinessnotifications Accounts API
  slug: google-business-profile-mybusinessnotifications-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-business-profile/openapi/google-business-profile-mybusinessnotifications-accounts-api-openapi.yml
- filename: google-business-profile-mybusinessplaceactions-locations-api-openapi.yml
  format: yaml
  label: Google Business Profile Business Profile Mybusinessplaceactions Locations API
  slug: google-business-profile-mybusinessplaceactions-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-business-profile/openapi/google-business-profile-mybusinessplaceactions-locations-api-openapi.yml
- filename: google-business-profile-mybusinessplaceactions-place-action-type-metadata-api-openapi.yml
  format: yaml
  label: Google Business Profile Business Profile Mybusinessplaceactions Place Action Type Metadata API
  slug: google-business-profile-mybusinessplaceactions-place-action-type-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-business-profile/openapi/google-business-profile-mybusinessplaceactions-place-action-type-metadata-api-openapi.yml
- filename: google-business-profile-mybusinessverifications-locations-api-openapi.yml
  format: yaml
  label: Google Business Profile Business Profile Mybusinessverifications Locations API
  slug: google-business-profile-mybusinessverifications-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-business-profile/openapi/google-business-profile-mybusinessverifications-locations-api-openapi.yml
- filename: google-business-profile-mybusinessverifications-verification-tokens-api-openapi.yml
  format: yaml
  label: Google Business Profile Business Profile Mybusinessverifications Verification Tokens API
  slug: google-business-profile-mybusinessverifications-verification-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-business-profile/openapi/google-business-profile-mybusinessverifications-verification-tokens-api-openapi.yml
consequence_counts:
  physical: 1
  read: 28
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Business Profile Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/locations/{locationsId}:transfer
operation_count: 51
overview: 'Google Business Profile exposes 51 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read, 22 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Business Profile
provider_slug: google-business-profile
slug: google-business-profile-agentic-access
source_filename: google-business-profile-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/google-business-profile-businessprofileperformance-locations-api-openapi.yml,\n  openapi/google-business-profile-mybusinessaccountmanagement-accounts-api-openapi.yml, openapi/google-business-profile-mybusinessaccountmanagement-locations-api-openapi.yml,\n  openapi/google-business-profile-mybusinessbusinessinformation-accounts-api-openapi.yml, openapi/google-business-profile-mybusinessbusinessinformation-attributes-api-openapi.yml,\n  openapi/google-business-profile-mybusinessbusinessinformation-categories-api-openapi.yml,\n  openapi/google-business-profile-mybusinessbusinessinformation-chains-api-openapi.yml, openapi/google-business-profile-mybusinessbusinessinformation-google-locations-api-openapi.yml,\n  openapi/google-business-profile-mybusinessbusinessinformation-locations-api-openapi.yml, openapi/google-business-profile-mybusinesslodging-locations-api-openapi.yml,\n  openapi/google-business-profile-mybusinessnotifications-accounts-api-openapi.yml,\
  \ openapi/google-business-profile-mybusinessplaceactions-locations-api-openapi.yml,\n  openapi/google-business-profile-mybusinessplaceactions-place-action-type-metadata-api-openapi.yml,\n  openapi/google-business-profile-mybusinessverifications-locations-api-openapi.yml, openapi/google-business-profile-mybusinessverifications-verification-tokens-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 51\n  by_action_class:\n    connected: 28\n    acting: 23\n  by_consequence:\n    read: 28\n    write: 22\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/locations/{locationsId}:fetchMultiDailyMetricsTimeSeries\n  method: get\n  operationId: businessprofileperformance.locations.fetchMultiDailyMetricsTimeSeries\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{locationsId}:getDailyMetricsTimeSeries\n  method: get\n  operationId: businessprofileperformance.locations.getDailyMetricsTimeSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{locationsId}/searchkeywords/impressions/monthly\n  method: get\n  operationId: businessprofileperformance.locations.searchkeywords.impressions.monthly.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts\n  method: post\n  operationId: mybusinessaccountmanagement.accounts.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts\n  method: get\n  operationId: mybusinessaccountmanagement.accounts.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{accountsId}\n  method: patch\n  operationId: mybusinessaccountmanagement.accounts.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{accountsId}\n  method: get\n  operationId: mybusinessaccountmanagement.accounts.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /v1/accounts/{accountsId}/invitations/{invitationsId}:decline\n  method: post\n  operationId: mybusinessaccountmanagement.accounts.invitations.decline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{accountsId}/invitations/{invitationsId}:accept\n  method: post\n  operationId: mybusinessaccountmanagement.accounts.invitations.accept\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{accountsId}/invitations\n  method: get\n  operationId: mybusinessaccountmanagement.accounts.invitations.list\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{accountsId}/admins\n  method: post\n  operationId: mybusinessaccountmanagement.accounts.admins.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{accountsId}/admins\n  method: get\n  operationId: mybusinessaccountmanagement.accounts.admins.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{accountsId}/admins/{adminsId}\n  method: delete\n  operationId: mybusinessaccountmanagement.accounts.admins.delete\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{accountsId}/admins/{adminsId}\n  method: patch\n  operationId: mybusinessaccountmanagement.accounts.admins.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/locations/{locationsId}:transfer\n  method: post\n  operationId: mybusinessaccountmanagement.locations.transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/locations/{locationsId}/admins\n  method: get\n  operationId: mybusinessaccountmanagement.locations.admins.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{locationsId}/admins\n  method: post\n  operationId: mybusinessaccountmanagement.locations.admins.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/locations/{locationsId}/admins/{adminsId}\n  method: patch\n  operationId: mybusinessaccountmanagement.locations.admins.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/locations/{locationsId}/admins/{adminsId}\n  method: delete\n  operationId: mybusinessaccountmanagement.locations.admins.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{accountsId}/locations\n  method: post\n  operationId: mybusinessbusinessinformation.accounts.locations.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/accounts/{accountsId}/locations\n  method: get\n  operationId: mybusinessbusinessinformation.accounts.locations.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attributes\n  method: get\n  operationId: mybusinessbusinessinformation.attributes.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/categories\n  method: get\n  operationId: mybusinessbusinessinformation.categories.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/categories:batchGet\n  method: get\n  operationId: mybusinessbusinessinformation.categories.batchGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/chains:search\n  method: get\n  operationId: mybusinessbusinessinformation.chains.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chains/{chainsId}\n  method: get\n  operationId: mybusinessbusinessinformation.chains.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/googleLocations:search\n  method: post\n  operationId: mybusinessbusinessinformation.googleLocations.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{locationsId}/attributes\n  method: patch\n  operationId: mybusinessbusinessinformation.locations.updateAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/locations/{locationsId}/attributes\n  method: get\n  operationId: mybusinessbusinessinformation.locations.getAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{locationsId}\n  method: get\n  operationId: mybusinessbusinessinformation.locations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{locationsId}\n  method: delete\n  operationId: mybusinessbusinessinformation.locations.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/locations/{locationsId}\n  method: patch\n  operationId: mybusinessbusinessinformation.locations.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/locations/{locationsId}:getGoogleUpdated\n  method: get\n  operationId: mybusinessbusinessinformation.locations.getGoogleUpdated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{locationsId}/attributes:getGoogleUpdated\n  method: get\n  operationId: mybusinessbusinessinformation.locations.attributes.getGoogleUpdated\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{locationsId}/lodging\n  method: get\n  operationId: mybusinesslodging.locations.getLodging\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{locationsId}/lodging\n  method: patch\n  operationId: mybusinesslodging.locations.updateLodging\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/locations/{locationsId}/lodging:getGoogleUpdated\n  method: get\n  operationId: mybusinesslodging.locations.lodging.getGoogleUpdated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{accountsId}/notificationSetting\n  method: patch\n  operationId: mybusinessnotifications.accounts.updateNotificationSetting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{accountsId}/notificationSetting\n  method: get\n  operationId: mybusinessnotifications.accounts.getNotificationSetting\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{locationsId}/placeActionLinks/{placeActionLinksId}\n  method: patch\n  operationId: mybusinessplaceactions.locations.placeActionLinks.patch\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/locations/{locationsId}/placeActionLinks/{placeActionLinksId}\n  method: delete\n  operationId: mybusinessplaceactions.locations.placeActionLinks.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/locations/{locationsId}/placeActionLinks/{placeActionLinksId}\n  method: get\n  operationId: mybusinessplaceactions.locations.placeActionLinks.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{locationsId}/placeActionLinks\n\
  \  method: get\n  operationId: mybusinessplaceactions.locations.placeActionLinks.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{locationsId}/placeActionLinks\n  method: post\n  operationId: mybusinessplaceactions.locations.placeActionLinks.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/placeActionTypeMetadata\n  method: get\n  operationId: mybusinessplaceactions.placeActionTypeMetadata.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{locationsId}:fetchVerificationOptions\n  method: post\n  operationId:\
  \ mybusinessverifications.locations.fetchVerificationOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{locationsId}:verify\n  method: post\n  operationId: mybusinessverifications.locations.verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/locations/{locationsId}/VoiceOfMerchantState\n  method: get\n  operationId: mybusinessverifications.locations.getVoiceOfMerchantState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{locationsId}/verifications\n  method: get\n  operationId: mybusinessverifications.locations.verifications.list\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{locationsId}/verifications/{verificationsId}:complete\n  method: post\n  operationId: mybusinessverifications.locations.verifications.complete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verificationTokens:generate\n  method: post\n  operationId: mybusinessverifications.verificationTokens.generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/google-business-profile/agentic-access/google-business-profile-agentic-access.yml
summary_line: 51 operations · 23 acting
tags:
- Business Profiles
- Google
- Local Business
- Location
- Reviews
---
