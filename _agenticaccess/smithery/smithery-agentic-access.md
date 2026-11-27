---
acting_count: 34
action_class_counts:
  acting: 34
  connected: 27
api_specs:
- filename: smithery-connect-api-openapi.yml
  format: yaml
  label: Smithery Connect API
  slug: smithery-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithery/openapi/smithery-connect-api-openapi.yml
- filename: smithery-connect-mcp-api-openapi.yml
  format: yaml
  label: Smithery connect.mcp API
  slug: smithery-connect-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithery/openapi/smithery-connect-mcp-api-openapi.yml
- filename: smithery-domains-api-openapi.yml
  format: yaml
  label: Smithery Domains API
  slug: smithery-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithery/openapi/smithery-domains-api-openapi.yml
- filename: smithery-health-api-openapi.yml
  format: yaml
  label: Smithery Health API
  slug: smithery-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithery/openapi/smithery-health-api-openapi.yml
- filename: smithery-namespaces-api-openapi.yml
  format: yaml
  label: Smithery Namespaces API
  slug: smithery-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithery/openapi/smithery-namespaces-api-openapi.yml
- filename: smithery-organizations-api-openapi.yml
  format: yaml
  label: Smithery Organizations API
  slug: smithery-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithery/openapi/smithery-organizations-api-openapi.yml
- filename: smithery-servers-api-openapi.yml
  format: yaml
  label: Smithery Servers API
  slug: smithery-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithery/openapi/smithery-servers-api-openapi.yml
- filename: smithery-skills-api-openapi.yml
  format: yaml
  label: Smithery Skills API
  slug: smithery-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithery/openapi/smithery-skills-api-openapi.yml
- filename: smithery-tokens-api-openapi.yml
  format: yaml
  label: Smithery Tokens API
  slug: smithery-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithery/openapi/smithery-tokens-api-openapi.yml
