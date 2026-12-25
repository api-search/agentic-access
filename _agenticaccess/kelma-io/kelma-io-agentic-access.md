---
acting_count: 65
action_class_counts:
  acting: 65
  connected: 45
api_specs:
- filename: kelma-io-account-api-openapi.yml
  format: yaml
  label: Kelma Account API
  slug: kelma-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-account-api-openapi.yml
- filename: kelma-io-applications-api-openapi.yml
  format: yaml
  label: Kelma Applications API
  slug: kelma-io-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-applications-api-openapi.yml
- filename: kelma-io-backups-api-openapi.yml
  format: yaml
  label: Kelma Backups API
  slug: kelma-io-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-backups-api-openapi.yml
- filename: kelma-io-cache-performance-api-openapi.yml
  format: yaml
  label: Kelma Cache & performance API
  slug: kelma-io-cache-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-cache-performance-api-openapi.yml
- filename: kelma-io-collaborators-api-openapi.yml
  format: yaml
  label: Kelma Collaborators API
  slug: kelma-io-collaborators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-collaborators-api-openapi.yml
- filename: kelma-io-credentials-api-openapi.yml
  format: yaml
  label: Kelma Credentials API
  slug: kelma-io-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-credentials-api-openapi.yml
- filename: kelma-io-cron-jobs-api-openapi.yml
  format: yaml
  label: Kelma Cron jobs API
  slug: kelma-io-cron-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-cron-jobs-api-openapi.yml
- filename: kelma-io-databases-api-openapi.yml
  format: yaml
  label: Kelma Databases API
  slug: kelma-io-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-databases-api-openapi.yml
- filename: kelma-io-dns-api-openapi.yml
  format: yaml
  label: Kelma DNS API
  slug: kelma-io-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-dns-api-openapi.yml
- filename: kelma-io-domains-api-openapi.yml
  format: yaml
  label: Kelma Domains API
  slug: kelma-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-domains-api-openapi.yml
- filename: kelma-io-git-api-openapi.yml
  format: yaml
  label: Kelma Git API
  slug: kelma-io-git-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-git-api-openapi.yml
- filename: kelma-io-monitoring-reports-api-openapi.yml
  format: yaml
  label: Kelma Monitoring & reports API
  slug: kelma-io-monitoring-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-monitoring-reports-api-openapi.yml
- filename: kelma-io-push-to-live-api-openapi.yml
  format: yaml
  label: Kelma Push to live API
  slug: kelma-io-push-to-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-push-to-live-api-openapi.yml
- filename: kelma-io-redirects-api-openapi.yml
  format: yaml
  label: Kelma Redirects API
  slug: kelma-io-redirects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-redirects-api-openapi.yml
- filename: kelma-io-security-api-openapi.yml
  format: yaml
  label: Kelma Security API
  slug: kelma-io-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-security-api-openapi.yml
- filename: kelma-io-sites-api-openapi.yml
  format: yaml
  label: Kelma Sites API
  slug: kelma-io-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-sites-api-openapi.yml
- filename: kelma-io-terminal-api-openapi.yml
  format: yaml
  label: Kelma Terminal API
  slug: kelma-io-terminal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-terminal-api-openapi.yml
- filename: kelma-io-wordpress-api-openapi.yml
  format: yaml
  label: Kelma Word Press API
  slug: kelma-io-wordpress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-wordpress-api-openapi.yml
