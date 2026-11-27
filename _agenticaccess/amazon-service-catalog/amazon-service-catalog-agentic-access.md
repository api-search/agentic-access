---
acting_count: 67
action_class_counts:
  acting: 67
  connected: 23
api_specs:
- filename: amazon-service-catalog-portfolios-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Portfolios API
  slug: amazon-service-catalog-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-portfolios-api-openapi.yml
- filename: amazon-service-catalog-products-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Products API
  slug: amazon-service-catalog-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-products-api-openapi.yml
- filename: amazon-service-catalog-provisioned-products-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Provisioned Products API
  slug: amazon-service-catalog-provisioned-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-provisioned-products-api-openapi.yml
- filename: amazon-service-catalog-budget-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Budget API
  slug: amazon-service-catalog-budget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-budget-api-openapi.yml
- filename: amazon-service-catalog-constraint-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Constraint API
  slug: amazon-service-catalog-constraint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-constraint-api-openapi.yml
- filename: amazon-service-catalog-operations-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Operations API
  slug: amazon-service-catalog-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-operations-api-openapi.yml
- filename: amazon-service-catalog-portfolio-share-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Portfolio Share API
  slug: amazon-service-catalog-portfolio-share-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-portfolio-share-api-openapi.yml
- filename: amazon-service-catalog-principal-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Principal API
  slug: amazon-service-catalog-principal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-principal-api-openapi.yml
- filename: amazon-service-catalog-provisioned-product-plan-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Provisioned Product Plan API
  slug: amazon-service-catalog-provisioned-product-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-provisioned-product-plan-api-openapi.yml
- filename: amazon-service-catalog-provisioning-artifact-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Provisioning Artifact API
  slug: amazon-service-catalog-provisioning-artifact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-provisioning-artifact-api-openapi.yml
- filename: amazon-service-catalog-service-action-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Service Action API
  slug: amazon-service-catalog-service-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-service-action-api-openapi.yml
- filename: amazon-service-catalog-tag-option-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Tag Option API
  slug: amazon-service-catalog-tag-option-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-tag-option-api-openapi.yml
- filename: amazon-service-catalog-applications-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Applications API
  slug: amazon-service-catalog-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-applications-api-openapi.yml
- filename: amazon-service-catalog-attribute-groups-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Attribute Groups API
  slug: amazon-service-catalog-attribute-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-attribute-groups-api-openapi.yml
- filename: amazon-service-catalog-resources-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Resources API
  slug: amazon-service-catalog-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-resources-api-openapi.yml
- filename: amazon-service-catalog-tags-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Tags API
  slug: amazon-service-catalog-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-tags-api-openapi.yml
