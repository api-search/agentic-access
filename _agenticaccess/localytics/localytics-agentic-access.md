---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 9
api_specs:
- filename: localytics-audiences-api-openapi.yml
  format: yaml
  label: Localytics Audiences API
  slug: localytics-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localytics/openapi/localytics-audiences-api-openapi.yml
- filename: localytics-campaigns-api-openapi.yml
  format: yaml
  label: Localytics Campaigns API
  slug: localytics-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localytics/openapi/localytics-campaigns-api-openapi.yml
- filename: localytics-push-campaigns-api-openapi.yml
  format: yaml
  label: Localytics Push Campaigns API
  slug: localytics-push-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localytics/openapi/localytics-push-campaigns-api-openapi.yml
- filename: localytics-meta-api-openapi.yml
  format: yaml
  label: Localytics Meta API
  slug: localytics-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localytics/openapi/localytics-meta-api-openapi.yml
- filename: localytics-push-api-openapi.yml
  format: yaml
  label: Localytics Push API
  slug: localytics-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localytics/openapi/localytics-push-api-openapi.yml
consequence_counts:
  read: 9
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Localytics Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Localytics exposes 18 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Localytics
provider_slug: localytics
slug: localytics-agentic-access
source_filename: localytics-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/localytics-audiences-api-openapi.yml, openapi/localytics-campaigns-api-openapi.yml,\n  openapi/localytics-meta-api-openapi.yml, openapi/localytics-push-api-openapi.yml, openapi/localytics-push-campaigns-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    acting: 9\n    connected: 9\n  by_consequence:\n    write: 9\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /orgs/{org_id}/apps/{app_id}/audiences\n  method: post\n  operationId: createAudiences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orgs/{org_id}/apps/{app_id}/audiences\n  method: get\n  operationId: ListAudiences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{org_id}/apps/{app_id}/audiences/{audience_id}/segmentation\n  method: post\n  operationId: AudienceSegmentation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{org_id}/apps/{app_id}/audiences/{audience_id}\n  method: get\n  operationId: GetAudienceSegmentationCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{org_id}/apps/{app_id}/audiences/{audience_id}\n  method: patch\n  operationId: editAudiences\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orgs/{org_id}/apps/{app_id}/audiences/{audience_id}\n  method: delete\n  operationId: DeleteAudience\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orgs/{org_id}/apps/{app_id}/campaigns\n  method: get\n  operationId: ListCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{org_id}/apps/{app_id}/campaigns/search\n  method: get\n  operationId: SearchCampaigns\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: getRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/test\n  method: post\n  operationId: postV1Test\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /swagger.json\n  method: get\n  operationId: getSwaggerJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /docs\n  method: get\n  operationId: getDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/push/{app_id}\n  method: post\n  operationId: postV2PushByAppId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orgs/{org_id}/apps/{app_id}/push/campaigns\n  method: post\n  operationId: CreatePushCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orgs/{org_id}/apps/{app_id}/push/campaigns/{campaign_id}\n  method: get\n  operationId: GetPushCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{org_id}/apps/{app_id}/push/campaigns/{campaign_id}\n  method: delete\n  operationId: DeletePushCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orgs/{org_id}/apps/{app_id}/push/campaigns/{campaign_id}\n  method: put\n  operationId: editPushCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orgs/{org_id}/apps/{app_id}/push/campaigns/{campaign_id}/archive\n  method: put\n  operationId: ArchivePushCampaign\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/localytics/agentic-access/localytics-agentic-access.yml
summary_line: 18 operations · 9 acting
tags:
- Company
- MarTech
- Mobile Analytics
- Push Notifications
- Customer Engagement
- Marketing Automation
- Mobile
- Segmentation
- Audiences
- Event Ingestion
- gRPC
---
