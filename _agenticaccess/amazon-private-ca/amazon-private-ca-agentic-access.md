---
acting_count: 33
action_class_counts:
  acting: 33
  connected: 22
api_specs:
- filename: amazon-private-ca-aws-certificate-manager-private-certificate-authority-api-openapi.yml
  format: yaml
  label: Amazon Private CA AWS Certificate Manager Private Certificate Authority API
  slug: amazon-private-ca-aws-certificate-manager-private-certificate-authority-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-private-ca/openapi/amazon-private-ca-aws-certificate-manager-private-certificate-authority-api-openapi.yml
- filename: amazon-private-ca-accesscontrolentries-api-openapi.yml
  format: yaml
  label: Amazon Private CA Private Ca Accesscontrolentries API
  slug: amazon-private-ca-accesscontrolentries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-private-ca/openapi/amazon-private-ca-accesscontrolentries-api-openapi.yml
- filename: amazon-private-ca-connectors-api-openapi.yml
  format: yaml
  label: Amazon Private CA Private Ca Connectors API
  slug: amazon-private-ca-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-private-ca/openapi/amazon-private-ca-connectors-api-openapi.yml
- filename: amazon-private-ca-directoryregistrations-api-openapi.yml
  format: yaml
  label: Amazon Private CA Private Ca Directoryregistrations API
  slug: amazon-private-ca-directoryregistrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-private-ca/openapi/amazon-private-ca-directoryregistrations-api-openapi.yml
- filename: amazon-private-ca-operations-api-openapi.yml
  format: yaml
  label: Amazon Private CA Private Ca Operations API
  slug: amazon-private-ca-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-private-ca/openapi/amazon-private-ca-operations-api-openapi.yml
- filename: amazon-private-ca-serviceprincipalnames-api-openapi.yml
  format: yaml
  label: Amazon Private CA Private Ca Serviceprincipalnames API
  slug: amazon-private-ca-serviceprincipalnames-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-private-ca/openapi/amazon-private-ca-serviceprincipalnames-api-openapi.yml
- filename: amazon-private-ca-tags-api-openapi.yml
  format: yaml
  label: Amazon Private CA Private Ca Tags API
  slug: amazon-private-ca-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-private-ca/openapi/amazon-private-ca-tags-api-openapi.yml
- filename: amazon-private-ca-templates-api-openapi.yml
  format: yaml
  label: Amazon Private CA Private Ca Templates API
  slug: amazon-private-ca-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-private-ca/openapi/amazon-private-ca-templates-api-openapi.yml
