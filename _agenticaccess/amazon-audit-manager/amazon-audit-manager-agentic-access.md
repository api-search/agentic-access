---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 31
api_specs:
- filename: amazon-audit-manager-assessments-api-openapi.yml
  format: yaml
  label: Amazon Audit Manager Assessments API
  slug: amazon-audit-manager-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-audit-manager/openapi/amazon-audit-manager-assessments-api-openapi.yml
- filename: amazon-audit-manager-controls-api-openapi.yml
  format: yaml
  label: Amazon Audit Manager Controls API
  slug: amazon-audit-manager-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-audit-manager/openapi/amazon-audit-manager-controls-api-openapi.yml
- filename: amazon-audit-manager-evidence-api-openapi.yml
  format: yaml
  label: Amazon Audit Manager Evidence API
  slug: amazon-audit-manager-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-audit-manager/openapi/amazon-audit-manager-evidence-api-openapi.yml
- filename: amazon-audit-manager-frameworks-api-openapi.yml
  format: yaml
  label: Amazon Audit Manager Frameworks API
  slug: amazon-audit-manager-frameworks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-audit-manager/openapi/amazon-audit-manager-frameworks-api-openapi.yml
- filename: amazon-audit-manager-reports-api-openapi.yml
  format: yaml
  label: Amazon Audit Manager Reports API
  slug: amazon-audit-manager-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-audit-manager/openapi/amazon-audit-manager-reports-api-openapi.yml
- filename: amazon-audit-manager-settings-api-openapi.yml
  format: yaml
  label: Amazon Audit Manager Settings API
  slug: amazon-audit-manager-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-audit-manager/openapi/amazon-audit-manager-settings-api-openapi.yml
- filename: amazon-audit-manager-account-api-openapi.yml
  format: yaml
  label: Amazon Audit Manager Audit Manager Account API
  slug: amazon-audit-manager-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-audit-manager/openapi/amazon-audit-manager-account-api-openapi.yml
- filename: amazon-audit-manager-assessmentframeworksharerequests-api-openapi.yml
  format: yaml
  label: Amazon Audit Manager Audit Manager Assessmentframeworksharerequests API
  slug: amazon-audit-manager-assessmentframeworksharerequests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-audit-manager/openapi/amazon-audit-manager-assessmentframeworksharerequests-api-openapi.yml
- filename: amazon-audit-manager-delegations-api-openapi.yml
  format: yaml
  label: Amazon Audit Manager Audit Manager Delegations API
  slug: amazon-audit-manager-delegations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-audit-manager/openapi/amazon-audit-manager-delegations-api-openapi.yml
- filename: amazon-audit-manager-insights-api-openapi.yml
  format: yaml
  label: Amazon Audit Manager Audit Manager Insights API
  slug: amazon-audit-manager-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-audit-manager/openapi/amazon-audit-manager-insights-api-openapi.yml
- filename: amazon-audit-manager-operations-api-openapi.yml
  format: yaml
  label: Amazon Audit Manager Audit Manager Operations API
  slug: amazon-audit-manager-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-audit-manager/openapi/amazon-audit-manager-operations-api-openapi.yml
- filename: amazon-audit-manager-tags-api-openapi.yml
  format: yaml
  label: Amazon Audit Manager Audit Manager Tags API
  slug: amazon-audit-manager-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-audit-manager/openapi/amazon-audit-manager-tags-api-openapi.yml
