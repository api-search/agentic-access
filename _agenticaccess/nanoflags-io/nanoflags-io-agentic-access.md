---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 32
api_specs:
- filename: nanoflags-io-audit-log-api-openapi.yml
  format: yaml
  label: NanoFlags Audit log API
  slug: nanoflags-io-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-audit-log-api-openapi.yml
- filename: nanoflags-io-changes-api-openapi.yml
  format: yaml
  label: NanoFlags Changes API
  slug: nanoflags-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-changes-api-openapi.yml
- filename: nanoflags-io-environments-api-openapi.yml
  format: yaml
  label: NanoFlags Environments API
  slug: nanoflags-io-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-environments-api-openapi.yml
- filename: nanoflags-io-flag-configurations-api-openapi.yml
  format: yaml
  label: NanoFlags Flag configurations API
  slug: nanoflags-io-flag-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-flag-configurations-api-openapi.yml
- filename: nanoflags-io-flags-api-openapi.yml
  format: yaml
  label: NanoFlags Flags API
  slug: nanoflags-io-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-flags-api-openapi.yml
- filename: nanoflags-io-imports-api-openapi.yml
  format: yaml
  label: NanoFlags Imports API
  slug: nanoflags-io-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-imports-api-openapi.yml
- filename: nanoflags-io-integrations-api-openapi.yml
  format: yaml
  label: NanoFlags Integrations API
  slug: nanoflags-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-integrations-api-openapi.yml
- filename: nanoflags-io-kill-switch-api-openapi.yml
  format: yaml
  label: NanoFlags Kill switch API
  slug: nanoflags-io-kill-switch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-kill-switch-api-openapi.yml
- filename: nanoflags-io-members-api-openapi.yml
  format: yaml
  label: NanoFlags Members API
  slug: nanoflags-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-members-api-openapi.yml
- filename: nanoflags-io-meta-api-openapi.yml
  format: yaml
  label: NanoFlags Meta API
  slug: nanoflags-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-meta-api-openapi.yml
- filename: nanoflags-io-projects-api-openapi.yml
  format: yaml
  label: NanoFlags Projects API
  slug: nanoflags-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-projects-api-openapi.yml
- filename: nanoflags-io-publishing-api-openapi.yml
  format: yaml
  label: NanoFlags Publishing API
  slug: nanoflags-io-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-publishing-api-openapi.yml
- filename: nanoflags-io-revisions-api-openapi.yml
  format: yaml
  label: NanoFlags Revisions API
  slug: nanoflags-io-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-revisions-api-openapi.yml
- filename: nanoflags-io-scenarios-api-openapi.yml
  format: yaml
  label: NanoFlags Scenarios API
  slug: nanoflags-io-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-scenarios-api-openapi.yml
- filename: nanoflags-io-scheduled-publishing-api-openapi.yml
  format: yaml
  label: NanoFlags Scheduled publishing API
  slug: nanoflags-io-scheduled-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-scheduled-publishing-api-openapi.yml
- filename: nanoflags-io-sdk-keys-api-openapi.yml
  format: yaml
  label: NanoFlags SDK keys API
  slug: nanoflags-io-sdk-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-sdk-keys-api-openapi.yml
- filename: nanoflags-io-segments-api-openapi.yml
  format: yaml
  label: NanoFlags Segments API
  slug: nanoflags-io-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-segments-api-openapi.yml
- filename: nanoflags-io-token-api-openapi.yml
  format: yaml
  label: NanoFlags Token API
  slug: nanoflags-io-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-token-api-openapi.yml
- filename: nanoflags-io-usage-insights-api-openapi.yml
  format: yaml
  label: NanoFlags Usage insights API
  slug: nanoflags-io-usage-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-usage-insights-api-openapi.yml
