---
acting_count: 56
action_class_counts:
  acting: 56
  connected: 55
api_specs:
- filename: hyperbrowser-sessions-api-openapi.yml
  format: yaml
  label: Hyperbrowser Sessions API
  slug: sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-sessions-api-openapi.yml
- filename: hyperbrowser-profiles-api-openapi.yml
  format: yaml
  label: Hyperbrowser Profiles API
  slug: profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-profiles-api-openapi.yml
- filename: hyperbrowser-scrape-api-openapi.yml
  format: yaml
  label: Hyperbrowser Scrape API
  slug: scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-scrape-api-openapi.yml
- filename: hyperbrowser-crawl-api-openapi.yml
  format: yaml
  label: Hyperbrowser Crawl API
  slug: crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-crawl-api-openapi.yml
- filename: hyperbrowser-extract-api-openapi.yml
  format: yaml
  label: Hyperbrowser Extract API
  slug: extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-extract-api-openapi.yml
- filename: hyperbrowser-extensions-api-openapi.yml
  format: yaml
  label: Hyperbrowser Extensions API
  slug: extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-extensions-api-openapi.yml
- filename: hyperbrowser-web-api-openapi.yml
  format: yaml
  label: Hyperbrowser Web API
  slug: web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-web-api-openapi.yml
- filename: hyperbrowser-profile-api-openapi.yml
  format: yaml
  label: Hyperbrowser Profile API
  slug: hyperbrowser-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-profile-api-openapi.yml
- filename: hyperbrowser-session-api-openapi.yml
  format: yaml
  label: Hyperbrowser Session API
  slug: hyperbrowser-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-session-api-openapi.yml
- filename: hyperbrowser-task-api-openapi.yml
  format: yaml
  label: Hyperbrowser Task API
  slug: hyperbrowser-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-task-api-openapi.yml
- filename: hyperbrowser-x402-api-openapi.yml
  format: yaml
  label: Hyperbrowser X402 API
  slug: hyperbrowser-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-x402-api-openapi.yml
- filename: hyperbrowser-images-api-openapi.yml
  format: yaml
  label: Hyperbrowser Images API
  slug: hyperbrowser-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-images-api-openapi.yml
- filename: hyperbrowser-sandboxes-api-openapi.yml
  format: yaml
  label: Hyperbrowser Sandboxes API
  slug: hyperbrowser-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-sandboxes-api-openapi.yml
- filename: hyperbrowser-secrets-api-openapi.yml
  format: yaml
  label: Hyperbrowser Secrets API
  slug: hyperbrowser-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-secrets-api-openapi.yml
- filename: hyperbrowser-snapshots-api-openapi.yml
  format: yaml
  label: Hyperbrowser Snapshots API
  slug: hyperbrowser-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-snapshots-api-openapi.yml
- filename: hyperbrowser-vaults-api-openapi.yml
  format: yaml
  label: Hyperbrowser Vaults API
  slug: hyperbrowser-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-vaults-api-openapi.yml
- filename: hyperbrowser-volumes-api-openapi.yml
  format: yaml
  label: Hyperbrowser Volumes API
  slug: hyperbrowser-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-volumes-api-openapi.yml
