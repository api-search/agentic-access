---
acting_count: 34
action_class_counts:
  acting: 34
  connected: 16
api_specs:
- filename: ozonetel-agent-api-openapi.yml
  format: yaml
  label: Ozonetel Agent API
  slug: ozonetel-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozonetel/openapi/ozonetel-agent-api-openapi.yml
- filename: ozonetel-aht-api-openapi.yml
  format: yaml
  label: Ozonetel AHT API
  slug: ozonetel-aht-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozonetel/openapi/ozonetel-aht-api-openapi.yml
- filename: ozonetel-campaign-api-openapi.yml
  format: yaml
  label: Ozonetel Campaign API
  slug: ozonetel-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozonetel/openapi/ozonetel-campaign-api-openapi.yml
- filename: ozonetel-campaign-reports-api-openapi.yml
  format: yaml
  label: Ozonetel Campaign Reports API
  slug: ozonetel-campaign-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozonetel/openapi/ozonetel-campaign-reports-api-openapi.yml
- filename: ozonetel-chat-campaign-api-openapi.yml
  format: yaml
  label: Ozonetel Chat Campaign API
  slug: ozonetel-chat-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozonetel/openapi/ozonetel-chat-campaign-api-openapi.yml
- filename: ozonetel-default-api-openapi.yml
  format: yaml
  label: Ozonetel Default API
  slug: ozonetel-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozonetel/openapi/ozonetel-default-api-openapi.yml
- filename: ozonetel-disposition-api-openapi.yml
  format: yaml
  label: Ozonetel Disposition API
  slug: ozonetel-disposition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozonetel/openapi/ozonetel-disposition-api-openapi.yml
- filename: ozonetel-reports-api-openapi.yml
  format: yaml
  label: Ozonetel Reports API
  slug: ozonetel-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozonetel/openapi/ozonetel-reports-api-openapi.yml
- filename: ozonetel-sms-api-openapi.yml
  format: yaml
  label: Ozonetel SMS API
  slug: ozonetel-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozonetel/openapi/ozonetel-sms-api-openapi.yml
