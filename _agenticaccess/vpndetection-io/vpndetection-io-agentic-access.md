---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 15
api_specs:
- filename: vpndetection-io-account-api-openapi.yml
  format: yaml
  label: VPNDetection Account API
  slug: vpndetection-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-account-api-openapi.yml
- filename: vpndetection-io-api-keys-api-openapi.yml
  format: yaml
  label: VPNDetection API keys API
  slug: vpndetection-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-api-keys-api-openapi.yml
- filename: vpndetection-io-authorization-api-openapi.yml
  format: yaml
  label: VPNDetection Authorization API
  slug: vpndetection-io-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-authorization-api-openapi.yml
- filename: vpndetection-io-database-api-openapi.yml
  format: yaml
  label: VPNDetection Database API
  slug: vpndetection-io-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-database-api-openapi.yml
- filename: vpndetection-io-entitlement-api-openapi.yml
  format: yaml
  label: VPNDetection Entitlement API
  slug: vpndetection-io-entitlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-entitlement-api-openapi.yml
- filename: vpndetection-io-lookup-api-openapi.yml
  format: yaml
  label: VPNDetection Lookup API
  slug: vpndetection-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-lookup-api-openapi.yml
- filename: vpndetection-io-organization-api-openapi.yml
  format: yaml
  label: VPNDetection Organization API
  slug: vpndetection-io-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-organization-api-openapi.yml
consequence_counts:
  read: 15
  safety-critical: 2
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: VPNDetection Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/iam/apikeys/{id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth/revoke
operation_count: 23
overview: 'VPNDetection exposes 23 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 6 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VPNDetection
provider_slug: vpndetection-io
slug: vpndetection-io-agentic-access
source_filename: vpndetection-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-14'\nmethod: generated\nsource: openapi/vpndetection-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 15\n    acting: 8\n  by_consequence:\n    read: 15\n    write: 6\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /{ip}\n  method: get\n  operationId: lookupIp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /myip\n  method: get\n  operationId: lookupMyIp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batch\n  method: post\n  operationId:\
  \ lookupBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/database/list\n  method: get\n  operationId: listDatabases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/database/download\n  method: get\n  operationId: downloadDatabase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/database/metadata\n  method: get\n  operationId: databaseMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/database/checksum\n  method: get\n  operationId: databaseChecksum\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/database/downloads\n  method: get\n  operationId: listDownloads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entitlement\n  method: get\n  operationId: myEntitlement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/iam/identity\n  method: get\n  operationId: accountIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - account.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/iam/org\n  method: get\n  operationId: accountOrg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - org.read\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /api/v1/iam/org/members\n  method: get\n  operationId: accountOrgMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - org.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/iam/apikeys\n  method: get\n  operationId: accountListApikeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - apikeys.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/iam/apikeys\n  method: post\n  operationId: accountCreateApikey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - apikeys.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/iam/apikeys/{id}/rotate\n  method: post\n  operationId: accountRotateApikey\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - apikeys.manage\n    - apikeys.reveal\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/iam/apikeys/{id}/revoke\n  method: post\n  operationId: accountRevokeApikey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - apikeys.manage\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/iam/apikeys/{id}/reveal\n  method: post\n  operationId: accountRevealApikey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - apikeys.reveal\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: oauthMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/device_authorization\n  method: post\n  operationId: oauthDeviceAuthorization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/register\n  method: post\n  operationId: oauthRegister\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/authorize\n  method: get\n  operationId: oauthAuthorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: oauthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/revoke\n  method: post\n  operationId: oauthRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/vpndetection-io/agentic-access/vpndetection-io-agentic-access.yml
summary_line: 23 operations · 8 acting · 2 human-in-the-loop
tags:
- VPN
- IP
- Security
- Data
- Detection
---
