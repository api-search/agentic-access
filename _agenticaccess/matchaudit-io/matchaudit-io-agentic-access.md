---
acting_count: 39
action_class_counts:
  acting: 39
  connected: 44
api_specs:
- filename: matchaudit-io-admin-api-openapi.yml
  format: yaml
  label: MatchAudit Admin API
  slug: matchaudit-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-admin-api-openapi.yml
- filename: matchaudit-io-analytics-api-openapi.yml
  format: yaml
  label: MatchAudit Analytics API
  slug: matchaudit-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-analytics-api-openapi.yml
- filename: matchaudit-io-audit-api-openapi.yml
  format: yaml
  label: MatchAudit Audit API
  slug: matchaudit-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-audit-api-openapi.yml
- filename: matchaudit-io-cases-api-openapi.yml
  format: yaml
  label: MatchAudit Cases API
  slug: matchaudit-io-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-cases-api-openapi.yml
- filename: matchaudit-io-core-api-openapi.yml
  format: yaml
  label: MatchAudit Core API
  slug: matchaudit-io-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-core-api-openapi.yml
- filename: matchaudit-io-cross-border-risk-api-openapi.yml
  format: yaml
  label: MatchAudit Cross-Border Risk API
  slug: matchaudit-io-cross-border-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-cross-border-risk-api-openapi.yml
- filename: matchaudit-io-directory-api-openapi.yml
  format: yaml
  label: MatchAudit Directory API
  slug: matchaudit-io-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-directory-api-openapi.yml
- filename: matchaudit-io-export-api-openapi.yml
  format: yaml
  label: MatchAudit Export API
  slug: matchaudit-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-export-api-openapi.yml
- filename: matchaudit-io-integrations-api-openapi.yml
  format: yaml
  label: MatchAudit Integrations API
  slug: matchaudit-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-integrations-api-openapi.yml
- filename: matchaudit-io-ownership-api-openapi.yml
  format: yaml
  label: MatchAudit Ownership API
  slug: matchaudit-io-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-ownership-api-openapi.yml
- filename: matchaudit-io-rescreen-api-openapi.yml
  format: yaml
  label: MatchAudit Rescreen API
  slug: matchaudit-io-rescreen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-rescreen-api-openapi.yml
- filename: matchaudit-io-sanctions-api-api-openapi.yml
  format: yaml
  label: MatchAudit Sanctions API
  slug: matchaudit-io-sanctions-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-sanctions-api-api-openapi.yml
- filename: matchaudit-io-screening-api-openapi.yml
  format: yaml
  label: MatchAudit Screening API
  slug: matchaudit-io-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-screening-api-openapi.yml
- filename: matchaudit-io-teams-api-openapi.yml
  format: yaml
  label: MatchAudit Teams API
  slug: matchaudit-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-teams-api-openapi.yml
- filename: matchaudit-io-usage-billing-api-openapi.yml
  format: yaml
  label: MatchAudit Usage & Billing API
  slug: matchaudit-io-usage-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-usage-billing-api-openapi.yml
- filename: matchaudit-io-webhooks-api-openapi.yml
  format: yaml
  label: MatchAudit Webhooks API
  slug: matchaudit-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-webhooks-api-openapi.yml
