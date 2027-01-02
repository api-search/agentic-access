---
acting_count: 41
action_class_counts:
  acting: 41
  connected: 42
api_specs:
- filename: portoperatingsystem-com-access-control-api-openapi.yml
  format: yaml
  label: Port OS Access control API
  slug: portoperatingsystem-com-access-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-access-control-api-openapi.yml
- filename: portoperatingsystem-com-auth-links-api-openapi.yml
  format: yaml
  label: Port OS Auth Links API
  slug: portoperatingsystem-com-auth-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-auth-links-api-openapi.yml
- filename: portoperatingsystem-com-clients-api-openapi.yml
  format: yaml
  label: Port OS Clients API
  slug: portoperatingsystem-com-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-clients-api-openapi.yml
- filename: portoperatingsystem-com-endpoint-group-routes-api-openapi.yml
  format: yaml
  label: Port OS Endpoint Group Routes API
  slug: portoperatingsystem-com-endpoint-group-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-endpoint-group-routes-api-openapi.yml
- filename: portoperatingsystem-com-endpoint-groups-api-openapi.yml
  format: yaml
  label: Port OS Endpoint Groups API
  slug: portoperatingsystem-com-endpoint-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-endpoint-groups-api-openapi.yml
- filename: portoperatingsystem-com-endpoint-simulators-api-openapi.yml
  format: yaml
  label: Port OS Endpoint Simulators API
  slug: portoperatingsystem-com-endpoint-simulators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-endpoint-simulators-api-openapi.yml
- filename: portoperatingsystem-com-endpoints-api-openapi.yml
  format: yaml
  label: Port OS Endpoints API
  slug: portoperatingsystem-com-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-endpoints-api-openapi.yml
- filename: portoperatingsystem-com-media-api-openapi.yml
  format: yaml
  label: Port OS Media API
  slug: portoperatingsystem-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-media-api-openapi.yml
- filename: portoperatingsystem-com-messages-api-openapi.yml
  format: yaml
  label: Port OS Messages API
  slug: portoperatingsystem-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-messages-api-openapi.yml
- filename: portoperatingsystem-com-oauth-flows-api-openapi.yml
  format: yaml
  label: Port OS OAuth flows API
  slug: portoperatingsystem-com-oauth-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-oauth-flows-api-openapi.yml
- filename: portoperatingsystem-com-plugins-api-openapi.yml
  format: yaml
  label: Port OS Plugins API
  slug: portoperatingsystem-com-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-plugins-api-openapi.yml
- filename: portoperatingsystem-com-principals-api-openapi.yml
  format: yaml
  label: Port OS Principals API
  slug: portoperatingsystem-com-principals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-principals-api-openapi.yml
- filename: portoperatingsystem-com-relationships-api-openapi.yml
  format: yaml
  label: Port OS Relationships API
  slug: portoperatingsystem-com-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-relationships-api-openapi.yml
- filename: portoperatingsystem-com-routes-api-openapi.yml
  format: yaml
  label: Port OS Routes API
  slug: portoperatingsystem-com-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-routes-api-openapi.yml
- filename: portoperatingsystem-com-secrets-api-openapi.yml
  format: yaml
  label: Port OS Secrets API
  slug: portoperatingsystem-com-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-secrets-api-openapi.yml
- filename: portoperatingsystem-com-subscriptions-api-openapi.yml
  format: yaml
  label: Port OS Subscriptions API
  slug: portoperatingsystem-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-subscriptions-api-openapi.yml
- filename: portoperatingsystem-com-tokens-api-openapi.yml
  format: yaml
  label: Port OS Tokens API
  slug: portoperatingsystem-com-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-tokens-api-openapi.yml
