---
acting_count: 33
action_class_counts:
  acting: 33
  connected: 23
api_specs:
- filename: craftquantities-com-agent-tools-api-openapi.yml
  format: yaml
  label: Craft Quantities Agent tools API
  slug: craftquantities-com-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-agent-tools-api-openapi.yml
- filename: craftquantities-com-benchmark-api-openapi.yml
  format: yaml
  label: Craft Quantities Benchmark API
  slug: craftquantities-com-benchmark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-benchmark-api-openapi.yml
- filename: craftquantities-com-calculators-api-openapi.yml
  format: yaml
  label: Craft Quantities Calculators API
  slug: craftquantities-com-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-calculators-api-openapi.yml
- filename: craftquantities-com-cutting-api-openapi.yml
  format: yaml
  label: Craft Quantities Cutting API
  slug: craftquantities-com-cutting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-cutting-api-openapi.yml
- filename: craftquantities-com-diagnoses-and-documents-api-openapi.yml
  format: yaml
  label: Craft Quantities Diagnoses and documents API
  slug: craftquantities-com-diagnoses-and-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-diagnoses-and-documents-api-openapi.yml
- filename: craftquantities-com-discovery-api-openapi.yml
  format: yaml
  label: Craft Quantities Discovery API
  slug: craftquantities-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-discovery-api-openapi.yml
- filename: craftquantities-com-house-and-canvas-api-openapi.yml
  format: yaml
  label: Craft Quantities House and canvas API
  slug: craftquantities-com-house-and-canvas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-house-and-canvas-api-openapi.yml
- filename: craftquantities-com-planner-api-openapi.yml
  format: yaml
  label: Craft Quantities Planner API
  slug: craftquantities-com-planner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-planner-api-openapi.yml
- filename: craftquantities-com-project-files-api-openapi.yml
  format: yaml
  label: Craft Quantities Project files API
  slug: craftquantities-com-project-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-project-files-api-openapi.yml
- filename: craftquantities-com-quotes-api-openapi.yml
  format: yaml
  label: Craft Quantities Quotes API
  slug: craftquantities-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-quotes-api-openapi.yml
- filename: craftquantities-com-solve-backwards-api-openapi.yml
  format: yaml
  label: Craft Quantities Solve backwards API
  slug: craftquantities-com-solve-backwards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-solve-backwards-api-openapi.yml
- filename: craftquantities-com-takeoffs-api-openapi.yml
  format: yaml
  label: Craft Quantities Takeoffs API
  slug: craftquantities-com-takeoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-takeoffs-api-openapi.yml
- filename: craftquantities-com-units-api-openapi.yml
  format: yaml
  label: Craft Quantities Units API
  slug: craftquantities-com-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-units-api-openapi.yml
- filename: craftquantities-com-worked-examples-api-openapi.yml
  format: yaml
  label: Craft Quantities Worked examples API
  slug: craftquantities-com-worked-examples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-worked-examples-api-openapi.yml