consequence_counts:
  read: 31
  safety-critical: 6
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Audit Manager Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /assessments/{assessmentId}/controlSets/{controlSetId}/controls/{controlId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /assessments/{assessmentId}/controlSets/{controlSetId}/controls/{controlId}/evidence
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /assessments/{assessmentId}/controlSets/{controlSetId}/status
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /controls
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /controls/{controlId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /controls/{controlId}
operation_count: 62
overview: 'Amazon Audit Manager exposes 62 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read, 25 write, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Audit Manager
provider_slug: amazon-audit-manager
slug: amazon-audit-manager-agentic-access
source_filename: amazon-audit-manager-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-audit-manager-account-api-openapi.yml, openapi/amazon-audit-manager-assessmentframeworksharerequests-api-openapi.yml,\n  openapi/amazon-audit-manager-assessments-api-openapi.yml, openapi/amazon-audit-manager-controls-api-openapi.yml,\n  openapi/amazon-audit-manager-delegations-api-openapi.yml, openapi/amazon-audit-manager-evidence-api-openapi.yml,\n  openapi/amazon-audit-manager-frameworks-api-openapi.yml, openapi/amazon-audit-manager-insights-api-openapi.yml,\n  openapi/amazon-audit-manager-operations-api-openapi.yml, openapi/amazon-audit-manager-reports-api-openapi.yml,\n  openapi/amazon-audit-manager-settings-api-openapi.yml, openapi/amazon-audit-manager-tags-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\n\
  summary:\n  operations: 62\n  by_action_class:\n    acting: 31\n    connected: 31\n  by_consequence:\n    write: 25\n    read: 31\n    safety-critical: 6\n  human_in_the_loop_required: 6\noperations:\n- path: /account/deregisterAccount\n  method: post\n  operationId: DeregisterAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/deregisterOrganizationAdminAccount\n  method: post\n  operationId: DeregisterOrganizationAdminAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/status\n  method: get\n\
  \  operationId: GetAccountStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/organizationAdminAccount\n  method: get\n  operationId: GetOrganizationAdminAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/registerAccount\n  method: post\n  operationId: RegisterAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/registerOrganizationAdminAccount\n  method: post\n  operationId: RegisterOrganizationAdminAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessmentFrameworkShareRequests/{requestId}\n  method: delete\n  operationId: DeleteAssessmentFrameworkShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessmentFrameworkShareRequests/{requestId}\n  method: put\n  operationId: UpdateAssessmentFrameworkShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessmentFrameworkShareRequests\n\
  \  method: get\n  operationId: ListAssessmentFrameworkShareRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessments\n  method: post\n  operationId: CreateAssessment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessments\n  method: get\n  operationId: ListAssessments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessments/{assessmentId}\n  method: delete\n  operationId: DeleteAssessment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessments/{assessmentId}\n  method: get\n  operationId: GetAssessment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessments/{assessmentId}\n  method: put\n  operationId: UpdateAssessment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /controls\n  method: post\n  operationId: CreateControl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n\
  \      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /controls\n  method: get\n  operationId: ListControls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /controls/{controlId}\n  method: delete\n  operationId: DeleteControl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /controls/{controlId}\n  method: get\n  operationId: GetControl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /controls/{controlId}\n  method: put\n  operationId: UpdateControl\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /assessments/{assessmentId}/controlSets/{controlSetId}/controls/{controlId}\n  method: put\n  operationId: UpdateAssessmentControl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /assessments/{assessmentId}/delegations\n  method: post\n  operationId: BatchCreateDelegationByAssessment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessments/{assessmentId}/delegations\n  method: put\n  operationId: BatchDeleteDelegationByAssessment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /delegations\n  method: get\n  operationId: GetDelegations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessments/{assessmentId}/controlSets/{controlSetId}/controls/{controlId}/evidence\n  method: post\n  operationId: BatchImportEvidenceToAssessmentControl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /assessments/{assessmentId}/controlSets/{controlSetId}/evidenceFolders/{evidenceFolderId}/evidence/{evidenceId}\n  method: get\n  operationId: GetEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessments/{assessmentId}/controlSets/{controlSetId}/evidenceFolders/{evidenceFolderId}/evidence\n  method: get\n  operationId: GetEvidenceByEvidenceFolder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessmentFrameworks\n  method: post\n  operationId: CreateAssessmentFramework\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessmentFrameworks\n  method: get\n  operationId: ListAssessmentFrameworks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessmentFrameworks/{frameworkId}\n  method: delete\n  operationId: DeleteAssessmentFramework\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessmentFrameworks/{frameworkId}\n  method: get\n  operationId: GetAssessmentFramework\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessmentFrameworks/{frameworkId}\n  method: put\n  operationId: UpdateAssessmentFramework\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /insights\n  method: get\n  operationId: GetInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/assessments/{assessmentId}\n  method: get\n  operationId: GetInsightsByAssessment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/controls-by-assessment\n  method: get\n  operationId: ListAssessmentControlInsightsByControlDomain\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/control-domains\n  method: get\n  operationId: ListControlDomainInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/control-domains-by-assessment\n  method: get\n  operationId: ListControlDomainInsightsByAssessment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/controls\n  method: get\n  operationId: ListControlInsightsByControlDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessments/{assessmentId}/associateToAssessmentReport\n  method: put\n  operationId: AssociateAssessmentReportEvidenceFolder\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessments/{assessmentId}/batchAssociateToAssessmentReport\n  method: put\n  operationId: BatchAssociateAssessmentReportEvidence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessments/{assessmentId}/batchDisassociateFromAssessmentReport\n  method: put\n  operationId: BatchDisassociateAssessmentReportEvidence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessments/{assessmentId}/disassociateFromAssessmentReport\n  method: put\n  operationId: DisassociateAssessmentReportEvidenceFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessments/{assessmentId}/reports/{assessmentReportId}/url\n  method: get\n  operationId: GetAssessmentReportUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessments/{assessmentId}/changelogs\n  method: get\n  operationId: GetChangeLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /evidenceFileUploadUrl\n  method: get\n  operationId: GetEvidenceFileUploadUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessments/{assessmentId}/controlSets/{controlSetId}/evidenceFolders/{evidenceFolderId}\n  method: get\n  operationId: GetEvidenceFolder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessments/{assessmentId}/evidenceFolders\n  method: get\n  operationId: GetEvidenceFoldersByAssessment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessments/{assessmentId}/evidenceFolders-by-assessment-control/{controlSetId}/{controlId}\n  method: get\n  operationId: GetEvidenceFoldersByAssessmentControl\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /services\n  method: get\n  operationId: GetServicesInScope\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessmentReports\n  method: get\n  operationId: ListAssessmentReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessmentReports/integrity\n  method: post\n  operationId: ValidateAssessmentReportIntegrity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataSourceKeywords\n  method: get\n  operationId: ListKeywordsForDataSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notifications\n  method: get\n  operationId: ListNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessmentFrameworks/{frameworkId}/shareRequests\n  method: post\n  operationId: StartAssessmentFrameworkShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessments/{assessmentId}/controlSets/{controlSetId}/status\n  method: put\n  operationId: UpdateAssessmentControlSetStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n\
  \      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /assessments/{assessmentId}/status\n  method: put\n  operationId: UpdateAssessmentStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessments/{assessmentId}/reports\n  method: post\n  operationId: CreateAssessmentReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessments/{assessmentId}/reports/{assessmentReportId}\n  method: delete\n  operationId: DeleteAssessmentReport\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/{attribute}\n  method: get\n  operationId: GetSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settings\n  method: put\n  operationId: UpdateSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{resourceArn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{resourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{resourceArn}\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-audit-manager/agentic-access/amazon-audit-manager-agentic-access.yml
summary_line: 62 operations · 31 acting · 6 human-in-the-loop
tags:
- Amazon Audit Manager
- Compliance
- Audit
- Risk Management
- Amazon Web Services
---