consequence_counts:
  physical: 2
  read: 42
  safety-critical: 5
  write: 34
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: Port OS Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /access-control-rules
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /access-control-rules/evaluate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /{namespace}/{principalType}/{principalId}/access-control-rules/{ruleId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /{namespace}/{principalType}/{principalId}/oauth-clients/{clientId}/secrets/{secretId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /message-requests
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /messages
operation_count: 83
overview: 'Port OS exposes 83 API operations that an AI agent could call, of which 41 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 42 read, 34 write, 2 physical, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Port OS
provider_slug: portoperatingsystem-com
slug: portoperatingsystem-com-agentic-access
source_filename: portoperatingsystem-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/portoperatingsystem-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 83\n  by_action_class:\n    connected: 42\n    acting: 41\n  by_consequence:\n    read: 42\n    write: 34\n    physical: 2\n    safety-critical: 5\n  human_in_the_loop_required: 5\noperations:\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: getOAuthAuthorizationServerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/jwks.json\n  method: get\n  operationId: getJWKS\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: getOAuthProtectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/mcp\n  method: get\n  operationId: getMCPOAuthProtectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/mcp/typed\n  method: get\n  operationId: getTypedMCPOAuthProtectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /endpoints\n  method: get\n  operationId: listEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    scope:\n    - endpoint:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /endpoints\n  method: post\n  operationId: upsertEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - endpoint:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /endpoint-query\n  method: post\n  operationId: endpointQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - endpoint:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    scope:\n    - message:send\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /endpoint-simulators\n  method: post\n  operationId: upsertSimulator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /endpoint-simulators\n  method: get\n  operationId: listSimulators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routes\n  method: get\n  operationId: getRoutes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    scope:\n    - endpoint:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routes\n  method: post\n  operationId: upsertRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - endpoint:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /plugins\n  method: get\n  operationId: listPlugins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plugins\n  method: post\n  operationId: upsertPlugin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /{namespace}/{principalType}/{principalId}/plugins/{pluginId}\n  method: get\n  operationId: getPlugin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{namespace}/{principalType}/{principalId}/plugins/{pluginId}\n  method: delete\n  operationId: deletePlugin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth-links\n  method: get\n  operationId: listAuthLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth-links\n  method: post\n  operationId: upsertAuthLink\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth-link-drafts\n  method: post\n  operationId: upsertAuthLinkDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth-link-client-credentials\n  method: get\n  operationId: listAuthLinkClientCredentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plugin-auth-code-exchanges\n  method: post\n  operationId: upsertPluginAuthCodeExchange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - endpoint:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /endpoint-groups\n  method: get\n  operationId: listEndpointGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - group:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /endpoint-groups\n  method: post\n  operationId: upsertEndpointGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - group:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /endpoint-groups-manage\n  method: post\n  operationId: upsertEndpointGroupsBatch\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - group:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /relationships\n  method: get\n  operationId: listRelationships\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - group:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{namespace}/{principalType}/{principalId}/endpoint-groups/{groupId}\n  method: get\n  operationId: getEndpointGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - group:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{namespace}/{principalType}/{principalId}/endpoint-groups/{groupId}\n  method: delete\n  operationId: deleteEndpointGroup\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - group:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /group-routes\n  method: get\n  operationId: listGroupRoutes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - group:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{namespace}/{principalType}/{principalId}/group-routes/{groupId}\n  method: delete\n  operationId: deleteGroupRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - group:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{namespace}/{principalType}/{principalId}/group-routes/{groupId}\n\
  \  method: get\n  operationId: getEndpointGroupRoute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - group:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /access-control-rules\n  method: post\n  operationId: upsertAccessControlRule\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /access-control-rules\n  method: get\n  operationId: getAccessControlRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /access-control-rule-audit-entries\n  method: get\n  operationId: getAccessControlRuleAudit\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /access-control-rules/evaluate\n  method: post\n  operationId: evaluateAccessControlRule\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /{namespace}/{principalType}/{principalId}/access-control-rules/{ruleId}\n  method: delete\n  operationId: deleteAccessControlRule\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /secrets\n  method:\
  \ get\n  operationId: listSecrets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /secrets\n  method: post\n  operationId: upsertSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{namespace}/{principalType}/{principalId}/secrets/{secretId}\n  method: delete\n  operationId: deleteSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /principals\n  method: get\n  operationId: listPrincipals\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /principals\n  method: post\n  operationId: upsertPrincipal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/token\n  method: post\n  operationId: generateToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/revoke\n  method: post\n  operationId: revokeOAuthGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /tokens\n  method: get\n  operationId: listTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens\n  method: post\n  operationId: upsertToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{namespace}/{principalType}/{principalId}/tokens/{tokenId}\n  method: delete\n  operationId: deleteToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{namespace}/{principalType}/{principalId}/tokens/{tokenId}\n  method: get\n  operationId: getToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /relay-credentials\n  method: get\n  operationId: getRelayCredentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /relay-tunnel\n  method: get\n  operationId: getRelayTunnel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/device-authorization\n  method: post\n  operationId: deviceAuthorize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth-clients\n  method: get\n  operationId: listOAuthClients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth-clients\n  method: post\n  operationId: upsertOAuthClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{namespace}/{principalType}/{principalId}/oauth-clients/{clientId}\n  method: get\n  operationId: getOAuthClient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /{namespace}/{principalType}/{principalId}/oauth-clients/{clientId}\n  method: delete\n  operationId: deleteOAuthClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{namespace}/{principalType}/{principalId}/oauth-clients/{clientId}/secrets\n  method: get\n  operationId: listOAuthClientSecrets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{namespace}/{principalType}/{principalId}/oauth-clients/{clientId}/secrets\n  method: post\n  operationId: upsertOAuthClientSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{namespace}/{principalType}/{principalId}/oauth-clients/{clientId}/secrets/{secretId}\n  method: delete\n  operationId: deleteOAuthClientSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /{namespace}/{principalType}/{principalId}/oauth-clients/{clientId}/secrets/{secretId}\n  method: get\n  operationId: getOAuthClientSecret\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/register\n  method: post\n  operationId: registerDynamicOAuthClient\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/authorize\n  method: get\n  operationId: beginOAuthAuthorization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize\n  method: post\n  operationId: completeOAuthConsent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/authorization-request\n  method: get\n  operationId: getPendingOAuthConsent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorization-request/client\n  method: get\n  operationId: getOAuthAuthorizationClient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorization-response\n  method: get\n  operationId: deliverOAuthAuthorizationResponse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions\n  method: get\n  operationId: listSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - subscription:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions\n  method: post\n  operationId: upsertSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - subscription:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{namespace}/{principalType}/{principalId}/subscriptions/{subscriptionId}\n  method: delete\n  operationId: deleteSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - subscription:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{namespace}/{principalType}/{principalId}/subscriptions/{subscriptionId}\n  method: get\n  operationId: getSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - subscription:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /principals/{principalId}\n\
  \  method: get\n  operationId: getPrincipal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /principals/{principalId}\n  method: delete\n  operationId: deletePrincipal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /endpoints/{id}\n  method: get\n  operationId: getEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - endpoint:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /endpoints/{id}\n  method: delete\n  operationId: deleteEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - endpoint:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /endpoints-manage\n  method: post\n  operationId: upsertEndpointsBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - endpoint:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /routes/{id}\n  method: get\n  operationId: getRoute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - endpoint:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routes/{id}\n  method: delete\n  operationId: deleteRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - endpoint:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /routes-manage\n  method: post\n  operationId: upsertRoutesBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth-links/{id}\n  method: get\n  operationId: getAuthLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth-links/{id}\n  method: delete\n  operationId: deleteAuthLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /message-requests\n  method: post\n  operationId: upsertMessageRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - message:send\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /message-requests/{id}\n  method: get\n  operationId: getMessageRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - message:send\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /message-requests/{id}/hold\n  method: get\n  operationId: getMessageRequestHold\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - message:send\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /endpoint-simulators/{id}\n  method: get\n  operationId: getSimulator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /endpoint-simulators/{id}\n  method: delete\n  operationId: deleteSimulator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/portoperatingsystem-com/agentic-access/portoperatingsystem-com-agentic-access.yml
summary_line: 83 operations · 41 acting · 5 human-in-the-loop
tags:
- Smart Home
- Open Source
- AI Integration
- Home Automation
- MCP
---
