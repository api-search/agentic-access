---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 61
api_specs:
- filename: riften-all-sites-api-openapi.yml
  format: yaml
  label: Riften All Sites API
  slug: riften-all-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-all-sites-api-openapi.yml
- filename: riften-campuses-api-openapi.yml
  format: yaml
  label: Riften Campuses API
  slug: riften-campuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-campuses-api-openapi.yml
- filename: riften-data-api-openapi.yml
  format: yaml
  label: Riften Data API
  slug: riften-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-data-api-openapi.yml
- filename: riften-equities-api-openapi.yml
  format: yaml
  label: Riften Equities API
  slug: riften-equities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-equities-api-openapi.yml
- filename: riften-geospatial-api-openapi.yml
  format: yaml
  label: Riften Geospatial API
  slug: riften-geospatial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-geospatial-api-openapi.yml
- filename: riften-grid-generation-api-openapi.yml
  format: yaml
  label: Riften Grid & Generation API
  slug: riften-grid-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-grid-generation-api-openapi.yml
- filename: riften-grid-pricing-api-openapi.yml
  format: yaml
  label: Riften Grid & Pricing API
  slug: riften-grid-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-grid-pricing-api-openapi.yml
- filename: riften-mcp-api-openapi.yml
  format: yaml
  label: Riften MCP API
  slug: riften-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-mcp-api-openapi.yml
- filename: riften-metadata-discovery-api-openapi.yml
  format: yaml
  label: Riften Metadata & Discovery API
  slug: riften-metadata-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-metadata-discovery-api-openapi.yml
- filename: riften-permitting-regulatory-api-openapi.yml
  format: yaml
  label: Riften Permitting & Regulatory API
  slug: riften-permitting-regulatory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-permitting-regulatory-api-openapi.yml
- filename: riften-satellite-signals-api-openapi.yml
  format: yaml
  label: Riften Satellite Signals API
  slug: riften-satellite-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-satellite-signals-api-openapi.yml