consequence_counts:
  read: 27
  safety-critical: 1
  write: 33
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Smithery Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /organizations/{orgId}/api-keys/{keyId}
operation_count: 61
overview: 'Smithery exposes 61 API operations that an AI agent could call, of which 34 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read, 33 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Smithery
provider_slug: smithery
slug: smithery-agentic-access
source_filename: smithery-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/smithery-connect-api-openapi.yml, openapi/smithery-connect-mcp-api-openapi.yml,\n  openapi/smithery-domains-api-openapi.yml, openapi/smithery-health-api-openapi.yml, openapi/smithery-namespaces-api-openapi.yml,\n  openapi/smithery-organizations-api-openapi.yml, openapi/smithery-servers-api-openapi.yml,\n  openapi/smithery-skills-api-openapi.yml, openapi/smithery-tokens-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 61\n  by_action_class:\n    connected: 27\n    acting: 34\n  by_consequence:\n    read: 27\n    write: 33\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /connect/{namespace}\n  method: get\n  operationId: getSmithery.run:namespace\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connect/{namespace}\n  method: post\n  operationId: postSmithery.run:namespace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/{namespace}/{connectionId}/.triggers\n  method: get\n  operationId: getSmithery.run:namespace:connectionId.triggers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connect/{namespace}/{connectionId}/.triggers/{triggerName}\n  method: get\n  operationId: getSmithery.run:namespace:connectionId.triggers:triggerName\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connect/{namespace}/{connectionId}/.triggers/{triggerName}\n  method: post\n  operationId: postSmithery.run:namespace:connectionId.triggers:triggerName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/{namespace}/{connectionId}/.triggers/{triggerName}\n  method: delete\n  operationId: deleteSmithery.run:namespace:connectionId.triggers:triggerName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/{namespace}/{connectionId}\n\
  \  method: get\n  operationId: getSmithery.run:namespace:connectionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connect/{namespace}/{connectionId}\n  method: put\n  operationId: putSmithery.run:namespace:connectionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/{namespace}/{connectionId}\n  method: delete\n  operationId: deleteSmithery.run:namespace:connectionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /connect/{namespace}/.tools\n  method: get\n  operationId: getSmithery.run:namespace.tools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connect/{namespace}/{connectionId}/.tools\n  method: get\n  operationId: getSmithery.run:namespace:connectionId.tools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connect/{namespace}/{connectionId}/.tools/{toolPath}\n  method: get\n  operationId: getSmithery.run:namespace:connectionId.tools:toolPath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connect/{namespace}/{connectionId}/.tools/{toolPath}\n  method: post\n  operationId: postSmithery.run:namespace:connectionId.tools:toolPath\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/{namespace}/.subscriptions\n  method: get\n  operationId: getSmithery.run:namespace.subscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connect/{namespace}/.subscriptions\n  method: post\n  operationId: postSmithery.run:namespace.subscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/{namespace}/.subscriptions/{subscriptionId}\n  method: delete\n  operationId: deleteSmithery.run:namespace.subscriptions:subscriptionId\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/{namespace}/{connectionId}/.triggers/{triggerName}/{triggerId}\n  method: get\n  operationId: getSmithery.run:namespace:connectionId.triggers:triggerName:triggerId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connect/{namespace}/{connectionId}/.triggers/{triggerName}/{triggerId}\n  method: delete\n  operationId: deleteSmithery.run:namespace:connectionId.triggers:triggerName:triggerId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/{namespace}/{connectionId}/.subscriptions\n  method: get\n  operationId: getSmithery.run:namespace:connectionId.subscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connect/{namespace}/{connectionId}/.subscriptions\n  method: post\n  operationId: postSmithery.run:namespace:connectionId.subscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/{namespace}/{connectionId}/.subscriptions/{subscriptionId}\n  method: delete\n  operationId: deleteSmithery.run:namespace:connectionId.subscriptions:subscriptionId\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/{namespace}/{connectionId}/mcp\n  method: post\n  operationId: post:namespace:connectionIdMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{qualifiedName}/domains\n  method: get\n  operationId: getServers:namespaceDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{qualifiedName}/domains/{domainId}\n  method: patch\n  operationId: patchServers:namespaceDomains:domainId\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /namespaces\n  method: get\n  operationId: getNamespaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /namespaces\n  method: post\n  operationId: postNamespaces\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /namespaces/{name}\n  method: put\n  operationId: putNamespaces:name\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /namespaces/{name}\n  method: delete\n  operationId: deleteNamespaces:name\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /namespaces/{namespace}/servers/{server}\n  method: put\n  operationId: putNamespaces:namespaceServers:server\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{orgId}/api-keys\n  method: post\n  operationId: postOrganizations:orgIdApi-keys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{orgId}/api-keys\n  method: get\n  operationId: getOrganizations:orgIdApi-keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{orgId}/api-keys/{keyId}\n  method: delete\n  operationId: deleteOrganizations:orgIdApi-keys:keyId\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /servers/{qualifiedName}\n  method: get\n  operationId: getServers:namespace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{qualifiedName}\n  method: put\n  operationId: putServers:namespace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{qualifiedName}\n  method: patch\n  operationId: patchServers:namespace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{qualifiedName}\n  method: delete\n  operationId: deleteServers:namespace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{qualifiedName}/download\n  method: get\n  operationId: getServers:namespaceDownload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{qualifiedName}/releases\n  method: put\n  operationId: putServers:namespaceReleases\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{qualifiedName}/releases\n  method: get\n  operationId: getServers:namespaceReleases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{qualifiedName}/releases/{id}\n  method: get\n  operationId: getServers:namespaceReleases:id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{qualifiedName}/releases/{id}/stream\n  method: get\n  operationId: getServers:namespaceReleases:idStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{qualifiedName}/releases/{id}/resume\n\
  \  method: post\n  operationId: postServers:namespaceReleases:idResume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{qualifiedName}/logs\n  method: get\n  operationId: getServers:namespaceLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{qualifiedName}/secrets\n  method: get\n  operationId: getServers:namespaceSecrets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{qualifiedName}/secrets\n  method: put\n  operationId: putServers:namespaceSecrets\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{qualifiedName}/secrets/{secretName}\n  method: delete\n  operationId: deleteServers:namespaceSecrets:secretName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{qualifiedName}/icon\n  method: put\n  operationId: putServers:namespaceIcon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /servers/{qualifiedName}/icon\n  method: delete\n  operationId: deleteServers:namespaceIcon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{qualifiedName}/icon\n  method: get\n  operationId: getServers:namespaceIcon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{qualifiedName}/experimental/tools/{toolName}/output-schema\n  method: get\n  operationId: getServers:namespaceExperimentalTools:toolNameOutput-schema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers\n  method: get\n  operationId: getServers\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /skills\n  method: get\n  operationId: getSkills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /skills\n  method: post\n  operationId: postSkills\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /skills/{namespace}/{slug}\n  method: get\n  operationId: getSkills:namespace:slug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /skills/{namespace}/{slug}\n  method: put\n  operationId: putSkills:namespace:slug\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /skills/{namespace}/{slug}\n  method: delete\n  operationId: deleteSkills:namespace:slug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /skills/{namespace}/{slug}/download\n  method: get\n  operationId: getSkills:namespace:slugDownload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /skills/{namespace}/{slug}/sync\n  method: post\n  operationId: postSkills:namespace:slugSync\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /skills/{namespace}/{slug}/upload\n  method: put\n  operationId: putSkills:namespace:slugUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokens\n  method: post\n  operationId: postTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/smithery/agentic-access/smithery-agentic-access.yml
summary_line: 61 operations · 34 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- LLM
- MCP
- AI Agents
- Developer Tools
- Registry
- Skills
- Tool Discovery
---
