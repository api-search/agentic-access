---
acting_count: 25
action_class_counts:
  acting: 25
  connected: 19
api_specs:
- filename: appcues-banners-api-openapi.yml
  format: yaml
  label: Appcues Banners API
  slug: appcues-banners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcues/openapi/appcues-banners-api-openapi.yml
- filename: appcues-events-api-openapi.yml
  format: yaml
  label: Appcues Events API
  slug: appcues-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcues/openapi/appcues-events-api-openapi.yml
- filename: appcues-exports-api-openapi.yml
  format: yaml
  label: Appcues Exports API
  slug: appcues-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcues/openapi/appcues-exports-api-openapi.yml
- filename: appcues-flows-api-openapi.yml
  format: yaml
  label: Appcues Flows API
  slug: appcues-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcues/openapi/appcues-flows-api-openapi.yml
- filename: appcues-groups-api-openapi.yml
  format: yaml
  label: Appcues Groups API
  slug: appcues-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcues/openapi/appcues-groups-api-openapi.yml
- filename: appcues-imports-api-openapi.yml
  format: yaml
  label: Appcues Imports API
  slug: appcues-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcues/openapi/appcues-imports-api-openapi.yml
- filename: appcues-jobs-api-openapi.yml
  format: yaml
  label: Appcues Jobs API
  slug: appcues-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcues/openapi/appcues-jobs-api-openapi.yml
- filename: appcues-launchpads-api-openapi.yml
  format: yaml
  label: Appcues Launchpads API
  slug: appcues-launchpads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcues/openapi/appcues-launchpads-api-openapi.yml
- filename: appcues-mobile-api-openapi.yml
  format: yaml
  label: Appcues Mobile API
  slug: appcues-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcues/openapi/appcues-mobile-api-openapi.yml
- filename: appcues-pins-api-openapi.yml
  format: yaml
  label: Appcues Pins API
  slug: appcues-pins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcues/openapi/appcues-pins-api-openapi.yml
- filename: appcues-segments-api-openapi.yml
  format: yaml
  label: Appcues Segments API
  slug: appcues-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcues/openapi/appcues-segments-api-openapi.yml
- filename: appcues-tags-api-openapi.yml
  format: yaml
  label: Appcues Tags API
  slug: appcues-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcues/openapi/appcues-tags-api-openapi.yml
- filename: appcues-users-api-openapi.yml
  format: yaml
  label: Appcues Users API
  slug: appcues-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcues/openapi/appcues-users-api-openapi.yml
