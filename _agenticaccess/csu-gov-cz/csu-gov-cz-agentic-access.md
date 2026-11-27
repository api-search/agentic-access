---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 58
api_specs:
- filename: csu-gov-cz-administrace-api-openapi.yml
  format: yaml
  label: Czech Statistical Office (CZSO) Administrace API
  slug: csu-gov-cz-administrace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csu-gov-cz/openapi/csu-gov-cz-administrace-api-openapi.yml
- filename: csu-gov-cz-data-api-openapi.yml
  format: yaml
  label: Czech Statistical Office (CZSO) Data API
  slug: csu-gov-cz-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csu-gov-cz/openapi/csu-gov-cz-data-api-openapi.yml
- filename: csu-gov-cz-dimenze-api-openapi.yml
  format: yaml
  label: Czech Statistical Office (CZSO) Dimenze API
  slug: csu-gov-cz-dimenze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csu-gov-cz/openapi/csu-gov-cz-dimenze-api-openapi.yml
- filename: csu-gov-cz-katalog-api-openapi.yml
  format: yaml
  label: Czech Statistical Office (CZSO) Katalog API
  slug: csu-gov-cz-katalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csu-gov-cz/openapi/csu-gov-cz-katalog-api-openapi.yml
- filename: csu-gov-cz-metadata-api-openapi.yml
  format: yaml
  label: Czech Statistical Office (CZSO) Metadata API
  slug: csu-gov-cz-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csu-gov-cz/openapi/csu-gov-cz-metadata-api-openapi.yml
- filename: csu-gov-cz-sady-api-openapi.yml
  format: yaml
  label: Czech Statistical Office (CZSO) Sady API
  slug: csu-gov-cz-sady-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csu-gov-cz/openapi/csu-gov-cz-sady-api-openapi.yml
- filename: csu-gov-cz-ukazatele-api-openapi.yml
  format: yaml
  label: Czech Statistical Office (CZSO) Ukazatele API
  slug: csu-gov-cz-ukazatele-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csu-gov-cz/openapi/csu-gov-cz-ukazatele-api-openapi.yml
- filename: csu-gov-cz-velikosti-api-openapi.yml
  format: yaml
  label: Czech Statistical Office (CZSO) Velikosti API
  slug: csu-gov-cz-velikosti-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csu-gov-cz/openapi/csu-gov-cz-velikosti-api-openapi.yml
- filename: csu-gov-cz-vybery-api-openapi.yml
  format: yaml
  label: Czech Statistical Office (CZSO) Vybery API
  slug: csu-gov-cz-vybery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/csu-gov-cz/openapi/csu-gov-cz-vybery-api-openapi.yml
