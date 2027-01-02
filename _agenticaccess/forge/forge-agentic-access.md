---
acting_count: 54
action_class_counts:
  acting: 54
  connected: 69
api_specs:
- filename: forge-approvals-api-openapi.yml
  format: yaml
  label: Forge Approvals API
  slug: forge-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-approvals-api-openapi.yml
- filename: forge-audit-api-openapi.yml
  format: yaml
  label: Forge Audit API
  slug: forge-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-audit-api-openapi.yml
- filename: forge-capabilities-api-openapi.yml
  format: yaml
  label: Forge Capabilities API
  slug: forge-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-capabilities-api-openapi.yml
- filename: forge-compliance-api-openapi.yml
  format: yaml
  label: Forge Compliance API
  slug: forge-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-compliance-api-openapi.yml
- filename: forge-findings-api-openapi.yml
  format: yaml
  label: Forge Findings API
  slug: forge-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-findings-api-openapi.yml
- filename: forge-fleet-api-openapi.yml
  format: yaml
  label: Forge Fleet API
  slug: forge-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-fleet-api-openapi.yml
- filename: forge-governance-api-openapi.yml
  format: yaml
  label: Forge Governance API
  slug: forge-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-governance-api-openapi.yml
- filename: forge-inventory-api-openapi.yml
  format: yaml
  label: Forge Inventory API
  slug: forge-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-inventory-api-openapi.yml
- filename: forge-investigation-api-openapi.yml
  format: yaml
  label: Forge Investigation API
  slug: forge-investigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-investigation-api-openapi.yml
- filename: forge-managed-config-api-openapi.yml
  format: yaml
  label: Forge Managed Config API
  slug: forge-managed-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-managed-config-api-openapi.yml
- filename: forge-mcp-api-openapi.yml
  format: yaml
  label: Forge MCP API
  slug: forge-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-mcp-api-openapi.yml
- filename: forge-mcp-registry-api-openapi.yml
  format: yaml
  label: Forge MCP Registry API
  slug: forge-mcp-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-mcp-registry-api-openapi.yml
- filename: forge-native-canary-api-openapi.yml
  format: yaml
  label: Forge Native Canary API
  slug: forge-native-canary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-native-canary-api-openapi.yml
- filename: forge-operations-api-openapi.yml
  format: yaml
  label: Forge Operations API
  slug: forge-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-operations-api-openapi.yml
- filename: forge-policies-api-openapi.yml
  format: yaml
  label: Forge Policies API
  slug: forge-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-policies-api-openapi.yml
- filename: forge-resources-api-openapi.yml
  format: yaml
  label: Forge Resources API
  slug: forge-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-resources-api-openapi.yml
- filename: forge-service-accounts-api-openapi.yml
  format: yaml
  label: Forge Service Accounts API
  slug: forge-service-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-service-accounts-api-openapi.yml
- filename: forge-settings-api-openapi.yml
  format: yaml
  label: Forge Settings API
  slug: forge-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-settings-api-openapi.yml
