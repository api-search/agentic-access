---
acting_count: 37
action_class_counts:
  acting: 37
  connected: 56
api_specs:
- filename: huntress-accounts-api-openapi.yml
  format: yaml
  label: Huntress Accounts API
  slug: huntress-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-accounts-api-openapi.yml
- filename: huntress-actor-api-openapi.yml
  format: yaml
  label: Huntress Actor API
  slug: huntress-actor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-actor-api-openapi.yml
- filename: huntress-agents-api-openapi.yml
  format: yaml
  label: Huntress Agents API
  slug: huntress-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-agents-api-openapi.yml
- filename: huntress-escalations-api-openapi.yml
  format: yaml
  label: Huntress Escalations API
  slug: huntress-escalations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-escalations-api-openapi.yml
- filename: huntress-external-recon-api-openapi.yml
  format: yaml
  label: Huntress External Recon API
  slug: huntress-external-recon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-external-recon-api-openapi.yml
- filename: huntress-identities-api-openapi.yml
  format: yaml
  label: Huntress Identities API
  slug: huntress-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-identities-api-openapi.yml
- filename: huntress-incident-reports-api-openapi.yml
  format: yaml
  label: Huntress Incident Reports API
  slug: huntress-incident-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-incident-reports-api-openapi.yml
- filename: huntress-invoices-api-openapi.yml
  format: yaml
  label: Huntress Invoices API
  slug: huntress-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-invoices-api-openapi.yml
- filename: huntress-known-vpns-api-openapi.yml
  format: yaml
  label: Huntress Known VPNs API
  slug: huntress-known-vpns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-known-vpns-api-openapi.yml
- filename: huntress-organizations-api-openapi.yml
  format: yaml
  label: Huntress Organizations API
  slug: huntress-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-organizations-api-openapi.yml
- filename: huntress-platform-actions-api-openapi.yml
  format: yaml
  label: Huntress Platform Actions API
  slug: huntress-platform-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-platform-actions-api-openapi.yml
- filename: huntress-reseller-api-openapi.yml
  format: yaml
  label: Huntress Reseller API
  slug: huntress-reseller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-reseller-api-openapi.yml
- filename: huntress-siem-api-openapi.yml
  format: yaml
  label: Huntress SIEM API
  slug: huntress-siem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-siem-api-openapi.yml
- filename: huntress-signals-api-openapi.yml
  format: yaml
  label: Huntress Signals API
  slug: huntress-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-signals-api-openapi.yml
- filename: huntress-summary-reports-api-openapi.yml
  format: yaml
  label: Huntress Summary Reports API
  slug: huntress-summary-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-summary-reports-api-openapi.yml
- filename: huntress-unwanted-access-rules-api-openapi.yml
  format: yaml
  label: Huntress Unwanted Access Rules API
  slug: huntress-unwanted-access-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-unwanted-access-rules-api-openapi.yml
- filename: huntress-users-api-openapi.yml
  format: yaml
  label: Huntress Users API
  slug: huntress-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-users-api-openapi.yml
- filename: huntress-pdf-reports-api-openapi.yml
  format: yaml
  label: Huntress PDF Reports API
  slug: huntress-pdf-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-pdf-reports-api-openapi.yml
- filename: huntress-posture-assessments-api-openapi.yml
  format: yaml
  label: Huntress Posture Assessments API
  slug: huntress-posture-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-posture-assessments-api-openapi.yml
- filename: huntress-remote-access-api-openapi.yml
  format: yaml
  label: Huntress Remote Access API
  slug: huntress-remote-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-remote-access-api-openapi.yml
- filename: huntress-security-controls-api-openapi.yml
  format: yaml
  label: Huntress Security Controls API
  slug: huntress-security-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-security-controls-api-openapi.yml
- filename: huntress-trials-api-openapi.yml
  format: yaml
  label: Huntress Trials API
  slug: huntress-trials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-trials-api-openapi.yml