consequence_counts:
  physical: 22
  read: 23
  safety-critical: 3
  write: 42
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Service Catalog Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#DisableAWSOrganizationsAccess
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#NotifyTerminateProvisionedProductEngineWorkflowResult
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#TerminateProvisionedProduct
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#AssociateServiceActionWithProvisioningArtifact
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#BatchAssociateServiceActionWithProvisioningArtifact
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#BatchDisassociateServiceActionFromProvisioningArtifact
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#CreateProvisionedProductPlan
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#CreateProvisioningArtifact
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#DeleteProvisionedProductPlan
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#DeleteProvisioningArtifact
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#DescribeProvisionedProduct
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#DescribeProvisionedProductPlan
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#DescribeProvisioningArtifact
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#DescribeProvisioningParameters
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#DisassociateServiceActionFromProvisioningArtifact
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#ExecuteProvisionedProductPlan
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#ExecuteProvisionedProductServiceAction
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#ImportAsProvisionedProduct
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#NotifyProvisionProductEngineWorkflowResult
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#NotifyUpdateProvisionedProductEngineWorkflowResult
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#ProvisionProduct
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#ScanProvisionedProducts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#UpdateProvisionedProduct
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#UpdateProvisionedProductProperties
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /#UpdateProvisioningArtifact
operation_count: 90
overview: 'Amazon Service Catalog exposes 90 API operations that an AI agent could call, of which 67 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 42 write, 22 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Service Catalog
provider_slug: amazon-service-catalog
slug: amazon-service-catalog-agentic-access
source_filename: amazon-service-catalog-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-service-catalog-budget-api-openapi.yml, openapi/amazon-service-catalog-constraint-api-openapi.yml,\n  openapi/amazon-service-catalog-operations-api-openapi.yml, openapi/amazon-service-catalog-portfolio-share-api-openapi.yml,\n  openapi/amazon-service-catalog-portfolios-api-openapi.yml, openapi/amazon-service-catalog-principal-api-openapi.yml,\n  openapi/amazon-service-catalog-products-api-openapi.yml, openapi/amazon-service-catalog-provisioned-product-plan-api-openapi.yml,\n  openapi/amazon-service-catalog-provisioned-products-api-openapi.yml, openapi/amazon-service-catalog-provisioning-artifact-api-openapi.yml,\n  openapi/amazon-service-catalog-service-action-api-openapi.yml, openapi/amazon-service-catalog-tag-option-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review\
  \ and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 90\n  by_action_class:\n    acting: 67\n    connected: 23\n  by_consequence:\n    write: 42\n    read: 23\n    physical: 22\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /#AssociateBudgetWithResource\n  method: post\n  operationId: AssociateBudgetWithResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DisassociateBudgetFromResource\n  method: post\n  operationId: DisassociateBudgetFromResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /#ListBudgetsForResource\n  method: post\n  operationId: ListBudgetsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateConstraint\n  method: post\n  operationId: CreateConstraint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteConstraint\n  method: post\n  operationId: DeleteConstraint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /#DescribeConstraint\n  method: post\n  operationId: DescribeConstraint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListConstraintsForPortfolio\n  method: post\n  operationId: ListConstraintsForPortfolio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateConstraint\n  method: post\n  operationId: UpdateConstraint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CopyProduct\n  method: post\n  operationId:\
  \ CopyProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#NotifyProvisionProductEngineWorkflowResult\n  method: post\n  operationId: NotifyProvisionProductEngineWorkflowResult\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#NotifyTerminateProvisionedProductEngineWorkflowResult\n  method: post\n  operationId: NotifyTerminateProvisionedProductEngineWorkflowResult\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#NotifyUpdateProvisionedProductEngineWorkflowResult\n  method: post\n  operationId: NotifyUpdateProvisionedProductEngineWorkflowResult\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ProvisionProduct\n  method: post\n  operationId: ProvisionProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ScanProvisionedProducts\n  method: post\n  operationId: ScanProvisionedProducts\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#TerminateProvisionedProduct\n  method: post\n  operationId: TerminateProvisionedProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#DescribeCopyProductStatus\n  method: post\n  operationId: DescribeCopyProductStatus\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribePortfolioShareStatus\n  method: post\n  operationId: DescribePortfolioShareStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeProductAsAdmin\n  method: post\n  operationId: DescribeProductAsAdmin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /#DescribeProductView\n  method: post\n  operationId: DescribeProductView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeProvisioningParameters\n  method: post\n  operationId: DescribeProvisioningParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeRecord\n  method: post\n  operationId: DescribeRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeServiceActionExecutionParameters\n  method: post\n  operationId: DescribeServiceActionExecutionParameters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DisableAWSOrganizationsAccess\n  method: post\n  operationId: DisableAWSOrganizationsAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#EnableAWSOrganizationsAccess\n\
  \  method: post\n  operationId: EnableAWSOrganizationsAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ExecuteProvisionedProductServiceAction\n  method: post\n  operationId: ExecuteProvisionedProductServiceAction\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetAWSOrganizationsAccessStatus\n  method: post\n  operationId: GetAWSOrganizationsAccessStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /#GetProvisionedProductOutputs\n  method: post\n  operationId: GetProvisionedProductOutputs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ImportAsProvisionedProduct\n  method: post\n  operationId: ImportAsProvisionedProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListAcceptedPortfolioShares\n  method: post\n  operationId: ListAcceptedPortfolioShares\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListLaunchPaths\n  method: post\n\
  \  operationId: ListLaunchPaths\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListOrganizationPortfolioAccess\n  method: post\n  operationId: ListOrganizationPortfolioAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListPortfolioAccess\n  method: post\n  operationId: ListPortfolioAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListRecordHistory\n  method: post\n  operationId: ListRecordHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListResourcesForTagOption\n  method: post\n  operationId: ListResourcesForTagOption\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListStackInstancesForProvisionedProduct\n  method: post\n  operationId: ListStackInstancesForProvisionedProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#SearchProductsAsAdmin\n  method: post\n  operationId: SearchProductsAsAdmin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateProvisionedProductProperties\n  method: post\n  operationId: UpdateProvisionedProductProperties\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#AcceptPortfolioShare\n  method: post\n  operationId: AcceptPortfolioShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreatePortfolioShare\n  method: post\n  operationId: CreatePortfolioShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeletePortfolioShare\n  method: post\n  operationId: DeletePortfolioShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribePortfolioShares\n  method: post\n  operationId: DescribePortfolioShares\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#RejectPortfolioShare\n  method: post\n  operationId: RejectPortfolioShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdatePortfolioShare\n  method: post\n  operationId: UpdatePortfolioShare\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreatePortfolio\n  method: post\n  operationId: CreatePortfolio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeletePortfolio\n  method: post\n  operationId: DeletePortfolio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribePortfolio\n  method:\
  \ post\n  operationId: DescribePortfolio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListPortfolios\n  method: post\n  operationId: ListPortfolios\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListPortfoliosForProduct\n  method: post\n  operationId: ListPortfoliosForProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdatePortfolio\n  method: post\n  operationId: UpdatePortfolio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#AssociatePrincipalWithPortfolio\n  method: post\n  operationId: AssociatePrincipalWithPortfolio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DisassociatePrincipalFromPortfolio\n  method: post\n  operationId: DisassociatePrincipalFromPortfolio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListPrincipalsForPortfolio\n  method: post\n  operationId: ListPrincipalsForPortfolio\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#AssociateProductWithPortfolio\n  method: post\n  operationId: AssociateProductWithPortfolio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateProduct\n  method: post\n  operationId: CreateProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteProduct\n  method: post\n  operationId: DeleteProduct\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeProduct\n  method: post\n  operationId: DescribeProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DisassociateProductFromPortfolio\n  method: post\n  operationId: DisassociateProductFromPortfolio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#SearchProducts\n  method: post\n  operationId:\
  \ SearchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateProduct\n  method: post\n  operationId: UpdateProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateProvisionedProductPlan\n  method: post\n  operationId: CreateProvisionedProductPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteProvisionedProductPlan\n  method: post\n\
  \  operationId: DeleteProvisionedProductPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeProvisionedProductPlan\n  method: post\n  operationId: DescribeProvisionedProductPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ExecuteProvisionedProductPlan\n  method: post\n  operationId: ExecuteProvisionedProductPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListProvisionedProductPlans\n  method: post\n  operationId: ListProvisionedProductPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#DescribeProvisionedProduct\n  method: post\n  operationId: DescribeProvisionedProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#SearchProvisionedProducts\n  method: post\n  operationId: SearchProvisionedProducts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateProvisionedProduct\n  method: post\n  operationId: UpdateProvisionedProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateProvisioningArtifact\n  method: post\n  operationId: CreateProvisioningArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /#DeleteProvisioningArtifact\n  method: post\n  operationId: DeleteProvisioningArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeProvisioningArtifact\n  method: post\n  operationId: DescribeProvisioningArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListProvisioningArtifacts\n  method: post\n  operationId: ListProvisioningArtifacts\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListProvisioningArtifactsForServiceAction\n  method: post\n  operationId: ListProvisioningArtifactsForServiceAction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateProvisioningArtifact\n  method: post\n  operationId: UpdateProvisioningArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#AssociateServiceActionWithProvisioningArtifact\n  method: post\n  operationId: AssociateServiceActionWithProvisioningArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#BatchAssociateServiceActionWithProvisioningArtifact\n  method: post\n  operationId: BatchAssociateServiceActionWithProvisioningArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#BatchDisassociateServiceActionFromProvisioningArtifact\n  method: post\n  operationId: BatchDisassociateServiceActionFromProvisioningArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateServiceAction\n  method: post\n  operationId: CreateServiceAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteServiceAction\n  method: post\n  operationId: DeleteServiceAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeServiceAction\n  method: post\n\
  \  operationId: DescribeServiceAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DisassociateServiceActionFromProvisioningArtifact\n  method: post\n  operationId: DisassociateServiceActionFromProvisioningArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListServiceActions\n  method: post\n  operationId: ListServiceActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /#ListServiceActionsForProvisioningArtifact\n  method: post\n  operationId: ListServiceActionsForProvisioningArtifact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateServiceAction\n  method: post\n  operationId: UpdateServiceAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#AssociateTagOptionWithResource\n  method: post\n  operationId: AssociateTagOptionWithResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /#CreateTagOption\n  method: post\n  operationId: CreateTagOption\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteTagOption\n  method: post\n  operationId: DeleteTagOption\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeTagOption\n  method: post\n  operationId: DescribeTagOption\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DisassociateTagOptionFromResource\n  method: post\n  operationId: DisassociateTagOptionFromResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListTagOptions\n  method: post\n  operationId: ListTagOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateTagOption\n  method: post\n  operationId: UpdateTagOption\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-service-catalog/agentic-access/amazon-service-catalog-agentic-access.yml
summary_line: 90 operations · 67 acting · 3 human-in-the-loop
tags:
- Amazon Web Services
- Cloud Governance
- Compliance
- IT Governance
- Service Catalog
---