consequence_counts:
  physical: 1
  read: 55
  safety-critical: 11
  write: 44
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 11
kind: agentic-access
layout: agentic-access
method: generated
name: Hyperbrowser Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/sandbox/{id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/session/{id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/task/browser-use/{id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/task/claude-computer-use/{id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/task/cua/{id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/task/gemini-computer-use/{id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/task/grok-computer-use/{id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/task/hyper-agent/{id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/task/jev/{id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/task/meta-computer-use/{id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /x402/session/{id}/stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402/session
operation_count: 111
overview: 'Hyperbrowser exposes 111 API operations that an AI agent could call, of which 56 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 55 read, 44 write, 1 physical, and 11 safety-critical.


  11 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hyperbrowser
provider_slug: hyperbrowser
slug: hyperbrowser-agentic-access
source_filename: hyperbrowser-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/hyperbrowser-crawl-api-openapi.yml, openapi/hyperbrowser-extensions-api-openapi.yml,\n  openapi/hyperbrowser-extract-api-openapi.yml, openapi/hyperbrowser-images-api-openapi.yml,\n  openapi/hyperbrowser-profile-api-openapi.yml, openapi/hyperbrowser-profiles-api-openapi.yml,\n  openapi/hyperbrowser-sandboxes-api-openapi.yml, openapi/hyperbrowser-scrape-api-openapi.yml,\n  openapi/hyperbrowser-secrets-api-openapi.yml, openapi/hyperbrowser-session-api-openapi.yml,\n  openapi/hyperbrowser-sessions-api-openapi.yml, openapi/hyperbrowser-snapshots-api-openapi.yml,\n  openapi/hyperbrowser-task-api-openapi.yml, openapi/hyperbrowser-vaults-api-openapi.yml, openapi/hyperbrowser-volumes-api-openapi.yml,\n  openapi/hyperbrowser-web-api-openapi.yml, openapi/hyperbrowser-x402-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for\
  \ exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 111\n  by_action_class:\n    acting: 56\n    connected: 55\n  by_consequence:\n    write: 44\n    read: 55\n    safety-critical: 11\n    physical: 1\n  human_in_the_loop_required: 11\noperations:\n- path: /api/crawl\n  method: post\n  operationId: postApiCrawl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/crawl/{id}\n  method: get\n  operationId: getApiCrawlById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/crawl/{id}/status\n  method: get\n  operationId: getApiCrawlByIdStatus\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/extensions/add\n  method: post\n  operationId: postApiExtensionsAdd\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/extensions/list\n  method: get\n  operationId: getApiExtensionsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/extract\n  method: post\n  operationId: postApiExtract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/extract/{id}\n  method: get\n  operationId: getApiExtractById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/extract/{id}/status\n  method: get\n  operationId: getApiExtractByIdStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/images\n  method: get\n  operationId: getApiImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/images/{key}\n  method: delete\n  operationId: deleteApiImagesByKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/images/builds\n  method: post\n  operationId: postApiImagesBuilds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/images/builds\n  method: get\n  operationId: getApiImagesBuilds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/images/builds/{buildId}\n  method: get\n  operationId: getApiImagesBuildsByBuildId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/images/builds/{buildId}/complete\n  method: post\n  operationId: postApiImagesBuildsByBuildIdComplete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/images/builds/{buildId}/cancel\n  method: post\n  operationId: postApiImagesBuildsByBuildIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/profile\n  method: post\n  operationId: postApiProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/profile/{id}\n  method: get\n  operationId: getApiProfileById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/profile/{id}\n  method: delete\n  operationId: deleteApiProfileById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/profiles\n  method: get\n  operationId: getApiProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sandbox\n  method: post\n  operationId: postApiSandbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sandbox/{id}\n  method: get\n  operationId: getApiSandboxById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sandboxes\n  method: get\n  operationId: getApiSandboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sandbox/{id}/stop\n  method: put\n  operationId: putApiSandboxByIdStop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/sandbox/{id}/expose\n\
  \  method: post\n  operationId: postApiSandboxByIdExpose\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sandbox/{id}/unexpose\n  method: post\n  operationId: postApiSandboxByIdUnexpose\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sandbox/{id}/snapshot\n  method: post\n  operationId: postApiSandboxByIdSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sandbox/{id}/network\n  method: put\n  operationId: putApiSandboxByIdNetwork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sandbox/{id}/processes\n  method: post\n  operationId: startSandboxSecretProcess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/scrape\n  method: post\n  operationId: postApiScrape\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/scrape/{id}\n  method: get\n  operationId: getApiScrapeById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/scrape/{id}/status\n  method: get\n  operationId: getApiScrapeByIdStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/scrape/batch\n  method: post\n  operationId: postApiScrapeBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/scrape/batch/{id}\n\
  \  method: get\n  operationId: getApiScrapeBatchById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/scrape/batch/{id}/status\n  method: get\n  operationId: getApiScrapeBatchByIdStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/secrets/public-key\n  method: get\n  operationId: getSecretsPublicKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/secrets\n  method: get\n  operationId: listSecrets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/secrets\n  method: post\n  operationId: createSecret\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/secrets/{id}\n  method: get\n  operationId: getSecret\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/secrets/{id}\n  method: patch\n  operationId: updateSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/secrets/{id}\n  method: delete\n  operationId: deleteSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/secrets/{id}/versions\n  method: post\n  operationId: addSecretVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/secrets/{id}/versions/{version}\n  method: delete\n  operationId: deleteSecretVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/session\n  method: post\n  operationId: postApiSession\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/session/{id}\n  method: get\n  operationId: getApiSessionById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/session/{id}/stop\n  method: put\n  operationId: putApiSessionByIdStop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/session/{id}/update\n  method: put\n  operationId: putApiSessionByIdUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/session/{id}/captcha/evaluate\n  method: post\n  operationId: postApiSessionByIdCaptchaEvaluate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/session/{id}/recording-url\n  method: get\n  operationId: getApiSessionByIdRecordingUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/session/{id}/video-recording-url\n  method: get\n  operationId: getApiSessionByIdVideoRecordingUrl\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/session/{id}/downloads-url\n  method: get\n  operationId: getApiSessionByIdDownloadsUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/session/{id}/webmcp/tools\n  method: get\n  operationId: listWebmcpTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/session/{id}/webmcp/invoke\n  method: post\n  operationId: invokeWebmcpTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/session/{id}/webmcp/invocations\n\
  \  method: post\n  operationId: startWebmcpInvocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/session/{id}/webmcp/invocations/{invocationId}\n  method: get\n  operationId: getWebmcpInvocationResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/session/{id}/webmcp/invocations/{invocationId}/cancel\n  method: post\n  operationId: cancelWebmcpInvocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/session/{id}/credentials/fill\n  method: post\n  operationId: fillSessionCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sessions\n  method: get\n  operationId: getApiSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/snapshots\n  method: get\n  operationId: getApiSnapshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/snapshots/{key}\n  method: get\n  operationId: getApiSnapshotsByKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/snapshots/{key}\n  method: delete\n  operationId: deleteApiSnapshotsByKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/task/hyper-agent\n  method: post\n  operationId: postApiTaskHyperAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/task/hyper-agent/{id}\n  method: get\n  operationId: getApiTaskHyperAgentById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/task/hyper-agent/{id}/stop\n\
  \  method: put\n  operationId: putApiTaskHyperAgentByIdStop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/task/hyper-agent/{id}/status\n  method: get\n  operationId: getApiTaskHyperAgentByIdStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/task/browser-use\n  method: post\n  operationId: postApiTaskBrowserUse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/task/browser-use/{id}\n\
  \  method: get\n  operationId: getApiTaskBrowserUseById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/task/browser-use/{id}/stop\n  method: put\n  operationId: putApiTaskBrowserUseByIdStop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/task/browser-use/{id}/status\n  method: get\n  operationId: getApiTaskBrowserUseByIdStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/task/claude-computer-use\n  method: post\n  operationId: postApiTaskClaudeComputerUse\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/task/claude-computer-use/{id}\n  method: get\n  operationId: getApiTaskClaudeComputerUseById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/task/claude-computer-use/{id}/stop\n  method: put\n  operationId: putApiTaskClaudeComputerUseByIdStop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/task/claude-computer-use/{id}/status\n  method: get\n  operationId:\
  \ getApiTaskClaudeComputerUseByIdStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/task/gemini-computer-use\n  method: post\n  operationId: postApiTaskGeminiComputerUse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/task/gemini-computer-use/{id}\n  method: get\n  operationId: getApiTaskGeminiComputerUseById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/task/gemini-computer-use/{id}/stop\n  method: put\n  operationId: putApiTaskGeminiComputerUseByIdStop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/task/gemini-computer-use/{id}/status\n  method: get\n  operationId: getApiTaskGeminiComputerUseByIdStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/task/meta-computer-use\n  method: post\n  operationId: postApiTaskMetaComputerUse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/task/meta-computer-use/{id}\n  method: get\n  operationId: getApiTaskMetaComputerUseById\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/task/meta-computer-use/{id}/stop\n  method: put\n  operationId: putApiTaskMetaComputerUseByIdStop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/task/meta-computer-use/{id}/status\n  method: get\n  operationId: getApiTaskMetaComputerUseByIdStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/task/grok-computer-use\n  method: post\n  operationId: postApiTaskGrokComputerUse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/task/grok-computer-use/{id}\n  method: get\n  operationId: getApiTaskGrokComputerUseById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/task/grok-computer-use/{id}/stop\n  method: put\n  operationId: putApiTaskGrokComputerUseByIdStop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/task/grok-computer-use/{id}/status\n  method: get\n  operationId: getApiTaskGrokComputerUseByIdStatus\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/task/cua\n  method: post\n  operationId: postApiTaskCua\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/task/cua/{id}\n  method: get\n  operationId: getApiTaskCuaById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/task/cua/{id}/stop\n  method: put\n  operationId: putApiTaskCuaByIdStop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/task/cua/{id}/status\n  method: get\n  operationId: getApiTaskCuaByIdStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/task/jev\n  method: post\n  operationId: postApiTaskJev\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/task/jev/{id}\n  method: get\n  operationId: getApiTaskJevById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/task/jev/{id}/stop\n  method: put\n  operationId: putApiTaskJevByIdStop\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/task/jev/{id}/status\n  method: get\n  operationId: getApiTaskJevByIdStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vaults\n  method: get\n  operationId: listVaults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vaults\n  method: post\n  operationId: createVault\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/vaults/{id}\n  method: get\n  operationId: getVault\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vaults/{id}\n  method: patch\n  operationId: updateVault\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/vaults/{id}\n  method: delete\n  operationId: deleteVault\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/volume\n  method:\
  \ post\n  operationId: postApiVolume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/volume\n  method: get\n  operationId: getApiVolume\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/volume/{id}\n  method: get\n  operationId: getApiVolumeById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/volume/{key}\n  method: delete\n  operationId: deleteApiVolumeByKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/web/fetch\n  method: post\n  operationId: postApiWebFetch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/web/search\n  method: post\n  operationId: postApiWebSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/web/crawl\n  method: post\n  operationId: postApiWebCrawl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/web/crawl/{id}\n  method: get\n  operationId: getApiWebCrawlById\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/web/crawl/{id}/status\n  method: get\n  operationId: getApiWebCrawlByIdStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/session\n  method: post\n  operationId: postX402Session\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/web/fetch\n  method: post\n  operationId: postX402WebFetch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (32 KB total)\
  \ ---\n# Full source: https://artifacts.apis.io/hyperbrowser/agentic-access/hyperbrowser-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/hyperbrowser/agentic-access/hyperbrowser-agentic-access.yml
summary_line: 111 operations · 56 acting · 11 human-in-the-loop
tags:
- Browser Automation
- Browser Infrastructure
- Web Scraping
- Web Crawling
- Data Extraction
- AI Agents
- Computer Use
- Stealth
- Proxies
- CAPTCHA Solving
- MCP
- Hyper Agent
- x402
---