consequence_counts:
  read: 32
  safety-critical: 2
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: NanoFlags Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /projects/{project}/flags/{flag}/kill
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /projects/{project}/flags/{flag}/restore
operation_count: 55
overview: 'NanoFlags exposes 55 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 32 read, 21 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NanoFlags
provider_slug: nanoflags-io
slug: nanoflags-io-agentic-access
source_filename: nanoflags-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/nanoflags-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 55\n  by_action_class:\n    connected: 32\n    acting: 23\n  by_consequence:\n    read: 32\n    write: 21\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /token\n  method: get\n  operationId: getToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}\n\
  \  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/environments\n  method: get\n  operationId: listEnvironments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/environments/{environment}\n  method: get\n  operationId: getEnvironment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/flags\n  method: get\n  operationId: listFlags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/flags\n  method: post\n  operationId: createFlag\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/flags/{flag}\n  method: get\n  operationId: getFlag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/flags/{flag}\n  method: patch\n  operationId: updateFlag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/flags/{flag}/archive\n  method: post\n  operationId: archiveFlag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/flags/{flag}/unarchive\n  method: post\n  operationId: unarchiveFlag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/flags/{flag}/kill\n  method: post\n  operationId: killFlag\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /projects/{project}/flags/{flag}/restore\n\
  \  method: post\n  operationId: restoreKilledFlag\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /projects/{project}/flags/{flag}/environments/{environment}\n  method: get\n  operationId: getFlagConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/flags/{flag}/environments/{environment}\n  method: patch\n  operationId: updateFlagConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /projects/{project}/segments\n  method: get\n  operationId: listSegments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/segments\n  method: post\n  operationId: createSegment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/segments/{segment}\n  method: get\n  operationId: getSegment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/segments/{segment}\n  method: patch\n  operationId: updateSegment\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/segments/{segment}\n  method: delete\n  operationId: deleteSegment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/changes\n  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/changes\n  method: post\n  operationId: createChange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/changes/{change}\n  method: get\n  operationId: getChange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/changes/{change}\n  method: patch\n  operationId: updateChange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/changes/{change}/flags\n  method: post\n  operationId: addChangeFlag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/changes/{change}/flags/{flag}\n  method: delete\n  operationId: removeChangeFlag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/changes/{change}/submit\n  method: post\n  operationId: submitChange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/changes/{change}/approvals\n  method: post\n  operationId: decideChange\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/environments/{environment}/publish-requirements\n  method: get\n  operationId: getPublishRequirements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/environments/{environment}/publish\n  method: post\n  operationId: publish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/environments/{environment}/schedules\n\
  \  method: get\n  operationId: listSchedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/environments/{environment}/schedules\n  method: post\n  operationId: createSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/environments/{environment}/schedules/{schedule}\n  method: delete\n  operationId: cancelSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/environments/{environment}/draft\n\
  \  method: get\n  operationId: getDraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/environments/{environment}/revisions\n  method: get\n  operationId: listRevisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/environments/{environment}/revisions/{number}\n  method: get\n  operationId: getRevision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/environments/{environment}/revisions/{number}/diff\n  method: get\n  operationId: diffRevision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/environments/{environment}/revisions/{number}/restore\n\
  \  method: post\n  operationId: restoreRevision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/scenarios\n  method: get\n  operationId: listScenarios\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/scenario-runs\n  method: get\n  operationId: listScenarioRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audit-log\n  method: get\n  operationId: listAuditLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /projects/{project}/keys\n  method: get\n  operationId: listSdkKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /members\n  method: get\n  operationId: listMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /members/{member}/access\n  method: get\n  operationId: getMemberAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/flags/{flag}/insights\n  method: get\n  operationId: getFlagInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/insights\n  method: get\n  operationId: getProjectInsights\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/slack/destinations\n  method: get\n  operationId: listSlackDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/slack/destinations\n  method: post\n  operationId: createSlackDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/slack/destinations/{destination}\n  method: delete\n  operationId: deleteSlackDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/imports\n  method: post\n  operationId: importFlags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project}/stale-flags\n  method: get\n  operationId: listStaleFlags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/flags/{flag}/code-refs\n  method: get\n  operationId: getFlagCodeRefs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/agent-policy\n\
  \  method: get\n  operationId: getAgentPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project}/imports/{import}\n  method: get\n  operationId: getImport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nanoflags-io/agentic-access/nanoflags-io-agentic-access.yml
summary_line: 55 operations · 23 acting · 2 human-in-the-loop
tags:
- Company
- Feature Flags
- Release Management
- Developer Tools
- OpenFeature
- MCP
- Approvals
- Configuration
---