consequence_counts:
  physical: 2
  read: 23
  safety-critical: 1
  write: 30
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Craft Quantities Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /trim-corner
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /programme
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /variation
operation_count: 56
overview: 'Craft Quantities exposes 56 API operations that an AI agent could call, of which 33 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 30 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Craft Quantities
provider_slug: craftquantities-com
slug: craftquantities-com-agentic-access
source_filename: craftquantities-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/craftquantities-com-agent-tools-api-openapi.yml, openapi/craftquantities-com-benchmark-api-openapi.yml,\n  openapi/craftquantities-com-calculators-api-openapi.yml, openapi/craftquantities-com-cutting-api-openapi.yml,\n  openapi/craftquantities-com-diagnoses-and-documents-api-openapi.yml, openapi/craftquantities-com-discovery-api-openapi.yml,\n  openapi/craftquantities-com-house-and-canvas-api-openapi.yml, openapi/craftquantities-com-planner-api-openapi.yml,\n  openapi/craftquantities-com-project-files-api-openapi.yml, openapi/craftquantities-com-quotes-api-openapi.yml,\n  openapi/craftquantities-com-solve-backwards-api-openapi.yml, openapi/craftquantities-com-takeoffs-api-openapi.yml,\n  openapi/craftquantities-com-units-api-openapi.yml, openapi/craftquantities-com-worked-examples-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance\
  \ starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 56\n  by_action_class:\n    connected: 23\n    acting: 33\n  by_consequence:\n    read: 23\n    write: 30\n    safety-critical: 1\n    physical: 2\n  human_in_the_loop_required: 1\noperations:\n- path: /calculate-batch\n  method: post\n  operationId: calculateBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /project-update\n  method: post\n  operationId: updateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /classify\n  method: post\n  operationId: classifyItems\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /id/{id}\n  method: get\n  operationId: resolveId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /canvas-link\n  method: post\n  operationId: makeCanvasLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /illustration\n  method: post\n  operationId: getIllustration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /benchmark\n  method: get\n  operationId: getBenchmark\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/{slug}\n  method: get\n  operationId: calculateGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/{slug}\n  method: post\n  operationId: calculate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /describe/{slug}\n  method: get\n  operationId: getCalculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sources/{slug}\n  method: get\n  operationId: getSources\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /link/{slug}\n  method: get\n  operationId: openInSiteLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /optimise-cuts\n  method: post\n  operationId: optimiseCuts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /compare-on-job\n  method: post\n  operationId: compareOnJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /guide-chain\n  method: post\n  operationId: runGuideChain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stair\n  method: post\n  operationId: stairFlight\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trim-corner\n  method: post\n  operationId: trimCorner\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n\
  \      human-in-the-loop: required\n    audit: required\n- path: /room-trim\n  method: post\n  operationId: planRoomTrim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scribe-template\n  method: post\n  operationId: scribeTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fit-panel\n  method: post\n  operationId: fitPanel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /worktop-run\n  method: post\n  operationId: fitWorktopRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /miter-chart\n  method: post\n  operationId: miterChart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /print-template\n  method: post\n  operationId: printTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /diagnose\n  method: get\n  operationId: diagnoseSymptomGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /diagnose\n  method: post\n  operationId: diagnoseSymptom\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents\n  method: get\n  operationId: marketDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /term\n  method: get\n  operationId: translateTerm\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /house\n  method: get\n  operationId: estimateHouseGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /house\n  method: post\n  operationId: estimateHouse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drawing\n  method: post\n  operationId: createDrawing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /sketch\n  method: post\n  operationId: measureSketch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drawing-export\n  method: post\n  operationId: exportDrawing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rebar-layout\n  method: post\n  operationId: layoutReinforcement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /planner/{kind}\n  method: get\n  operationId: getPlanner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plan\n  method: post\n  operationId: planRoom\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /plan-project\n  method: post\n  operationId: planProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /my-project-file\n\
  \  method: post\n  operationId: createMyProjectFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /programme\n  method: post\n  operationId: planProgramme\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hours\n  method: post\n  operationId: estimateHours\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /variation\n  method: post\n  operationId: writeVariation\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proposal\n  method: post\n  operationId: writeProposal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /check/{slug}\n  method: post\n  operationId: checkQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /quote-import\n  method: post\n  operationId: importQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /supplier-quote-request\n  method: post\n  operationId: createSupplierQuoteRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /level-quotes\n  method: post\n  operationId: levelQuotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solve/{page}\n  method: get\n  operationId: solveBackwardsGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solve\n  method: post\n  operationId: solveBackwards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /takeoff/{id}\n  method: get\n  operationId: getTakeoff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /takeoff/{id}/run\n  method: get\n  operationId: runTakeoffGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /takeoff/{id}/run\n  method: post\n  operationId: runTakeoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /job-sheet\n  method: post\n  operationId: makeJobSheet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /convert\n  method: get\n  operationId: convertUnits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /example/{slug}\n  method: get\n\
  \  operationId: getExample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /example/{slug}/run\n  method: get\n  operationId: runExample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /example-live\n  method: post\n  operationId: runExampleLive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/craftquantities-com/agentic-access/craftquantities-com-agentic-access.yml
summary_line: 56 operations · 33 acting · 1 human-in-the-loop
tags:
- Company
- Construction
- Calculators
- Estimating
- Building Materials
- Open Data
- MCP
---
