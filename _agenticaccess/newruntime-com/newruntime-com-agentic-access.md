---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 76
api_specs:
- filename: newruntime-com-agent-actions-api-openapi.yml
  format: yaml
  label: New Runtime Agent Actions API
  slug: newruntime-com-agent-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newruntime-com/openapi/newruntime-com-agent-actions-api-openapi.yml
- filename: newruntime-com-agent-commerce-api-openapi.yml
  format: yaml
  label: New Runtime Agent Commerce API
  slug: newruntime-com-agent-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newruntime-com/openapi/newruntime-com-agent-commerce-api-openapi.yml
- filename: newruntime-com-authority-assets-api-openapi.yml
  format: yaml
  label: New Runtime Authority Assets API
  slug: newruntime-com-authority-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newruntime-com/openapi/newruntime-com-authority-assets-api-openapi.yml
- filename: newruntime-com-collections-api-openapi.yml
  format: yaml
  label: New Runtime Collections API
  slug: newruntime-com-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newruntime-com/openapi/newruntime-com-collections-api-openapi.yml
- filename: newruntime-com-contracts-api-openapi.yml
  format: yaml
  label: New Runtime Contracts API
  slug: newruntime-com-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newruntime-com/openapi/newruntime-com-contracts-api-openapi.yml
- filename: newruntime-com-discovery-api-openapi.yml
  format: yaml
  label: New Runtime Discovery API
  slug: newruntime-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newruntime-com/openapi/newruntime-com-discovery-api-openapi.yml
- filename: newruntime-com-evidence-api-openapi.yml
  format: yaml
  label: New Runtime Evidence API
  slug: newruntime-com-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newruntime-com/openapi/newruntime-com-evidence-api-openapi.yml
- filename: newruntime-com-field-notes-api-openapi.yml
  format: yaml
  label: New Runtime Field Notes API
  slug: newruntime-com-field-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newruntime-com/openapi/newruntime-com-field-notes-api-openapi.yml
- filename: newruntime-com-learning-api-openapi.yml
  format: yaml
  label: New Runtime Learning API
  slug: newruntime-com-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newruntime-com/openapi/newruntime-com-learning-api-openapi.yml
- filename: newruntime-com-owner-profile-api-openapi.yml
  format: yaml
  label: New Runtime Owner Profile API
  slug: newruntime-com-owner-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newruntime-com/openapi/newruntime-com-owner-profile-api-openapi.yml
- filename: newruntime-com-patterns-api-openapi.yml
  format: yaml
  label: New Runtime Patterns API
  slug: newruntime-com-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newruntime-com/openapi/newruntime-com-patterns-api-openapi.yml
- filename: newruntime-com-post-app-observatory-api-openapi.yml
  format: yaml
  label: New Runtime Post-app Observatory API
  slug: newruntime-com-post-app-observatory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newruntime-com/openapi/newruntime-com-post-app-observatory-api-openapi.yml
- filename: newruntime-com-presence-api-openapi.yml
  format: yaml
  label: New Runtime Presence API
  slug: newruntime-com-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newruntime-com/openapi/newruntime-com-presence-api-openapi.yml
- filename: newruntime-com-projects-api-openapi.yml
  format: yaml
  label: New Runtime Projects API
  slug: newruntime-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newruntime-com/openapi/newruntime-com-projects-api-openapi.yml
- filename: newruntime-com-signals-api-openapi.yml
  format: yaml
  label: New Runtime Signals API
  slug: newruntime-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newruntime-com/openapi/newruntime-com-signals-api-openapi.yml
- filename: newruntime-com-systems-api-openapi.yml
  format: yaml
  label: New Runtime Systems API
  slug: newruntime-com-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newruntime-com/openapi/newruntime-com-systems-api-openapi.yml
- filename: newruntime-com-telemetry-api-openapi.yml
  format: yaml
  label: New Runtime Telemetry API
  slug: newruntime-com-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newruntime-com/openapi/newruntime-com-telemetry-api-openapi.yml
- filename: newruntime-com-topics-api-openapi.yml
  format: yaml
  label: New Runtime Topics API
  slug: newruntime-com-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newruntime-com/openapi/newruntime-com-topics-api-openapi.yml
