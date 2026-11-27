---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 36
api_specs:
- filename: heymilo-ats-api-openapi.yml
  format: yaml
  label: HeyMilo ATS API
  slug: heymilo-ats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-ats-api-openapi.yml
- filename: heymilo-candidates-api-openapi.yml
  format: yaml
  label: HeyMilo Candidates API
  slug: heymilo-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-candidates-api-openapi.yml
- filename: heymilo-design-template-groups-api-openapi.yml
  format: yaml
  label: HeyMilo Design Template Groups API
  slug: heymilo-design-template-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-design-template-groups-api-openapi.yml
- filename: heymilo-design-templates-api-openapi.yml
  format: yaml
  label: HeyMilo Design Templates API
  slug: heymilo-design-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-design-templates-api-openapi.yml
- filename: heymilo-domains-api-openapi.yml
  format: yaml
  label: HeyMilo Domains API
  slug: heymilo-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-domains-api-openapi.yml
- filename: heymilo-email-template-groups-api-openapi.yml
  format: yaml
  label: HeyMilo Email Template Groups API
  slug: heymilo-email-template-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-email-template-groups-api-openapi.yml
- filename: heymilo-email-templates-api-openapi.yml
  format: yaml
  label: HeyMilo Email Templates API
  slug: heymilo-email-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-email-templates-api-openapi.yml
- filename: heymilo-health-api-openapi.yml
  format: yaml
  label: HeyMilo Health API
  slug: heymilo-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-health-api-openapi.yml
- filename: heymilo-interview-templates-api-openapi.yml
  format: yaml
  label: HeyMilo Interview Templates API
  slug: heymilo-interview-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-interview-templates-api-openapi.yml
- filename: heymilo-interviewers-api-openapi.yml
  format: yaml
  label: HeyMilo Interviewers API
  slug: heymilo-interviewers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-interviewers-api-openapi.yml
- filename: heymilo-interviews-api-openapi.yml
  format: yaml
  label: HeyMilo Interviews API
  slug: heymilo-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-interviews-api-openapi.yml
- filename: heymilo-phone-numbers-api-openapi.yml
  format: yaml
  label: HeyMilo Phone Numbers API
  slug: heymilo-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-phone-numbers-api-openapi.yml
- filename: heymilo-questions-api-openapi.yml
  format: yaml
  label: HeyMilo Questions API
  slug: heymilo-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-questions-api-openapi.yml
- filename: heymilo-schema-discovery-api-openapi.yml
  format: yaml
  label: HeyMilo Schema Discovery API
  slug: heymilo-schema-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-schema-discovery-api-openapi.yml
- filename: heymilo-sender-emails-api-openapi.yml
  format: yaml
  label: HeyMilo Sender Emails API
  slug: heymilo-sender-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-sender-emails-api-openapi.yml
- filename: heymilo-voices-api-openapi.yml
  format: yaml
  label: HeyMilo Voices API
  slug: heymilo-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-voices-api-openapi.yml
- filename: heymilo-webhooks-api-openapi.yml
  format: yaml
  label: HeyMilo Webhooks API
  slug: heymilo-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-webhooks-api-openapi.yml
- filename: heymilo-workspaces-api-openapi.yml
  format: yaml
  label: HeyMilo Workspaces API
  slug: heymilo-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-workspaces-api-openapi.yml
