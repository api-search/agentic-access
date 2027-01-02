---
acting_count: 27
action_class_counts:
  acting: 27
  connected: 28
api_specs:
- filename: tokencanopy-com-artifacts-api-openapi.yml
  format: yaml
  label: Token Canopy Artifacts API
  slug: tokencanopy-com-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-artifacts-api-openapi.yml
- filename: tokencanopy-com-changes-api-openapi.yml
  format: yaml
  label: Token Canopy Changes API
  slug: tokencanopy-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-changes-api-openapi.yml
- filename: tokencanopy-com-discovery-api-openapi.yml
  format: yaml
  label: Token Canopy Discovery API
  slug: tokencanopy-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-discovery-api-openapi.yml
- filename: tokencanopy-com-downloads-api-openapi.yml
  format: yaml
  label: Token Canopy Downloads API
  slug: tokencanopy-com-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-downloads-api-openapi.yml
- filename: tokencanopy-com-drives-api-openapi.yml
  format: yaml
  label: Token Canopy Drives API
  slug: tokencanopy-com-drives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-drives-api-openapi.yml
- filename: tokencanopy-com-folders-api-openapi.yml
  format: yaml
  label: Token Canopy Folders API
  slug: tokencanopy-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-folders-api-openapi.yml
- filename: tokencanopy-com-grants-api-openapi.yml
  format: yaml
  label: Token Canopy Grants API
  slug: tokencanopy-com-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-grants-api-openapi.yml
- filename: tokencanopy-com-health-api-openapi.yml
  format: yaml
  label: Token Canopy Health API
  slug: tokencanopy-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-health-api-openapi.yml
- filename: tokencanopy-com-navigation-api-openapi.yml
  format: yaml
  label: Token Canopy Navigation API
  slug: tokencanopy-com-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-navigation-api-openapi.yml
- filename: tokencanopy-com-search-api-openapi.yml
  format: yaml
  label: Token Canopy Search API
  slug: tokencanopy-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-search-api-openapi.yml
- filename: tokencanopy-com-shares-api-openapi.yml
  format: yaml
  label: Token Canopy Shares API
  slug: tokencanopy-com-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-shares-api-openapi.yml
- filename: tokencanopy-com-shares-redemption-api-openapi.yml
  format: yaml
  label: Token Canopy Shares Redemption API
  slug: tokencanopy-com-shares-redemption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-shares-redemption-api-openapi.yml
- filename: tokencanopy-com-sheets-api-openapi.yml
  format: yaml
  label: Token Canopy Sheets API
  slug: tokencanopy-com-sheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-sheets-api-openapi.yml
- filename: tokencanopy-com-uploads-api-openapi.yml
  format: yaml
  label: Token Canopy Uploads API
  slug: tokencanopy-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-uploads-api-openapi.yml
- filename: tokencanopy-com-versions-api-openapi.yml
  format: yaml
  label: Token Canopy Versions API
  slug: tokencanopy-com-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-versions-api-openapi.yml
- filename: tokencanopy-com-viewer-sessions-api-openapi.yml
  format: yaml
  label: Token Canopy Viewer Sessions API
  slug: tokencanopy-com-viewer-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokencanopy-com/openapi/tokencanopy-com-viewer-sessions-api-openapi.yml
