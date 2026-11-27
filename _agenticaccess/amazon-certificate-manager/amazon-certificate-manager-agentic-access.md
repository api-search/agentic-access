---
acting_count: 29
action_class_counts:
  acting: 29
  connected: 11
api_specs:
- filename: amazon-certificate-manager-certificates-api-openapi.yml
  format: yaml
  label: Amazon Certificate Manager Certificates API
  slug: amazon-certificate-manager-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-certificate-manager/openapi/amazon-certificate-manager-certificates-api-openapi.yml
- filename: amazon-certificate-manager-acme-account-api-openapi.yml
  format: yaml
  label: Amazon Certificate Manager Certificate Manager Acme Account API
  slug: amazon-certificate-manager-acme-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-certificate-manager/openapi/amazon-certificate-manager-acme-account-api-openapi.yml
- filename: amazon-certificate-manager-acme-domain-validation-api-openapi.yml
  format: yaml
  label: Amazon Certificate Manager Certificate Manager Acme Domain Validation API
  slug: amazon-certificate-manager-acme-domain-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-certificate-manager/openapi/amazon-certificate-manager-acme-domain-validation-api-openapi.yml
- filename: amazon-certificate-manager-acme-endpoint-api-openapi.yml
  format: yaml
  label: Amazon Certificate Manager Certificate Manager Acme Endpoint API
  slug: amazon-certificate-manager-acme-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-certificate-manager/openapi/amazon-certificate-manager-acme-endpoint-api-openapi.yml
- filename: amazon-certificate-manager-acme-external-account-binding-api-openapi.yml
  format: yaml
  label: Amazon Certificate Manager Certificate Manager Acme External Account Binding API
  slug: amazon-certificate-manager-acme-external-account-binding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-certificate-manager/openapi/amazon-certificate-manager-acme-external-account-binding-api-openapi.yml
- filename: amazon-certificate-manager-operations-api-openapi.yml
  format: yaml
  label: Amazon Certificate Manager Certificate Manager Operations API
  slug: amazon-certificate-manager-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-certificate-manager/openapi/amazon-certificate-manager-operations-api-openapi.yml
- filename: amazon-certificate-manager-tag-api-openapi.yml
  format: yaml
  label: Amazon Certificate Manager Certificate Manager Tag API
  slug: amazon-certificate-manager-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-certificate-manager/openapi/amazon-certificate-manager-tag-api-openapi.yml
consequence_counts:
  read: 11
  safety-critical: 3
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Certificate Manager Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#RevokeAcmeAccount
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#RevokeAcmeExternalAccountBinding
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#RevokeCertificate
operation_count: 40
overview: 'Amazon Certificate Manager exposes 40 API operations that an AI agent could call, of which 29 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 26 write, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Certificate Manager
provider_slug: amazon-certificate-manager
slug: amazon-certificate-manager-agentic-access
source_filename: amazon-certificate-manager-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-certificate-manager-acme-account-api-openapi.yml, openapi/amazon-certificate-manager-acme-domain-validation-api-openapi.yml,\n  openapi/amazon-certificate-manager-acme-endpoint-api-openapi.yml, openapi/amazon-certificate-manager-acme-external-account-binding-api-openapi.yml,\n  openapi/amazon-certificate-manager-certificates-api-openapi.yml, openapi/amazon-certificate-manager-operations-api-openapi.yml,\n  openapi/amazon-certificate-manager-tag-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 40\n  by_action_class:\n    acting: 29\n    connected: 11\n  by_consequence:\n    write: 26\n    read: 11\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n\
  - path: /#DescribeAcmeAccount\n  method: post\n  operationId: DescribeAcmeAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListAcmeAccounts\n  method: post\n  operationId: ListAcmeAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#RevokeAcmeAccount\n  method: post\n  operationId: RevokeAcmeAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#CreateAcmeDomainValidation\n\
  \  method: post\n  operationId: CreateAcmeDomainValidation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteAcmeDomainValidation\n  method: post\n  operationId: DeleteAcmeDomainValidation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeAcmeDomainValidation\n  method: post\n  operationId: DescribeAcmeDomainValidation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListAcmeDomainValidations\n  method: post\n  operationId: ListAcmeDomainValidations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateAcmeDomainValidation\n  method: post\n  operationId: UpdateAcmeDomainValidation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateAcmeEndpoint\n  method: post\n  operationId: CreateAcmeEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteAcmeEndpoint\n  method: post\n  operationId: DeleteAcmeEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeAcmeEndpoint\n  method: post\n  operationId: DescribeAcmeEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListAcmeEndpoints\n  method: post\n  operationId: ListAcmeEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /#UpdateAcmeEndpoint\n  method: post\n  operationId: UpdateAcmeEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateAcmeExternalAccountBinding\n  method: post\n  operationId: CreateAcmeExternalAccountBinding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteAcmeExternalAccountBinding\n  method: post\n  operationId: DeleteAcmeExternalAccountBinding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeAcmeExternalAccountBinding\n  method: post\n  operationId: DescribeAcmeExternalAccountBinding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListAcmeExternalAccountBindings\n  method: post\n  operationId: ListAcmeExternalAccountBindings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#RevokeAcmeExternalAccountBinding\n  method: post\n  operationId: RevokeAcmeExternalAccountBinding\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#DeleteCertificate\n  method: post\n  operationId: DeleteCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeCertificate\n  method: post\n  operationId: DescribeCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ExportCertificate\n  method: post\n  operationId: ExportCertificate\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetCertificate\n  method: post\n  operationId: GetCertificate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ImportCertificate\n  method: post\n  operationId: ImportCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListCertificates\n  method: post\n  operationId: ListCertificates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /#RevokeCertificate\n  method: post\n  operationId: RevokeCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#SearchCertificates\n  method: post\n  operationId: SearchCertificates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#RequestCertificate\n  method: post\n  operationId: RequestCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /#RenewCertificate\n  method: post\n  operationId: RenewCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ResendValidationEmail\n  method: post\n  operationId: ResendValidationEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetAccountConfiguration\n  method: post\n  operationId: GetAccountConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutAccountConfiguration\n\
  \  method: post\n  operationId: PutAccountConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetAcmeExternalAccountBindingCredentials\n  method: post\n  operationId: GetAcmeExternalAccountBindingCredentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListCertificateDomainValidations\n  method: post\n  operationId: ListCertificateDomainValidations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#TagResource\n\
  \  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UntagResource\n  method: post\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateCertificateOptions\n  method: post\n  operationId: UpdateCertificateOptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /#AddTagsToCertificate\n  method: post\n  operationId: AddTagsToCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListTagsForCertificate\n  method: post\n  operationId: ListTagsForCertificate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListTagsForResource\n  method: post\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#RemoveTagsFromCertificate\n  method: post\n  operationId: RemoveTagsFromCertificate\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-certificate-manager/agentic-access/amazon-certificate-manager-agentic-access.yml
summary_line: 40 operations · 29 acting · 3 human-in-the-loop
tags:
- Amazon Web Services
- Certificates
- Encryption
- Security
- SSL
- TLS
---