consequence_counts:
  physical: 1
  read: 16
  safety-critical: 4
  write: 29
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Ozonetel Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /APIServices/campaignControl/chat
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /APIServices/campaignControl/inbound
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /APIServices/campaignControl/outbound
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /ca_apis/CallControl_V4
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /OzonetelSMS/api.php?action=sendBulkSMS
operation_count: 50
overview: 'Ozonetel exposes 50 API operations that an AI agent could call, of which 34 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 29 write, 1 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ozonetel
provider_slug: ozonetel
slug: ozonetel-agentic-access
source_filename: ozonetel-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/ozonetel-agent-api-openapi.yml, openapi/ozonetel-aht-api-openapi.yml, openapi/ozonetel-campaign-api-openapi.yml,\n  openapi/ozonetel-campaign-reports-api-openapi.yml, openapi/ozonetel-chat-campaign-api-openapi.yml,\n  openapi/ozonetel-default-api-openapi.yml, openapi/ozonetel-disposition-api-openapi.yml, openapi/ozonetel-reports-api-openapi.yml,\n  openapi/ozonetel-sms-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 50\n  by_action_class:\n    acting: 34\n    connected: 16\n  by_consequence:\n    write: 29\n    read: 16\n    safety-critical: 4\n    physical: 1\n  human_in_the_loop_required: 4\noperations:\n- path: /CAServices/AgentAuthenticationV2/index.php\n  method:\
  \ post\n  operationId: postCAServicesAgentAuthenticationV2IndexPhp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/changeAgentState\n  method: post\n  operationId: postCaApisChangeAgentState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/ReleaseFwpNumber\n  method: post\n  operationId: postCaApisReleaseFwpNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/aht\n  method: get\n  operationId: getCaApisAht\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ca_apis/AddCampaignData\n  method: post\n  operationId: postCaApisAddCampaignData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /AddCampaignDataBulkV4\n  method: post\n  operationId: addCampaignDataBulkV4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /ca_apis/campaigns/lookup/phoneNumber\n  method: post\n  operationId: postCaApisCampaignsLookupPhoneNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /APIServices/campaignControl/outbound\n  method: post\n  operationId: postAPIServicesCampaignControlOutbound\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /ca_apis/abandonCalls\n  method: get\n  operationId: getCaApisAbandonCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /APIServices/campaignControl/chat\n  method: post\n\
  \  operationId: postAPIServicesCampaignControlChat\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /cloudAgentRestAPI/index.php/AddCampaignBulkDataV4/addBulkData/format/json\n  method: post\n  operationId: postCloudAgentRestAPIIndexPhpAddCampaignBulkDataV4AddBulkDataFormatJson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/CAToken/generateToken\n  method: post\n  operationId: postCaApisCATokenGenerateToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/AgentDetails\n  method: post\n  operationId: postCaApisAgentDetails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/AgentManualDial\n  method: post\n  operationId: postCaApisAgentManualDial\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/getAvailableCampaigns\n  method: get\n  operationId:\
  \ getCaApisGetAvailableCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ca_apis/CallControl_V4\n  method: post\n  operationId: postCaApisCallControlV4\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /CAServices/Call/Record.php\n  method: get\n  operationId: getCAServicesCallRecordPhp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ca_apis/createAgent\n  method: post\n  operationId: postCaApisCreateAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/createBlockNumber\n  method: post\n  operationId: postCaApisCreateBlockNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/PhoneManageV2\n  method: post\n  operationId: postCaApisPhoneManageV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/PhoneManageV2\n  method: get\n  operationId: getCaApisPhoneManageV2\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ca_apis/deleteAgent\n  method: delete\n  operationId: deleteCaApisDeleteAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/deleteBlockNumber\n  method: delete\n  operationId: deleteCaApisDeleteBlockNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/deleteCampaignData\n  method: delete\n  operationId: deleteCaApisDeleteCampaignData\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/deleteScheduledData\n  method: delete\n  operationId: deleteCaApisDeleteScheduledData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/DeleteBulkData\n  method: delete\n  operationId: deleteCaApisDeleteBulkData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /APIServices/dynamic/did/update\n  method: post\n  operationId: postAPIServicesDynamicDidUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/updateAgent\n  method: put\n  operationId: putCaApisUpdateAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/subscribe\n  method: post\n  operationId: postEventsSubscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/subscriptions/list\n  method: get\n  operationId: getEventsSubscriptionsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/un-subscribe\n  method: post\n  operationId: postEventsUnSubscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_reports/fetchCdrByPagination\n  method: get\n  operationId: getCaReportsFetchCdrByPagination\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ca_reports/fetchCdrByUCID\n  method: get\n  operationId:\
  \ getCaReportsFetchCdrByUCID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ca_reports/fetchCDRDetails\n  method: get\n  operationId: getCaReportsFetchCDRDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ca_reports/CAToken/generateToken\n  method: post\n  operationId: postCaReportsCATokenGenerateToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/getBlockNumber\n  method: get\n  operationId: getCaApisGetBlockNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /ca_apis/campaignStatus\n  method: get\n  operationId: getCaApisCampaignStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ca_reports/getCustomerHoldData\n  method: get\n  operationId: getCaReportsGetCustomerHoldData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/chat/OzonetelMetaAPI/message_templates/waba_id/{waba_id}\n  method: get\n  operationId: getApiChatOzonetelMetaAPIMessageTemplatesWabaIdByWabaId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /APIServices/campaignControl/inbound\n  method: post\n  operationId: postAPIServicesCampaignControlInbound\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /ca_apis/PhoneManualDial\n  method: post\n  operationId: postCaApisPhoneManualDial\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/PhoneManualDialSkillWise\n  method: post\n  operationId: postCaApisPhoneManualDialSkillWise\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /ca_apis/CampaignScheduledData\n  method: post\n  operationId: postCaApisCampaignScheduledData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/setCampaignStatus\n  method: put\n  operationId: putCaApisSetCampaignStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/updateBlockNumber\n  method: put\n  operationId: putCaApisUpdateBlockNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /endpoint/dailer/data/bulk/startCampaign\n  method: post\n  operationId: postEndpointDailerDataBulkStartCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /endpoint/dailer/data/bulk/upload\n  method: post\n  operationId: postEndpointDailerDataBulkUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ca_apis/DispositionAPIV2\n  method: post\n  operationId: postCaApisDispositionAPIV2\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ca_reports/summaryReport\n  method: post\n  operationId: postCaReportsSummaryReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /OzonetelSMS/api.php?action=sendBulkSMS\n  method: post\n  operationId: postOzonetelSMSApiPhp?action=sendBulkSMS\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ozonetel/agentic-access/ozonetel-agentic-access.yml
summary_line: 50 operations · 34 acting · 4 human-in-the-loop
tags:
- Company
- CX Platform
- Cloud Communications
- Contact Center
---
