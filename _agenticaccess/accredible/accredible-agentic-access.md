---
acting_count: 38
action_class_counts:
  acting: 38
  connected: 26
api_specs:
- filename: accredible-analytics-api-openapi.yml
  format: yaml
  label: Accredible Analytics API
  slug: accredible-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accredible/openapi/accredible-analytics-api-openapi.yml
- filename: accredible-credentials-api-openapi.yml
  format: yaml
  label: Accredible Credentials API
  slug: accredible-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accredible/openapi/accredible-credentials-api-openapi.yml
- filename: accredible-departments-api-openapi.yml
  format: yaml
  label: Accredible Departments API
  slug: accredible-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accredible/openapi/accredible-departments-api-openapi.yml
- filename: accredible-designs-api-openapi.yml
  format: yaml
  label: Accredible Designs API
  slug: accredible-designs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accredible/openapi/accredible-designs-api-openapi.yml
- filename: accredible-evidence-items-api-openapi.yml
  format: yaml
  label: Accredible Evidence Items API
  slug: accredible-evidence-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accredible/openapi/accredible-evidence-items-api-openapi.yml
- filename: accredible-groups-api-openapi.yml
  format: yaml
  label: Accredible Groups API
  slug: accredible-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accredible/openapi/accredible-groups-api-openapi.yml
- filename: accredible-references-api-openapi.yml
  format: yaml
  label: Accredible References API
  slug: accredible-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accredible/openapi/accredible-references-api-openapi.yml
- filename: accredible-sso-api-openapi.yml
  format: yaml
  label: Accredible SSO API
  slug: accredible-sso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accredible/openapi/accredible-sso-api-openapi.yml
- filename: accredible-team-members-api-openapi.yml
  format: yaml
  label: Accredible Team Members API
  slug: accredible-team-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accredible/openapi/accredible-team-members-api-openapi.yml
- filename: accredible-attributes-api-openapi.yml
  format: yaml
  label: Accredible Attributes API
  slug: accredible-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accredible/openapi/accredible-attributes-api-openapi.yml
- filename: accredible-collections-api-openapi.yml
  format: yaml
  label: Accredible Collections API
  slug: accredible-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accredible/openapi/accredible-collections-api-openapi.yml
- filename: accredible-data-exports-api-openapi.yml
  format: yaml
  label: Accredible Data Exports API
  slug: accredible-data-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accredible/openapi/accredible-data-exports-api-openapi.yml
- filename: accredible-issuers-api-openapi.yml
  format: yaml
  label: Accredible Issuers API
  slug: accredible-issuers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accredible/openapi/accredible-issuers-api-openapi.yml
- filename: accredible-skills-frameworks-api-openapi.yml
  format: yaml
  label: Accredible Skills Frameworks API
  slug: accredible-skills-frameworks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accredible/openapi/accredible-skills-frameworks-api-openapi.yml
