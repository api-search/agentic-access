---
acting_count: 0
action_class_counts:
  connected: 20
api_specs:
- filename: sparklaun-ch-compare-api-openapi.yml
  format: yaml
  label: SparkLaunch Compare API
  slug: sparklaun-ch-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparklaun-ch/openapi/sparklaun-ch-compare-api-openapi.yml
- filename: sparklaun-ch-facts-json-api-openapi.yml
  format: yaml
  label: SparkLaunch Facts.json API
  slug: sparklaun-ch-facts-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparklaun-ch/openapi/sparklaun-ch-facts-json-api-openapi.yml
- filename: sparklaun-ch-features-api-openapi.yml
  format: yaml
  label: SparkLaunch Features API
  slug: sparklaun-ch-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparklaun-ch/openapi/sparklaun-ch-features-api-openapi.yml
- filename: sparklaun-ch-pricing-api-openapi.yml
  format: yaml
  label: SparkLaunch Pricing API
  slug: sparklaun-ch-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparklaun-ch/openapi/sparklaun-ch-pricing-api-openapi.yml
- filename: sparklaun-ch-public-api-openapi.yml
  format: yaml
  label: SparkLaunch Public API
  slug: sparklaun-ch-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparklaun-ch/openapi/sparklaun-ch-public-api-openapi.yml
consequence_counts:
  read: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SparkLaunch Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'SparkLaunch exposes 20 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SparkLaunch
provider_slug: sparklaun-ch
slug: sparklaun-ch-agentic-access
source_filename: sparklaun-ch-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/sparklaun-ch-openapi.yaml, openapi/sparklaun-ch-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 20\n  by_consequence:\n    read: 20\n  human_in_the_loop_required: 0\noperations:\n- path: /facts.json\n  method: get\n  operationId: getSparkLaunchFactsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing/facts.json\n  method: get\n  operationId: getSparkLaunchPricingFactsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /features/facts.json\n  method: get\n  operationId: getSparkLaunchFeatureFactsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare/facts.json\n  method: get\n  operationId: getSparkLaunchComparisonFactsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare/{slug}/facts.json\n  method: get\n  operationId: getSparkLaunchComparisonPageFactsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public\n  method: get\n  operationId: getSparkLaunchPublicApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/search\n  method: get\n\
  \  operationId: searchPublicSparkLaunchContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/docs/latest\n  method: get\n  operationId: getLatestPublicSparkLaunchDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/guides/static-metadata\n  method: get\n  operationId: getPublishedStaticGuideMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/guides/static-metadata/{slug}\n  method: get\n  operationId: getPublishedStaticGuideMetadataBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facts.json\n  method: get\n  operationId:\
  \ getSparkLaunchFactsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing/facts.json\n  method: get\n  operationId: getSparkLaunchPricingFactsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /features/facts.json\n  method: get\n  operationId: getSparkLaunchFeatureFactsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare/facts.json\n  method: get\n  operationId: getSparkLaunchComparisonFactsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare/{slug}/facts.json\n  method: get\n  operationId: getSparkLaunchComparisonPageFactsJson\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public\n  method: get\n  operationId: getSparkLaunchPublicApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/search\n  method: get\n  operationId: searchPublicSparkLaunchContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/docs/latest\n  method: get\n  operationId: getLatestPublicSparkLaunchDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/guides/static-metadata\n  method: get\n  operationId: getPublishedStaticGuideMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/guides/static-metadata/{slug}\n  method: get\n  operationId: getPublishedStaticGuideMetadataBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sparklaun-ch/agentic-access/sparklaun-ch-agentic-access.yml
summary_line: 20 operations
tags:
- Startups
- Incorporation
- Equity Management
- Artificial Intelligence
- Fundraising
---
