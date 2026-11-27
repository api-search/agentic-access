---
acting_count: 49
action_class_counts:
  acting: 49
  connected: 53
api_specs:
- filename: nevermined-app-agent-services-catalog-api-openapi.yml
  format: yaml
  label: Nevermined Agent Services Catalog API
  slug: nevermined-app-agent-services-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-agent-services-catalog-api-openapi.yml
- filename: nevermined-app-ard-registry-api-openapi.yml
  format: yaml
  label: Nevermined ARD Registry API
  slug: nevermined-app-ard-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-ard-registry-api-openapi.yml
- filename: nevermined-app-delegation-api-openapi.yml
  format: yaml
  label: Nevermined Delegation API
  slug: nevermined-app-delegation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-delegation-api-openapi.yml
- filename: nevermined-app-info-api-openapi.yml
  format: yaml
  label: Nevermined Info API
  slug: nevermined-app-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-info-api-openapi.yml
- filename: nevermined-app-oauth-api-openapi.yml
  format: yaml
  label: Nevermined OAuth API
  slug: nevermined-app-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-oauth-api-openapi.yml
- filename: nevermined-app-organizations-integration-api-openapi.yml
  format: yaml
  label: Nevermined Organizations - Integration API
  slug: nevermined-app-organizations-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-organizations-integration-api-openapi.yml
- filename: nevermined-app-payment-methods-api-openapi.yml
  format: yaml
  label: Nevermined Payment Methods API
  slug: nevermined-app-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-payment-methods-api-openapi.yml
- filename: nevermined-app-protocol-api-openapi.yml
  format: yaml
  label: Nevermined Protocol API
  slug: nevermined-app-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-protocol-api-openapi.yml
- filename: nevermined-app-router-api-openapi.yml
  format: yaml
  label: Nevermined Router API
  slug: nevermined-app-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-router-api-openapi.yml
- filename: nevermined-app-subscription-agent-api-openapi.yml
  format: yaml
  label: Nevermined Subscription - Agent API
  slug: nevermined-app-subscription-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-subscription-agent-api-openapi.yml
- filename: nevermined-app-subscription-api-openapi.yml
  format: yaml
  label: Nevermined Subscription API
  slug: nevermined-app-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-subscription-api-openapi.yml
- filename: nevermined-app-well-known-api-openapi.yml
  format: yaml
  label: Nevermined Well Known API
  slug: nevermined-app-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-well-known-api-openapi.yml
- filename: nevermined-app-x402-api-openapi.yml
  format: yaml
  label: Nevermined X402 API
  slug: nevermined-app-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevermined-app/openapi/nevermined-app-x402-api-openapi.yml
