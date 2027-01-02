---
acting_count: 53
action_class_counts:
  acting: 53
  connected: 225
api_specs:
- filename: eia-aeo-api-openapi.yml
  format: yaml
  label: EIA AEO API
  slug: eia-aeo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eia/openapi/eia-aeo-api-openapi.yml
- filename: eia-coal-api-openapi.yml
  format: yaml
  label: EIA COAL API
  slug: eia-coal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eia/openapi/eia-coal-api-openapi.yml
- filename: eia-crud-imports-api-openapi.yml
  format: yaml
  label: EIA CRUD IMPORTS API
  slug: eia-crud-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eia/openapi/eia-crud-imports-api-openapi.yml
- filename: eia-dbf-api-openapi.yml
  format: yaml
  label: EIA DBF API
  slug: eia-dbf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eia/openapi/eia-dbf-api-openapi.yml
- filename: eia-elec-api-openapi.yml
  format: yaml
  label: EIA ELEC API
  slug: eia-elec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eia/openapi/eia-elec-api-openapi.yml
- filename: eia-emiss-api-openapi.yml
  format: yaml
  label: EIA EMISS API
  slug: eia-emiss-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eia/openapi/eia-emiss-api-openapi.yml
- filename: eia-ieo-api-openapi.yml
  format: yaml
  label: EIA IEO API
  slug: eia-ieo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eia/openapi/eia-ieo-api-openapi.yml
- filename: eia-intl-api-openapi.yml
  format: yaml
  label: EIA INTL API
  slug: eia-intl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eia/openapi/eia-intl-api-openapi.yml
- filename: eia-ng-api-openapi.yml
  format: yaml
  label: EIA NG API
  slug: eia-ng-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eia/openapi/eia-ng-api-openapi.yml
- filename: eia-pet-api-openapi.yml
  format: yaml
  label: EIA PET API
  slug: eia-pet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eia/openapi/eia-pet-api-openapi.yml
- filename: eia-nuc-status-api-openapi.yml
  format: yaml
  label: EIA NUC STATUS API
  slug: eia-nuc-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eia/openapi/eia-nuc-status-api-openapi.yml
- filename: eia-root-api-openapi.yml
  format: yaml
  label: EIA Root API
  slug: eia-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eia/openapi/eia-root-api-openapi.yml
- filename: eia-rto-api-openapi.yml
  format: yaml
  label: EIA RTO API
  slug: eia-rto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eia/openapi/eia-rto-api-openapi.yml
- filename: eia-seds-api-openapi.yml
  format: yaml
  label: EIA SEDS API
  slug: eia-seds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eia/openapi/eia-seds-api-openapi.yml
- filename: eia-sep-api-openapi.yml
  format: yaml
  label: EIA SEP API
  slug: eia-sep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eia/openapi/eia-sep-api-openapi.yml
- filename: eia-steo-api-openapi.yml
  format: yaml
  label: EIA STEO API
  slug: eia-steo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eia/openapi/eia-steo-api-openapi.yml
- filename: eia-total-api-openapi.yml
  format: yaml
  label: EIA TOTAL API
  slug: eia-total-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eia/openapi/eia-total-api-openapi.yml
