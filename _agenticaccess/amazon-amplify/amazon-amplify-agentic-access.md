---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 15
api_specs:
- filename: amazon-amplify-apps-api-openapi.yml
  format: yaml
  label: Amazon Amplify Apps API
  slug: amazon-amplify-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-amplify/openapi/amazon-amplify-apps-api-openapi.yml
- filename: amazon-amplify-backendenvironments-api-openapi.yml
  format: yaml
  label: Amazon Amplify Amplify Backendenvironments API
  slug: amazon-amplify-backendenvironments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-amplify/openapi/amazon-amplify-backendenvironments-api-openapi.yml
- filename: amazon-amplify-branches-api-openapi.yml
  format: yaml
  label: Amazon Amplify Amplify Branches API
  slug: amazon-amplify-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-amplify/openapi/amazon-amplify-branches-api-openapi.yml
- filename: amazon-amplify-domains-api-openapi.yml
  format: yaml
  label: Amazon Amplify Amplify Domains API
  slug: amazon-amplify-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-amplify/openapi/amazon-amplify-domains-api-openapi.yml
- filename: amazon-amplify-jobs-api-openapi.yml
  format: yaml
  label: Amazon Amplify Amplify Jobs API
  slug: amazon-amplify-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-amplify/openapi/amazon-amplify-jobs-api-openapi.yml
- filename: amazon-amplify-operations-api-openapi.yml
  format: yaml
  label: Amazon Amplify Amplify Operations API
  slug: amazon-amplify-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-amplify/openapi/amazon-amplify-operations-api-openapi.yml
- filename: amazon-amplify-tags-api-openapi.yml
  format: yaml
  label: Amazon Amplify Amplify Tags API
  slug: amazon-amplify-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-amplify/openapi/amazon-amplify-tags-api-openapi.yml
- filename: amazon-amplify-webhooks-api-openapi.yml
  format: yaml
  label: Amazon Amplify Amplify Webhooks API
  slug: amazon-amplify-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-amplify/openapi/amazon-amplify-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 15
  safety-critical: 1
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Amplify Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /apps/{appId}/branches/{branchName}/jobs/{jobId}/stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /apps/{appId}/branches/{branchName}/deployments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /apps/{appId}/branches/{branchName}/deployments/start
operation_count: 37
overview: 'Amazon Amplify exposes 37 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 19 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Amplify
provider_slug: amazon-amplify
slug: amazon-amplify-agentic-access
source_filename: amazon-amplify-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-amplify-apps-api-openapi.yml, openapi/amazon-amplify-backendenvironments-api-openapi.yml,\n  openapi/amazon-amplify-branches-api-openapi.yml, openapi/amazon-amplify-domains-api-openapi.yml,\n  openapi/amazon-amplify-jobs-api-openapi.yml, openapi/amazon-amplify-operations-api-openapi.yml,\n  openapi/amazon-amplify-tags-api-openapi.yml, openapi/amazon-amplify-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    acting: 22\n    connected: 15\n  by_consequence:\n    write: 19\n    read: 15\n    physical: 2\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /apps\n  method: post\n  operationId: CreateApp\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps\n  method: get\n  operationId: ListApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}\n  method: delete\n  operationId: DeleteApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}\n  method: get\n  operationId: GetApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /apps/{appId}\n  method: post\n  operationId: UpdateApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/backendenvironments\n  method: post\n  operationId: CreateBackendEnvironment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/backendenvironments\n  method: get\n  operationId: ListBackendEnvironments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/backendenvironments/{environmentName}\n\
  \  method: delete\n  operationId: DeleteBackendEnvironment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/backendenvironments/{environmentName}\n  method: get\n  operationId: GetBackendEnvironment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/branches\n  method: post\n  operationId: CreateBranch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/branches\n  method: get\n \
  \ operationId: ListBranches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/branches/{branchName}\n  method: delete\n  operationId: DeleteBranch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/branches/{branchName}\n  method: get\n  operationId: GetBranch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/branches/{branchName}\n  method: post\n  operationId: UpdateBranch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/domains\n  method: post\n  operationId: CreateDomainAssociation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/domains\n  method: get\n  operationId: ListDomainAssociations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/domains/{domainName}\n  method: delete\n  operationId: DeleteDomainAssociation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/domains/{domainName}\n  method: get\n  operationId: GetDomainAssociation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/domains/{domainName}\n  method: post\n  operationId: UpdateDomainAssociation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/branches/{branchName}/jobs/{jobId}\n  method: delete\n  operationId: DeleteJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/branches/{branchName}/jobs/{jobId}\n  method: get\n  operationId: GetJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/branches/{branchName}/jobs\n  method: get\n  operationId: ListJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/branches/{branchName}/jobs\n  method: post\n  operationId: StartJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/branches/{branchName}/deployments\n\
  \  method: post\n  operationId: CreateDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/branches/{branchName}/deployments/start\n  method: post\n  operationId: StartDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/accesslogs\n  method: post\n  operationId: GenerateAccessLogs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts/{artifactId}\n  method: get\n  operationId: GetArtifactUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/branches/{branchName}/jobs/{jobId}/artifacts\n  method: get\n  operationId: ListArtifacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/branches/{branchName}/jobs/{jobId}/stop\n  method: delete\n  operationId: StopJob\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /tags/{resourceArn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{resourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{resourceArn}\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /apps/{appId}/webhooks\n  method: post\n  operationId: CreateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/webhooks\n  method: get\n  operationId: ListWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhookId}\n  method: delete\n  operationId: DeleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhookId}\n  method: get\n  operationId:\
  \ GetWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhookId}\n  method: post\n  operationId: UpdateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-amplify/agentic-access/amazon-amplify-agentic-access.yml
summary_line: 37 operations · 22 acting · 1 human-in-the-loop
tags:
- Amazon Web Services
- Frontend
- Full-Stack
- Hosting
- Mobile Development
- Web Applications
---
