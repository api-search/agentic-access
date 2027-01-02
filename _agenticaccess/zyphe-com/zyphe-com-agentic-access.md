---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 21
api_specs:
- filename: zyphe-com-flows-api-openapi.yml
  format: yaml
  label: Zyphe Flows API
  slug: zyphe-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-flows-api-openapi.yml
- filename: zyphe-com-sdk-aml-api-openapi.yml
  format: yaml
  label: 'Zyphe SDK: AML API'
  slug: zyphe-com-sdk-aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-sdk-aml-api-openapi.yml
- filename: zyphe-com-sdk-external-alerts-api-openapi.yml
  format: yaml
  label: 'Zyphe SDK: External alerts API'
  slug: zyphe-com-sdk-external-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-sdk-external-alerts-api-openapi.yml
- filename: zyphe-com-sdk-kyb-api-openapi.yml
  format: yaml
  label: 'Zyphe SDK: KYB API'
  slug: zyphe-com-sdk-kyb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-sdk-kyb-api-openapi.yml
- filename: zyphe-com-sdk-organizations-api-openapi.yml
  format: yaml
  label: 'Zyphe SDK: Organizations API'
  slug: zyphe-com-sdk-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-sdk-organizations-api-openapi.yml
- filename: zyphe-com-sdk-tin-check-api-openapi.yml
  format: yaml
  label: 'Zyphe SDK: TIN Check API'
  slug: zyphe-com-sdk-tin-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-sdk-tin-check-api-openapi.yml
- filename: zyphe-com-sdk-verification-requests-api-openapi.yml
  format: yaml
  label: 'Zyphe SDK: Verification Requests API'
  slug: zyphe-com-sdk-verification-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-sdk-verification-requests-api-openapi.yml
- filename: zyphe-com-transaction-monitoring-api-openapi.yml
  format: yaml
  label: Zyphe Transaction Monitoring API
  slug: zyphe-com-transaction-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-transaction-monitoring-api-openapi.yml
- filename: zyphe-com-verification-requests-api-openapi.yml
  format: yaml
  label: Zyphe Verification Requests API
  slug: zyphe-com-verification-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-verification-requests-api-openapi.yml
