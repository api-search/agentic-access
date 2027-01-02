---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 10
api_specs:
- filename: getsonar-report-agents-api-openapi.yml
  format: yaml
  label: SONAR KYB Agents API
  slug: getsonar-report-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsonar-report/openapi/getsonar-report-agents-api-openapi.yml
- filename: getsonar-report-auth-api-openapi.yml
  format: yaml
  label: SONAR KYB Auth API
  slug: getsonar-report-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsonar-report/openapi/getsonar-report-auth-api-openapi.yml
- filename: getsonar-report-companies-api-openapi.yml
  format: yaml
  label: SONAR KYB Companies API
  slug: getsonar-report-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsonar-report/openapi/getsonar-report-companies-api-openapi.yml
- filename: getsonar-report-meta-api-openapi.yml
  format: yaml
  label: SONAR KYB Meta API
  slug: getsonar-report-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsonar-report/openapi/getsonar-report-meta-api-openapi.yml
- filename: getsonar-report-usage-api-openapi.yml
  format: yaml
  label: SONAR KYB Usage API
  slug: getsonar-report-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsonar-report/openapi/getsonar-report-usage-api-openapi.yml
consequence_counts:
  read: 10
  safety-critical: 1
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: SONAR KYB Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/auth/keys/{key_id}
operation_count: 18
overview: 'SONAR KYB exposes 18 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 7 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SONAR KYB
provider_slug: getsonar-report
slug: getsonar-report-agentic-access
source_filename: getsonar-report-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: generated\nsource: openapi/getsonar-report-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    acting: 8\n    connected: 10\n  by_consequence:\n    write: 7\n    read: 10\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/agents/{agent_type}/findings\n  method: post\n  operationId: create_findings_v1_agents__agent_type__findings_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/findings/{job_id}\n\
  \  method: get\n  operationId: get_findings_v1_agents_findings__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agent_type}/run\n  method: post\n  operationId: create_run_v1_agents__agent_type__run_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_type}/run/{run_id}\n  method: get\n  operationId: get_run_v1_agents__agent_type__run__run_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agent_type}/run/{run_id}/share\n  method: post\n  operationId: share_run_v1_agents__agent_type__run__run_id__share_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_type}/run/{run_id}/share\n  method: delete\n  operationId: unshare_run_v1_agents__agent_type__run__run_id__share_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/lookup\n  method: post\n  operationId: lookup_company_v1_companies_lookup_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/lookup/{request_id}\n  method:\
  \ get\n  operationId: get_lookup_v1_companies_lookup__request_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/lookup/{request_id}\n  method: delete\n  operationId: delete_lookup_v1_companies_lookup__request_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/lookups\n  method: delete\n  operationId: delete_lookups_v1_companies_lookups_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/companies/{country}/{registration_number}/officers\n  method: get\n  operationId: company_officers_v1_companies__country___registration_number__officers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/keys\n  method: post\n  operationId: create_key_v1_auth_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/keys\n  method: get\n  operationId: list_keys_v1_auth_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/keys/{key_id}\n  method: delete\n  operationId: revoke_key_v1_auth_keys__key_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/coverage\n  method: get\n  operationId: get_coverage_v1_coverage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/limits\n  method: get\n  operationId: get_limits_v1_limits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: get_usage_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/export\n\
  \  method: get\n  operationId: export_usage_v1_usage_export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/getsonar-report/agentic-access/getsonar-report-agentic-access.yml
summary_line: 18 operations · 8 acting · 1 human-in-the-loop
tags:
- Company
- KYB
- Compliance
- Due Diligence
---