consequence_counts:
  read: 61
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Riften Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 63
overview: 'Riften exposes 63 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 61 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Riften
provider_slug: riften
slug: riften-agentic-access
source_filename: riften-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/riften-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 63\n  by_action_class:\n    connected: 61\n    acting: 2\n  by_consequence:\n    read: 61\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /data/v6/feeds/campuses.json\n  method: get\n  operationId: getCampusesJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/campuses.csv\n  method: get\n  operationId: getCampusesCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/tickers.json\n\
  \  method: get\n  operationId: getTickersJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/all_sites.csv\n  method: get\n  operationId: getAllSitesCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/permits_moratoriums.json\n  method: get\n  operationId: getPermitsMoratoriumsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/permits_moratoriums.csv\n  method: get\n  operationId: getPermitsMoratoriumsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/planned_generation.csv\n  method: get\n  operationId:\
  \ getPlannedGenerationCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/campus_permits.json\n  method: get\n  operationId: getCampusPermitsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/changelog.json\n  method: get\n  operationId: getChangelogJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/sample_campuses.csv\n  method: get\n  operationId: getSampleCampusesCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/outlines.json\n  method: get\n  operationId: getOutlinesGeoJson\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/catalog.json\n  method: get\n  operationId: getCatalogJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/openapi.json\n  method: get\n  operationId: getOpenApiSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/time_to_power.json\n  method: get\n  operationId: getTimeToPowerJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/time_to_power.csv\n  method: get\n  operationId: getTimeToPowerCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/market_pricing.json\n  method: get\n  operationId: getMarketPricingJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/construction_velocity.json\n  method: get\n  operationId: getConstructionVelocityJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/construction_velocity.csv\n  method: get\n  operationId: getConstructionVelocityCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/thermal_energization.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /data/v6/feeds/thermal_energization.csv\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/pit_history.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/pit_history.csv\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/weekly_diff.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/weekly_diff.md\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /data/v6/feeds/oem_pipeline.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/oem_pipeline.csv\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/{name}\n  method: get\n  operationId: getGatedFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/request-access\n  method: post\n  operationId: requestInstitutionalAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data/v6/feeds/gas_pipeline_proximity.json\n  method: get\n  operationId: getGasPipelineProximityJSON\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/gas_pipeline_proximity.csv\n  method: get\n  operationId: getGasPipelineProximityCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/regional_power_balance.json\n  method: get\n  operationId: getRegionalPowerBalanceJSON\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/regional_power_balance.csv\n  method: get\n  operationId: getRegionalPowerBalanceCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/onsite_generation.json\n  method: get\n  operationId: getOnsiteGenerationJSON\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/onsite_generation.csv\n  method: get\n  operationId: getOnsiteGenerationCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/equipment_trade_flows.json\n  method: get\n  operationId: getEquipmentTradeFlowsJSON\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/equipment_trade_flows.csv\n  method: get\n  operationId: getEquipmentTradeFlowsCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/sec_capex_alignment.json\n  method: get\n  operationId: getSecCapexAlignmentJSON\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/sec_capex_alignment.csv\n  method: get\n  operationId: getSecCapexAlignmentCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/water_drought_risk.json\n  method: get\n  operationId: getWaterDroughtRiskJSON\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/water_drought_risk.csv\n  method: get\n  operationId: getWaterDroughtRiskCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/fiber_ixp_proximity.json\n  method: get\n  operationId: getFiberIxpProximityJSON\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/fiber_ixp_proximity.csv\n  method: get\n  operationId: getFiberIxpProximityCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/compute_cooling_specs.json\n  method: get\n  operationId: getComputeCoolingSpecsJSON\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/compute_cooling_specs.csv\n  method: get\n  operationId: getComputeCoolingSpecsCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/grid_lmp_pricing.json\n  method: get\n  operationId: getGridLmpPricingJSON\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/grid_lmp_pricing.csv\n  method: get\n  operationId: getGridLmpPricingCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/nighttime_radiance.json\n  method: get\n  operationId: getNighttimeRadianceJSON\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/nighttime_radiance.csv\n  method: get\n  operationId: getNighttimeRadianceCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/semiconductor_fabs.json\n  method: get\n  operationId: getSemiconductorFabsJSON\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/semiconductor_fabs.csv\n  method: get\n  operationId: getSemiconductorFabsCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/power_nuclear_bess.json\n  method: get\n  operationId: getPowerNuclearBessJSON\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/power_nuclear_bess.csv\n  method: get\n  operationId: getPowerNuclearBessCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/entity_master.json\n  method: get\n  operationId: getEntityMasterJSON\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/entity_master.csv\n  method: get\n  operationId: getEntityMasterCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/quarterly_capacity_ramp.json\n  method: get\n  operationId: getQuarterlyCapacityRampJSON\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/quarterly_capacity_ramp.csv\n  method: get\n  operationId: getQuarterlyCapacityRampCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/grid_metals_trade.json\n  method: get\n  operationId: getGridMetalsTradeJSON\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/grid_metals_trade.csv\n  method: get\n  operationId: getGridMetalsTradeCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/physical_bottleneck_index.json\n  method: get\n  operationId: getPhysicalBottleneckIndexJSON\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/physical_bottleneck_index.csv\n  method: get\n  operationId: getPhysicalBottleneckIndexCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/orbital_divergence_signals.json\n  method: get\n  operationId: getOrbitalDivergenceSignalsJSON\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v6/feeds/orbital_divergence_signals.csv\n  method: get\n  operationId: getOrbitalDivergenceSignalsCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/riften/agentic-access/riften-agentic-access.yml
summary_line: 63 operations · 2 acting
tags:
- Company
- Artificial Intelligence
- Language Models
- Research
- Data Center
- Infrastructure Data
- Geospatial
- MCP
---
