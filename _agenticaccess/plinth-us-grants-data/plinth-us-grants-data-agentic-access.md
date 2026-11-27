---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 28
api_specs:
- filename: plinth-us-grants-data-analyze-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Analyze API
  slug: plinth-us-grants-data-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-analyze-api-openapi.yml
- filename: plinth-us-grants-data-grants-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Grants API
  slug: plinth-us-grants-data-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-grants-api-openapi.yml
- filename: plinth-us-grants-data-organizations-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Organizations API
  slug: plinth-us-grants-data-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-organizations-api-openapi.yml
- filename: plinth-us-grants-data-resolve-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Resolve API
  slug: plinth-us-grants-data-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-resolve-api-openapi.yml
- filename: plinth-us-grants-data-sql-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data SQL API
  slug: plinth-us-grants-data-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-sql-api-openapi.yml
- filename: plinth-us-grants-data-pulse-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Pulse API
  slug: plinth-us-grants-data-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-pulse-api-openapi.yml
- filename: plinth-us-grants-data-batch-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Batch API
  slug: plinth-us-grants-data-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-batch-api-openapi.yml
- filename: plinth-us-grants-data-credentials-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Credentials API
  slug: plinth-us-grants-data-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-credentials-api-openapi.yml
- filename: plinth-us-grants-data-meta-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Meta API
  slug: plinth-us-grants-data-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-meta-api-openapi.yml
consequence_counts:
  read: 28
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Plinth US Grants Data Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 40
overview: 'Plinth US Grants Data exposes 40 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Plinth US Grants Data
provider_slug: plinth-us-grants-data
slug: plinth-us-grants-data-agentic-access
source_filename: plinth-us-grants-data-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/plinth-us-grants-data-analyze-api-openapi.yml, openapi/plinth-us-grants-data-batch-api-openapi.yml,\n  openapi/plinth-us-grants-data-credentials-api-openapi.yml, openapi/plinth-us-grants-data-grants-api-openapi.yml,\n  openapi/plinth-us-grants-data-meta-api-openapi.yml, openapi/plinth-us-grants-data-organizations-api-openapi.yml,\n  openapi/plinth-us-grants-data-pulse-api-openapi.yml, openapi/plinth-us-grants-data-resolve-api-openapi.yml,\n  openapi/plinth-us-grants-data-sql-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 40\n  by_action_class:\n    acting: 12\n    connected: 28\n  by_consequence:\n    write: 12\n    read: 28\n  human_in_the_loop_required: 0\noperations:\n\
  - path: /api/analyze\n  method: post\n  operationId: askQuestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/batch/fields\n  method: get\n  operationId: listBatchFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/batch\n  method: post\n  operationId: batchLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent-key\n  method: get\n  operationId: describeAgentKey\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-key\n  method: post\n  operationId: mintAgentKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent-key/challenge\n  method: post\n  operationId: takeChallenge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent-key/challenge\n  method: get\n  operationId: describeChallenge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-key/answer\n  method: post\n  operationId: answerChallenge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/grants/transactions\n  method: get\n  operationId: listGrants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/grants/funders\n  method: get\n  operationId: listFunders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/grants/recipients\n  method: get\n  operationId: listRecipients\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/grants/summary\n  method: get\n  operationId: getGrantsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/grants/transactions\n  method: get\n  operationId: getApiV1GrantsTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/grants/funders\n  method: get\n  operationId: getApiV1GrantsFunders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/grants/recipients\n  method: get\n  operationId: getApiV1GrantsRecipients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /api/v1/grants/summary\n  method: get\n  operationId: getApiV1GrantsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/meta\n  method: get\n  operationId: getMeta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/compliance/{ein}\n  method: get\n  operationId: getCompliance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/essentials/{ein}\n  method: get\n  operationId: getEssentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/premier/{ein}\n  method: get\n  operationId: getPremier\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screening/{ein}\n  method: get\n  operationId: getApiV1ScreeningByEin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screening/verify\n  method: post\n  operationId: verifyComplianceReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/screening/bulk\n  method: post\n  operationId: getComplianceBulk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/essentials/{ein}\n  method: get\n  operationId:\
  \ getApiV1EssentialsByEin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/essentials\n  method: post\n  operationId: searchEssentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gov-funding/{ein}\n  method: get\n  operationId: getGovFunding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/premier/{ein}\n  method: get\n  operationId: getApiV1PremierByEin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pulse\n  method: get\n  operationId: listPulse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pulse\n  method: post\n  operationId: createPulse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pulse/{sub_id}\n  method: get\n  operationId: getPulse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pulse/{sub_id}\n  method: patch\n  operationId: updatePulse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pulse/{sub_id}\n\
  \  method: delete\n  operationId: deletePulse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pulse/{sub_id}/run\n  method: post\n  operationId: runPulse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pulse/{sub_id}/latest\n  method: get\n  operationId: getPulseLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pulse/{sub_id}/runs\n  method: get\n  operationId: listPulseRuns\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pulse/{sub_id}/runs/{run_id}\n  method: get\n  operationId: getPulseRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search\n  method: get\n  operationId: searchOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: getApiV1Search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sql\n  method: post\n  operationId: runSql\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sql\n  method: post\n  operationId: postApiV1Sql\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/plinth-us-grants-data/agentic-access/plinth-us-grants-data-agentic-access.yml
summary_line: 40 operations · 12 acting
tags:
- Philanthropy
- Grants
- Non-Profit
- Foundations
- IRS 990
- Open Data
- Government Spending
- Research
- Agents
- REST
- JSON
- MCP
- SQL
---