consequence_counts:
  read: 28
  safety-critical: 2
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Token Canopy Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v0/drives/{drive_id}/grants/{grant_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v0/drives/{drive_id}/shares/{share_id}
operation_count: 55
overview: 'Token Canopy exposes 55 API operations that an AI agent could call, of which 27 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read, 25 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Token Canopy
provider_slug: tokencanopy-com
slug: tokencanopy-com-agentic-access
source_filename: tokencanopy-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/tokencanopy-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 55\n  by_action_class:\n    connected: 28\n    acting: 27\n  by_consequence:\n    read: 28\n    write: 25\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /s/{share_key}\n  method: get\n  operationId: shares_redeem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives\n  method: get\n  operationId: drives_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives\n\
  \  method: post\n  operationId: drives_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}\n  method: get\n  operationId: drives_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}\n  method: patch\n  operationId: drives_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}\n  method: delete\n  operationId: drives_delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/restore\n  method: post\n  operationId: drives_restore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/usage\n  method: get\n  operationId: drives_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/folders\n  method: get\n  operationId: folders_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/folders\n  method: post\n  operationId: folders_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/folders/{folder_id}\n  method: get\n  operationId: folders_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/folders/{folder_id}\n  method: patch\n  operationId: folders_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/folders/{folder_id}\n  method: delete\n  operationId: folders_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/folders/{folder_id}/restore\n  method: post\n  operationId: folders_restore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/folders/{folder_id}/copy\n  method: post\n  operationId: folders_copy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/grants\n  method: get\n  operationId: grants_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/grants\n  method: post\n  operationId: grants_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/grants/{grant_id}\n  method: get\n  operationId: grants_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v0/drives/{drive_id}/grants/{grant_id}\n  method: patch\n  operationId: grants_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/grants/{grant_id}\n  method: delete\n  operationId: grants_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v0/drives/{drive_id}/shares\n  method: get\n  operationId: shares_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v0/drives/{drive_id}/shares\n  method: post\n  operationId: shares_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/shares/{share_id}\n  method: get\n  operationId: shares_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/shares/{share_id}\n  method: delete\n  operationId: shares_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /v0/drives/{drive_id}/shares/{share_id}/rotate\n  method: post\n  operationId: shares_rotate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/entries\n  method: get\n  operationId: entries_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/lookup\n  method: get\n  operationId: lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/search\n  method: get\n  operationId: drive_search\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/artifacts\n  method: get\n  operationId: artifacts_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/artifacts\n  method: post\n  operationId: artifacts_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/artifacts/{artifact_id}\n  method: get\n  operationId: artifacts_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/artifacts/{artifact_id}\n  method: patch\n\
  \  operationId: artifacts_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/artifacts/{artifact_id}\n  method: delete\n  operationId: artifacts_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/artifacts/{artifact_id}/restore\n  method: post\n  operationId: artifacts_restore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/artifacts/{artifact_id}/content\n  method: get\n  operationId: artifacts_content\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/artifacts/{artifact_id}/copy\n  method: post\n  operationId: artifacts_copy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/artifacts/{artifact_id}/sheets\n  method: get\n  operationId: sheets_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/artifacts/{artifact_id}/cells\n\
  \  method: get\n  operationId: sheet_cells_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/artifacts/{artifact_id}/versions/{version_id}/sheets\n  method: get\n  operationId: version_sheets_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/artifacts/{artifact_id}/versions/{version_id}/cells\n  method: get\n  operationId: version_cells_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/changes\n  method: get\n  operationId: changes_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/artifacts/{artifact_id}/versions\n\
  \  method: get\n  operationId: versions_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/artifacts/{artifact_id}/versions\n  method: post\n  operationId: versions_append\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/artifacts/{artifact_id}/versions/{version_id}\n  method: get\n  operationId: versions_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/artifacts/{artifact_id}/versions/{version_id}/content\n  method: get\n  operationId: versions_content\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/artifacts/{artifact_id}/versions/{version_id}/restore\n  method: post\n  operationId: versions_restore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/uploads\n  method: post\n  operationId: uploads_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/uploads/{upload_id}\n  method: get\n  operationId: uploads_read\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/drives/{drive_id}/uploads/{upload_id}\n  method: delete\n  operationId: uploads_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/uploads/{upload_id}/complete\n  method: post\n  operationId: uploads_complete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/download-capabilities\n  method: post\n  operationId: download_capabilities_create\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/drives/{drive_id}/artifacts/{artifact_id}/viewer-sessions\n  method: post\n  operationId: viewer_sessions_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: oauth_protected_resource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/mcp\n  method: get\n  operationId:\
  \ oauth_protected_resource_mcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tokencanopy-com/agentic-access/tokencanopy-com-agentic-access.yml
summary_line: 55 operations · 27 acting · 2 human-in-the-loop
tags:
- Artificial Intelligence
- Collaboration
- Workspace
- Privacy
- Email
---