consequence_counts:
  read: 56
  safety-critical: 1
  write: 36
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Huntress Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/accounts/{account_id}
operation_count: 93
overview: 'Huntress exposes 93 API operations that an AI agent could call, of which 37 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 56 read, 36 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Huntress
provider_slug: huntress
slug: huntress-agentic-access
source_filename: huntress-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/huntress-accounts-api-openapi.yml, openapi/huntress-actor-api-openapi.yml, openapi/huntress-agents-api-openapi.yml,\n  openapi/huntress-escalations-api-openapi.yml, openapi/huntress-external-recon-api-openapi.yml,\n  openapi/huntress-identities-api-openapi.yml, openapi/huntress-incident-reports-api-openapi.yml,\n  openapi/huntress-invoices-api-openapi.yml, openapi/huntress-known-vpns-api-openapi.yml, openapi/huntress-organizations-api-openapi.yml,\n  openapi/huntress-platform-actions-api-openapi.yml, openapi/huntress-reseller-api-openapi.yml,\n  openapi/huntress-siem-api-openapi.yml, openapi/huntress-signals-api-openapi.yml, openapi/huntress-summary-reports-api-openapi.yml,\n  openapi/huntress-unwanted-access-rules-api-openapi.yml, openapi/huntress-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing\
  \ this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 93\n  by_action_class:\n    connected: 56\n    acting: 37\n  by_consequence:\n    read: 56\n    write: 36\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/account\n  method: get\n  operationId: getV1Account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/actor\n  method: get\n  operationId: getV1Actor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/agents\n  method: get\n  operationId: getV1Agents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  \    scope:\n    - basic_auth\n- path: /v1/agents/{id}\n  method: get\n  operationId: getV1AgentsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/agents/{id}\n  method: patch\n  operationId: UpdateAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/agents/{id}\n  method: delete\n  operationId: UninstallAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  \    scope:\n    - basic_auth\n- path: /v1/agents/{id}/isolation\n  method: post\n  operationId: IsolateAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/agents/{id}/isolation\n  method: delete\n  operationId: ReleaseAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/escalations\n  method: get\n  operationId: getV1Escalations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/escalations/{id}\n  method: get\n  operationId: getV1EscalationsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/escalations/{id}/resolution\n  method: post\n  operationId: EscalationResolutionParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/external_ports\n  method: get\n  operationId: getV1ExternalPorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/external_ports/{id}\n\
  \  method: get\n  operationId: getV1ExternalPortsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/identities\n  method: get\n  operationId: getV1Identities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/identities/{id}\n  method: get\n  operationId: getV1IdentitiesId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/incident_reports\n  method: get\n  operationId: getV1IncidentReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/incident_reports/{id}\n\
  \  method: get\n  operationId: getV1IncidentReportsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/incident_reports/{id}/resolution\n  method: post\n  operationId: postV1IncidentReportsIdResolution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/incident_reports/{incident_report_id}/remediations\n  method: get\n  operationId: getV1IncidentReportsIncidentReportIdRemediations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/incident_reports/{incident_report_id}/remediations/{remediation_id}\n\
  \  method: get\n  operationId: getV1IncidentReportsIncidentReportIdRemediationsRemediationId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/incident_reports/{incident_report_id}/remediations/bulk_approval\n  method: post\n  operationId: postV1IncidentReportsIncidentReportIdRemediationsBulkApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/incident_reports/{incident_report_id}/remediations/bulk_rejection\n  method: post\n  operationId: RemediationBulkRejectionParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/invoices\n  method: get\n  operationId: getV1Invoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/invoices/{id}\n  method: get\n  operationId: getV1InvoicesId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/known_vpns\n  method: get\n  operationId: getV1KnownVpns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/organizations\n  method: get\n  operationId: getV1Organizations\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/organizations\n  method: post\n  operationId: OrganizationCreationParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/organizations/{id}\n  method: get\n  operationId: getV1OrganizationsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/organizations/{id}\n  method: patch\n  operationId: OrganizationUpdateParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/organizations/{id}\n  method: delete\n  operationId: deleteV1OrganizationsId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/platform_actions\n  method: get\n  operationId: getV1PlatformActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/platform_actions/{id}\n  method: get\n  operationId: getV1PlatformActionsId\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/reseller/invoices\n  method: get\n  operationId: getV1ResellerInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/reseller/invoices/{id}\n  method: get\n  operationId: getV1ResellerInvoicesId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/reseller/invoices/{id}/account_usage_line_items\n  method: get\n  operationId: getV1ResellerInvoicesIdAccountUsageLineItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path:\
  \ /v1/reseller/invoices/{id}/organization_usage_line_items\n  method: get\n  operationId: getV1ResellerInvoicesIdOrganizationUsageLineItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/reseller/subscriptions\n  method: get\n  operationId: getV1ResellerSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/reseller/subscriptions\n  method: post\n  operationId: SubscriptionCreationParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path:\
  \ /v1/reseller/subscriptions/{id}\n  method: get\n  operationId: getV1ResellerSubscriptionsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/reseller/subscriptions/{id}\n  method: patch\n  operationId: SubscriptionUpdateParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/reseller/subscriptions/{id}/upgrade\n  method: post\n  operationId: SubscriptionUpgradeParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/accounts\n  method: get\n  operationId: getV1Accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/accounts\n  method: post\n  operationId: AccountCreationParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}\n  method: get\n  operationId: getV1AccountsAccountId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}\n\
  \  method: patch\n  operationId: AccountUpdateParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}\n  method: delete\n  operationId: deleteV1AccountsAccountId\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/agents\n  method: get\n  operationId: getV1AccountsAccountIdAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/agents/{id}\n  method: get\n  operationId: getV1AccountsAccountIdAgentsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/agents/{id}\n  method: patch\n  operationId: UpdateAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/agents/{id}\n  method: delete\n  operationId: UninstallAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/agents/{id}/isolation\n  method: post\n  operationId: IsolateAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/agents/{id}/isolation\n  method: delete\n  operationId: ReleaseAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/external_ports\n\
  \  method: get\n  operationId: getV1AccountsAccountIdExternalPorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/external_ports/{id}\n  method: get\n  operationId: getV1AccountsAccountIdExternalPortsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/invoices\n  method: get\n  operationId: getV1AccountsAccountIdInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/invoices/{id}\n  method: get\n  operationId: getV1AccountsAccountIdInvoicesId\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/incident_reports\n  method: get\n  operationId: getV1AccountsAccountIdIncidentReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/incident_reports/{id}\n  method: get\n  operationId: getV1AccountsAccountIdIncidentReportsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/incident_reports/{id}/resolution\n  method: post\n  operationId: postV1AccountsAccountIdIncidentReportsIdResolution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/memberships\n  method: get\n  operationId: getV1AccountsAccountIdMemberships\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/memberships\n  method: post\n  operationId: MembershipCreationParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/memberships/{id}\n  method: get\n  operationId: getV1AccountsAccountIdMembershipsId\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/memberships/{id}\n  method: delete\n  operationId: deleteV1AccountsAccountIdMembershipsId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/memberships/{id}\n  method: patch\n  operationId: MembershipUpdateParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n\
  - path: /v1/accounts/{account_id}/organizations\n  method: get\n  operationId: getV1AccountsAccountIdOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/organizations\n  method: post\n  operationId: OrganizationCreationParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/organizations/{id}\n  method: get\n  operationId: getV1AccountsAccountIdOrganizationsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n\
  - path: /v1/accounts/{account_id}/organizations/{id}\n  method: patch\n  operationId: OrganizationUpdateParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/organizations/{id}\n  method: delete\n  operationId: deleteV1AccountsAccountIdOrganizationsId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/incident_reports/{incident_report_id}/remediations\n  method: get\n  operationId: getV1AccountsAccountIdIncidentReportsIncidentReportIdRemediations\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/incident_reports/{incident_report_id}/remediations/{remediation_id}\n  method: get\n  operationId: getV1AccountsAccountIdIncidentReportsIncidentReportIdRemediationsRemediationId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/incident_reports/{incident_report_id}/remediations/bulk_approval\n  method: post\n  operationId: postV1AccountsAccountIdIncidentReportsIncidentReportIdRemediationsBulkApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/incident_reports/{incident_report_id}/remediations/bulk_rejection\n  method: post\n  operationId: RemediationBulkRejectionParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/reports\n  method: get\n  operationId: getV1AccountsAccountIdReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/reports/{id}\n  method: get\n  operationId: getV1AccountsAccountIdReportsId\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/signals\n  method: get\n  operationId: getV1AccountsAccountIdSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/accounts/{account_id}/signals/{id}\n  method: get\n  operationId: getV1AccountsAccountIdSignalsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/actor\n  method: get\n  operationId: getV1Actor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/siem/query\n  method: post\n  operationId: postV1SiemQuery\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/signals\n  method: get\n  operationId: getV1Signals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/signals/{id}\n  method: get\n  operationId: getV1SignalsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/reports\n  method: get\n  operationId: getV1Reports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n    scope:\n    - basic_auth\n- path: /v1/reports/{id}\n  method: get\n  operationId: getV1ReportsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/unwanted_access_rules\n  method: get\n  operationId: getV1UnwantedAccessRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/unwanted_access_rules\n  method: post\n  operationId: UnwantedAccessRuleCreationParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/unwanted_access_rules/{id}\n\
  \  method: get\n  operationId: getV1UnwantedAccessRulesId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/unwanted_access_rules/{id}\n  method: delete\n  operationId: deleteV1UnwantedAccessRulesId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/unwanted_access_rules/{id}\n  method: patch\n  operationId: UnwantedAccessRuleUpdateParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n    scope:\n    - basic_auth\n- path: /v1/memberships\n  method: get\n  operationId: getV1Memberships\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/memberships\n  method: post\n  operationId: MembershipCreationParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/memberships/{id}\n  method: get\n  operationId: getV1MembershipsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - basic_auth\n- path: /v1/memberships/{id}\n  method: delete\n \
  \ operationId: deleteV1MembershipsId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n- path: /v1/memberships/{id}\n  method: patch\n  operationId: MembershipUpdateParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - basic_auth\n"
source_yaml_url: https://artifacts.apis.io/huntress/agentic-access/huntress-agentic-access.yml
summary_line: 93 operations · 37 acting · 1 human-in-the-loop
tags:
- Company
- Security
- Cybersecurity
- Managed Detection and Response
- Endpoint Security
- SOC
- SIEM
- Identity Threat Detection
- MSP
- Webhook
---
