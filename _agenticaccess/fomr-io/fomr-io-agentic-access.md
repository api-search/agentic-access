---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 19
api_specs:
- filename: fomr-io-domains-api-openapi.yml
  format: yaml
  label: Fomr Domains API
  slug: fomr-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-domains-api-openapi.yml
- filename: fomr-io-forms-api-openapi.yml
  format: yaml
  label: Fomr Forms API
  slug: fomr-io-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-forms-api-openapi.yml
- filename: fomr-io-identity-api-openapi.yml
  format: yaml
  label: Fomr Identity API
  slug: fomr-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-identity-api-openapi.yml
- filename: fomr-io-submissions-api-openapi.yml
  format: yaml
  label: Fomr Submissions API
  slug: fomr-io-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-submissions-api-openapi.yml
- filename: fomr-io-templates-api-openapi.yml
  format: yaml
  label: Fomr Templates API
  slug: fomr-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-templates-api-openapi.yml
- filename: fomr-io-themes-api-openapi.yml
  format: yaml
  label: Fomr Themes API
  slug: fomr-io-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-themes-api-openapi.yml
- filename: fomr-io-usage-api-openapi.yml
  format: yaml
  label: Fomr Usage API
  slug: fomr-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-usage-api-openapi.yml
- filename: fomr-io-workflows-api-openapi.yml
  format: yaml
  label: Fomr Workflows API
  slug: fomr-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-workflows-api-openapi.yml
- filename: fomr-io-workspaces-api-openapi.yml
  format: yaml
  label: Fomr Workspaces API
  slug: fomr-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-workspaces-api-openapi.yml
consequence_counts:
  read: 19
  safety-critical: 3
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Fomr Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/forms/{form_public_id}/close
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/forms/{form_public_id}/workflows/{workflow_public_id}/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/me/token
operation_count: 43
overview: 'Fomr exposes 43 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 21 write, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fomr
provider_slug: fomr-io
slug: fomr-io-agentic-access
source_filename: fomr-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/fomr-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    connected: 19\n    acting: 24\n  by_consequence:\n    read: 19\n    safety-critical: 3\n    write: 21\n  human_in_the_loop_required: 3\noperations:\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/token\n  method: delete\n  operationId: revokeCurrentToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange:\
  \ true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces\n  method: get\n  operationId: listWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces\n  method: post\n  operationId: createWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_public_id}\n  method: get\n  operationId: getWorkspace\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_public_id}\n  method: patch\n  operationId: updateWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains\n  method: get\n  operationId: listDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/themes\n  method: get\n  operationId: listThemes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/unsplash/photos\n  method: get\n  operationId: searchUnsplashPhotos\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/themes/{theme_id}\n  method: get\n  operationId: getTheme\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms\n  method: get\n  operationId: listForms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms\n  method: post\n  operationId: createForm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{form_public_id}\n  method: get\n  operationId: getForm\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/{form_public_id}\n  method: delete\n  operationId: deleteForm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{form_public_id}/draft\n  method: get\n  operationId: getFormDraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/{form_public_id}/draft\n  method: put\n  operationId: updateFormDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{form_public_id}/published\n  method: get\n  operationId: getFormPublished\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/{form_public_id}/submissions\n  method: get\n  operationId: listSubmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/{form_public_id}/submissions/export\n  method: get\n  operationId: exportSubmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/{form_public_id}/submissions/{submission_public_id}\n  method: get\n  operationId: getSubmission\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/{form_public_id}/draft/background-image\n  method: put\n  operationId: setFormBackgroundImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{form_public_id}/restore\n  method: post\n  operationId: restoreForm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{form_public_id}/move\n  method: post\n  operationId: moveForm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{form_public_id}/validate\n  method: post\n  operationId: validateForm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/{form_public_id}/simulate\n  method: post\n  operationId: simulateForm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{form_public_id}/publish\n  method: post\n  operationId: publishForm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{form_public_id}/unpublish\n  method: post\n  operationId: unpublishForm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{form_public_id}/close\n  method: post\n  operationId: closeForm\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/forms/{form_public_id}/reopen\n  method: post\n  operationId: reopenForm\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{form_public_id}/access\n  method: patch\n  operationId: updateFormAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{form_public_id}/domain\n  method: put\n  operationId: setFormDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/forms/{form_public_id}/domain\n  method: delete\n  operationId: deleteFormDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{form_public_id}/duplicate\n  method: post\n  operationId: duplicateForm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{form_public_id}/mark-template\n  method: post\n  operationId: markFormTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{form_public_id}/workflows\n  method: get\n  operationId: listFormWorkflows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/{form_public_id}/workflows\n  method: post\n  operationId: createFormWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{form_public_id}/workflows/{workflow_public_id}\n  method: get\n  operationId: getFormWorkflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/forms/{form_public_id}/workflows/{workflow_public_id}\n  method: put\n  operationId: replaceFormWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{form_public_id}/workflows/{workflow_public_id}\n  method: delete\n  operationId: deleteFormWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{form_public_id}/workflows/{workflow_public_id}/enable\n  method: post\n  operationId: enableFormWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/{form_public_id}/workflows/{workflow_public_id}/disable\n  method: post\n  operationId: disableFormWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/integration-connections\n  method: get\n  operationId: listIntegrationConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fomr-io/agentic-access/fomr-io-agentic-access.yml
summary_line: 43 operations · 24 acting · 3 human-in-the-loop
tags:
- Company
- Forms
- Form Builder
- MCP
- AI Agents
- Surveys
- No Code
---