consequence_counts:
  read: 26
  write: 38
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Accredible Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 64
overview: 'Accredible exposes 64 API operations that an AI agent could call, of which 38 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read and 38 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Accredible
provider_slug: accredible
slug: accredible-agentic-access
source_filename: accredible-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/accredible-analytics-api-openapi.yml, openapi/accredible-attributes-api-openapi.yml,\n  openapi/accredible-collections-api-openapi.yml, openapi/accredible-credentials-api-openapi.yml,\n  openapi/accredible-data-exports-api-openapi.yml, openapi/accredible-departments-api-openapi.yml,\n  openapi/accredible-designs-api-openapi.yml, openapi/accredible-evidence-items-api-openapi.yml,\n  openapi/accredible-groups-api-openapi.yml, openapi/accredible-issuers-api-openapi.yml, openapi/accredible-references-api-openapi.yml,\n  openapi/accredible-skills-frameworks-api-openapi.yml, openapi/accredible-sso-api-openapi.yml,\n  openapi/accredible-team-members-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\n\
  summary:\n  operations: 64\n  by_action_class:\n    connected: 26\n    acting: 38\n  by_consequence:\n    read: 26\n    write: 38\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/analytics\n  method: get\n  operationId: IndexAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attribute_keys\n  method: post\n  operationId: CreateANewCustomAttributeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/attribute_keys/search\n  method: post\n  operationId: SearchForAttributeKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/collections\n  method: post\n  operationId: CreateACollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{collection_id}\n  method: put\n  operationId: UpdateACollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{collection_id}\n  method: delete\n  operationId: DeleteACollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/search\n  method: post\n  operationId: SearchForCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials\n  method: post\n  operationId: CreateANewCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials/bulk_create\n  method: post\n  operationId: BulkCreateCredentials(v1)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /v2/credentials/bulk_create\n  method: post\n  operationId: BulkCreateCredentials(v2)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials/{id}\n  method: get\n  operationId: ViewACredential\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/{id}\n  method: put\n  operationId: UpdateACredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials/{id}\n\
  \  method: delete\n  operationId: DeleteACredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/all_credentials\n  method: get\n  operationId: ViewManyCredentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/search\n  method: post\n  operationId: SearchForCredentials(v1)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/credentials/search\n  method: post\n  operationId: SearchForCredentials(v2)\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials/generate_pdf\n  method: post\n  operationId: GeneratePDFForCredentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials/generate_single_pdf/{id}\n  method: post\n  operationId: GeneratePDFForASingleCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/issuer/credential_redirect\n  method: get\n  operationId: RedirectToTheCredential\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/blockchain_data/{id}\n  method: get\n  operationId: VerifyBlockChainCredential(v1)\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/credentials/{id}/blockchain_data\n  method: get\n  operationId: VerifyBlockChainCredential(v2)\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/analytics/{id}\n  method: post\n  operationId: ViewCredentialAnalytics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data_exports\n  method: get\n  operationId: ViewAllDataExports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data_exports\n  method: post\n  operationId: CreateNewDataExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data_exports/{id}\n  method: get\n  operationId: ViewADataExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/departments\n  method:\
  \ post\n  operationId: CreateANewDepartment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/departments/{department_id}\n  method: get\n  operationId: ViewADepartment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/departments/{department_id}\n  method: put\n  operationId: UpdateADepartment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/departments/{department_id}\n  method: delete\n  operationId: DeleteADepartment\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/departments/search\n  method: post\n  operationId: SearchForDepartments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/designs\n  method: post\n  operationId: CreateADesign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/designs\n  method: get\n  operationId: ViewAllDesignsDEPRECATED\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/designs/{design_id}\n  method: get\n  operationId: ViewADesign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/designs/{design_id}\n  method: put\n  operationId: UpdateADesign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/designs/{design_id}\n  method: delete\n  operationId: DeleteADesign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/designs/{design_id}/copy\n  method: post\n  operationId: CopyADesign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/designs/search\n  method: post\n  operationId: SearchForDesigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/designs/{design_id}/preview\n  method: post\n  operationId: PreviewADesign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/designers/badge/initialize\n  method: post\n  operationId: InitializeEmbeddedBadgeDesigner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/designers/certificate/initialize\n  method: post\n  operationId: InitializeEmbeddedCertificateDesigner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials/{credential_id}/evidence_items\n  method: post\n  operationId: CreateANewEvidenceItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials/{credential_id}/evidence_items/{evidence_item_id}\n\
  \  method: get\n  operationId: ViewAnEvidenceItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/{credential_id}/evidence_items/{evidence_item_id}\n  method: put\n  operationId: UpdateAnEvidenceItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials/{credential_id}/evidence_items/{evidence_item_id}\n  method: delete\n  operationId: DeleteAnEvidenceItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/issuer/groups\n  method: post\n  operationId: CreateAGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/issuer/groups/{group_id}\n  method: get\n  operationId: ViewAGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/issuer/groups/{group_id}\n  method: put\n  operationId: UpdateAGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/issuer/groups/{group_id}\n  method: delete\n  operationId:\
  \ DeleteAGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/issuer/groups/{group_id}/clone\n  method: post\n  operationId: CloneAGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/issuer/all_groups\n  method: get\n  operationId: ViewAllGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/issuer/groups/search\n  method: post\n  operationId: SearchForGroups\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skill_categories\n  method: get\n  operationId: ViewAllSkillCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/issuer/details\n  method: get\n  operationId: ViewAnIssuer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/{credential_id}/references\n  method: post\n  operationId: CreateANewReference\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials/{credential_id}/references/{reference_id}\n\
  \  method: get\n  operationId: ViewAReference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/{credential_id}/references/{reference_id}\n  method: put\n  operationId: UpdateAReference\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials/{credential_id}/references/{reference_id}\n  method: delete\n  operationId: DeleteAReference\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skill_frameworks\n\
  \  method: get\n  operationId: ViewAllSkillFrameworks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skill_frameworks/{skill_framework_id}/versions/{version_id}/skills\n  method: get\n  operationId: SearchSkillsInAFrameworkVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sso/generate_link\n  method: post\n  operationId: GenerateSSOLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team_members\n  method: post\n  operationId: CreateATeamMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team_members/{id}\n  method: get\n  operationId: ViewATeamMember\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/team_members/{id}\n  method: put\n  operationId: UpdateATeamMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team_members/{id}\n  method: delete\n  operationId: DeleteATeamMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/accredible/agentic-access/accredible-agentic-access.yml
summary_line: 64 operations · 38 acting
tags:
- Digital Credentials
- Certificates
- Badges
- Open Badges
- Credentialing
- Verification
- Digital Badges
---