consequence_counts:
  read: 36
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HeyMilo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 56
overview: 'HeyMilo exposes 56 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 36 read and 20 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HeyMilo
provider_slug: heymilo
slug: heymilo-agentic-access
source_filename: heymilo-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/heymilo-ats-api-openapi.yml, openapi/heymilo-candidates-api-openapi.yml, openapi/heymilo-design-template-groups-api-openapi.yml,\n  openapi/heymilo-design-templates-api-openapi.yml, openapi/heymilo-domains-api-openapi.yml,\n  openapi/heymilo-email-template-groups-api-openapi.yml, openapi/heymilo-email-templates-api-openapi.yml,\n  openapi/heymilo-health-api-openapi.yml, openapi/heymilo-interview-templates-api-openapi.yml,\n  openapi/heymilo-interviewers-api-openapi.yml, openapi/heymilo-interviews-api-openapi.yml,\n  openapi/heymilo-phone-numbers-api-openapi.yml, openapi/heymilo-questions-api-openapi.yml,\n  openapi/heymilo-schema-discovery-api-openapi.yml, openapi/heymilo-sender-emails-api-openapi.yml,\n  openapi/heymilo-voices-api-openapi.yml, openapi/heymilo-webhooks-api-openapi.yml, openapi/heymilo-workspaces-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically\
  \ from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 56\n  by_action_class:\n    acting: 20\n    connected: 36\n  by_consequence:\n    write: 20\n    read: 36\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v2/ats/candidates/resolve\n  method: post\n  operationId: resolveAtsCandidate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/ats/candidates/push\n  method: post\n  operationId: pushAtsCandidate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/ats/candidates/push/{item_id}\n  method: get\n  operationId: getAtsPushStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/ats/connections\n  method: get\n  operationId: listAtsConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/postings/{posting_id}/candidates\n  method: post\n  operationId: ingestCandidate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/postings/{posting_id}/candidates\n  method: get\n  operationId:\
  \ listCandidates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/postings/{posting_id}/candidates/bulk\n  method: post\n  operationId: ingestCandidatesBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/postings/{posting_id}/candidates/async\n  method: post\n  operationId: ingestCandidateAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/postings/{posting_id}/candidates/bulk/async\n  method:\
  \ post\n  operationId: ingestCandidatesBulkAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/design-template-groups\n  method: get\n  operationId: listDesignTemplateGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/design-template-groups/{group_id}\n  method: get\n  operationId: getDesignTemplateGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/design-templates\n  method: get\n  operationId: listDesignTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/design-templates/{template_id}\n  method: get\n  operationId: getDesignTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/domains\n  method: get\n  operationId: listDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/domains/{config_id}\n  method: get\n  operationId: getDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/email-template-groups\n  method: get\n  operationId: listEmailTemplateGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/email-template-groups/{group_id}\n\
  \  method: get\n  operationId: getEmailTemplateGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/email-templates\n  method: get\n  operationId: listEmailTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/email-templates/{template_id}\n  method: get\n  operationId: getEmailTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/interview-templates\n  method: get\n  operationId: listInterviewTemplates\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/interview-templates/{template_id}\n  method: get\n  operationId: getInterviewTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/postings\n  method: post\n  operationId: createPosting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/postings\n  method: get\n  operationId: listPostings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/postings/list\n  method: get\n  operationId:\
  \ listPostingSummaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/postings/{posting_id}\n  method: get\n  operationId: getPosting\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/postings/{posting_id}\n  method: patch\n  operationId: updatePosting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/postings/{posting_id}/stats\n  method: get\n  operationId: getPostingStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /api/v2/postings/{posting_id}/workflow/{step_id}\n  method: patch\n  operationId: updateInterviewerWorkflowStep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/postings/{posting_id}/archive\n  method: post\n  operationId: archivePosting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/postings/{posting_id}/activate\n  method: post\n  operationId: activatePosting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/postings/{posting_id}/clone\n  method: post\n  operationId: clonePosting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/interviews/{interview_id}/data\n  method: get\n  operationId: getInterviewData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/interviews/{interview_id}/metadata\n  method: get\n  operationId: getInterviewMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v2/interviews/{interview_id}/metadata\n  method: post\n  operationId: setInterviewMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/interviews/{interview_id}/metadata\n  method: delete\n  operationId: deleteInterviewMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/phone-numbers\n  method: get\n  operationId: listPhoneNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/phone-numbers/{config_id}\n\
  \  method: get\n  operationId: getPhoneNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/postings/{posting_id}/questions\n  method: get\n  operationId: listQuestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/postings/{posting_id}/questions\n  method: post\n  operationId: createQuestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/postings/{posting_id}/questions/{question_id}\n  method: get\n  operationId: getQuestion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/postings/{posting_id}/questions/{question_id}\n  method: patch\n  operationId: updateQuestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/postings/{posting_id}/questions/{question_id}\n  method: delete\n  operationId: deleteQuestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/postings/{posting_id}/questions/reorder\n  method: post\n  operationId: reorderQuestions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/schemas/agents\n  method: get\n  operationId: list_agent_types_api_v2_schemas_agents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/schemas/question-types\n  method: get\n  operationId: list_question_types_api_v2_schemas_question_types_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/sender-emails\n  method: get\n  operationId: listSenderEmails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/sender-emails/{sender_email_id}\n\
  \  method: get\n  operationId: getSenderEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/voices\n  method: get\n  operationId: listVoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/voices/{voice_id}/preview\n  method: get\n  operationId: getVoicePreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/voices/{voice_id}\n  method: get\n  operationId: getVoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/webhooks/{webhook_id}\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/webhooks/{webhook_id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v2/workspaces\n  method: get\n  operationId: listWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/heymilo/agentic-access/heymilo-agentic-access.yml
summary_line: 56 operations · 20 acting
tags:
- Company
- Recruiting
- Hiring
- Human Resources
- Artificial Intelligence
- AI Agents
- Interviewing
- Candidate Screening
- Voice AI
- Webhook
- ATS Integration
---
