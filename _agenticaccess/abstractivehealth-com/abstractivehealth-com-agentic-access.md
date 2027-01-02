---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 6
api_specs:
- filename: abstractivehealth-com-care-notifications-api-openapi.yml
  format: yaml
  label: Abstractive Health Care Notifications API
  slug: abstractivehealth-com-care-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-care-notifications-api-openapi.yml
- filename: abstractivehealth-com-get-token-api-openapi.yml
  format: yaml
  label: Abstractive Health Get Token API
  slug: abstractivehealth-com-get-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-get-token-api-openapi.yml
- filename: abstractivehealth-com-job-status-api-openapi.yml
  format: yaml
  label: Abstractive Health Job Status API
  slug: abstractivehealth-com-job-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-job-status-api-openapi.yml
- filename: abstractivehealth-com-push-document-api-openapi.yml
  format: yaml
  label: Abstractive Health Push Document API
  slug: abstractivehealth-com-push-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-push-document-api-openapi.yml
- filename: abstractivehealth-com-question-answering-api-openapi.yml
  format: yaml
  label: Abstractive Health Question Answering API
  slug: abstractivehealth-com-question-answering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-question-answering-api-openapi.yml
- filename: abstractivehealth-com-request-summary-api-openapi.yml
  format: yaml
  label: Abstractive Health Request Summary API
  slug: abstractivehealth-com-request-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-request-summary-api-openapi.yml
- filename: abstractivehealth-com-retrieve-patient-docs-api-openapi.yml
  format: yaml
  label: Abstractive Health Retrieve Patient Docs API
  slug: abstractivehealth-com-retrieve-patient-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-retrieve-patient-docs-api-openapi.yml
- filename: abstractivehealth-com-retrieve-summary-api-openapi.yml
  format: yaml
  label: Abstractive Health Retrieve Summary API
  slug: abstractivehealth-com-retrieve-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-retrieve-summary-api-openapi.yml
- filename: abstractivehealth-com-search-patient-api-openapi.yml
  format: yaml
  label: Abstractive Health Search Patient API
  slug: abstractivehealth-com-search-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-search-patient-api-openapi.yml
- filename: abstractivehealth-com-upload-patient-docs-api-openapi.yml
  format: yaml
  label: Abstractive Health Upload Patient Docs API
  slug: abstractivehealth-com-upload-patient-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-upload-patient-docs-api-openapi.yml
consequence_counts:
  read: 6
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Abstractive Health Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'Abstractive Health exposes 26 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 20 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Abstractive Health
provider_slug: abstractivehealth-com
slug: abstractivehealth-com-agentic-access
source_filename: abstractivehealth-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/abstractivehealth-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    acting: 20\n    connected: 6\n  by_consequence:\n    write: 20\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /get-token\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search-patient\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /job-status\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /retrieve-patient-docs\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /upload-patient-docs\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /request-summary\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /retrieve-summary\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /push-document\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ask\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /list-conversations\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /list-conversations\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /get-conversation\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get-conversation\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /create-alert\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /edit-alert\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /list-alerts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /list-alerts\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /list-alert-events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /list-alert-events\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /get-alert-event\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get-alert-event\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /delete-alert\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /run-alerts\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /set-webhook\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /get-webhook\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get-webhook\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/abstractivehealth-com/agentic-access/abstractivehealth-com-agentic-access.yml
summary_line: 26 operations · 20 acting
tags:
- Company
- Healthcare
- Health Information Exchange
- Medical Records
- Clinical AI
- AI Summarization
- FHIR
- Carequality
---