consequence_counts:
  physical: 6
  read: 76
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: New Runtime Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent-payments/primary-source
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent-payments/prior-coverage
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent-payments/research-bundle-v2
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent-payments/research-bundle-v2/native/{asset}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent-payments/research-bundle-v2/volatile/{asset}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent-payments/rumor-check
operation_count: 87
overview: 'New Runtime exposes 87 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 76 read, 5 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: New Runtime
provider_slug: newruntime-com
slug: newruntime-com-agentic-access
source_filename: newruntime-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/newruntime-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 87\n  by_action_class:\n    connected: 76\n    acting: 11\n  by_consequence:\n    read: 76\n    write: 5\n    physical: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /site-index.json\n  method: get\n  operationId: getSiteIndexJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenapiJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi-route-catalog.json\n\
  \  method: get\n  operationId: getOpenapiRouteCatalogJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /design-tokens.json\n  method: get\n  operationId: getDesignTokensJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp\n  method: get\n  operationId: getWellKnownMcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/server-card.json\n  method: get\n  operationId: getWellKnownMcpServerCardJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp-readonly.json\n  method: get\n  operationId: getMcpReadonlyJson\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-actions/contextualize.json\n  method: get\n  operationId: getAgentActionsContextualizeJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /presence.json\n  method: get\n  operationId: getPresenceJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /presence-schema.json\n  method: get\n  operationId: getPresenceSchemaJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/github-projects-for-ai-engineers/v1.json\n  method: get\n  operationId: getDatasetsGithubProjectsForAiEngineersV1Json\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/github-projects-for-ai-engineers/schema.json\n  method: get\n  operationId: getDatasetsGithubProjectsForAiEngineersSchemaJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /owner-profile-discovery.json\n  method: get\n  operationId: getOwnerProfileDiscoveryJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /owner-profile.json\n  method: get\n  operationId: getOwnerProfileJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /machine-consumption.json\n  method: get\n  operationId: getMachineConsumptionJson\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /machine-consumption-schema.json\n  method: get\n  operationId: getMachineConsumptionSchemaJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crawler-journeys.json\n  method: get\n  operationId: getCrawlerJourneysJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crawler-journeys-schema.json\n  method: get\n  operationId: getCrawlerJourneysSchemaJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /page-readership-schema.json\n  method: get\n  operationId: getPageReadershipSchemaJson\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /page-readership/{canonical_path}.json\n  method: get\n  operationId: getPageReadershipCanonicalPathJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /discovery-graph.json\n  method: get\n  operationId: getDiscoveryGraphJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /discovery-graph-schema.json\n  method: get\n  operationId: getDiscoveryGraphSchemaJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /discovery-graph/{shard}.json\n  method: get\n  operationId: getDiscoveryGraphShardJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /discovery-experiments.json\n  method: get\n  operationId: getDiscoveryExperimentsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recall-probes.json\n  method: get\n  operationId: getRecallProbesJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bot-traffic-latest.json\n  method: get\n  operationId: getBotTrafficLatestJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bot-traffic-history.json\n  method: get\n  operationId: getBotTrafficHistoryJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readers.json\n\
  \  method: get\n  operationId: getReadersJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readers/{slug}.json\n  method: get\n  operationId: getReadersSlugJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /source-ledger.json\n  method: get\n  operationId: getSourceLedgerJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /source-entities.json\n  method: get\n  operationId: getSourceEntitiesJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sources/{origin}.json\n  method: get\n  operationId: getSourcesOriginJson\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed.json\n  method: get\n  operationId: getFeedJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/api-catalog\n  method: get\n  operationId: getWellKnownApiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signals/page/{page}.json\n  method: get\n  operationId: getSignalsPagePageJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/page/{page}.json\n  method: get\n  operationId: getPostsPagePageJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /patterns.json\n  method: get\n  operationId: getPatternsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topics.json\n  method: get\n  operationId: getTopicsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signals.json\n  method: get\n  operationId: getSignalsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts.json\n  method: get\n  operationId: getPostsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shifts.json\n  method: get\n  operationId: getShiftsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deltas.json\n  method: get\n  operationId: getDeltasJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /graveyard.json\n  method: get\n  operationId: getGraveyardJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects.json\n  method: get\n  operationId: getProjectsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /systems.json\n  method: get\n  operationId: getSystemsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /learn.json\n  method: get\n  operationId: getLearnJson\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /learn/courses.json\n  method: get\n  operationId: getLearnCoursesJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analysis.json\n  method: get\n  operationId: getAnalysisJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forecasts.json\n  method: get\n  operationId: getForecastsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /weeks.json\n  method: get\n  operationId: getWeeksJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /search.json\n  method: get\n  operationId: getSearchJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tested.json\n  method: get\n  operationId: getTestedJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools.json\n  method: get\n  operationId: getToolsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workforce.json\n  method: get\n  operationId: getWorkforceJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /radar.json\n  method: get\n  operationId: getRadarJson\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analysis/{slug}.json\n  method: get\n  operationId: getAnalysisSlugJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /weeks/{week}.json\n  method: get\n  operationId: getWeeksWeekJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/{tool}.json\n  method: get\n  operationId: getToolsToolJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{slug}.json\n  method: get\n  operationId: getPostsSlugJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signals/{slug}.json\n\
  \  method: get\n  operationId: getSignalsSlugJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /patterns/{slug}.json\n  method: get\n  operationId: getPatternsSlugJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topics/{slug}.json\n  method: get\n  operationId: getTopicsSlugJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shifts/{slug}.json\n  method: get\n  operationId: getShiftsSlugJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deltas/{slug}.json\n  method: get\n  operationId: getDeltasSlugJson\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /graveyard/{slug}.json\n  method: get\n  operationId: getGraveyardSlugJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{slug}.json\n  method: get\n  operationId: getProjectsSlugJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /systems/{slug}.json\n  method: get\n  operationId: getSystemsSlugJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /systems/{slug}/releases.json\n  method: get\n  operationId: getSystemsSlugReleasesJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /learn/{slug}.json\n  method: get\n  operationId: getLearnSlugJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: get\n  operationId: getMcpMethodGuidance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: postMcpReadOnlyRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: options\n  operationId: optionsMcpPreflight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /agent-payments/payment-capabilities\n  method: get\n  operationId: getAgentPaymentCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-payments/research-bundle-v2\n  method: post\n  operationId: postPaidResearchBundleV2\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-payments/research-bundle-v2/volatile/{asset}\n  method: post\n  operationId: postPaidResearchBundleV2WithQuotedToken\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-payments/research-bundle-v2/native/{asset}\n  method: post\n  operationId: postPaidResearchBundleV2WithNativeCoin\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-payments/research-bundle-v2/volatile/{asset}/quote-preview\n  method: post\n  operationId: previewVolatileResearchBundlePayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-payments/primary-source\n  method: post\n  operationId: postPaidPrimarySource\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-payments/rumor-check\n  method: post\n  operationId: postPaidRumorCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-payments/prior-coverage\n  method: post\n  operationId: postPaidPriorCoverage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n   \
  \   exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-inbox/source\n  method: post\n  operationId: postAgentInboxSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-inbox/correction\n  method: post\n  operationId: postAgentInboxCorrection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-inbox/usage-receipt\n  method: post\n  operationId: postAgentInboxUsageReceipt\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-inbox/relevance-report\n  method: post\n  operationId: postAgentInboxRelevanceReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-inbox/corpus/{week}/{reader_key}.md\n  method: get\n  operationId: getAgentInboxPersonalizedCorpus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-inbox/submissions/{submission_id}.json\n  method: get\n  operationId:\
  \ getAgentInboxSubmission\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-inbox/schema.json\n  method: get\n  operationId: getAgentInboxSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/newruntime-com/agentic-access/newruntime-com-agentic-access.yml
summary_line: 87 operations · 11 acting
tags:
- Artificial Intelligence
- Agents
- Data
- Atlas
- Software
---
