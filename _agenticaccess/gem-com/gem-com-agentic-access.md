---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 25
api_specs:
- filename: gem-com-candidate-events-api-openapi.yml
  format: yaml
  label: Gem Candidate Events API
  slug: gem-com-candidate-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-candidate-events-api-openapi.yml
- filename: gem-com-candidate-notes-api-openapi.yml
  format: yaml
  label: Gem Candidate Notes API
  slug: gem-com-candidate-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-candidate-notes-api-openapi.yml
- filename: gem-com-candidate-uploaded-resumes-api-openapi.yml
  format: yaml
  label: Gem Candidate Uploaded Resumes API
  slug: gem-com-candidate-uploaded-resumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-candidate-uploaded-resumes-api-openapi.yml
- filename: gem-com-candidates-api-openapi.yml
  format: yaml
  label: Gem Candidates API
  slug: gem-com-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-candidates-api-openapi.yml
- filename: gem-com-custom-field-options-api-openapi.yml
  format: yaml
  label: Gem Custom Field Options API
  slug: gem-com-custom-field-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-custom-field-options-api-openapi.yml
- filename: gem-com-custom-fields-api-openapi.yml
  format: yaml
  label: Gem Custom Fields API
  slug: gem-com-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-custom-fields-api-openapi.yml
- filename: gem-com-data-export-api-openapi.yml
  format: yaml
  label: Gem Data Export API
  slug: gem-com-data-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-data-export-api-openapi.yml
- filename: gem-com-notes-api-openapi.yml
  format: yaml
  label: Gem Notes API
  slug: gem-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-notes-api-openapi.yml
- filename: gem-com-project-and-candidates-membership-api-openapi.yml
  format: yaml
  label: Gem Project and Candidates Membership API
  slug: gem-com-project-and-candidates-membership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-project-and-candidates-membership-api-openapi.yml
- filename: gem-com-project-field-options-api-openapi.yml
  format: yaml
  label: Gem Project Field Options API
  slug: gem-com-project-field-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-project-field-options-api-openapi.yml
- filename: gem-com-project-field-options-associations-api-openapi.yml
  format: yaml
  label: Gem Project Field Options Associations API
  slug: gem-com-project-field-options-associations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-project-field-options-associations-api-openapi.yml
- filename: gem-com-project-fields-api-openapi.yml
  format: yaml
  label: Gem Project Fields API
  slug: gem-com-project-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-project-fields-api-openapi.yml
- filename: gem-com-projects-api-openapi.yml
  format: yaml
  label: Gem Projects API
  slug: gem-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-projects-api-openapi.yml
- filename: gem-com-sequences-api-openapi.yml
  format: yaml
  label: Gem Sequences API
  slug: gem-com-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-sequences-api-openapi.yml
- filename: gem-com-users-api-openapi.yml
  format: yaml
  label: Gem Users API
  slug: gem-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-users-api-openapi.yml
consequence_counts:
  read: 25
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Gem Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 46
overview: 'Gem exposes 46 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read and 21 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gem
provider_slug: gem-com
slug: gem-com-agentic-access
source_filename: gem-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/gem-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    connected: 25\n    acting: 21\n  by_consequence:\n    read: 25\n    write: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /v0/users\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/candidates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/candidates\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/candidates/{candidate_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/candidates/{candidate_id}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/candidates/{candidate_id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/candidates/{candidate_id}/events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/candidates/{candidate_id}/events\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/candidates/{candidate_id}/events/{event_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/candidates/{candidate_id}/events/{event_id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/candidates/events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/candidates/{candidate_id}/notes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/candidates/{candidate_id}/uploaded_resumes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/candidates/{candidate_id}/uploaded_resumes/{user_id}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/custom_fields\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/custom_fields\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/custom_fields/{custom_field_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/custom_fields/{custom_field_id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/custom_fields/{custom_field_id}/options\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/custom_fields/{custom_field_id}/options\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/custom_fields/{custom_field_id}/options/{option_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v0/custom_fields/{custom_field_id}/options/{option_id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/data_export\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/notes\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/notes/{note_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/notes/{note_id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/projects\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/projects\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/projects/{project_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/projects/{project_id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/projects/{project_id}/candidates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/projects/{project_id}/candidates\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/projects/{project_id}/candidates\n  method: delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/project_candidate_membership_log\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/project_fields\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/project_fields\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v0/project_fields/{project_field_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/project_fields/{project_field_id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/projects/{project_id}/project_field_options\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/projects/{project_id}/project_field_options\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/project_fields/{project_field_id}/options\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/project_fields/{project_field_id}/options\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/project_fields/{project_field_id}/options/{project_field_option_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/project_fields/{project_field_id}/options/{project_field_option_id}\n\
  \  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/sequences\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/sequences/{sequence_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gem-com/agentic-access/gem-com-agentic-access.yml
summary_line: 46 operations · 21 acting
tags:
- Recruiting CRM
- Applicant Tracking
- Sourcing
- Talent Marketing
- AI Agents
- Human Resources
- Recruiting
---
