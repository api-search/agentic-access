---
acting_count: 29
action_class_counts:
  acting: 29
  connected: 13
api_specs:
- filename: orphestra-io-audio-api-openapi.yml
  format: yaml
  label: Orphestra Audio API
  slug: orphestra-io-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-audio-api-openapi.yml
- filename: orphestra-io-deals-api-openapi.yml
  format: yaml
  label: Orphestra Deals API
  slug: orphestra-io-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-deals-api-openapi.yml
- filename: orphestra-io-deliveries-api-openapi.yml
  format: yaml
  label: Orphestra Deliveries API
  slug: orphestra-io-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-deliveries-api-openapi.yml
- filename: orphestra-io-detect-api-openapi.yml
  format: yaml
  label: Orphestra Detect API
  slug: orphestra-io-detect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-detect-api-openapi.yml
- filename: orphestra-io-embed-api-openapi.yml
  format: yaml
  label: Orphestra Embed API
  slug: orphestra-io-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-embed-api-openapi.yml
- filename: orphestra-io-envelopes-api-openapi.yml
  format: yaml
  label: Orphestra Envelopes API
  slug: orphestra-io-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-envelopes-api-openapi.yml
- filename: orphestra-io-intakes-api-openapi.yml
  format: yaml
  label: Orphestra Intakes API
  slug: orphestra-io-intakes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-intakes-api-openapi.yml
- filename: orphestra-io-integrations-api-openapi.yml
  format: yaml
  label: Orphestra Integrations API
  slug: orphestra-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-integrations-api-openapi.yml
- filename: orphestra-io-keys-api-openapi.yml
  format: yaml
  label: Orphestra Keys API
  slug: orphestra-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-keys-api-openapi.yml
- filename: orphestra-io-mcp-api-openapi.yml
  format: yaml
  label: Orphestra MCP API
  slug: orphestra-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-mcp-api-openapi.yml
- filename: orphestra-io-oembed-api-openapi.yml
  format: yaml
  label: Orphestra Oembed API
  slug: orphestra-io-oembed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-oembed-api-openapi.yml
- filename: orphestra-io-partners-api-openapi.yml
  format: yaml
  label: Orphestra Partners API
  slug: orphestra-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-partners-api-openapi.yml
- filename: orphestra-io-provenance-api-openapi.yml
  format: yaml
  label: Orphestra Provenance API
  slug: orphestra-io-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-provenance-api-openapi.yml
- filename: orphestra-io-qc-pack-api-openapi.yml
  format: yaml
  label: Orphestra Qc Pack API
  slug: orphestra-io-qc-pack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-qc-pack-api-openapi.yml
- filename: orphestra-io-rooms-api-openapi.yml
  format: yaml
  label: Orphestra Rooms API
  slug: orphestra-io-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-rooms-api-openapi.yml
- filename: orphestra-io-splits-api-openapi.yml
  format: yaml
  label: Orphestra Splits API
  slug: orphestra-io-splits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-splits-api-openapi.yml
- filename: orphestra-io-templates-api-openapi.yml
  format: yaml
  label: Orphestra Templates API
  slug: orphestra-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-templates-api-openapi.yml
consequence_counts:
  physical: 6
  read: 13
  safety-critical: 1
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Orphestra Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /mcp
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/deals
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/deals/{dealId}/accept
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/integrations/accounting/invoice-paid
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/keys/sandbox
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/partners/pilot
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/qc-pack/checkout
operation_count: 42
overview: 'Orphestra exposes 42 API operations that an AI agent could call, of which 29 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 22 write, 6 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Orphestra
provider_slug: orphestra-io
slug: orphestra-io-agentic-access
source_filename: orphestra-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/orphestra-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    connected: 13\n    acting: 29\n  by_consequence:\n    read: 13\n    write: 22\n    safety-critical: 1\n    physical: 6\n  human_in_the_loop_required: 1\noperations:\n- path: /mcp\n  method: get\n  operationId: getMcpServerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: invokeMcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: delete\n  operationId: closeMcpSession\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/templates\n  method: get\n  operationId: listPaperworkTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/splits/validate\n  method: post\n  operationId: validateMusicRoyaltySplits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audio/inspect\n  method:\
  \ post\n  operationId: inspectWavTechnicalSpecsAndDspQc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/envelopes/bundle\n  method: post\n  operationId: generateReleaseLegalPacket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/sandbox\n  method: post\n  operationId: issueSandboxApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/embed\n  method: post\n  operationId: embedAudioWatermark\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/detect\n  method: post\n  operationId: detectAudioWatermark\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deliveries\n  method: post\n  operationId: createListeningOrEscrowRoom\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/envelopes/render-pdf\n  method: post\n  operationId: renderStudioPaperworkPdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/envelopes\n  method: post\n  operationId: createSignableEnvelope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/envelopes/{envelopeId}\n  method: get\n  operationId: getAgreementEnvelope\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/envelopes/{envelopeId}/sign\n  method: post\n  operationId: signAgreementEnvelope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/envelopes/{envelopeId}/pdf\n  method: get\n  operationId: downloadEnvelopePdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/envelopes/public-key\n  method: get\n  operationId: getEnvelopeEd25519PublicKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deals\n  method:\
  \ post\n  operationId: createMusicCpqDealQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deals/{dealId}\n  method: get\n  operationId: getMusicCpqDealQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deals/{dealId}/accept\n  method: post\n  operationId: acceptAndSealMusicCpqDealQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /v1/splits/payouts\n  method: post\n  operationId: calculateStripeConnectPayoutSplits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partners/pilot\n  method: post\n  operationId: provisionEmbeddedPartnerSandbox\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partners/{partnerId}/subaccounts\n  method: get\n  operationId: listPartnerSubaccountActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partners/{partnerId}/webhook\n \
  \ method: put\n  operationId: configurePartnerSignedWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oembed\n  method: get\n  operationId: getStudioOembedIframe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/slack/command\n  method: post\n  operationId: handleSlackOrphestraCommand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/discord/interactions\n  method: post\n  operationId:\
  \ handleDiscordOrphestraInteraction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/automation/create-session-pack\n  method: post\n  operationId: createAutomationSessionPack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/accounting/invoice-paid\n  method: post\n  operationId: recordAccountingInvoicePaid\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rooms/markers/parse-and-export\n  method: post\n  operationId: parseRawMixNotesToDawMarkers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rooms/markers/export\n  method: post\n  operationId: exportDawTimelineMarkers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rooms/{roomId}/markers\n  method: get\n  operationId: getRoomDawMarkers\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/provenance/fingerprint\n  method: post\n  operationId: computeAudioFingerprint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/provenance/sign-wav\n  method: post\n  operationId: signWavProvenanceManifest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/provenance/verify-wav\n  method: post\n  operationId: verifyWavProvenanceManifest\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/provenance/ab-session-plan\n  method: post\n  operationId: generateAbSessionPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/provenance/ab-session-decode\n  method: post\n  operationId: decodeAbSessionLeak\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/qc-pack/checkout\n  method: post\n\
  \  operationId: createQcPackCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/qc-pack/status\n  method: get\n  operationId: getQcPackCheckoutStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/qc-pack/sign-manifest\n  method: post\n  operationId: signReleaseQcManifest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deals/presets\n  method:\
  \ get\n  operationId: listMusicQuotePresets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intakes\n  method: post\n  operationId: createStemIntake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/orphestra-io/agentic-access/orphestra-io-agentic-access.yml
summary_line: 42 operations · 29 acting · 1 human-in-the-loop
tags:
- Company
- Music
- Audio
- Watermarking
- Digital Rights
- E-Signature
- Royalties
- MCP
---
