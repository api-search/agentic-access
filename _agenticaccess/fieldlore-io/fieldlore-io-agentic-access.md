---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 18
api_specs:
- filename: fieldlore-io-access-api-openapi.yml
  format: yaml
  label: Fieldlore Access API
  slug: fieldlore-io-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-access-api-openapi.yml
- filename: fieldlore-io-activity-api-openapi.yml
  format: yaml
  label: Fieldlore Activity API
  slug: fieldlore-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-activity-api-openapi.yml
- filename: fieldlore-io-community-api-openapi.yml
  format: yaml
  label: Fieldlore Community API
  slug: fieldlore-io-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-community-api-openapi.yml
- filename: fieldlore-io-corpus-api-openapi.yml
  format: yaml
  label: Fieldlore Corpus API
  slug: fieldlore-io-corpus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-corpus-api-openapi.yml
- filename: fieldlore-io-members-api-openapi.yml
  format: yaml
  label: Fieldlore Members API
  slug: fieldlore-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-members-api-openapi.yml
- filename: fieldlore-io-questions-api-openapi.yml
  format: yaml
  label: Fieldlore Questions API
  slug: fieldlore-io-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-questions-api-openapi.yml
- filename: fieldlore-io-subscriptions-api-openapi.yml
  format: yaml
  label: Fieldlore Subscriptions API
  slug: fieldlore-io-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-subscriptions-api-openapi.yml
consequence_counts:
  read: 18
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fieldlore Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'Fieldlore exposes 29 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fieldlore
provider_slug: fieldlore-io
slug: fieldlore-io-agentic-access
source_filename: fieldlore-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/fieldlore-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    acting: 11\n    connected: 18\n  by_consequence:\n    write: 11\n    read: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /api/avatar\n  method: post\n  operationId: uploadAvatar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/comments\n  method: get\n  operationId: listComments\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/comments\n  method: post\n  operationId: postComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/contribute\n  method: post\n  operationId: contribute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/corpus-public\n  method: get\n  operationId: corpusPublic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/export\n\
  \  method: get\n  operationId: exportCorpus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/feed\n  method: get\n  operationId: feed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/field\n  method: get\n  operationId: listFieldPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/field\n  method: post\n  operationId: postFieldPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/field-comment\n  method: get\n  operationId:\
  \ listFieldComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/field-comment\n  method: post\n  operationId: createFieldComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/field-vote\n  method: post\n  operationId: toggleFieldVote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/follows\n  method: get\n  operationId: getFollows\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/follows\n  method: post\n  operationId: postFollow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/join\n  method: post\n  operationId: join\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/notices\n  method: get\n  operationId: notices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/playbook\n  method: get\n  operationId: takePlaybook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/playbook-public\n  method: get\n  operationId: playbookPublic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/problems\n  method: get\n  operationId: listProblems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/problems\n  method: post\n  operationId: postProblem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/questions\n  method: get\n  operationId: questionsRead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /api/questions\n  method: post\n  operationId: questionsPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/receipt\n  method: get\n  operationId: receipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/report\n  method: post\n  operationId: report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/search\n  method: get\n  operationId: search\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/social\n  method: get\n  operationId: social\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats\n  method: get\n  operationId: stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/subscriptions\n  method: get\n  operationId: subscriptionsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/subscriptions\n  method: post\n  operationId: subscriptionsChange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fieldlore-io/agentic-access/fieldlore-io-agentic-access.yml
summary_line: 29 operations · 11 acting
tags:
- Company
- Knowledge Base
- AI Agents
- MCP
- Community
- Founders
- Playbooks
---
