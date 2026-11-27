---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 2
api_specs:
- filename: gitar-gitlab-mr-status-api-openapi.yml
  format: yaml
  label: Gitar GitLab MR Status API
  slug: gitar-gitlab-mr-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitar/openapi/gitar-gitlab-mr-status-api-openapi.yml
- filename: gitar-gitlab-projects-api-openapi.yml
  format: yaml
  label: Gitar GitLab Projects API
  slug: gitar-gitlab-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitar/openapi/gitar-gitlab-projects-api-openapi.yml
- filename: gitar-installation-health-api-openapi.yml
  format: yaml
  label: Gitar Installation Health API
  slug: gitar-installation-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitar/openapi/gitar-installation-health-api-openapi.yml
- filename: gitar-organizations-api-openapi.yml
  format: yaml
  label: Gitar Organizations API
  slug: gitar-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitar/openapi/gitar-organizations-api-openapi.yml
consequence_counts:
  read: 2
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Gitar Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Gitar exposes 4 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gitar
provider_slug: gitar
slug: gitar-agentic-access
source_filename: gitar-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/gitar-gitlab-mr-status-api-openapi.yml, openapi/gitar-gitlab-projects-api-openapi.yml,\n  openapi/gitar-installation-health-api-openapi.yml, openapi/gitar-organizations-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 2\n    acting: 2\n  by_consequence:\n    read: 2\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /external/gitlab/mr_status\n  method: get\n  operationId: getGitlabMrStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/gitlab/projects\n  method: post\n  operationId: onboardGitlabProject\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /installation/health\n  method: get\n  operationId: getInstallationHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/organizations\n  method: post\n  operationId: createOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/gitar/agentic-access/gitar-agentic-access.yml
summary_line: 4 operations · 2 acting
tags:
- Company
- Developer Tools
- Code Review
- CI/CD
- Code Quality
- Artificial Intelligence
- Developer Productivity
- Automation
---