consequence_counts:
  read: 19
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Appcues Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 44
overview: 'Appcues exposes 44 API operations that an AI agent could call, of which 25 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 25 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Appcues
provider_slug: appcues
slug: appcues-agentic-access
source_filename: appcues-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/appcues-banners-api-openapi.yml, openapi/appcues-events-api-openapi.yml, openapi/appcues-exports-api-openapi.yml,\n  openapi/appcues-flows-api-openapi.yml, openapi/appcues-groups-api-openapi.yml, openapi/appcues-imports-api-openapi.yml,\n  openapi/appcues-jobs-api-openapi.yml, openapi/appcues-launchpads-api-openapi.yml, openapi/appcues-mobile-api-openapi.yml,\n  openapi/appcues-pins-api-openapi.yml, openapi/appcues-segments-api-openapi.yml, openapi/appcues-tags-api-openapi.yml,\n  openapi/appcues-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    connected: 19\n    acting: 25\n  by_consequence:\n    read: 19\n    write: 25\n  human_in_the_loop_required:\
  \ 0\noperations:\n- path: /v2/accounts/{account_id}/banners\n  method: get\n  operationId: getV2AccountsByAccountIdBanners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/banners/{banner_id}\n  method: get\n  operationId: getV2AccountsByAccountIdBannersByBannerId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/banners/{banner_id}/publish\n  method: post\n  operationId: postV2AccountsByAccountIdBannersByBannerIdPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/banners/{banner_id}/unpublish\n\
  \  method: post\n  operationId: postV2AccountsByAccountIdBannersByBannerIdUnpublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/users/{user_id}/events\n  method: get\n  operationId: getV2AccountsByAccountIdUsersByUserIdEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/users/{user_id}/events\n  method: post\n  operationId: postV2AccountsByAccountIdUsersByUserIdEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/export/events\n  method: post\n  operationId: postV2AccountsByAccountIdExportEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/flows\n  method: get\n  operationId: getV2AccountsByAccountIdFlows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/flows/{flow_id}\n  method: get\n  operationId: getV2AccountsByAccountIdFlowsByFlowId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/flows/{flow_id}/publish\n\
  \  method: post\n  operationId: postV2AccountsByAccountIdFlowsByFlowIdPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/flows/{flow_id}/unpublish\n  method: post\n  operationId: postV2AccountsByAccountIdFlowsByFlowIdUnpublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/groups/{group_id}/profile\n  method: get\n  operationId: getV2AccountsByAccountIdGroupsByGroupIdProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/groups/{group_id}/profile\n  method: patch\n  operationId: patchV2AccountsByAccountIdGroupsByGroupIdProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/groups/{group_id}/users\n  method: patch\n  operationId: patchV2AccountsByAccountIdGroupsByGroupIdUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/import/profiles\n  method: post\n  operationId: postV2AccountsByAccountIdImportProfiles\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/import/groups\n  method: post\n  operationId: postV2AccountsByAccountIdImportGroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/import/events\n  method: post\n  operationId: postV2AccountsByAccountIdImportEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/jobs\n  method: get\n  operationId: getV2AccountsByAccountIdJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/jobs/{job_id}\n  method: get\n  operationId: getV2AccountsByAccountIdJobsByJobId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/launchpads\n  method: get\n  operationId: getV2AccountsByAccountIdLaunchpads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/launchpads/{launchpad_id}\n  method: get\n  operationId: getV2AccountsByAccountIdLaunchpadsByLaunchpadId\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/launchpads/{launchpad_id}/publish\n  method: post\n  operationId: postV2AccountsByAccountIdLaunchpadsByLaunchpadIdPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/launchpads/{launchpad_id}/unpublish\n  method: post\n  operationId: postV2AccountsByAccountIdLaunchpadsByLaunchpadIdUnpublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /v2/accounts/{account_id}/mobile\n  method: get\n  operationId: getV2AccountsByAccountIdMobile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/mobile/{mobile_id}\n  method: get\n  operationId: getV2AccountsByAccountIdMobileByMobileId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/mobile/{mobile_id}/publish\n  method: post\n  operationId: postV2AccountsByAccountIdMobileByMobileIdPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/mobile/{mobile_id}/unpublish\n\
  \  method: post\n  operationId: postV2AccountsByAccountIdMobileByMobileIdUnpublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/pins\n  method: get\n  operationId: getV2AccountsByAccountIdPins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/pins/{pin_id}\n  method: get\n  operationId: getV2AccountsByAccountIdPinsByPinId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/pins/{pin_id}/publish\n  method: post\n  operationId: postV2AccountsByAccountIdPinsByPinIdPublish\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/pins/{pin_id}/unpublish\n  method: post\n  operationId: postV2AccountsByAccountIdPinsByPinIdUnpublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/segments\n  method: get\n  operationId: getV2AccountsByAccountIdSegments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/segments\n  method:\
  \ post\n  operationId: postV2AccountsByAccountIdSegments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/segments/{segment_id}\n  method: get\n  operationId: getV2AccountsByAccountIdSegmentsBySegmentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/segments/{segment_id}\n  method: patch\n  operationId: patchV2AccountsByAccountIdSegmentsBySegmentId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v2/accounts/{account_id}/segments/{segment_id}\n  method: delete\n  operationId: deleteV2AccountsByAccountIdSegmentsBySegmentId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/segments/{segment_id}/add_user_ids\n  method: post\n  operationId: postV2AccountsByAccountIdSegmentsBySegmentIdAddUserIds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/segments/{segment_id}/remove_user_ids\n  method: post\n  operationId: postV2AccountsByAccountIdSegmentsBySegmentIdRemoveUserIds\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/segments/{segment_id}/segment_membership_export\n  method: post\n  operationId: postV2AccountsByAccountIdSegmentsBySegmentIdSegmentMembershipExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/tags\n  method: get\n  operationId: getV2AccountsByAccountIdTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/tags/{tag_id}\n\
  \  method: get\n  operationId: getV2AccountsByAccountIdTagsByTagId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/users/{user_id}/profile\n  method: get\n  operationId: getV2AccountsByAccountIdUsersByUserIdProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}/users/{user_id}/profile\n  method: patch\n  operationId: patchV2AccountsByAccountIdUsersByUserIdProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts/{account_id}/users/{user_id}/profile\n  method: delete\n  operationId:\
  \ deleteV2AccountsByAccountIdUsersByUserIdProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/appcues/agentic-access/appcues-agentic-access.yml
summary_line: 44 operations · 25 acting
tags:
- Product
- Onboarding
- In-App Guidance
- Analytics
- Customer Success
---