consequence_counts:
  physical: 10
  read: 53
  safety-critical: 6
  write: 33
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: Nevermined Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/delegation/{delegationId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/payment-methods/{paymentMethodId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/router/commerce/route/with-controls
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/router/route/with-controls
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/x402/permissions/{permissionHash}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/payment-methods/{paymentMethodId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/protocol/agents/plans
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v1/protocol/agents/{agentId}/plan/{planId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/protocol/agents/{agentId}/plan/{planId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/protocol/plans
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v1/protocol/plans/{planId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v1/protocol/plans/{planId}/list/{activate}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/protocol/plans/{planId}/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/router/payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/router/payments/{id}/settled
operation_count: 102
overview: 'Nevermined exposes 102 API operations that an AI agent could call, of which 49 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 53 read, 33 write, 10 physical, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nevermined
provider_slug: nevermined-app
slug: nevermined-app-agentic-access
source_filename: nevermined-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/nevermined-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 102\n  by_action_class:\n    connected: 53\n    acting: 49\n  by_consequence:\n    read: 53\n    write: 33\n    safety-critical: 6\n    physical: 10\n  human_in_the_loop_required: 6\noperations:\n- path: /api/v1/organizations/{orgId}/llms.txt\n  method: get\n  operationId: OrganizationsIntegrationController_llmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/organizations/{orgId}/agentic-instructions.md\n  method: get\n  operationId: OrganizationsIntegrationController_agenticInstructionsMd\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/organizations/{orgId}/ai-catalog.json\n  method: get\n  operationId: OrganizationsIntegrationController_aiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/delegation/create\n  method: post\n  operationId: DelegationController_createDelegation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/delegation\n  method: get\n  operationId: DelegationController_listDelegations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/delegation/{delegationId}\n  method: get\n  operationId: DelegationController_getDelegation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/delegation/{delegationId}\n  method: delete\n  operationId: DelegationController_revokeDelegation\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/delegation/{delegationId}/transactions\n  method: get\n  operationId: DelegationController_getTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /\n  method: get\n  operationId: InfoController_getInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: InfoController_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/protocol/plans/{planId}\n  method: get\n  operationId: ProtocolController_getPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/protocol/plans/{planId}\n  method: put\n  operationId: ProtocolController_updatePlan\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/protocol/agents/{agentId}\n  method: get\n  operationId: ProtocolController_getAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/protocol/agents/{agentId}\n  method: put\n  operationId: ProtocolController_updateAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/protocol/plans/{planId}/balance/{holderAddress}\n  method: get\n  operationId: ProtocolController_getPlanBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/protocol/plans\n  method: post\n  operationId: ProtocolController_registerPaymentPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/protocol/plans\n  method: get\n  operationId: ProtocolController_getUserPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/protocol/agents/plans\n  method: post\n  operationId: ProtocolController_registerAgentAndPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/protocol/agents\n  method: post\n  operationId: ProtocolController_registerAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/protocol/agents\n  method: get\n  operationId: ProtocolController_getUserAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/protocol/plans/{planId}/order\n  method: post\n  operationId: ProtocolController_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/protocol/plans/mint\n  method: post\n  operationId: ProtocolController_mintCredits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/protocol/plans/mintExpirable\n  method: post\n  operationId: ProtocolController_mintCreditsExpirable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/protocol/agents/{agentId}/plan/{planId}\n \
  \ method: delete\n  operationId: ProtocolController_removePlanFromAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/protocol/agents/{agentId}/plan/{planId}\n  method: post\n  operationId: ProtocolController_addPlanToAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/protocol/agents/{agentId}/list/{activate}\n  method: put\n  operationId: ProtocolController_manageAgentActivationStatus\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/protocol/plans/{planId}/list/{activate}\n  method: put\n  operationId: ProtocolController_managePlanActivationStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/protocol/all-plans\n  method: get\n  operationId: ProtocolController_getAllPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/protocol/agents/{agentId}/plans\n\
  \  method: get\n  operationId: ProtocolController_getPaymentPlansAssociatedToAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/protocol/plans/{planId}/agents\n  method: get\n  operationId: ProtocolController_getAgentsAssociatedToPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/protocol/agent-sub-tasks\n  method: post\n  operationId: ProtocolController_trackAgentSubTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/protocol/agents/simulate/start\n  method: post\n  operationId: ProtocolController_simulateAgentRequest\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/protocol/agents/simulate/finish\n  method: post\n  operationId: ProtocolController_simulateRedeemCredits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/token\n  method: post\n  operationId: OAuthController_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /oauth/device_authorization\n  method: post\n  operationId: OAuthController_deviceAuthorization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/revoke\n  method: post\n  operationId: OAuthController_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/x402/permissions\n  method: post\n  operationId: X402Controller_createPermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/x402/permissions\n  method: get\n  operationId: X402Controller_getPermissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/x402/verify\n  method: post\n  operationId: X402Controller_verifyPermissions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/x402/settle\n  method: post\n  operationId: X402Controller_settlePermissions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/x402/permissions/{permissionHash}\n  method: get\n  operationId: X402Controller_getPermissionDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/x402/permissions/{permissionHash}\n  method: delete\n  operationId: X402Controller_revokePermission\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /.well-known/ai-catalog.json\n  method: get\n  operationId: WellKnownController_aiCatalog\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-services-catalog.json\n  method: get\n  operationId: WellKnownController_agentServicesCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ard.json\n  method: get\n  operationId: WellKnownController_ardJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/llms.txt\n  method: get\n  operationId: WellKnownController_llmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agentic-instructions.md\n  method: get\n  operationId: WellKnownController_agenticInstructionsMd\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/jwks.json\n  method: get\n  operationId: WellKnownController_getJWKS\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: WellKnownController_getOAuthAuthorizationServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: WellKnownController_getOAuthProtectedResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/instructions.md\n  method: get\n  operationId: CatalogController_catalogInstructionsMd\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/listings\n  method: post\n  operationId: CatalogListingsController_publish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/catalog/mine\n  method: get\n  operationId: CatalogListingsController_mine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/listings/{id}\n  method: patch\n  operationId: CatalogListingsController_edit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/catalog/listings/{id}\n  method: delete\n  operationId: CatalogListingsController_remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/catalog/listings/{id}/logo\n  method: post\n  operationId: CatalogListingsController_setLogo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/catalog/listings/{id}/resubmit\n  method: post\n  operationId: CatalogListingsController_resubmit\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/catalog/listings/{id}/validate\n  method: post\n  operationId: CatalogListingsController_validate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/listings/{id}/claim/challenge\n  method: get\n  operationId: CatalogClaimController_challenge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/listings/{id}/claim/verify\n  method: post\n  operationId: CatalogClaimController_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/catalog/claim/by-slug/{slug}\n  method: get\n  operationId: CatalogClaimController_claimBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/listings/{id}/claim\n  method: patch\n  operationId: CatalogClaimController_edit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/catalog/scoring/analyses\n  method: post\n  operationId: CatalogScoringOwnerController_requestAnalysis\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/catalog/scoring/analyses\n  method: get\n  operationId: CatalogScoringOwnerController_listHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/scoring/analyses/{id}/result\n  method: get\n  operationId: CatalogScoringOwnerController_getResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/scoring/analyses/{id}\n  method: get\n  operationId: CatalogScoringOwnerController_getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/catalog/scoring/listings/latest\n  method: get\n  operationId: CatalogScoringOwnerController_getLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/scoring/public/{slug}\n  method: get\n  operationId: CatalogScoringPublicController_publicScore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/scoring/badge/{slug}.svg\n  method: get\n  operationId: CatalogScoringPublicController_badge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/router/payments\n  method: post\n  operationId: mintX402PaymentCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/router/payments\n  method: get\n  operationId: listRouterPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/router/route\n  method: post\n  operationId: routeAndPayRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/router/route/with-controls\n  method: post\n  operationId: routeAndPayRequestWithControls\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/router/quote\n  method: post\n  operationId: quoteRouteRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/router/commerce/quote\n  method: post\n  operationId: quoteRouteRequestFromGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/router/select\n\
  \  method: post\n  operationId: selectService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/router/commerce/select\n  method: post\n  operationId: selectServiceFromGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/router/commerce/route\n  method: post\n  operationId: routeAndPayRequestFromGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/router/commerce/route/with-controls\n  method: post\n  operationId: routeAndPayRequestFromGrantWithControls\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/router/payments/{id}/settled\n  method: post\n  operationId: reportPaymentSettlement\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/router/payments/{id}/result\n  method:\
  \ get\n  operationId: getRouterPaymentResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/router/payments/{id}/result/content\n  method: get\n  operationId: getRouterPaymentResultContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/router/delegations/{id}\n  method: get\n  operationId: getRouterDelegationCap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/router/payments/summary\n  method: get\n  operationId: routerPaymentsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/router/buyer-identity\n  method: get\n  operationId:\
  \ RouterBuyerIdentityController_contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/router/buyer-identity/jwks\n  method: get\n  operationId: RouterBuyerIdentityController_jwks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ard/search\n  method: post\n  operationId: ArdRegistryController_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ard/explore\n  method: post\n  operationId: ArdRegistryController_explore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/ard/agents\n  method: get\n  operationId: ArdRegistryController_agents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/payment-methods\n  method: get\n  operationId: PaymentMethodsController_listPaymentMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/payment-methods/{paymentMethodId}\n  method: patch\n  operationId: PaymentMethodsController_updatePaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/payment-methods/{paymentMethodId}\n\
  \  method: delete\n  operationId: PaymentMethodsController_revokePaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/router/subscription/route\n  method: post\n  operationId: routeSubscriptionCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/credits/topups/pack\n  method: post\n  operationId: triggerCreditTopupPack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/credits/topups/pack\n  method: get\n  operationId: readCreditTopupPackSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/subscription/catalog/coverage\n  method: get\n  operationId: getSubscriptionCatalogCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/subscription/catalog/credits\n  method: get\n  operationId: getSubscriptionCatalogCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/router/subscription/balance\n  method: get\n  operationId: getSubscriptionBalance\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/credits/balance\n  method: get\n  operationId: getCreditsBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/credits/welcome/offer\n  method: get\n  operationId: getWelcomeCreditsOffer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/router/proxy\n  method: post\n  operationId: routeAndPayStreaming\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/router/svc/{slug}\n  method: post\n\
  \  operationId: routeAndPayBySlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nevermined-app/agentic-access/nevermined-app-agentic-access.yml
summary_line: 102 operations · 49 acting · 6 human-in-the-loop
tags:
- Payments
- Artificial Intelligence
- Platform
- Fintech
- AI Agents
---