consequence_counts:
  physical: 6
  read: 225
  write: 47
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: EIA Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/coal/shipments/by-mine-by-plant/data
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/coal/shipments/mine-aggregates/data
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/coal/shipments/mine-state-aggregates/data
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/coal/shipments/plant-aggregates/data
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/coal/shipments/plant-state-aggregates/data
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/coal/shipments/receipts/data
operation_count: 278
overview: 'EIA exposes 278 API operations that an AI agent could call, of which 53 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 225 read, 47 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EIA
provider_slug: eia
slug: eia-agentic-access
source_filename: eia-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/eia-aeo-api-openapi.yml, openapi/eia-coal-api-openapi.yml, openapi/eia-crud-imports-api-openapi.yml,\n  openapi/eia-dbf-api-openapi.yml, openapi/eia-elec-api-openapi.yml, openapi/eia-emiss-api-openapi.yml,\n  openapi/eia-ieo-api-openapi.yml, openapi/eia-intl-api-openapi.yml, openapi/eia-ng-api-openapi.yml,\n  openapi/eia-nuc-status-api-openapi.yml, openapi/eia-root-api-openapi.yml, openapi/eia-rto-api-openapi.yml,\n  openapi/eia-seds-api-openapi.yml, openapi/eia-sep-api-openapi.yml, openapi/eia-steo-api-openapi.yml,\n  openapi/eia-total-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 278\n  by_action_class:\n    connected: 225\n    acting: 53\n  by_consequence:\n   \
  \ read: 225\n    write: 47\n    physical: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/aeo/{route1}\n  method: get\n  operationId: getV2AeoByRoute1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/aeo/{route1}/facet\n  method: get\n  operationId: getV2AeoByRoute1Facet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/aeo/{route1}/facet/{facet_id}\n  method: get\n  operationId: getV2AeoByRoute1FacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/aeo/{route1}/data\n  method: get\n  operationId: getV2AeoByRoute1Data\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v2/aeo/{route1}/data\n  method: post\n  operationId: postV2AeoByRoute1Data\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/aeo\n  method: get\n  operationId: getV2Aeo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/aggregate-production/facet/{facet_id}\n  method: get\n  operationId: getV2CoalAggregateProductionFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/consumption-and-quality/facet/{facet_id}\n  method: get\n  operationId: getV2CoalConsumptionAndQualityFacetByFacetId\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/exports-imports-quantity-price/facet/{facet_id}\n  method: get\n  operationId: getV2CoalExportsImportsQuantityPriceFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/market-sales-price/facet/{facet_id}\n  method: get\n  operationId: getV2CoalMarketSalesPriceFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/mine-production/facet/{facet_id}\n  method: get\n  operationId: getV2CoalMineProductionFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/price-by-rank/facet/{facet_id}\n\
  \  method: get\n  operationId: getV2CoalPriceByRankFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/reserves-capacity/facet/{facet_id}\n  method: get\n  operationId: getV2CoalReservesCapacityFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/by-mine-by-plant/facet/{facet_id}\n  method: get\n  operationId: getV2CoalShipmentsByMineByPlantFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/mine-aggregates/facet/{facet_id}\n  method: get\n  operationId: getV2CoalShipmentsMineAggregatesFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/mine-state-aggregates/facet/{facet_id}\n  method: get\n  operationId: getV2CoalShipmentsMineStateAggregatesFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/plant-aggregates/facet/{facet_id}\n  method: get\n  operationId: getV2CoalShipmentsPlantAggregatesFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/plant-state-aggregates/facet/{facet_id}\n  method: get\n  operationId: getV2CoalShipmentsPlantStateAggregatesFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/receipts/facet/{facet_id}\n  method: get\n\
  \  operationId: getV2CoalShipmentsReceiptsFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/aggregate-production\n  method: get\n  operationId: getV2CoalAggregateProduction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/aggregate-production/facet\n  method: get\n  operationId: getV2CoalAggregateProductionFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/aggregate-production/data\n  method: get\n  operationId: getV2CoalAggregateProductionData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/aggregate-production/data\n\
  \  method: post\n  operationId: postV2CoalAggregateProductionData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/coal\n  method: get\n  operationId: getV2Coal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/consumption-and-quality\n  method: get\n  operationId: getV2CoalConsumptionAndQuality\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/consumption-and-quality/facet\n  method: get\n  operationId: getV2CoalConsumptionAndQualityFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/consumption-and-quality/data\n  method: get\n  operationId: getV2CoalConsumptionAndQualityData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/consumption-and-quality/data\n  method: post\n  operationId: postV2CoalConsumptionAndQualityData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/coal/exports-imports-quantity-price\n  method: get\n  operationId: getV2CoalExportsImportsQuantityPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/exports-imports-quantity-price/facet\n\
  \  method: get\n  operationId: getV2CoalExportsImportsQuantityPriceFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/exports-imports-quantity-price/data\n  method: get\n  operationId: getV2CoalExportsImportsQuantityPriceData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/exports-imports-quantity-price/data\n  method: post\n  operationId: postV2CoalExportsImportsQuantityPriceData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/coal/market-sales-price\n  method: get\n  operationId: getV2CoalMarketSalesPrice\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/market-sales-price/facet\n  method: get\n  operationId: getV2CoalMarketSalesPriceFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/market-sales-price/data\n  method: get\n  operationId: getV2CoalMarketSalesPriceData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/market-sales-price/data\n  method: post\n  operationId: postV2CoalMarketSalesPriceData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v2/coal/mine-production\n  method: get\n  operationId: getV2CoalMineProduction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/mine-production/facet\n  method: get\n  operationId: getV2CoalMineProductionFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/mine-production/data\n  method: get\n  operationId: getV2CoalMineProductionData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/mine-production/data\n  method: post\n  operationId: postV2CoalMineProductionData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/coal/price-by-rank\n  method: get\n  operationId: getV2CoalPriceByRank\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/price-by-rank/facet\n  method: get\n  operationId: getV2CoalPriceByRankFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/price-by-rank/data\n  method: get\n  operationId: getV2CoalPriceByRankData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/price-by-rank/data\n  method: post\n  operationId: postV2CoalPriceByRankData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/coal/reserves-capacity\n  method: get\n  operationId: getV2CoalReservesCapacity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/reserves-capacity/facet\n  method: get\n  operationId: getV2CoalReservesCapacityFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/reserves-capacity/data\n  method: get\n  operationId: getV2CoalReservesCapacityData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/reserves-capacity/data\n  method: post\n  operationId: postV2CoalReservesCapacityData\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/coal/shipments/by-mine-by-plant\n  method: get\n  operationId: getV2CoalShipmentsByMineByPlant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/by-mine-by-plant/facet\n  method: get\n  operationId: getV2CoalShipmentsByMineByPlantFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/by-mine-by-plant/data\n  method: get\n  operationId: getV2CoalShipmentsByMineByPlantData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/by-mine-by-plant/data\n  method: post\n  operationId: postV2CoalShipmentsByMineByPlantData\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/coal/shipments/mine-aggregates\n  method: get\n  operationId: getV2CoalShipmentsMineAggregates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/mine-aggregates/facet\n  method: get\n  operationId: getV2CoalShipmentsMineAggregatesFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/mine-aggregates/data\n  method: get\n  operationId: getV2CoalShipmentsMineAggregatesData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/mine-aggregates/data\n  method: post\n  operationId: postV2CoalShipmentsMineAggregatesData\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/coal/shipments/mine-state-aggregates\n  method: get\n  operationId: getV2CoalShipmentsMineStateAggregates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /v2/coal/shipments/mine-state-aggregates/facet\n  method: get\n  operationId: getV2CoalShipmentsMineStateAggregatesFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/mine-state-aggregates/data\n  method: get\n  operationId: getV2CoalShipmentsMineStateAggregatesData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/mine-state-aggregates/data\n  method: post\n  operationId: postV2CoalShipmentsMineStateAggregatesData\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v2/coal/shipments/plant-aggregates\n  method: get\n  operationId: getV2CoalShipmentsPlantAggregates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/plant-aggregates/facet\n  method: get\n  operationId: getV2CoalShipmentsPlantAggregatesFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/plant-aggregates/data\n  method: get\n  operationId: getV2CoalShipmentsPlantAggregatesData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/plant-aggregates/data\n  method: post\n  operationId: postV2CoalShipmentsPlantAggregatesData\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/coal/shipments/plant-state-aggregates\n  method: get\n  operationId: getV2CoalShipmentsPlantStateAggregates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/plant-state-aggregates/facet\n  method: get\n  operationId: getV2CoalShipmentsPlantStateAggregatesFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/plant-state-aggregates/data\n  method: get\n  operationId: getV2CoalShipmentsPlantStateAggregatesData\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/plant-state-aggregates/data\n  method: post\n  operationId: postV2CoalShipmentsPlantStateAggregatesData\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/coal/shipments/receipts\n  method: get\n  operationId: getV2CoalShipmentsReceipts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/receipts/facet\n  method: get\n  operationId: getV2CoalShipmentsReceiptsFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/receipts/data\n  method: get\n  operationId: getV2CoalShipmentsReceiptsData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coal/shipments/receipts/data\n  method: post\n  operationId: postV2CoalShipmentsReceiptsData\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/coal/shipments\n  method: get\n  operationId: getV2CoalShipments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/crude-oil-imports/facet/{facet_id}\n\
  \  method: get\n  operationId: getV2CrudeOilImportsFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/crude-oil-imports\n  method: get\n  operationId: getV2CrudeOilImports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/crude-oil-imports/facet\n  method: get\n  operationId: getV2CrudeOilImportsFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/crude-oil-imports/data\n  method: get\n  operationId: getV2CrudeOilImportsData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/crude-oil-imports/data\n  method: post\n  operationId: postV2CrudeOilImportsData\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/densified-biomass/capacity-by-region/facet/{facet_id}\n  method: get\n  operationId: getV2DensifiedBiomassCapacityByRegionFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/characteristics-by-region/facet/{facet_id}\n  method: get\n  operationId: getV2DensifiedBiomassCharacteristicsByRegionFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/export-sales-and-price/facet/{facet_id}\n  method: get\n  operationId: getV2DensifiedBiomassExportSalesAndPriceFacetByFacetId\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/feedstocks-and-cost/facet/{facet_id}\n  method: get\n  operationId: getV2DensifiedBiomassFeedstocksAndCostFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/inventories-by-region/facet/{facet_id}\n  method: get\n  operationId: getV2DensifiedBiomassInventoriesByRegionFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/production-by-region/facet/{facet_id}\n  method: get\n  operationId: getV2DensifiedBiomassProductionByRegionFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/sales-and-price-by-region/facet/{facet_id}\n  method: get\n  operationId: getV2DensifiedBiomassSalesAndPriceByRegionFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/wood-pellet-plants/facet/{facet_id}\n  method: get\n  operationId: getV2DensifiedBiomassWoodPelletPlantsFacetByFacetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/capacity-by-region\n  method: get\n  operationId: getV2DensifiedBiomassCapacityByRegion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/capacity-by-region/facet\n  method: get\n  operationId:\
  \ getV2DensifiedBiomassCapacityByRegionFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/capacity-by-region/data\n  method: get\n  operationId: getV2DensifiedBiomassCapacityByRegionData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/capacity-by-region/data\n  method: post\n  operationId: postV2DensifiedBiomassCapacityByRegionData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/densified-biomass/characteristics-by-region\n  method: get\n  operationId: getV2DensifiedBiomassCharacteristicsByRegion\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/characteristics-by-region/facet\n  method: get\n  operationId: getV2DensifiedBiomassCharacteristicsByRegionFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/characteristics-by-region/data\n  method: get\n  operationId: getV2DensifiedBiomassCharacteristicsByRegionData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/characteristics-by-region/data\n  method: post\n  operationId: postV2DensifiedBiomassCharacteristicsByRegionData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/densified-biomass\n  method: get\n  operationId: getV2DensifiedBiomass\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/export-sales-and-price\n  method: get\n  operationId: getV2DensifiedBiomassExportSalesAndPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/export-sales-and-price/facet\n  method: get\n  operationId: getV2DensifiedBiomassExportSalesAndPriceFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/export-sales-and-price/data\n  method:\
  \ get\n  operationId: getV2DensifiedBiomassExportSalesAndPriceData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/export-sales-and-price/data\n  method: post\n  operationId: postV2DensifiedBiomassExportSalesAndPriceData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/densified-biomass/feedstocks-and-cost\n  method: get\n  operationId: getV2DensifiedBiomassFeedstocksAndCost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/feedstocks-and-cost/facet\n  method: get\n  operationId: getV2DensifiedBiomassFeedstocksAndCostFacet\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/feedstocks-and-cost/data\n  method: get\n  operationId: getV2DensifiedBiomassFeedstocksAndCostData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/feedstocks-and-cost/data\n  method: post\n  operationId: postV2DensifiedBiomassFeedstocksAndCostData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/densified-biomass/inventories-by-region\n  method: get\n  operationId: getV2DensifiedBiomassInventoriesByRegion\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/inventories-by-region/facet\n  method: get\n  operationId: getV2DensifiedBiomassInventoriesByRegionFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/inventories-by-region/data\n  method: get\n  operationId: getV2DensifiedBiomassInventoriesByRegionData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/inventories-by-region/data\n  method: post\n  operationId: postV2DensifiedBiomassInventoriesByRegionData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/densified-biomass/production-by-region\n  method: get\n  operationId: getV2DensifiedBiomassProductionByRegion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/production-by-region/facet\n  method: get\n  operationId: getV2DensifiedBiomassProductionByRegionFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/production-by-region/data\n  method: get\n  operationId: getV2DensifiedBiomassProductionByRegionData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/production-by-region/data\n  method: post\n  operationId: postV2DensifiedBiomassProductionByRegionData\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/densified-biomass/sales-and-price-by-region\n  method: get\n  operationId: getV2DensifiedBiomassSalesAndPriceByRegion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/densified-biomass/sales-and-price-by-region/facet\n  method: get\n  operationId: getV2DensifiedBiomassSalesAndPriceByRegionFacet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (78 KB total) ---\n# Full source: https://artifacts.apis.io/eia/agentic-access/eia-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/eia/agentic-access/eia-agentic-access.yml
summary_line: 278 operations · 53 acting
tags:
- Energy
- United States
- Energy Markets
- Electricity
- Natural Gas
- Petroleum
- Coal
- Nuclear
- Renewables
- Grid
- Emissions
- Government
- Open Data
- Energy Statistics
- Federal Government
- Data
- Statistics
- Power Generation
---
