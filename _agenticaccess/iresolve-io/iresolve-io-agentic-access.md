---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 39
api_specs:
- filename: iresolve-io-agent-api-openapi.yml
  format: yaml
  label: iResolve Agent API
  slug: iresolve-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iresolve-io/openapi/iresolve-io-agent-api-openapi.yml
- filename: iresolve-io-codemeta-json-api-openapi.yml
  format: yaml
  label: iResolve Codemeta.json API
  slug: iresolve-io-codemeta-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iresolve-io/openapi/iresolve-io-codemeta-json-api-openapi.yml
- filename: iresolve-io-feed-json-api-openapi.yml
  format: yaml
  label: iResolve Feed.json API
  slug: iresolve-io-feed-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iresolve-io/openapi/iresolve-io-feed-json-api-openapi.yml
- filename: iresolve-io-feed-xml-api-openapi.yml
  format: yaml
  label: iResolve Feed.xml API
  slug: iresolve-io-feed-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iresolve-io/openapi/iresolve-io-feed-xml-api-openapi.yml
- filename: iresolve-io-integrations-api-openapi.yml
  format: yaml
  label: iResolve Integrations API
  slug: iresolve-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iresolve-io/openapi/iresolve-io-integrations-api-openapi.yml
- filename: iresolve-io-well-known-api-openapi.yml
  format: yaml
  label: iResolve .well Known API
  slug: iresolve-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iresolve-io/openapi/iresolve-io-well-known-api-openapi.yml
consequence_counts:
  read: 39
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: iResolve Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 41
overview: 'iResolve exposes 41 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 39 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: iResolve
provider_slug: iresolve-io
slug: iresolve-io-agentic-access
source_filename: iresolve-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/iresolve-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    connected: 39\n    acting: 2\n  by_consequence:\n    read: 39\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/integrations/openapi\n  method: get\n  operationId: getAlignmentPlatformCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/openapi\n  method: post\n  operationId: preparePrivateAlignmentLaunch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/evaluate\n  method: get\n  operationId: getAgentEvaluateCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/evaluate\n  method: post\n  operationId: evaluatePrivateAlignmentTopic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/integrations/trust\n  method: get\n  operationId: getSecurityAndTrustPosture\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /api/integrations/deliverability\n  method: get\n  operationId: getEmailDeliverabilityPosture\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/status\n  method: get\n  operationId: getEcosystemReadinessStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/citation\n  method: get\n  operationId: getScholarlyCitationExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed.xml\n  method: get\n  operationId: getResearchAtomFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed.json\n  method: get\n  operationId: getResearchJsonFeed\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/codemeta\n  method: get\n  operationId: getCodeMetaAndCitationCff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /codemeta.json\n  method: get\n  operationId: getStaticCodeMetaDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/research\n  method: get\n  operationId: getResearchGraphAndDataCite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/research-graph.json\n  method: get\n  operationId: getStaticResearchGraph\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/linkset\n  method: get\n  operationId: getRfc9264LinksetAndTdmPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/linkset.json\n  method: get\n  operationId: getStaticRfc9264Linkset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/api-catalog\n  method: get\n  operationId: getWellKnownApiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/tdmrep.json\n  method: get\n  operationId: getW3cTdmReservationManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/croissant\n  method: get\n  operationId: getCroissantDatasetManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/croissant.json\n  method: get\n  operationId: getStaticCroissantDatasetManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/provenance\n  method: get\n  operationId: getTransparencySbomAndProvOLineage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/sbom.json\n  method: get\n  operationId: getStaticCycloneDxTransparencySbom\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /api/integrations/governance\n  method: get\n  operationId: getAiGovernanceAndRfc9457Schema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ai-governance.json\n  method: get\n  operationId: getStaticAiGovernanceManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/accessibility\n  method: get\n  operationId: getAccessibilityConformanceManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/accessibility.json\n  method: get\n  operationId: getStaticAccessibilityConformanceManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/residency\n  method: get\n  operationId: getDataResidencyAndGreenSciManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/data-residency.json\n  method: get\n  operationId: getStaticDataResidencyAndGreenSciManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/security\n  method: get\n  operationId: getSecurityAssuranceAndCsafMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/caiq-lite.json\n  method: get\n  operationId: getStaticCsaCaiqLiteManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/csaf/provider-metadata.json\n  method: get\n  operationId: getStaticOasisCsafProviderMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/ropa\n  method: get\n  operationId: getPrivacyRopaAndIso27018Manifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/privacy-ropa.json\n  method: get\n  operationId: getStaticPrivacyRopaManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/slsa\n  method: get\n  operationId: getSlsaProvenanceAndPromptIntegrityManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/slsa-provenance.json\n  method: get\n  operationId: getStaticSlsaProvenanceManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/slo\n  method: get\n  operationId: getSloAndOtelGenAiManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/slo-manifest.json\n  method: get\n  operationId: getStaticSloAndOtelGenAiManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/finops\n  method: get\n  operationId: getFinOpsFocusAndCostCapManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /.well-known/finops-focus.json\n  method: get\n  operationId: getStaticFinOpsFocusManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/llm-safety\n  method: get\n  operationId: getOwaspLlmAndMitreAtlasManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/owasp-llm-top10.json\n  method: get\n  operationId: getStaticOwaspLlmSafetyManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/iresolve-io/agentic-access/iresolve-io-agentic-access.yml
summary_line: 41 operations · 2 acting
tags:
- AI conflict coaching
- private conversation rooms
- asynchronous alignment
- Dispute Resolution
---
