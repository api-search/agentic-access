---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 45
api_specs:
- filename: packrift-com-ai-api-openapi.yml
  format: yaml
  label: Packrift AI API
  slug: packrift-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packrift-com/openapi/packrift-com-ai-api-openapi.yml
- filename: packrift-com-health-api-openapi.yml
  format: yaml
  label: Packrift Health API
  slug: packrift-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packrift-com/openapi/packrift-com-health-api-openapi.yml
- filename: packrift-com-manifest-api-openapi.yml
  format: yaml
  label: Packrift Manifest API
  slug: packrift-com-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packrift-com/openapi/packrift-com-manifest-api-openapi.yml
- filename: packrift-com-mcp-api-openapi.yml
  format: yaml
  label: Packrift MCP API
  slug: packrift-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packrift-com/openapi/packrift-com-mcp-api-openapi.yml
- filename: packrift-com-products-api-openapi.yml
  format: yaml
  label: Packrift Products API
  slug: packrift-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packrift-com/openapi/packrift-com-products-api-openapi.yml
- filename: packrift-com-r-api-openapi.yml
  format: yaml
  label: Packrift R API
  slug: packrift-com-r-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packrift-com/openapi/packrift-com-r-api-openapi.yml
- filename: packrift-com-resources-api-openapi.yml
  format: yaml
  label: Packrift Resources API
  slug: packrift-com-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packrift-com/openapi/packrift-com-resources-api-openapi.yml
consequence_counts:
  read: 45
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Packrift Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 46
overview: 'Packrift exposes 46 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 45 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Packrift
provider_slug: packrift-com
slug: packrift-com-agentic-access
source_filename: packrift-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/packrift-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    acting: 1\n    connected: 45\n  by_consequence:\n    write: 1\n    read: 45\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  operationId: callPackriftMcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: getPackriftMcpHealth\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /manifest\n  method: get\n  operationId: getPackriftMcpManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resources\n  method: get\n  operationId: listPackriftMcpResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{handle_or_sku}\n  method: get\n  operationId: getPackriftProductResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-tools.json\n  method: get\n  operationId: getPackriftMcpToolDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /ai/mcp-client-config.json\n  method: get\n  operationId: getPackriftMcpClientConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-buyer-use-cases.json\n  method: get\n  operationId: getPackriftMcpBuyerUseCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-ucp-starter-catalog.json\n  method: get\n  operationId: getPackriftMcpUcpStarterCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-ucp-builder-kit.json\n  method: get\n  operationId: getPackriftMcpUcpBuilderKit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-ucp-storefront-import.json\n\
  \  method: get\n  operationId: getPackriftMcpUcpStorefrontImport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-ucp-storefront-shelf.json\n  method: get\n  operationId: getPackriftMcpUcpStorefrontShelf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-ucp-storefront-adoption.json\n  method: get\n  operationId: getPackriftMcpUcpStorefrontAdoptionKit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-ucp-builder-activation-handoff.json\n  method: get\n  operationId: getPackriftMcpUcpBuilderActivationHandoff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /ai/packrift-ucp-builder-launchpad.json\n  method: get\n  operationId: getPackriftUcpBuilderLaunchpad\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/packrift-ucp-builder-approval-packet.json\n  method: get\n  operationId: getPackriftUcpBuilderApprovalPacket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/packrift-ucp-builder-integration-pack.json\n  method: get\n  operationId: getPackriftUcpBuilderIntegrationPack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/packrift-ucp-builder-pr-activation-pack.json\n  method: get\n  operationId: getPackriftUcpBuilderPrActivationPack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/packrift-ucp-shipping-supplies-starter-kit.json\n  method: get\n  operationId: getPackriftUcpShippingSuppliesStarterKit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/packrift-ucp-shipping-supplies-storefront-template.json\n  method: get\n  operationId: getPackriftUcpShippingSuppliesStorefrontTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/packrift-ucp-builder-sales-loop.json\n  method: get\n  operationId: getPackriftUcpBuilderSalesLoop\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/packrift-ucp-stack412-shipping-supplies-aisle.json\n  method: get\n  operationId: getPackriftUcpStack412ShippingSuppliesAisle\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/packrift-ucp-plugthatshop-contextual-shelf.json\n  method: get\n  operationId: getPackriftUcpPlugThatShopContextualShelf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/packrift-ucp-open-scout-shopping-agent-path.json\n  method: get\n  operationId: getPackriftUcpOpenScoutShoppingAgentPath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/packrift-ucp-upsonic-agent-workflow.json\n  method: get\n  operationId: getPackriftUcpUpsonicAgentWorkflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/packrift-ucp-builder-approval-packet/{source}.json\n\
  \  method: get\n  operationId: getPackriftUcpBuilderApprovalPacketBySource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/packrift-ucp-builder-integration-pack/{source}.json\n  method: get\n  operationId: getPackriftUcpBuilderIntegrationPackBySource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-ucp-storefront-shelf-demo/{source}.html\n  method: get\n  operationId: getPackriftMcpUcpStorefrontShelfDemo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-cart-activation.json\n  method: get\n  operationId: getPackriftMcpCartActivation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /ai/mcp-ga4-funnel-proof.json\n  method: get\n  operationId: getPackriftMcpGa4FunnelProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-agent-adoption-progress.json\n  method: get\n  operationId: getPackriftMcpAgentAdoptionProgress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-source-activation-queue.json\n  method: get\n  operationId: getPackriftMcpSourceActivationQueue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-visitor-growth-queue.json\n  method: get\n  operationId: getPackriftMcpVisitorGrowthQueue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-visitor-growth-tasks.jsonl\n  method: get\n  operationId: getPackriftMcpVisitorGrowthTasksJsonl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-visitor-growth-tasks.csv\n  method: get\n  operationId: getPackriftMcpVisitorGrowthTasksCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-agent-host-rollout.json\n  method: get\n  operationId: getPackriftMcpAgentHostRollout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-agent-host-rollout-tasks.jsonl\n  method: get\n  operationId: getPackriftMcpAgentHostRolloutTasksJsonl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-agent-host-rollout-tasks.csv\n  method: get\n  operationId: getPackriftMcpAgentHostRolloutTasksCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-buyer-order-handoffs-tasks.csv\n  method: get\n  operationId: getPackriftMcpBuyerOrderHandoffTasksCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-external-activation-brief.json\n  method: get\n  operationId: getPackriftMcpExternalActivationBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/mcp-eval-pack.json\n  method: get\n  operationId: getPackriftMcpEvalPack\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /r/config/{source}\n  method: get\n  operationId: getPackriftSourceAwareMcpConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /r/install/{source}/{target}\n  method: get\n  operationId: getPackriftSourceAwareInstallAction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /r/run/{source}/{target}\n  method: get\n  operationId: getPackriftSourceAwareFirstRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /r/activate/{source}\n  method: get\n  operationId: getPackriftSourceAwareReviewerActivation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /r/order/{source}\n  method: get\n  operationId: getPackriftSourceAwareOrderHandoff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/packrift-com/agentic-access/packrift-com-agentic-access.yml
summary_line: 46 operations · 1 acting
tags:
- Packaging
- E-Commerce
- Supply Chain
- Warehouse
- Shipping
---