consequence_counts:
  physical: 2
  read: 69
  safety-critical: 5
  write: 47
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: Forge Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/headless/v1/organizations/{organizationId}/governance/grants/{grantId}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/headless/v1/organizations/{organizationId}/mcp-registry/{itemRef}/tokens/{tokenId}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/headless/v1/organizations/{organizationId}/mcp/sessions/{sessionId}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/headless/v1/organizations/{organizationId}/service-accounts/{serviceAccountId}/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/headless/v1/organizations/{organizationId}/service-accounts/{serviceAccountId}/tokens/{tokenId}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/headless/v1/organizations/{organizationId}/mcp-deployments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/headless/v1/organizations/{organizationId}/mcp-deployments/{deploymentRef}/deploy
operation_count: 123
overview: 'Forge exposes 123 API operations that an AI agent could call, of which 54 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 69 read, 47 write, 2 physical, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Forge
provider_slug: forge
slug: forge-agentic-access
source_filename: forge-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/forge-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 123\n  by_action_class:\n    connected: 69\n    acting: 54\n  by_consequence:\n    read: 69\n    write: 47\n    safety-critical: 5\n    physical: 2\n  human_in_the_loop_required: 5\noperations:\n- path: /api/headless/v1/capabilities\n  method: get\n  operationId: listHeadlessCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/capabilities\n  method: get\n  operationId: listOrganizationHeadlessCapabilities\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/native-canary/evidence\n  method: post\n  operationId: verifyNativeCanaryEvidence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/sessions\n  method: get\n  operationId: listHeadlessSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/sessions/aggregates\n  method: get\n  operationId: getHeadlessSessionAggregates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/llm-gateway/catalog\n  method: get\n  operationId: getHeadlessLlmGatewayCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/llm-gateway/budgets\n  method: get\n  operationId: listHeadlessLlmGatewayBudgets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/llm-gateway/budgets\n  method: post\n  operationId: createHeadlessLlmGatewayBudget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/llm-gateway/budgets/{budgetId}\n  method: put\n  operationId: updateHeadlessLlmGatewayBudget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/llm-gateway/experiments\n  method: get\n  operationId: listHeadlessLlmGatewayExperiments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/llm-gateway/experiments\n  method: post\n  operationId: saveHeadlessLlmGatewayExperiment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/llm-gateway/usage\n  method: get\n  operationId: getHeadlessLlmGatewayUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/sessions/{sessionId}/compact\n  method: get\n  operationId: getHeadlessSessionCompact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/findings\n  method: get\n  operationId: listHeadlessFindings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/findings/{findingId}\n  method: get\n  operationId: getHeadlessFinding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/findings/{findingId}/lifecycle\n  method: get\n  operationId: listHeadlessFindingLifecycle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/policies/backtests\n  method: post\n  operationId: createHeadlessPolicyBacktest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/headless/v1/organizations/{organizationId}/policies/backtests\n  method: get\n  operationId: listHeadlessPolicyBacktests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/policies/backtests/{runId}\n  method: get\n  operationId: getHeadlessPolicyBacktest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/policies/backtests/{runId}/cancel\n  method: post\n  operationId: cancelHeadlessPolicyBacktest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/headless/v1/organizations/{organizationId}/policies/backtests/{runId}/events\n  method: get\n  operationId: listHeadlessPolicyBacktestEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/policies\n  method: get\n  operationId: searchHeadlessPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/policies/{policyId}\n  method: get\n  operationId: getHeadlessPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/policies/{policyId}/impact\n  method: get\n  operationId: getHeadlessPolicyImpact\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/violations\n  method: get\n  operationId: listHeadlessViolations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/findings/{findingId}/transitions\n  method: post\n  operationId: transitionHeadlessFinding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/entities\n  method: get\n  operationId: listHeadlessEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/entities/{entityId}\n  method: get\n  operationId: getHeadlessEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/inventory\n  method: get\n  operationId: searchHeadlessInventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/inventory/subjects/{itemId}\n  method: get\n  operationId: getHeadlessInventoryItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/inventory/items/{itemId}/related\n  method: get\n  operationId:\
  \ listHeadlessInventoryItemRelated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/mcp-registry\n  method: get\n  operationId: listHeadlessMcpRegistry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/mcp-registry/oauth/discover\n  method: post\n  operationId: discoverHeadlessMcpRegistryOAuth\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/mcp-registry/{itemRef}\n  method: get\n  operationId: getHeadlessMcpRegistryItem\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/mcp-registry/{itemId}/oauth/register-upstream\n  method: post\n  operationId: registerHeadlessMcpRegistryUpstreamOAuth\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/mcp-registry/{itemRef}/cli-install\n  method: post\n  operationId: installHeadlessMcpRegistryItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/mcp-registry/{itemRef}/cli-uninstall\n  method: post\n  operationId: uninstallHeadlessMcpRegistryItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/mcp-registry/{itemRef}/tokens\n  method: get\n  operationId: listHeadlessMcpRegistryGatewayTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/mcp-registry/{itemRef}/tokens\n  method: post\n  operationId: issueHeadlessMcpRegistryGatewayToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/mcp-registry/{itemRef}/tokens/{tokenId}/rotate\n  method: post\n  operationId: rotateHeadlessMcpRegistryGatewayToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/mcp-registry/{itemRef}/tokens/{tokenId}/revoke\n  method: post\n  operationId: revokeHeadlessMcpRegistryGatewayToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/skill-registry\n  method: get\n  operationId: listHeadlessSkillRegistry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/skill-registry/{itemRef}\n  method: get\n  operationId: getHeadlessSkillRegistryItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/skill-registry/{itemRef}/cli-install\n  method: post\n  operationId: installHeadlessSkillRegistryItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/skill-registry/{itemRef}/cli-uninstall\n  method: post\n  operationId: uninstallHeadlessSkillRegistryItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/mcp-deployments\n  method: post\n  operationId: createHeadlessMcpDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/mcp-deployments/validate\n  method: post\n  operationId: validateHeadlessMcpDeployment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/mcp-deployments/{deploymentRef}\n  method: get\n  operationId: getHeadlessMcpDeployment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/mcp-deployments/{deploymentRef}/deploy\n  method: post\n  operationId: deployHeadlessMcpDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/approvals\n  method: get\n  operationId: listHeadlessMcpApprovals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/approvals/mine\n  method: get\n  operationId: listHeadlessMyMcpApprovals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/approvals/mcp\n  method: post\n  operationId: createHeadlessMcpApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/approvals/{approvalId}\n  method: get\n  operationId: getHeadlessMcpApproval\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/approvals/{approvalId}/approve\n  method: post\n  operationId: approveHeadlessMcpApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/approvals/{approvalId}/deny\n  method: post\n  operationId: denyHeadlessMcpApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/approvals/{approvalId}/mcp/policy-suggestions/{suggestionId}\n  method: patch\n  operationId: updateHeadlessMcpApprovalPolicySuggestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/approvals/{approvalId}/mcp/scanner-runs\n  method: post\n  operationId: runHeadlessMcpApprovalScanner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/fleet/devices\n  method: get\n  operationId: listHeadlessFleetDevices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/fleet/devices/{deviceId}\n  method: get\n  operationId: getHeadlessFleetDevice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/fleet/summary\n  method: get\n  operationId: getHeadlessFleetSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/fleet/actions\n  method: post\n  operationId:\
  \ createHeadlessFleetAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/managed-config/profiles\n  method: get\n  operationId: listHeadlessManagedConfigProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/managed-config/profiles/{profileId}\n  method: get\n  operationId: getHeadlessManagedConfigProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/managed-config/rollout-states\n  method: get\n\
  \  operationId: listHeadlessManagedConfigRolloutStates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/managed-config/inventory-snapshots\n  method: get\n  operationId: listHeadlessManagedConfigInventorySnapshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/managed-config/assignments\n  method: get\n  operationId: listHeadlessManagedConfigAssignments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/managed-config/profiles/{profileId}/preview\n  method: post\n  operationId: previewHeadlessManagedConfigProfile\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/managed-config/profiles/{profileId}/publish\n  method: post\n  operationId: publishHeadlessManagedConfigProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/managed-config/profiles/{profileId}/rollback\n  method: post\n  operationId: rollbackHeadlessManagedConfigProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/compliance/snapshot\n  method: get\n  operationId: getHeadlessComplianceSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/compliance/controls\n  method: get\n  operationId: searchHeadlessComplianceControls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/compliance/exports/{format}\n  method: get\n  operationId: exportHeadlessComplianceSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/governance\n  method: get\n  operationId: searchHeadlessGovernance\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/governance/items/{itemId}\n  method: get\n  operationId: getHeadlessGovernanceItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/governance/requests/{requestId}/resolve\n  method: post\n  operationId: resolveHeadlessGovernanceRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/governance/requests/{requestId}/complete-scope\n  method: post\n  operationId:\
  \ completeHeadlessGovernanceRequestScope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/governance/requests/{requestId}/policy-edit-escalation\n  method: post\n  operationId: escalateHeadlessGovernanceRequestPolicyEdit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/governance/grants/{grantId}/revoke\n  method: post\n  operationId: revokeHeadlessGovernanceGrant\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/governance/interventions\n  method: get\n  operationId: listHeadlessGovernanceInterventions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/governance/interventions\n  method: post\n  operationId: createHeadlessGovernanceIntervention\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/governance/interventions/{interventionId}/clear\n\
  \  method: post\n  operationId: clearHeadlessGovernanceIntervention\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/settings\n  method: get\n  operationId: getOrganizationHeadlessSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/settings\n  method: patch\n  operationId: updateOrganizationHeadlessSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/mcp/sessions\n  method: get\n  operationId: listHeadlessMcpSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/mcp/sessions/{sessionId}/revoke\n  method: post\n  operationId: revokeHeadlessMcpSession\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/llm-gateway/subjects/resolve\n  method: post\n  operationId: resolveHeadlessForgeLLMGatewaySubjects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/resources\n  method: get\n  operationId: listHeadlessResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/resources\n  method: post\n  operationId: createHeadlessResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/resources/{resourceId}\n  method: get\n  operationId: getHeadlessResource\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/resources/{resourceId}\n  method: put\n  operationId: updateHeadlessResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/resources/{resourceId}\n  method: delete\n  operationId: deleteHeadlessResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/resource-gateways\n\
  \  method: get\n  operationId: listHeadlessResourceGateways\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/resource-gateways\n  method: post\n  operationId: createHeadlessResourceGateway\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/resource-gateways/{gatewayId}\n  method: get\n  operationId: getHeadlessResourceGateway\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headless/v1/organizations/{organizationId}/resource-gateways/{gatewayId}\n\
  \  method: put\n  operationId: updateHeadlessResourceGateway\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/headless/v1/organizations/{organizationId}/resource-gateways/{gatewayId}\n  method: delete\n  operationId: deleteHeadlessResourceGateway\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (41 KB total) ---\n# Full source: https://artifacts.apis.io/forge/agentic-access/forge-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/forge/agentic-access/forge-agentic-access.yml
summary_line: 123 operations · 54 acting · 5 human-in-the-loop
tags:
- Artificial Intelligence
- Governance
- Security
- Enterprise
- Agents
---
