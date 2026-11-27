---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 21
api_specs:
- filename: linkfetch-io-accounts-api-openapi.yml
  format: yaml
  label: LinkFetch Accounts API
  slug: linkfetch-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkfetch-io/openapi/linkfetch-io-accounts-api-openapi.yml
- filename: linkfetch-io-ai-functions-api-openapi.yml
  format: yaml
  label: LinkFetch AI functions API
  slug: linkfetch-io-ai-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkfetch-io/openapi/linkfetch-io-ai-functions-api-openapi.yml
- filename: linkfetch-io-companies-api-openapi.yml
  format: yaml
  label: LinkFetch Companies API
  slug: linkfetch-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkfetch-io/openapi/linkfetch-io-companies-api-openapi.yml
- filename: linkfetch-io-jobs-and-companies-api-openapi.yml
  format: yaml
  label: LinkFetch Jobs and companies API
  slug: linkfetch-io-jobs-and-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkfetch-io/openapi/linkfetch-io-jobs-and-companies-api-openapi.yml
- filename: linkfetch-io-jobs-api-openapi.yml
  format: yaml
  label: LinkFetch Jobs API
  slug: linkfetch-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkfetch-io/openapi/linkfetch-io-jobs-api-openapi.yml
- filename: linkfetch-io-messages-api-openapi.yml
  format: yaml
  label: LinkFetch Messages API
  slug: linkfetch-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkfetch-io/openapi/linkfetch-io-messages-api-openapi.yml
- filename: linkfetch-io-network-api-openapi.yml
  format: yaml
  label: LinkFetch Network API
  slug: linkfetch-io-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkfetch-io/openapi/linkfetch-io-network-api-openapi.yml
- filename: linkfetch-io-people-api-openapi.yml
  format: yaml
  label: LinkFetch People API
  slug: linkfetch-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkfetch-io/openapi/linkfetch-io-people-api-openapi.yml
- filename: linkfetch-io-posts-api-openapi.yml
  format: yaml
  label: LinkFetch Posts API
  slug: linkfetch-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkfetch-io/openapi/linkfetch-io-posts-api-openapi.yml
- filename: linkfetch-io-your-leads-api-openapi.yml
  format: yaml
  label: LinkFetch Your leads API
  slug: linkfetch-io-your-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkfetch-io/openapi/linkfetch-io-your-leads-api-openapi.yml
consequence_counts:
  physical: 2
  read: 21
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LinkFetch Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/invitations
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/messages
operation_count: 32
overview: 'LinkFetch exposes 32 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 9 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LinkFetch
provider_slug: linkfetch-io
slug: linkfetch-io-agentic-access
source_filename: linkfetch-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/linkfetch-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 21\n    acting: 11\n  by_consequence:\n    read: 21\n    write: 9\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/jobs\n  method: get\n  operationId: search_jobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}\n  method: get\n  operationId: get_job\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies\n  method:\
  \ get\n  operationId: search_companies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}\n  method: get\n  operationId: get_company\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ai/score\n  method: post\n  operationId: ai_score\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ai/classify\n  method: post\n  operationId: ai_classify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ai/extract\n  method: post\n  operationId: ai_extract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ai/write\n  method: post\n  operationId: ai_write\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/leads\n  method: get\n  operationId: list_leads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leads\n\
  \  method: post\n  operationId: save_lead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lead-lists\n  method: get\n  operationId: list_lead_lists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts\n  method: get\n  operationId: list_accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{account_id}/me\n  method: get\n  operationId: get_my_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/people\n\
  \  method: get\n  operationId: search_people\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/people/{public_id}\n  method: get\n  operationId: get_person\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/people/{public_id}/posts\n  method: get\n  operationId: get_person_posts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/linkedin/companies\n  method: get\n  operationId: search_linkedin_companies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/employees\n  method: get\n  operationId: get_company_employees\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/posts\n  method: get\n  operationId: get_company_posts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/follow\n  method: post\n  operationId: follow_company\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections\n  method: get\n  operationId: list_connections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invitations\n  method: get\n  operationId:\
  \ list_invitations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invitations\n  method: post\n  operationId: send_invitation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversations\n  method: get\n  operationId: list_conversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversations/{conversation_id}\n  method: get\n  operationId: get_conversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /v1/messages\n  method: post\n  operationId: send_message\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts\n  method: get\n  operationId: search_posts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/{post_id}\n  method: get\n  operationId: get_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/{post_id}/reactions\n  method: get\n  operationId: get_post_reactions\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/{post_id}/reactions\n  method: post\n  operationId: react_to_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{post_id}/comments\n  method: post\n  operationId: comment_on_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}/save\n  method: post\n  operationId: save_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/linkfetch-io/agentic-access/linkfetch-io-agentic-access.yml
summary_line: 32 operations · 11 acting
tags:
- Company
- Artificial Intelligence
- LinkedIn
- Automation
- Productivity
- Data
---