consequence_counts:
  physical: 4
  read: 45
  safety-critical: 5
  write: 56
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: Kelma Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/sites/{site}/cache/opcache/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/sites/{site}/collaborators/invitations/{invitation}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/sites/{site}/credentials/sftp/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/sites/{site}/databases/{database}/reset-password
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/sites/{site}/wordpress/users/{user}/reset-password
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/sites/{site}/git/auto-deploy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/sites/{site}/git/deploy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/sites/{site}/git/key
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/sites/{site}/git/script
operation_count: 110
overview: 'Kelma exposes 110 API operations that an AI agent could call, of which 65 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 45 read, 56 write, 4 physical, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kelma
provider_slug: kelma-io
slug: kelma-io-agentic-access
source_filename: kelma-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/kelma-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 110\n  by_action_class:\n    connected: 45\n    acting: 65\n  by_consequence:\n    read: 45\n    write: 56\n    safety-critical: 5\n    physical: 4\n  human_in_the_loop_required: 5\noperations:\n- path: /v1/me\n  method: get\n  operationId: getTheCurrentToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/activity\n  method: get\n  operationId: listAccountActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/sites\n  method: get\n  operationId: listSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites\n  method: post\n  operationId: createASite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/statuses\n  method: get\n  operationId: getSiteStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}\n  method: get\n  operationId: getASite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}\n\
  \  method: delete\n  operationId: deleteASite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/settings\n  method: get\n  operationId: getSiteSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/settings\n  method: patch\n  operationId: updateSiteSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/settings/php-version\n  method: patch\n  operationId: changeThePhpVersion\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/operations\n  method: get\n  operationId: listServerOperations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/operations/{operation}\n  method: get\n  operationId: getAServerOperation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/apps\n  method: get\n  operationId: getTheInstalledApplication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/sites/{site}/apps\n  method: post\n  operationId: installAnApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/apps\n  method: delete\n  operationId: uninstallTheApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/apps/detect\n  method: get\n  operationId: detectWordpress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/multisite\n  method: get\n\
  \  operationId: getMultisiteStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/multisite\n  method: post\n  operationId: turnMultisiteOnOrOff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/multisite/domains\n  method: post\n  operationId: connectASubSiteAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/redis\n  method: get\n  operationId: getRedisObjectCacheStatus\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/redis\n  method: post\n  operationId: turnRedisObjectCacheOnOrOff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/redis/flush\n  method: post\n  operationId: flushTheRedisObjectCache\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/wordpress\n  method: get\n  operationId: getWordpressVersionAndUpdates\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/wordpress/updates\n  method: post\n  operationId: updateWordpress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/wordpress/tasks/{task}\n  method: get\n  operationId: getAWordpressTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/wordpress/plugins\n  method: get\n  operationId: listPlugins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/wordpress/plugins\n\
  \  method: post\n  operationId: installAPlugin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/wordpress/plugins/{plugin}/activate\n  method: post\n  operationId: activateAPlugin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/wordpress/plugins/{plugin}/deactivate\n  method: post\n  operationId: deactivateAPlugin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/wordpress/plugins/{plugin}\n  method: delete\n  operationId: deleteAPlugin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/wordpress/themes\n  method: get\n  operationId: listThemes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/wordpress/themes\n  method: post\n  operationId: installATheme\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/wordpress/themes/{theme}/activate\n  method: post\n  operationId: activateATheme\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/wordpress/themes/{theme}\n  method: delete\n  operationId: deleteATheme\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/wordpress/search-replace\n  method: post\n  operationId: searchAndReplaceInTheDatabase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/wordpress/users\n  method: get\n  operationId: listWordpressUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/wordpress/users\n  method: post\n  operationId: createAWordpressUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/wordpress/users/{user}\n  method: patch\n  operationId: changeAWordpressUserRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/wordpress/users/{user}\n  method: delete\n  operationId: deleteAWordpressUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/wordpress/users/{user}/reset-password\n  method: post\n  operationId: resetAWordpressUserPassword\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit:\
  \ required\n- path: /v1/sites/{site}/domains\n  method: get\n  operationId: listDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/domains\n  method: post\n  operationId: addADomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/domains/primary\n  method: post\n  operationId: setThePrimaryDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/domains/{alias}\n\
  \  method: delete\n  operationId: removeADomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/dns/zones\n  method: get\n  operationId: listCloudflareZones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/dns/zones/{zone}/records\n  method: get\n  operationId: listDnsRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/dns/zones/{zone}/records\n  method: post\n  operationId: createADnsRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/dns/zones/{zone}/records/{record}\n  method: put\n  operationId: updateADnsRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/dns/zones/{zone}/records/{record}\n  method: delete\n  operationId: deleteADnsRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/dns/zones/{zone}/export\n\
  \  method: get\n  operationId: exportAZoneFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/dns/zones/{zone}/import\n  method: post\n  operationId: importAZoneFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/dns/zones/{zone}/connect\n  method: get\n  operationId: previewPointToKelma\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/dns/zones/{zone}/connect\n  method: post\n  operationId: pointAHostnameToKelma\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/databases\n  method: get\n  operationId: listDatabases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/databases\n  method: post\n  operationId: createADatabase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/databases/{database}\n  method: delete\n  operationId: deleteADatabase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/backups\n  method: get\n  operationId: listBackups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/backups\n  method: post\n  operationId: takeASnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/backup-runs\n  method: get\n  operationId: listBackupRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/backup-runs/{run}\n\
  \  method: get\n  operationId: getABackupRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/backups/schedule\n  method: get\n  operationId: getNightlyBackupStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/backups/schedule\n  method: post\n  operationId: turnOnNightlyBackups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/backups/schedule\n  method: delete\n  operationId: turnOffNightlyBackups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/backups/contents\n  method: get\n  operationId: listWhatIsInsideABackup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/backups/download\n  method: get\n  operationId: downloadABackup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/backups/restore\n  method: post\n  operationId: restoreABackup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/sites/{site}/backups/{backup}\n  method: delete\n  operationId: turnOffABackupSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/push\n  method: get\n  operationId: getPushStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/push\n  method: post\n  operationId: pushToAnotherSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/push/tables\n\
  \  method: get\n  operationId: listSourceTables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/git\n  method: post\n  operationId: connectARepository\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/git/branches\n  method: get\n  operationId: listBranches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/git/key\n  method: post\n  operationId: getTheDeployKey\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/git/deploy\n  method: post\n  operationId: deployNow\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/git/auto-deploy\n  method: patch\n  operationId: turnPushToDeployOnOrOff\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/sites/{site}/git/deployments\n  method: get\n  operationId: listDeployments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/git/deployments/{deployment}\n  method: get\n  operationId: getADeployment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/git/deployments/{deployment}/log\n  method: get\n  operationId: getADeploymentLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/git/script\n  method: get\n  operationId: getTheDeployScript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/git/script\n\
  \  method: patch\n  operationId: updateTheDeployScript\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/git/webhook\n  method: get\n  operationId: getTheDeployWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/git/webhook/rotate\n  method: post\n  operationId: rotateTheWebhookSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/sites/{site}/cache/purge\n  method: post\n  operationId: purgeAllCaches\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/cache/fastcgi/flush\n  method: post\n  operationId: flushTheNginxFastcgiCache\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/cache/opcache/reset\n  method: post\n  operationId: resetPhpOpcache\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange:\
  \ true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/sites/{site}/security\n  method: get\n  operationId: getSecuritySettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/security\n  method: patch\n  operationId: updateSecuritySettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/cronjobs\n  method: get\n  operationId: listCronJobsAndAutomations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/cronjobs\n\
  \  method: post\n  operationId: createACronJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/cronjobs/automations/{automation}\n  method: post\n  operationId: toggleABuiltInAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/cronjobs/{cronjob}\n  method: delete\n  operationId: deleteACronJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/redirects\n  method: get\n  operationId: listRedirects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/redirects\n  method: post\n  operationId: createARedirect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/redirects\n  method: delete\n  operationId: deleteAllRedirects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/sites/{site}/redirects/export\n  method: get\n  operationId: exportRedirectsAsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/redirects/import\n  method: post\n  operationId: importRedirectsFromCsv\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/redirects/{redirect}\n  method: delete\n  operationId: deleteARedirect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/sites/{site}/monitoring\n  method: get\n  operationId: getServerHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/monitoring/reports\n  method: post\n  operationId: setEmailReports\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/reports\n  method: get\n  operationId: getTrafficAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/logs\n  method: get\n  operationId: getTrafficAndSecurityLogs\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/collaborators\n  method: get\n  operationId: listCollaboratorsAndInvitations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site}/collaborators\n  method: post\n  operationId: inviteACollaborator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/collaborators/invitations/{invitation}\n  method: delete\n  operationId: revokeAnInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n    \
  \  purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/sites/{site}/collaborators/{collaborator}\n  method: delete\n  operationId: removeACollaborator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site}/terminal\n  method: post\n  operationId: runACommand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (33 KB total) ---\n# Full source: https://artifacts.apis.io/kelma-io/agentic-access/kelma-io-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/kelma-io/agentic-access/kelma-io-agentic-access.yml
summary_line: 110 operations · 65 acting · 5 human-in-the-loop
tags:
- Company
- WordPress
- WooCommerce
- Hosting
- Cloud
- MCP
- Middle East
- AI Agents
---