consequence_counts:
  read: 58
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Czech Statistical Office (CZSO) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 67
overview: 'Czech Statistical Office (CZSO) exposes 67 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 58 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Czech Statistical Office (CZSO)
provider_slug: csu-gov-cz
slug: csu-gov-cz-agentic-access
source_filename: csu-gov-cz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/csu-gov-cz-datastat-catalog-openapi.yml, openapi/csu-gov-cz-datastat-query-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 67\n  by_action_class:\n    acting: 9\n    connected: 58\n  by_consequence:\n    write: 9\n    read: 58\n  human_in_the_loop_required: 0\noperations:\n- path: /vybery/hledani\n  method: post\n  operationId: postDatasetViewSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ukazatele/hledani\n  method: post\n  operationId:\
  \ postIndicatorSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sady/{sadaKod}/vybery/validace\n  method: post\n  operationId: postSadySadaKodVyberyValidace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sady/hledani\n  method: post\n  operationId: postDatasetSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /polozky/hledani\n  method: post\n  operationId: postCatalogSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dimenze/{dimenzeKod}/polozky/hledani\n  method: post\n  operationId: postItemsOfDimensionSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dimenze/polozky/hledani\n  method: post\n  operationId: postDimensionItemsSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dimenze/hledani\n  method: post\n  operationId: postDimensionsSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ukazatele/{ukazatelKod}\n  method: get\n  operationId: getIndicatorDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ukazatele/{ukazatelKod}\n  method: head\n  operationId: headKatalogUkazateleUkazatelKod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sady/{sadaKod}\n  method: get\n  operationId:\
  \ getCatalogDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sady/{sadaKod}\n  method: head\n  operationId: headKatalogSadySadaKod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sady/{sadaKod}/vybery/{vyberKod}\n  method: get\n  operationId: getDatasetView\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sady/{sadaKod}/vybery/{vyberKod}\n  method: head\n  operationId: headKatalogSadySadaKodVyberyVyberKod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dimenze/{dimenzeKod}\n  method: get\n  operationId: getDimensionDetail\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dimenze/{dimenzeKod}\n  method: head\n  operationId: headKatalogDimenzeDimenzeKod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vybery\n  method: get\n  operationId: getViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vybery/{vyberKod}\n  method: get\n  operationId: getViewDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /urovneHierarchie\n  method: get\n  operationId: getUrovneHierarchieUrovenHierarchieKod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /ukazatele\n  method: get\n  operationId: getIndicators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ukazatele/{ukazatelKod}/verze\n  method: get\n  operationId: getIndicatorVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ukazatele/{ukazatelKod}/sady\n  method: get\n  operationId: getIndicatorDatasetsUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ukazatele/{ukazatelKod}/nekonzistence\n  method: get\n  operationId: getIndicatorConsistency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /typyDimenze/{typDimenzeKod}/urovneHierarchie\n\
  \  method: get\n  operationId: getTypyDimenzeUrovne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sady\n  method: get\n  operationId: getCatalogDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sady/{sadaKod}/vybery\n  method: get\n  operationId: getDatasetViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sady/{sadaKod}/vybery/{vyberKod}/verze\n  method: get\n  operationId: getDatasetViewVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sady/{sadaKod}/vybery/nekonzistence\n  method: get\n  operationId: getCatalogDatasetViewsInconsistency\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sady/{sadaKod}/verze\n  method: get\n  operationId: getDatasetVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sady/{sadaKod}/ukazatele\n  method: get\n  operationId: getDatasetIndicators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sady/{sadaKod}/nekonzistence\n  method: get\n  operationId: getCatalogDatasetInconsistency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sady/{sadaKod}/kompatibilni\n  method: get\n  operationId: getSadySadaKodKompatibilni\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sady/{sadaKod}/dimenze\n  method: get\n  operationId: getDatasetDimensions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polozky\n  method: get\n  operationId: getCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polozky/{kodPolozky}\n  method: get\n  operationId: getCatalogItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dimenze\n  method: get\n  operationId: getDimensions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dimenze/{dimenzeKod}/verze\n  method: get\n  operationId:\
  \ getDimensionVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dimenze/{dimenzeKod}/sady\n  method: get\n  operationId: getDimensionDatasetsUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dimenze/{dimenzeKod}/polozky\n  method: get\n  operationId: getDimensionItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dimenze/{dimenzeKod}/polozky/{polozkaKod}\n  method: get\n  operationId: getDimensionItemDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dimenze/{dimenzeKod}/nekonzistence\n  method: get\n  operationId: getDimensionConsistency\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /administrace/uzivatele\n  method: get\n  operationId: getAdministraceUzivatele\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /administrace/skupiny\n  method: get\n  operationId: getAdministraceSkupiny\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /administrace/sady/{sadaKod}/vybery/{vyberKod}/export/aktualizace\n  method: get\n  operationId: getAdministraceVyberySdmxAktualizace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /administrace/sady/{sadaKod}/nkod/aktualizace\n  method: get\n  operationId: getAdministraceSadyAktualizaceNkod\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /administrace/sady/{sadaKod}/aktualizace\n  method: get\n  operationId: getAdministraceSadyAktualizace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /administrace/nastaveni\n  method: get\n  operationId: getAdministraceNastaveni\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /administrace/mapy\n  method: get\n  operationId: getAdministraceMapy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /administrace/mapy/{kod}/geojson\n  method: get\n  operationId: getAdministraceMapyGeojson\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /velikosti/sady/{sadaKod}/vlastni\n  method: post\n  operationId: postDatasetViewCheckResultSize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /metadata/sady/{sadaKod}/vlastni\n  method: get\n  operationId: getDatasetDataCustomMetadataFromParams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/sady/{sadaKod}/vlastni\n  method: post\n  operationId: getDatasetDataCustomMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /metadata/sady/seznam\n  method: get\n  operationId: getAllDatasetMetaData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/sady/seznam\n  method: post\n  operationId: getListDatasetMetaData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/sady/{sadaKod}/vlastni\n  method: get\n  operationId: getDatasetDataCustomFromParams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/sady/{sadaKod}/vlastni\n  method: post\n  operationId: getDatasetDataCustom\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /velikosti/sady/{sadaKod}\n  method: get\n  operationId:\
  \ getDatasetCheckResultSize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/vybery/{vyberKod}\n  method: get\n  operationId: getViewMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/vybery/uzivatelske/{vyberId}\n  method: get\n  operationId: getUserProfileViewMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/sady/{sadaKod}\n  method: get\n  operationId: getDatasetMetaData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/sady/{sadaKod}/historie\n  method: get\n  operationId: getDatasetMetaDataHistory\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/sady/zmenene\n  method: get\n  operationId: getDatasetChangedList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/sady/casovyrozsah\n  method: get\n  operationId: getDatasetTimeDimRange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/vybery/{vyberKod}\n  method: get\n  operationId: getViewData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/vybery/uzivatelske/{vyberId}\n  method: get\n  operationId: getUserProfileViewData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/sady/{sadaKod}\n  method: get\n  operationId: getDatasetData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/sady/{sadaKod}/hodnoty/{ukazatelKod}\n  method: get\n  operationId: getDatasetDataValue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/csu-gov-cz/agentic-access/csu-gov-cz-agentic-access.yml
summary_line: 67 operations · 9 acting
tags:
- Government
- Statistics
- Open Data
- Czech Republic
- JSON-stat
- Public Sector
---
