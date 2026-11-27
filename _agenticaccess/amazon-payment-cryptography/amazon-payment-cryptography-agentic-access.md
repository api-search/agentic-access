---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 11
api_specs:
- filename: amazon-payment-cryptography-payment-cryptography-control-plane-api-openapi.yml
  format: yaml
  label: Amazon Payment Cryptography Payment Cryptography Control Plane API
  slug: amazon-payment-cryptography-payment-cryptography-control-plane-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-payment-cryptography/openapi/amazon-payment-cryptography-payment-cryptography-control-plane-api-openapi.yml
- filename: amazon-payment-cryptography-default-key-replication-region-api-openapi.yml
  format: yaml
  label: Amazon Payment Cryptography Payment Cryptography Default Key Replication Region API
  slug: amazon-payment-cryptography-default-key-replication-region-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-payment-cryptography/openapi/amazon-payment-cryptography-default-key-replication-region-api-openapi.yml
- filename: amazon-payment-cryptography-operations-api-openapi.yml
  format: yaml
  label: Amazon Payment Cryptography Payment Cryptography Operations API
  slug: amazon-payment-cryptography-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-payment-cryptography/openapi/amazon-payment-cryptography-operations-api-openapi.yml
- filename: amazon-payment-cryptography-resource-policy-api-openapi.yml
  format: yaml
  label: Amazon Payment Cryptography Payment Cryptography Resource Policy API
  slug: amazon-payment-cryptography-resource-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-payment-cryptography/openapi/amazon-payment-cryptography-resource-policy-api-openapi.yml
- filename: amazon-payment-cryptography-pindata-api-openapi.yml
  format: yaml
  label: Amazon Payment Cryptography Payment Cryptography Pindata API
  slug: amazon-payment-cryptography-pindata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-payment-cryptography/openapi/amazon-payment-cryptography-pindata-api-openapi.yml
consequence_counts:
  read: 11
  safety-critical: 14
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 14
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Payment Cryptography Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#CreateAlias
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#CreateKey
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#DeleteAlias
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#DeleteKey
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#DisableDefaultKeyReplicationRegions
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#ExportKey
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#GetParametersForImport
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#ImportKey
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#RestoreKey
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#StartKeyUsage
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#StopKeyUsage
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#TagResource
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#UntagResource
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#UpdateAlias
operation_count: 32
overview: 'Amazon Payment Cryptography exposes 32 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 7 write, and 14 safety-critical.


  14 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Payment Cryptography
provider_slug: amazon-payment-cryptography
slug: amazon-payment-cryptography-agentic-access
source_filename: amazon-payment-cryptography-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-payment-cryptography-default-key-replication-region-api-openapi.yml,\n  openapi/amazon-payment-cryptography-operations-api-openapi.yml, openapi/amazon-payment-cryptography-payment-cryptography-control-plane-api-openapi.yml,\n  openapi/amazon-payment-cryptography-resource-policy-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    acting: 21\n    connected: 11\n  by_consequence:\n    safety-critical: 14\n    write: 7\n    read: 11\n  human_in_the_loop_required: 14\noperations:\n- path: /#DisableDefaultKeyReplicationRegions\n  method: post\n  operationId: DisableDefaultKeyReplicationRegions\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#EnableDefaultKeyReplicationRegions\n  method: post\n  operationId: EnableDefaultKeyReplicationRegions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetDefaultKeyReplicationRegions\n  method: post\n  operationId: GetDefaultKeyReplicationRegions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#AssociateMpaTeam\n  method: post\n  operationId: AssociateMpaTeam\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DisassociateMpaTeam\n  method: post\n  operationId: DisassociateMpaTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetCertificateSigningRequest\n  method: post\n  operationId: GetCertificateSigningRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetMpaTeamAssociation\n  method: post\n  operationId: GetMpaTeamAssociation\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#AddKeyReplicationRegions\n  method: post\n  operationId: AddKeyReplicationRegions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#RemoveKeyReplicationRegions\n  method: post\n  operationId: RemoveKeyReplicationRegions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ExportKey\n  method: post\n  operationId: ExportKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#ImportKey\n  method: post\n  operationId: ImportKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#RestoreKey\n  method: post\n  operationId: RestoreKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#CreateKey\n\
  \  method: post\n  operationId: CreateKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#GetKey\n  method: post\n  operationId: GetKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#DeleteKey\n  method: post\n  operationId: DeleteKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#ListKeys\n  method: post\n  operationId: ListKeys\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetParametersForExport\n  method: post\n  operationId: GetParametersForExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetParametersForImport\n  method: post\n  operationId: GetParametersForImport\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#GetPublicKeyCertificate\n  method: post\n  operationId: GetPublicKeyCertificate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /#ListTagsForResource\n  method: post\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#TagResource\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#UntagResource\n  method: post\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit:\
  \ required\n- path: /#CreateAlias\n  method: post\n  operationId: CreateAlias\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#GetAlias\n  method: post\n  operationId: GetAlias\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateAlias\n  method: post\n  operationId: UpdateAlias\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#DeleteAlias\n\
  \  method: post\n  operationId: DeleteAlias\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#ListAliases\n  method: post\n  operationId: ListAliases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#StartKeyUsage\n  method: post\n  operationId: StartKeyUsage\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#StopKeyUsage\n  method: post\n  operationId:\
  \ StopKeyUsage\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#DeleteResourcePolicy\n  method: post\n  operationId: DeleteResourcePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetResourcePolicy\n  method: post\n  operationId: GetResourcePolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutResourcePolicy\n  method: post\n  operationId: PutResourcePolicy\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-payment-cryptography/agentic-access/amazon-payment-cryptography-agentic-access.yml
summary_line: 32 operations · 21 acting · 14 human-in-the-loop
tags:
- Amazon Web Services
- Cryptography
- Financial Services
- Payment Processing
- PCI
---
