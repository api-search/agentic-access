---
acting_count: 35
action_class_counts:
  acting: 35
  connected: 17
api_specs:
- filename: dittowords-activity-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Activity API
  slug: dittowords-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-activity-api-openapi.yml
- filename: dittowords-component-folders-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Component Folders API
  slug: dittowords-component-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-component-folders-api-openapi.yml
- filename: dittowords-components-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Components API
  slug: dittowords-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-components-api-openapi.yml
- filename: dittowords-components-folders-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Components Folders API
  slug: dittowords-components-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-components-folders-api-openapi.yml
- filename: dittowords-project-blocks-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Project Blocks API
  slug: dittowords-project-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-project-blocks-api-openapi.yml
- filename: dittowords-projects-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Projects API
  slug: dittowords-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-projects-api-openapi.yml
- filename: dittowords-statuses-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Statuses API
  slug: dittowords-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-statuses-api-openapi.yml
- filename: dittowords-text-items-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Text Items API
  slug: dittowords-text-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-text-items-api-openapi.yml
- filename: dittowords-variables-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Variables API
  slug: dittowords-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-variables-api-openapi.yml
- filename: dittowords-variants-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Variants API
  slug: dittowords-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-variants-api-openapi.yml
- filename: dittowords-styleguides-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Styleguides API
  slug: dittowords-styleguides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-styleguides-api-openapi.yml
consequence_counts:
  read: 17
  write: 35
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ditto (dittowords.com) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 52
overview: 'Ditto (dittowords.com) exposes 52 API operations that an AI agent could call, of which 35 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 35 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ditto (dittowords.com)
provider_slug: dittowords
slug: dittowords-agentic-access
source_filename: dittowords-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/dittowords-activity-api-openapi.yml, openapi/dittowords-component-folders-api-openapi.yml,\n  openapi/dittowords-components-api-openapi.yml, openapi/dittowords-components-folders-api-openapi.yml,\n  openapi/dittowords-project-blocks-api-openapi.yml, openapi/dittowords-projects-api-openapi.yml,\n  openapi/dittowords-statuses-api-openapi.yml, openapi/dittowords-styleguides-api-openapi.yml,\n  openapi/dittowords-text-items-api-openapi.yml, openapi/dittowords-variables-api-openapi.yml,\n  openapi/dittowords-variants-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 52\n  by_action_class:\n    connected: 17\n    acting: 35\n  by_consequence:\n    read: 17\n    write: 35\n \
  \ human_in_the_loop_required: 0\noperations:\n- path: /activity\n  method: get\n  operationId: getActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /componentFolders\n  method: get\n  operationId: getComponentFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /componentFolders\n  method: post\n  operationId: postComponentFolders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /componentFolders\n  method: patch\n  operationId: patchComponentFolders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /componentFolders\n  method: delete\n  operationId: deleteComponentFolders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /components\n  method: get\n  operationId: getComponents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /components\n  method: put\n  operationId: putComponents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /components\n  method: post\n  operationId: postComponents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /components\n  method: patch\n  operationId: patchComponents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /components\n  method: delete\n  operationId: deleteComponents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /components/export\n  method: get\n  operationId: getComponentsExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /components/publish\n  method: post\n  operationId: postComponentsPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /components/link\n  method: patch\n  operationId: patchComponentsLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /components/unlink\n  method: patch\n  operationId: patchComponentsUnlink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /components/staged\n  method: get\n  operationId: getComponentsStaged\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /components/staged\n  method: patch\n  operationId: patchComponentsStaged\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /components/staged\n  method: delete\n  operationId: deleteComponentsStaged\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /components/staged/publish\n  method: post\n  operationId: postComponentsStagedPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /components/upgrade\n  method: patch\n  operationId: patchComponentsUpgrade\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /component-folders\n  method: get\n  operationId: getComponentFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /component-folders/{api_id}/components\n  method: get\n  operationId: getComponentFoldersByApiIdComponents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projectBlocks\n  method: get\n  operationId: getProjectBlocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projectBlocks\n  method: post\n  operationId: postProjectBlocks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projectBlocks\n  method: patch\n  operationId: patchProjectBlocks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projectBlocks\n  method: delete\n  operationId: deleteProjectBlocks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects\n  method: get\n  operationId: getProjects\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: post\n  operationId: postProjects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{id}\n  method: get\n  operationId: getProjectsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{id}/components\n  method: get\n  operationId: getProjectsByIdComponents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}\n  method: patch\n  operationId: patchProjectsByProjectId\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /statuses\n  method: get\n  operationId: getStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /styleguides\n  method: get\n  operationId: getStyleguides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /styleguides\n  method: post\n  operationId: postStyleguides\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /styleguides\n  method: patch\n  operationId: patchStyleguides\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /styleguides/rules\n  method: post\n  operationId: postStyleguidesRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /styleguides/rules\n  method: patch\n  operationId: patchStyleguidesRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /styleguides/rules\n  method: delete\n  operationId: deleteStyleguidesRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /textItems\n  method: get\n  operationId: getTextItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /textItems\n  method: post\n  operationId: postTextItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /textItems\n  method: put\n  operationId: putTextItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /textItems\n  method: patch\n  operationId: patchTextItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /textItems\n  method: delete\n  operationId: deleteTextItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /textItems/export\n  method: get\n  operationId: getTextItemsExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /textItems/linkFigmaNodes\n  method: post\n  operationId: postTextItemsLinkFigmaNodes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /variables\n  method: get\n  operationId: getVariables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /variables\n  method: post\n  operationId: postVariables\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /variables\n  method: patch\n  operationId: patchVariables\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /variables\n  method: delete\n  operationId: deleteVariables\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /variants\n  method: get\n  operationId: getVariants\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /variants\n  method: post\n  operationId: postVariants\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /variants\n  method: patch\n  operationId: patchVariants\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /variants\n  method: delete\n  operationId: deleteVariants\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/dittowords/agentic-access/dittowords-agentic-access.yml
summary_line: 52 operations · 35 acting
tags:
- Company
- Artificial Intelligence
- Content
- Localization
- Software-as-a-Service
---