consequence_counts:
  read: 22
  safety-critical: 4
  write: 29
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Private CA Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#RevokeCertificate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /templates/{TemplateArn}/accessControlEntries
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /templates/{TemplateArn}/accessControlEntries/{GroupSecurityIdentifier}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /templates/{TemplateArn}/accessControlEntries/{GroupSecurityIdentifier}
operation_count: 55
overview: 'Amazon Private CA exposes 55 API operations that an AI agent could call, of which 33 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 29 write, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Private CA
provider_slug: amazon-private-ca
slug: amazon-private-ca-agentic-access
source_filename: amazon-private-ca-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/amazon-private-ca-accesscontrolentries-api-openapi.yml, openapi/amazon-private-ca-aws-certificate-manager-private-certificate-authority-api-openapi.yml,\n  openapi/amazon-private-ca-connectors-api-openapi.yml, openapi/amazon-private-ca-directoryregistrations-api-openapi.yml,\n  openapi/amazon-private-ca-operations-api-openapi.yml, openapi/amazon-private-ca-serviceprincipalnames-api-openapi.yml,\n  openapi/amazon-private-ca-tags-api-openapi.yml, openapi/amazon-private-ca-templates-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 55\n  by_action_class:\n    acting: 33\n    connected: 22\n  by_consequence:\n    safety-critical: 4\n    read: 22\n    write: 29\n  human_in_the_loop_required:\
  \ 4\noperations:\n- path: /templates/{TemplateArn}/accessControlEntries\n  method: post\n  operationId: CreateTemplateGroupAccessControlEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /templates/{TemplateArn}/accessControlEntries\n  method: get\n  operationId: ListTemplateGroupAccessControlEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{TemplateArn}/accessControlEntries/{GroupSecurityIdentifier}\n  method: get\n  operationId: GetTemplateGroupAccessControlEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /templates/{TemplateArn}/accessControlEntries/{GroupSecurityIdentifier}\n  method: patch\n  operationId: UpdateTemplateGroupAccessControlEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /templates/{TemplateArn}/accessControlEntries/{GroupSecurityIdentifier}\n  method: delete\n  operationId: DeleteTemplateGroupAccessControlEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#CreateCertificateAuthority\n  method: post\n\
  \  operationId: CreateCertificateAuthority\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteCertificateAuthority\n  method: post\n  operationId: DeleteCertificateAuthority\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeCertificateAuthority\n  method: post\n  operationId: DescribeCertificateAuthority\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListCertificateAuthorities\n  method: post\n  operationId: ListCertificateAuthorities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#RestoreCertificateAuthority\n  method: post\n  operationId: RestoreCertificateAuthority\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#TagCertificateAuthority\n  method: post\n  operationId: TagCertificateAuthority\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /#UntagCertificateAuthority\n  method: post\n  operationId: UntagCertificateAuthority\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateCertificateAuthority\n  method: post\n  operationId: UpdateCertificateAuthority\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateCertificateAuthorityAuditReport\n  method: post\n  operationId: CreateCertificateAuthorityAuditReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeCertificateAuthorityAuditReport\n  method: post\n  operationId: DescribeCertificateAuthorityAuditReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreatePermission\n  method: post\n  operationId: CreatePermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeletePermission\n  method: post\n\
  \  operationId: DeletePermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListPermissions\n  method: post\n  operationId: ListPermissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#DeletePolicy\n  method: post\n  operationId: DeletePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetPolicy\n  method: post\n  operationId: GetPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutPolicy\n  method: post\n  operationId: PutPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetCertificate\n  method: post\n  operationId: GetCertificate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#RevokeCertificate\n  method: post\n  operationId: RevokeCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /#GetCertificateAuthorityCertificate\n  method: post\n  operationId: GetCertificateAuthorityCertificate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ImportCertificateAuthorityCertificate\n  method: post\n  operationId: ImportCertificateAuthorityCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetCertificateAuthorityCsr\n  method: post\n  operationId: GetCertificateAuthorityCsr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#IssueCertificate\n  method: post\n  operationId: IssueCertificate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListTags\n  method: post\n  operationId: ListTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connectors\n  method: post\n  operationId: CreateConnector\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connectors\n  method: get\n  operationId: ListConnectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /connectors/{ConnectorArn}\n  method: get\n  operationId: GetConnector\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connectors/{ConnectorArn}\n  method: delete\n  operationId: DeleteConnector\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /directoryRegistrations\n  method: post\n  operationId: CreateDirectoryRegistration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /directoryRegistrations\n  method: get\n  operationId: ListDirectoryRegistrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /directoryRegistrations/{DirectoryRegistrationArn}\n  method: get\n  operationId: GetDirectoryRegistration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /directoryRegistrations/{DirectoryRegistrationArn}\n  method: delete\n  operationId: DeleteDirectoryRegistration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#IssueCertificate\n  method: post\n  operationId: IssueCertificate\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /challengePasswords/{ChallengeArn}\n  method: get\n  operationId: GetChallengePassword\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /challenges\n  method: post\n  operationId: CreateChallenge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /challenges/{ChallengeArn}\n  method: delete\n  operationId: DeleteChallenge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /challengeMetadata/{ChallengeArn}\n  method: get\n  operationId: GetChallengeMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /challengeMetadata\n  method: get\n  operationId: ListChallengeMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /directoryRegistrations/{DirectoryRegistrationArn}/servicePrincipalNames/{ConnectorArn}\n  method: post\n  operationId: CreateServicePrincipalName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /directoryRegistrations/{DirectoryRegistrationArn}/servicePrincipalNames/{ConnectorArn}\n  method: get\n  operationId: GetServicePrincipalName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /directoryRegistrations/{DirectoryRegistrationArn}/servicePrincipalNames/{ConnectorArn}\n  method: delete\n  operationId: DeleteServicePrincipalName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /directoryRegistrations/{DirectoryRegistrationArn}/servicePrincipalNames\n  method: get\n  operationId: ListServicePrincipalNames\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListTags\n  method: post\n  operationId: ListTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{ResourceArn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{ResourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{ResourceArn}\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates\n  method: post\n  operationId: CreateTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates\n  method: get\n  operationId: ListTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{TemplateArn}\n  method: get\n  operationId: GetTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /templates/{TemplateArn}\n  method: patch\n  operationId: UpdateTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{TemplateArn}\n  method: delete\n  operationId: DeleteTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-private-ca/agentic-access/amazon-private-ca-agentic-access.yml
summary_line: 55 operations · 33 acting · 4 human-in-the-loop
tags:
- Amazon Web Services
- Certificate Authority
- Certificates
- PKI
- Security
- X.509
- TLS
- IoT
---
