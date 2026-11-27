---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 14
api_specs:
- filename: method-security-audit-api-openapi.yml
  format: yaml
  label: Method Security Audit API
  slug: method-security-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-audit-api-openapi.yml
- filename: method-security-auth-api-openapi.yml
  format: yaml
  label: Method Security Auth API
  slug: method-security-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-auth-api-openapi.yml
- filename: method-security-blueprints-api-openapi.yml
  format: yaml
  label: Method Security Blueprints API
  slug: method-security-blueprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-blueprints-api-openapi.yml
- filename: method-security-environments-api-openapi.yml
  format: yaml
  label: Method Security Environments API
  slug: method-security-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-environments-api-openapi.yml
- filename: method-security-issues-api-openapi.yml
  format: yaml
  label: Method Security Issues API
  slug: method-security-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-issues-api-openapi.yml
- filename: method-security-reports-api-openapi.yml
  format: yaml
  label: Method Security Reports API
  slug: method-security-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-reports-api-openapi.yml
- filename: method-security-signals-api-openapi.yml
  format: yaml
  label: Method Security Signals API
  slug: method-security-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-signals-api-openapi.yml
- filename: method-security-skills-api-openapi.yml
  format: yaml
  label: Method Security Skills API
  slug: method-security-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-skills-api-openapi.yml
- filename: method-security-system-api-openapi.yml
  format: yaml
  label: Method Security System API
  slug: method-security-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-system-api-openapi.yml
- filename: method-security-targets-api-openapi.yml
  format: yaml
  label: Method Security Targets API
  slug: method-security-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-targets-api-openapi.yml
- filename: method-security-finding-definitions-api-openapi.yml
  format: yaml
  label: Method Security Finding Definitions API
  slug: method-security-finding-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-finding-definitions-api-openapi.yml
- filename: method-security-findings-api-openapi.yml
  format: yaml
  label: Method Security Findings API
  slug: method-security-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-findings-api-openapi.yml
consequence_counts:
  read: 14
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Method Security Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Method Security exposes 23 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Method Security
provider_slug: method-security
slug: method-security-agentic-access
source_filename: method-security-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/method-security-audit-api-openapi.yml, openapi/method-security-auth-api-openapi.yml,\n  openapi/method-security-blueprints-api-openapi.yml, openapi/method-security-environments-api-openapi.yml,\n  openapi/method-security-finding-definitions-api-openapi.yml, openapi/method-security-findings-api-openapi.yml,\n  openapi/method-security-issues-api-openapi.yml, openapi/method-security-reports-api-openapi.yml,\n  openapi/method-security-signals-api-openapi.yml, openapi/method-security-skills-api-openapi.yml,\n  openapi/method-security-system-api-openapi.yml, openapi/method-security-targets-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected:\
  \ 14\n    acting: 9\n  by_consequence:\n    read: 14\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /method-api-gateway/api/v1/audit/getAuditEvents\n  method: post\n  operationId: getAuditEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /method-api-gateway/api/auth/getToken\n  method: post\n  operationId: getTokenWithClientCredentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /method-api-gateway/api/v1/blueprints/\n  method: get\n  operationId: listBlueprints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /method-api-gateway/api/v1/blueprints/{blueprintId}/run\n\
  \  method: post\n  operationId: runBlueprint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /method-api-gateway/api/v1/environments/\n  method: post\n  operationId: createEnvironment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /method-api-gateway/api/v1/environments/{environmentId}/intel\n  method: post\n  operationId: uploadEnvironmentIntel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /method-api-gateway/api/v2/finding-definitions/{findingDefinitionId}\n  method: get\n  operationId: findingDefinitions_getFindingDefinition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /method-api-gateway/api/v2/finding-definitions/search\n  method: post\n  operationId: findingDefinitions_searchFindingDefinitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /method-api-gateway/api/v2/finding-definitions/{findingDefinitionId}/severity\n  method: post\n  operationId: findingDefinitions_updateFindingDefinitionSeverity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /method-api-gateway/api/v2/findings/{findingId}\n  method: get\n  operationId: findings_getFinding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /method-api-gateway/api/v2/findings/{findingId}/update\n  method: post\n  operationId: findings_updateFinding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /method-api-gateway/api/v1/issues/{id}\n  method: get\n  operationId: getIssue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /method-api-gateway/api/v1/issues/{id}/update\n  method: post\n  operationId: updateIssue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /method-api-gateway/api/v1/reports/{reportId}\n  method: get\n  operationId: getReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /method-api-gateway/api/v1/signals/{signalId}/content\n  method: get\n  operationId: getSignalContentServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /method-api-gateway/api/v1/skills/search\n  method: post\n  operationId: searchSkills\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /method-api-gateway/api/v1/skills/{skillId}\n  method: get\n  operationId: getSkill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /method-api-gateway/api/v1/skills/{skillId}\n  method: put\n  operationId: updateSkill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /method-api-gateway/api/v1/skills/\n  method: post\n  operationId: createSkill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /method-api-gateway/api/v1/system/externalIp\n  method: get\n  operationId: getExternalIPAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /method-api-gateway/api/v1/targets/search\n  method: post\n  operationId: searchTargets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /method-api-gateway/api/v1/targets/{targetId}\n  method: get\n  operationId: getTarget\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /method-api-gateway/api/v1/targets/{targetId}/reports\n  method: get\n  operationId: getTargetReports\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/method-security/agentic-access/method-security-agentic-access.yml
summary_line: 23 operations · 9 acting
tags:
- Company
- Security
- Cybersecurity
- Offensive Security
- Exposure Management
- Attack Surface Management
- Vulnerability Management
- Red Team
- AI Agents
- Government
---