consequence_counts:
  read: 44
  safety-critical: 4
  write: 35
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: MatchAudit Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/keys/{id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/keys/{id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/sanctions/sub-accounts/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/sanctions/sub-accounts/{id}
operation_count: 83
overview: 'MatchAudit exposes 83 API operations that an AI agent could call, of which 39 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 44 read, 35 write, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MatchAudit
provider_slug: matchaudit-io
slug: matchaudit-io-agentic-access
source_filename: matchaudit-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/matchaudit-io-sanctions-api-openapi.yml, openapi/matchaudit-io-workspace-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 83\n  by_action_class:\n    connected: 44\n    acting: 39\n  by_consequence:\n    read: 44\n    write: 35\n    safety-critical: 4\n  human_in_the_loop_required: 4\noperations:\n- path: /api/v1/sanctions/keys/{id}\n  method: get\n  operationId: getSanctionsKeysId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sanctions/keys/{id}\n  method: patch\n  operationId: patchSanctionsKeysId\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sanctions/list-changes\n  method: get\n  operationId: getSanctionsListChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sanctions/lists/{listKey}/entries/{entryId}\n  method: get\n  operationId: getSanctionsListEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sanctions/lists\n  method: get\n  operationId: getSanctionsListStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sanctions/receipt-key\n  method: get\n\
  \  operationId: getSanctionsReceiptKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sanctions/screen\n  method: post\n  operationId: postSanctionsScreen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sanctions/sub-accounts/{id}\n  method: delete\n  operationId: deleteSanctionsSubAccountsId\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/sanctions/sub-accounts\n\
  \  method: get\n  operationId: getSanctionsSubAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sanctions/sub-accounts\n  method: post\n  operationId: postSanctionsSubAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sanctions/usage\n  method: get\n  operationId: getSanctionsUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/adverse-media/status\n  method: get\n  operationId: getAdverseMediaStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics\n  method: get\n  operationId: getAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/audit/list\n  method: get\n  operationId: getAuditList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/summary\n  method: get\n  operationId: getBillingSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/usage\n  method: get\n  operationId: getBillingUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cases/{id}\n  method: get\n  operationId: getCasesId\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cases/{id}\n  method: patch\n  operationId: patchCasesId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/cases/analytics\n  method: get\n  operationId: getCasesAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cases\n  method: get\n  operationId: getCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cases\n  method: post\n  operationId: postCases\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/cases/status-by-audit\n  method: post\n  operationId: postCasesStatusByAudit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/cross-border-risk\n  method: post\n  operationId: postCrossBorderRisk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/datasets\n  method: get\n  operationId: getDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/directory/entities\n  method: get\n  operationId: getDirectoryEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/directory/entities\n  method: post\n  operationId: postDirectoryEntities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/directory/entities\n  method: patch\n  operationId: patchDirectoryEntities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/directory/entities\n  method: delete\n  operationId: deleteDirectoryEntities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/directory/rescreen\n  method: post\n  operationId: postDirectoryRescreen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/directory/teams\n  method: get\n  operationId: getDirectoryTeams\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/evidence-hub/domains\n  method: get\n  operationId: getEvidenceHubDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/evidence-hub/records/{id}\n  method: get\n  operationId: getEvidenceHubRecordsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/evidence-hub/records\n  method: get\n  operationId: getEvidenceHubRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/evidence-hub/records\n  method: post\n  operationId: postEvidenceHubRecords\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/export\n  method: get\n  operationId: getExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/salesforce/screen\n  method: post\n  operationId: postIntegrationsSalesforceScreen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/integrations/sap-gts/automation\n  method: get\n  operationId: getIntegrationsSapGtsAutomation\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/sap-gts/automation\n  method: post\n  operationId: postIntegrationsSapGtsAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/integrations/sap-gts\n  method: get\n  operationId: getIntegrationsSapGts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/sap-gts/sync\n  method: post\n  operationId: postIntegrationsSapGtsSync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys/{id}/revoke\n  method: post\n  operationId: postKeysIdRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/keys/{id}/revoke\n  method: delete\n  operationId: deleteKeysIdRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/keys\n  method: get\n  operationId: getKeys\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: post\n  operationId: postKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys\n  method: delete\n  operationId: deleteKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ownership/check\n  method: get\n  operationId: getOwnershipCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/ping\n  method: get\n  operationId: getPing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rescreen/cohorts\n  method: get\n  operationId: getRescreenCohorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rescreen/cohorts\n  method: post\n  operationId: postRescreenCohorts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rescreen/cohorts\n  method: delete\n  operationId: deleteRescreenCohorts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rescreen/jobs\n  method: get\n  operationId: getRescreenJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rescreen/jobs\n  method: post\n  operationId: postRescreenJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rescreen/jobs\n  method: patch\n  operationId: patchRescreenJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rescreen/jobs\n  method: delete\n  operationId: deleteRescreenJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rescreen/runs\n  method: get\n  operationId: getRescreenRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rescreen/runs\n  method: post\n  operationId: postRescreenRuns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /api/v1/sanctions/keys/{id}\n  method: get\n  operationId: getSanctionsKeysId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sanctions/keys/{id}\n  method: patch\n  operationId: patchSanctionsKeysId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sanctions/list-changes\n  method: get\n  operationId: getSanctionsListChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sanctions/lists/{listKey}/entries/{entryId}\n  method: get\n  operationId: getSanctionsListEntry\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sanctions/lists\n  method: get\n  operationId: getSanctionsListStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sanctions/receipt-key\n  method: get\n  operationId: getSanctionsReceiptKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sanctions/screen\n  method: post\n  operationId: postSanctionsScreen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sanctions/sub-accounts/{id}\n\
  \  method: delete\n  operationId: deleteSanctionsSubAccountsId\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/sanctions/sub-accounts\n  method: get\n  operationId: getSanctionsSubAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sanctions/sub-accounts\n  method: post\n  operationId: postSanctionsSubAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/sanctions/usage\n  method: get\n  operationId: getSanctionsUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screen\n  method: post\n  operationId: postScreen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/settings\n  method: get\n  operationId: getSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/settings\n  method: put\n  operationId: putSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/team/{teamId}/members\n  method: get\n  operationId: getTeamTeamIdMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/team/{teamId}/members\n  method: put\n  operationId: putTeamTeamIdMembers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/team/{teamId}/members\n  method: delete\n  operationId: deleteTeamTeamIdMembers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/team\n  method: get\n  operationId: getTeam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/team\n  method: post\n  operationId: postTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/usage/summary\n  method: get\n  operationId: getUsageSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/deliveries\n  method: get\n  operationId: getWebhooksDeliveries\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/endpoints\n  method: get\n  operationId: getWebhooksEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/endpoints\n  method: post\n  operationId: postWebhooksEndpoints\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/endpoints\n  method: patch\n  operationId: patchWebhooksEndpoints\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/endpoints\n  method: delete\n  operationId: deleteWebhooksEndpoints\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/test-fire\n  method: get\n  operationId: getWebhooksTestFire\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/test-fire\n  method: post\n  operationId: postWebhooksTestFire\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/matchaudit-io/agentic-access/matchaudit-io-agentic-access.yml
summary_line: 83 operations · 39 acting · 4 human-in-the-loop
tags:
- Company
- Sanctions Screening
- Compliance
- KYC
- Restricted Party Screening
- Fintech
- MCP
- RegTech
---