consequence_counts:
  physical: 3
  read: 21
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Zyphe Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sdk/organizations/{organization_id}/kyb-cases/{case_id}/reminders/ubo/{recipient_index}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sdk/organizations/{organization_id}/kyb/{kyb_result_id}/reminders/ubo/{recipient_index}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /sdk/organizations/{organization_id}/transactions/{transaction_id}
operation_count: 45
overview: 'Zyphe exposes 45 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 21 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Zyphe
provider_slug: zyphe-com
slug: zyphe-com-agentic-access
source_filename: zyphe-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/zyphe-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 21\n    acting: 24\n  by_consequence:\n    read: 21\n    write: 21\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /flows/{slug}/fullflow\n  method: get\n  operationId: get_full_flow_details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flow/{flow_id}/vr/{verification_request_id}/get\n  method: get\n  operationId: get_verification_request\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /sdk/flow/{flow_id}/vr/create\n  method: post\n  operationId: createVerificationRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/flow/{flow_id}/vr/next-step\n  method: get\n  operationId: getNextStep\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/flow/{flow_id}/vr/{verification_request_id}/dv/process-dv-document\n  method: post\n  operationId: sdk_process_dv_document\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/flow/{flow_id}/vr/{verification_request_id}/dv/liveness-challenge\n  method: get\n  operationId: sdk_get_liveness_challenge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/flow/{flow_id}/vr/{verification_request_id}/dv/process-dv-liveness\n  method: post\n  operationId: sdk_process_dv_liveness\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/flow/{flow_id}/vr/{verification_request_id}/dv/process-dv-selection\n  method: post\n  operationId: sdk_process_dv_selection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flow/{flow_id}/vr/completed\n  method: get\n  operationId: get_completed_verification_requests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/organizations/{organization_id}/flow-results/flow/{flow_slug}/list\n  method: get\n  operationId: listFlowResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/organizations/{organization_id}/flow-results/search\n  method: post\n  operationId: searchFlowResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/organizations/{organization_id}/kyb-cases/{case_id}/reminders/ubo/{recipient_index}\n\
  \  method: post\n  operationId: sendUboKycReminder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/kyb/{kyb_result_id}/ubos\n  method: post\n  operationId: addKybUbosDeprecated\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/kyb/{kyb_result_id}/ubos/{person_id}\n  method: delete\n  operationId: removeKybUboDeprecated\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/kyb/{kyb_result_id}/directors\n  method: post\n  operationId: addKybDirectorsDeprecated\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/kyb/{kyb_result_id}/directors/{person_id}\n  method: delete\n  operationId: removeKybDirectorDeprecated\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/kyb-cases/{case_id}/officers\n  method: get\n  operationId: getKybCaseOfficers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/organizations/{organization_id}/kyb-cases/{case_id}/ubos\n  method: post\n  operationId: addKybUbos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/kyb-cases/{case_id}/ubos/{person_id}\n  method: delete\n  operationId: removeKybUbo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/kyb-cases/{case_id}/directors\n  method: post\n  operationId: addKybDirectors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/kyb-cases/{case_id}/directors/{person_id}\n  method: delete\n  operationId: removeKybDirector\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/kyb/{kyb_result_id}/approve\n\
  \  method: post\n  operationId: approveKybResult\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/kyb/{kyb_result_id}/reject\n  method: post\n  operationId: rejectKybResult\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/kyb-cases/{case_id}/document-requests/on-demand\n  method: post\n  operationId: requestKybDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/kyb-cases/{case_id}\n  method: get\n  operationId: getKybCase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/organizations/{organization_id}/kyb-cases/{case_id}/report\n  method: get\n  operationId: getKybCaseReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/organizations/{organization_id}/kyb-cases/{case_id}/decision\n  method: post\n  operationId: decideKybCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/flow-results/{flow_result_id}/flow/{flow_slug}/details\n  method: get\n  operationId: getFlowResultDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/organizations/{organization_id}/flow-results/{flow_result_id}/flow/{flow_slug}/dv/{dv_result_id}/details\n  method: get\n  operationId: getDocumentVerificationResultDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/organizations/{organization_id}/flow-results/{flow_result_id}/flow/{flow_slug}/dv/{dv_result_id}/report\n  method: get\n  operationId: getDocumentVerificationResultReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /sdk/organizations/{organization_id}/flow-results/{flow_result_id}/flow/{flow_slug}/poa/{poa_result_id}/details\n  method: get\n  operationId: getProofOfAddressResultDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/organizations/{organization_id}/flow-results/{flow_result_id}/flow/{flow_slug}/wallet/{wallet_result_id}/details\n  method: get\n  operationId: getWalletResultDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/organizations/{organization_id}/flow-results/{flow_result_id}/flow/{flow_slug}/phone/{phone_result_id}/details\n  method: get\n  operationId: getPhoneResultDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /sdk/organizations/{organization_id}/flow-results/{flow_result_id}/flow/{flow_slug}/form/{form_result_id}/details\n  method: get\n  operationId: getFormResultDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/organizations/{organization_id}/aml/screen\n  method: post\n  operationId: sdkScreenAml\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/transactions\n  method: post\n  operationId: sdkIngestTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/transactions/{transaction_id}\n  method: get\n  operationId: sdkGetTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/organizations/{organization_id}/transactions/{transaction_id}\n  method: patch\n  operationId: sdkUpdateTransactionStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/tin-checks\n  method: get\n  operationId: sdkListTinChecks\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/organizations/{organization_id}/tin-checks\n  method: post\n  operationId: sdkRunTinCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/tin-checks/quote\n  method: get\n  operationId: sdkGetTinCheckQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/organizations/{organization_id}/tin-checks/{check_id}\n  method: get\n  operationId: sdkGetTinCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/organizations/{organization_id}/external-alerts\n\
  \  method: post\n  operationId: sdkPushExternalAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/kyb/{kyb_result_id}/reminders/ubo/{recipient_index}\n  method: post\n  operationId: sendUboKycReminderDeprecated\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/organizations/{organization_id}/kyb/{kyb_result_id}/document-requests/on-demand\n  method: post\n  operationId: requestKybDocumentDeprecated\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/zyphe-com/agentic-access/zyphe-com-agentic-access.yml
summary_line: 45 operations · 24 acting
tags:
- Artificial Intelligence
- Compliance
- KYC
- KYB
- AML
---
