---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 21
api_specs:
- filename: spring-beans-api-openapi.yml
  format: yaml
  label: Spring Framework Beans API
  slug: spring-beans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-beans-api-openapi.yml
- filename: spring-environment-api-openapi.yml
  format: yaml
  label: Spring Framework Environment API
  slug: spring-environment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-environment-api-openapi.yml
- filename: spring-health-api-openapi.yml
  format: yaml
  label: Spring Framework Health API
  slug: spring-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-health-api-openapi.yml
- filename: spring-info-api-openapi.yml
  format: yaml
  label: Spring Framework Info API
  slug: spring-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-info-api-openapi.yml
- filename: spring-loggers-api-openapi.yml
  format: yaml
  label: Spring Framework Loggers API
  slug: spring-loggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-loggers-api-openapi.yml
- filename: spring-mappings-api-openapi.yml
  format: yaml
  label: Spring Framework Mappings API
  slug: spring-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-mappings-api-openapi.yml
- filename: spring-metadata-api-openapi.yml
  format: yaml
  label: Spring Framework Metadata API
  slug: spring-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-metadata-api-openapi.yml
- filename: spring-metrics-api-openapi.yml
  format: yaml
  label: Spring Framework Metrics API
  slug: spring-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-metrics-api-openapi.yml
- filename: spring-project-generation-api-openapi.yml
  format: yaml
  label: Spring Framework Project Generation API
  slug: spring-project-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-project-generation-api-openapi.yml
- filename: spring-threads-api-openapi.yml
  format: yaml
  label: Spring Framework Threads API
  slug: spring-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-threads-api-openapi.yml
- filename: spring-filters-api-openapi.yml
  format: yaml
  label: Spring Framework Filters API
  slug: spring-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-filters-api-openapi.yml
- filename: spring-predicates-api-openapi.yml
  format: yaml
  label: Spring Framework Predicates API
  slug: spring-predicates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-predicates-api-openapi.yml
- filename: spring-routes-api-openapi.yml
  format: yaml
  label: Spring Framework Routes API
  slug: spring-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-routes-api-openapi.yml
consequence_counts:
  read: 21
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Spring Framework Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'Spring Framework exposes 26 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Spring Framework
provider_slug: spring
slug: spring-agentic-access
source_filename: spring-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/spring-beans-api-openapi.yml, openapi/spring-environment-api-openapi.yml, openapi/spring-filters-api-openapi.yml,\n  openapi/spring-health-api-openapi.yml, openapi/spring-info-api-openapi.yml, openapi/spring-loggers-api-openapi.yml,\n  openapi/spring-mappings-api-openapi.yml, openapi/spring-metadata-api-openapi.yml, openapi/spring-metrics-api-openapi.yml,\n  openapi/spring-predicates-api-openapi.yml, openapi/spring-project-generation-api-openapi.yml,\n  openapi/spring-routes-api-openapi.yml, openapi/spring-threads-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 21\n    acting: 5\n  by_consequence:\n    read: 21\n    write: 5\n \
  \ human_in_the_loop_required: 0\noperations:\n- path: /beans\n  method: get\n  operationId: getBeans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /env\n  method: get\n  operationId: getEnvironment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /env/{toMatch}\n  method: get\n  operationId: getEnvironmentProperty\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /globalfilters\n  method: get\n  operationId: getGlobalFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routefilters\n  method: get\n  operationId: getRouteFilters\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/{component}\n  method: get\n  operationId: getComponentHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /info\n  method: get\n  operationId: getInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /loggers\n  method: get\n  operationId: listLoggers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /loggers/{name}\n  method: get\n  operationId:\
  \ getLogger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /loggers/{name}\n  method: post\n  operationId: setLoggerLevel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mappings\n  method: get\n  operationId: getMappings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: getMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dependencies\n  method: get\n  operationId: getDependencies\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metrics\n  method: get\n  operationId: listMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metrics/{requiredMetricName}\n  method: get\n  operationId: getMetric\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routepredicates\n  method: get\n  operationId: getRoutePredicates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /starter.zip\n  method: get\n  operationId: generateProjectZip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /starter.tgz\n  method: get\n  operationId: generateProjectTgz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routes\n  method: get\n  operationId: getRoutes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routes\n  method: post\n  operationId: createRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /routes/{id}\n  method: get\n  operationId: getRoute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routes/{id}\n  method:\
  \ put\n  operationId: updateRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /routes/{id}\n  method: delete\n  operationId: deleteRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /refresh\n  method: post\n  operationId: refreshRoutes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /threaddump\n  method: get\n  operationId: getThreadDump\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/spring/agentic-access/spring-agentic-access.yml
summary_line: 26 operations · 5 acting
tags:
- Spring Framework
- Artificial Intelligence
- Cloud-Native
- Enterprise
- Framework
- Java
- Microservices
- Open Source
- REST
- Spring Boot
---
