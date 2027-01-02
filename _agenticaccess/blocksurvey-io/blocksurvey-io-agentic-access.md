---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 12
api_specs:
- filename: blocksurvey-io-contact-api-openapi.yml
  format: yaml
  label: BlockSurvey Contact API
  slug: blocksurvey-io-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-contact-api-openapi.yml
- filename: blocksurvey-io-contacts-api-openapi.yml
  format: yaml
  label: BlockSurvey Contacts API
  slug: blocksurvey-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-contacts-api-openapi.yml
- filename: blocksurvey-io-hooks-api-openapi.yml
  format: yaml
  label: BlockSurvey Hooks API
  slug: blocksurvey-io-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-hooks-api-openapi.yml
- filename: blocksurvey-io-lists-api-openapi.yml
  format: yaml
  label: BlockSurvey Lists API
  slug: blocksurvey-io-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-lists-api-openapi.yml
- filename: blocksurvey-io-me-api-openapi.yml
  format: yaml
  label: BlockSurvey Me API
  slug: blocksurvey-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-me-api-openapi.yml
- filename: blocksurvey-io-oauth-api-openapi.yml
  format: yaml
  label: BlockSurvey OAuth API
  slug: blocksurvey-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-oauth-api-openapi.yml
- filename: blocksurvey-io-responses-api-openapi.yml
  format: yaml
  label: BlockSurvey Responses API
  slug: blocksurvey-io-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-responses-api-openapi.yml
- filename: blocksurvey-io-survey-api-openapi.yml
  format: yaml
  label: BlockSurvey Survey API
  slug: blocksurvey-io-survey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-survey-api-openapi.yml
- filename: blocksurvey-io-surveys-api-openapi.yml
  format: yaml
  label: BlockSurvey Surveys API
  slug: blocksurvey-io-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-surveys-api-openapi.yml
- filename: blocksurvey-io-workspaces-api-openapi.yml
  format: yaml
  label: BlockSurvey Workspaces API
  slug: blocksurvey-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-workspaces-api-openapi.yml
consequence_counts:
  read: 12
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: BlockSurvey Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'BlockSurvey exposes 24 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BlockSurvey
provider_slug: blocksurvey-io
slug: blocksurvey-io-agentic-access
source_filename: blocksurvey-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/blocksurvey-io-integrations-api-openapi.yml, openapi/blocksurvey-io-rest-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    acting: 12\n    connected: 12\n  by_consequence:\n    write: 12\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /contacts\n  method: post\n  operationId: post_contacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hooks/responses\n  method: post\n  operationId: post_hooks_responses\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hooks/responses/{hookid}\n  method: delete\n  operationId: delete_hooks_responses_hookid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hooks/responses/{hookid}\n  method: get\n  operationId: get_hooks_responses_hookid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists\n  method: get\n  operationId: get_lists\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists/fields\n  method: get\n  operationId: get_lists_fields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: get_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /responses/sample\n  method: get\n  operationId: get_responses_sample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveys\n  method: get\n  operationId: get_surveys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces\n  method: get\n  operationId: get_workspaces\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: post_oauth_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact/create-contact\n  method: post\n  operationId: post_contact_create_contact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact/delete-contact\n  method: delete\n  operationId: delete_contact_delete_contact\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact/get-contact\n  method: get\n  operationId: get_contact_get_contact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact/get-contact\n  method: post\n  operationId: post_contact_get_contact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact/update-contact\n  method: put\n  operationId: put_contact_update_contact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/survey/cut_off_date\n  method: get\n  operationId: get_v1_survey_cut_off_date\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/survey/cut_off_date\n  method: post\n  operationId: post_v1_survey_cut_off_date\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/survey/limit_maximum_response_count\n  method: get\n  operationId: get_v1_survey_limit_maximum_response_count\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/survey/limit_maximum_response_count\n  method: post\n  operationId: post_v1_survey_limit_maximum_response_count\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/survey/scheduled_start_date\n  method: get\n  operationId: get_v1_survey_scheduled_start_date\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/survey/scheduled_start_date\n  method: post\n  operationId: post_v1_survey_scheduled_start_date\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/survey/text_variable_value\n  method: get\n  operationId: get_v1_survey_text_variable_value\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/survey/text_variable_value\n  method: post\n  operationId: post_v1_survey_text_variable_value\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/blocksurvey-io/agentic-access/blocksurvey-io-agentic-access.yml
summary_line: 24 operations · 12 acting
tags:
- Company
- Surveys
- Forms
- Encryption
- Privacy
- Market Research
- MCP
- Webhook
- Artificial Intelligence
---
