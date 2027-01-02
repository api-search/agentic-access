---
acting_count: 843
action_class_counts:
  acting: 843
  connected: 1204
api_specs:
- filename: sharepoint-admin-edge-api-openapi.yml
  format: yaml
  label: Microsoft SharePoint Admin.edge API
  slug: sharepoint-admin-edge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharepoint/openapi/sharepoint-admin-edge-api-openapi.yml
- filename: sharepoint-groups-group-functions-api-openapi.yml
  format: yaml
  label: Microsoft SharePoint Groups.group.Functions API
  slug: sharepoint-groups-group-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharepoint/openapi/sharepoint-groups-group-functions-api-openapi.yml
- filename: sharepoint-groups-site-api-openapi.yml
  format: yaml
  label: Microsoft SharePoint Groups.site API
  slug: sharepoint-groups-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharepoint/openapi/sharepoint-groups-site-api-openapi.yml
- filename: sharepoint-sites-baseitem-api-openapi.yml
  format: yaml
  label: Microsoft SharePoint Sites.base Item API
  slug: sharepoint-sites-baseitem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharepoint/openapi/sharepoint-sites-baseitem-api-openapi.yml
- filename: sharepoint-sites-basesitepage-api-openapi.yml
  format: yaml
  label: Microsoft SharePoint Sites.base Site Page API
  slug: sharepoint-sites-basesitepage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharepoint/openapi/sharepoint-sites-basesitepage-api-openapi.yml
- filename: sharepoint-sites-columndefinition-api-openapi.yml
  format: yaml
  label: Microsoft SharePoint Sites.column Definition API
  slug: sharepoint-sites-columndefinition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharepoint/openapi/sharepoint-sites-columndefinition-api-openapi.yml
- filename: sharepoint-sites-contenttype-api-openapi.yml
  format: yaml
  label: Microsoft SharePoint Sites.content Type API
  slug: sharepoint-sites-contenttype-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharepoint/openapi/sharepoint-sites-contenttype-api-openapi.yml
- filename: sharepoint-sites-drive-api-openapi.yml
  format: yaml
  label: Microsoft SharePoint Sites.drive API
  slug: sharepoint-sites-drive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharepoint/openapi/sharepoint-sites-drive-api-openapi.yml
- filename: sharepoint-sites-itemanalytics-api-openapi.yml
  format: yaml
  label: Microsoft SharePoint Sites.item Analytics API
  slug: sharepoint-sites-itemanalytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharepoint/openapi/sharepoint-sites-itemanalytics-api-openapi.yml
- filename: sharepoint-sites-list-api-openapi.yml
  format: yaml
  label: Microsoft SharePoint Sites.list API
  slug: sharepoint-sites-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharepoint/openapi/sharepoint-sites-list-api-openapi.yml
- filename: sharepoint-sites-onenote-api-openapi.yml
  format: yaml
  label: Microsoft SharePoint Sites.onenote API
  slug: sharepoint-sites-onenote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharepoint/openapi/sharepoint-sites-onenote-api-openapi.yml
- filename: sharepoint-sites-permission-api-openapi.yml
  format: yaml
  label: Microsoft SharePoint Sites.permission API
  slug: sharepoint-sites-permission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharepoint/openapi/sharepoint-sites-permission-api-openapi.yml
- filename: sharepoint-sites-richlongrunningoperation-api-openapi.yml
  format: yaml
  label: Microsoft SharePoint Sites.rich Long Running Operation API
  slug: sharepoint-sites-richlongrunningoperation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharepoint/openapi/sharepoint-sites-richlongrunningoperation-api-openapi.yml
- filename: sharepoint-sites-site-actions-api-openapi.yml
  format: yaml
  label: Microsoft SharePoint Sites.site.Actions API
  slug: sharepoint-sites-site-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharepoint/openapi/sharepoint-sites-site-actions-api-openapi.yml
- filename: sharepoint-sites-site-api-openapi.yml
  format: yaml
  label: Microsoft SharePoint Sites.site API
  slug: sharepoint-sites-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharepoint/openapi/sharepoint-sites-site-api-openapi.yml
- filename: sharepoint-sites-site-functions-api-openapi.yml
  format: yaml
  label: Microsoft SharePoint Sites.site.Functions API
  slug: sharepoint-sites-site-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharepoint/openapi/sharepoint-sites-site-functions-api-openapi.yml
- filename: sharepoint-sites-store-api-openapi.yml
  format: yaml
  label: Microsoft SharePoint Sites.store API
  slug: sharepoint-sites-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharepoint/openapi/sharepoint-sites-store-api-openapi.yml
- filename: sharepoint-sites-user-api-openapi.yml
  format: yaml
  label: Microsoft SharePoint Sites.user API
  slug: sharepoint-sites-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharepoint/openapi/sharepoint-sites-user-api-openapi.yml
consequence_counts:
  read: 1204
  safety-critical: 6
  write: 837
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: Microsoft SharePoint Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /groups/{group-id}/sites/{site-id}/lists/{list-id}/items/{listItem-id}/permissions/{permission-id}/revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /groups/{group-id}/sites/{site-id}/lists/{list-id}/permissions/{permission-id}/revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /groups/{group-id}/sites/{site-id}/permissions/{permission-id}/revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /sites/{site-id}/lists/{list-id}/items/{listItem-id}/permissions/{permission-id}/revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /sites/{site-id}/lists/{list-id}/permissions/{permission-id}/revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /sites/{site-id}/permissions/{permission-id}/revokeGrants
operation_count: 2047
overview: 'Microsoft SharePoint exposes 2047 API operations that an AI agent could call, of which 843 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1204 read, 837 write, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Microsoft SharePoint
provider_slug: sharepoint
slug: sharepoint-agentic-access
source_filename: sharepoint-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/sharepoint-admin-edge-api-openapi.yml, openapi/sharepoint-batch-api-openapi.yml,\n  openapi/sharepoint-files-api-openapi.yml, openapi/sharepoint-groups-group-functions-api-openapi.yml,\n  openapi/sharepoint-groups-site-api-openapi.yml, openapi/sharepoint-items-api-openapi.yml,\n  openapi/sharepoint-listitems-api-openapi.yml, openapi/sharepoint-lists-api-openapi.yml, openapi/sharepoint-search-api-openapi.yml,\n  openapi/sharepoint-site-api-openapi.yml, openapi/sharepoint-sites-api-openapi.yml, openapi/sharepoint-sites-baseitem-api-openapi.yml,\n  openapi/sharepoint-sites-basesitepage-api-openapi.yml, openapi/sharepoint-sites-columndefinition-api-openapi.yml,\n  openapi/sharepoint-sites-contenttype-api-openapi.yml, openapi/sharepoint-sites-drive-api-openapi.yml,\n  openapi/sharepoint-sites-itemanalytics-api-openapi.yml, openapi/sharepoint-sites-list-api-openapi.yml,\n  openapi/sharepoint-sites-onenote-api-openapi.yml,\
  \ openapi/sharepoint-sites-permission-api-openapi.yml,\n  openapi/sharepoint-sites-richlongrunningoperation-api-openapi.yml, openapi/sharepoint-sites-site-actions-api-openapi.yml,\n  openapi/sharepoint-sites-site-api-openapi.yml, openapi/sharepoint-sites-site-functions-api-openapi.yml,\n  openapi/sharepoint-sites-store-api-openapi.yml, openapi/sharepoint-sites-user-api-openapi.yml,\n  openapi/sharepoint-user-profiles-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 2047\n  by_action_class:\n    connected: 1204\n    acting: 843\n  by_consequence:\n    read: 1204\n    write: 837\n    safety-critical: 6\n  human_in_the_loop_required: 6\noperations:\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/sites\n  method: get\n\
  \  operationId: admin.edge.internetExplorerMode.siteLists.ListSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/sites\n  method: post\n  operationId: admin.edge.internetExplorerMode.siteLists.CreateSites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/sites/{browserSite-id}\n  method: get\n  operationId: admin.edge.internetExplorerMode.siteLists.GetSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/sites/{browserSite-id}\n\
  \  method: patch\n  operationId: admin.edge.internetExplorerMode.siteLists.UpdateSites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/sites/{browserSite-id}\n  method: delete\n  operationId: admin.edge.internetExplorerMode.siteLists.DeleteSites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/sites/$count\n  method: get\n  operationId: admin.edge.internetExplorerMode.siteLists.sites.GetCount-da97\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /$batch\n  method: post\n  operationId: batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /web/getfolderbyserverrelativeurl('{folder_url}')/files\n  method: get\n  operationId: getFilesInFolder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /web/getfolderbyserverrelativeurl('{folder_url}')/files/add(url='{file_name}',overwrite=true)\n  method: post\n  operationId: uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /web/getfilebyserverrelativeurl('{file_url}')/$value\n  method: get\n  operationId: downloadFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/getByPath(path='{path}')/getActivitiesByInterval()\n  method: get\n  operationId: groups.group.sites.site.getByPath.getActivitiesByInterval-4c35\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/getByPath(path='{path}')/getActivitiesByInterval(startDateTime='{startDateTime}',endDateTime='{endDateTime}',interval='{interval}')\n  method: get\n  operationId: groups.group.sites.site.getByPath.getActivitiesByInterval-ad27\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/getByPath(path='{path}')/getApplicableContentTypesForList(listId='{listId}')\n  method: get\n  operationId: groups.group.sites.site.getByPath.getApplicableContentTypesForList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites\n  method: get\n  operationId: groups.ListSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}\n  method: get\n  operationId: groups.GetSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}\n\
  \  method: patch\n  operationId: groups.UpdateSites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/analytics\n  method: get\n  operationId: groups.sites.GetAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/analytics\n  method: patch\n  operationId: groups.sites.UpdateAnalytics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/analytics\n\
  \  method: delete\n  operationId: groups.sites.DeleteAnalytics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/analytics/allTime\n  method: get\n  operationId: groups.sites.analytics.GetAllTime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/analytics/itemActivityStats\n  method: get\n  operationId: groups.sites.analytics.ListItemActivityStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/analytics/itemActivityStats\n  method: post\n  operationId:\
  \ groups.sites.analytics.CreateItemActivityStats\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/analytics/itemActivityStats/{itemActivityStat-id}\n  method: get\n  operationId: groups.sites.analytics.GetItemActivityStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/analytics/itemActivityStats/{itemActivityStat-id}\n  method: patch\n  operationId: groups.sites.analytics.UpdateItemActivityStats\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/analytics/itemActivityStats/{itemActivityStat-id}\n  method: delete\n  operationId: groups.sites.analytics.DeleteItemActivityStats\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/analytics/itemActivityStats/{itemActivityStat-id}/activities\n  method: get\n  operationId: groups.sites.analytics.itemActivityStats.ListActivities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/analytics/itemActivityStats/{itemActivityStat-id}/activities\n  method: post\n\
  \  operationId: groups.sites.analytics.itemActivityStats.CreateActivities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/analytics/itemActivityStats/{itemActivityStat-id}/activities/{itemActivity-id}\n  method: get\n  operationId: groups.sites.analytics.itemActivityStats.GetActivities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/analytics/itemActivityStats/{itemActivityStat-id}/activities/{itemActivity-id}\n  method: patch\n  operationId: groups.sites.analytics.itemActivityStats.UpdateActivities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/analytics/itemActivityStats/{itemActivityStat-id}/activities/{itemActivity-id}\n  method: delete\n  operationId: groups.sites.analytics.itemActivityStats.DeleteActivities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/analytics/itemActivityStats/{itemActivityStat-id}/activities/{itemActivity-id}/driveItem\n  method: get\n  operationId: groups.sites.analytics.itemActivityStats.activities.GetDriveItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/analytics/itemActivityStats/{itemActivityStat-id}/activities/{itemActivity-id}/driveItem/content\n  method: get\n  operationId: groups.sites.analytics.itemActivityStats.activities.GetDriveItemContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/analytics/itemActivityStats/{itemActivityStat-id}/activities/{itemActivity-id}/driveItem/content\n  method: put\n  operationId: groups.sites.analytics.itemActivityStats.activities.UpdateDriveItemContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/analytics/itemActivityStats/{itemActivityStat-id}/activities/{itemActivity-id}/driveItem/content\n\
  \  method: delete\n  operationId: groups.sites.analytics.itemActivityStats.activities.DeleteDriveItemContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/analytics/itemActivityStats/{itemActivityStat-id}/activities/$count\n  method: get\n  operationId: groups.sites.analytics.itemActivityStats.activities.GetCount-adef\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/analytics/itemActivityStats/$count\n  method: get\n  operationId: groups.sites.analytics.itemActivityStats.GetCount-81ab\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/analytics/lastSevenDays\n  method: get\n  operationId: groups.sites.analytics.GetLastSevenDays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/columns\n  method: get\n  operationId: groups.sites.ListColumns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/columns\n  method: post\n  operationId: groups.sites.CreateColumns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/columns/{columnDefinition-id}\n\
  \  method: get\n  operationId: groups.sites.GetColumns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/columns/{columnDefinition-id}\n  method: patch\n  operationId: groups.sites.UpdateColumns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/columns/{columnDefinition-id}\n  method: delete\n  operationId: groups.sites.DeleteColumns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /groups/{group-id}/sites/{site-id}/columns/{columnDefinition-id}/sourceColumn\n  method: get\n  operationId: groups.sites.columns.GetSourceColumn\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/columns/$count\n  method: get\n  operationId: groups.sites.columns.GetCount-c1d5\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes\n  method: get\n  operationId: groups.sites.ListContentTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes\n  method: post\n  operationId: groups.sites.CreateContentTypes\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}\n  method: get\n  operationId: groups.sites.GetContentTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}\n  method: patch\n  operationId: groups.sites.UpdateContentTypes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}\n\
  \  method: delete\n  operationId: groups.sites.DeleteContentTypes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/base\n  method: get\n  operationId: groups.sites.contentTypes.GetBase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/baseTypes\n  method: get\n  operationId: groups.sites.contentTypes.ListBaseTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/baseTypes/{contentType-id1}\n\
  \  method: get\n  operationId: groups.sites.contentTypes.GetBaseTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/baseTypes/$count\n  method: get\n  operationId: groups.sites.contentTypes.baseTypes.GetCount-968b\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/columnLinks\n  method: get\n  operationId: groups.sites.contentTypes.ListColumnLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/columnLinks\n  method: post\n  operationId: groups.sites.contentTypes.CreateColumnLinks\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/columnLinks/{columnLink-id}\n  method: get\n  operationId: groups.sites.contentTypes.GetColumnLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/columnLinks/{columnLink-id}\n  method: patch\n  operationId: groups.sites.contentTypes.UpdateColumnLinks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/columnLinks/{columnLink-id}\n  method: delete\n  operationId: groups.sites.contentTypes.DeleteColumnLinks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/columnLinks/$count\n  method: get\n  operationId: groups.sites.contentTypes.columnLinks.GetCount-6e1c\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/columnPositions\n  method: get\n  operationId: groups.sites.contentTypes.ListColumnPositions\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/columnPositions/{columnDefinition-id}\n  method: get\n  operationId: groups.sites.contentTypes.GetColumnPositions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/columnPositions/$count\n  method: get\n  operationId: groups.sites.contentTypes.columnPositions.GetCount-1e7b\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/columns\n  method: get\n  operationId: groups.sites.contentTypes.ListColumns\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/columns\n  method: post\n  operationId: groups.sites.contentTypes.CreateColumns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/columns/{columnDefinition-id}\n  method: get\n  operationId: groups.sites.contentTypes.GetColumns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/columns/{columnDefinition-id}\n  method: patch\n  operationId: groups.sites.contentTypes.UpdateColumns\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/columns/{columnDefinition-id}\n  method: delete\n  operationId: groups.sites.contentTypes.DeleteColumns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/columns/{columnDefinition-id}/sourceColumn\n  method: get\n  operationId: groups.sites.contentTypes.columns.GetSourceColumn\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/columns/$count\n  method: get\n  operationId: groups.sites.contentTypes.columns.GetCount-7525\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/associateWithHubSites\n  method: post\n  operationId: groups.group.sites.site.contentTypes.contentType.associateWithHubSites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/copyToDefaultContentLocation\n  method: post\n  operationId: groups.group.sites.site.contentTypes.contentType.copyToDefaultContentLocation\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/isPublished()\n  method: get\n  operationId: groups.group.sites.site.contentTypes.contentType.isPublished\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/publish\n  method: post\n  operationId: groups.group.sites.site.contentTypes.contentType.publish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/{contentType-id}/unpublish\n  method: post\n  operationId: groups.group.sites.site.contentTypes.contentType.unpublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/$count\n  method: get\n  operationId: groups.sites.contentTypes.GetCount-4805\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/addCopy\n  method: post\n  operationId: groups.group.sites.site.contentTypes.addCopy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/addCopyFromContentTypeHub\n  method: post\n  operationId: groups.group.sites.site.contentTypes.addCopyFromContentTypeHub\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/contentTypes/getCompatibleHubContentTypes()\n  method: get\n  operationId: groups.group.sites.site.contentTypes.getCompatibleHubContentTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /groups/{group-id}/sites/{site-id}/createdByUser\n  method: get\n  operationId: groups.sites.GetCreatedByUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/createdByUser/mailboxSettings\n  method: get\n  operationId: groups.sites.createdByUser.GetMailboxSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/createdByUser/mailboxSettings\n  method: patch\n  operationId: groups.sites.createdByUser.UpdateMailboxSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/{group-id}/sites/{site-id}/createdByUser/serviceProvisioningErrors\n\
  \  method: get\n  operationId: groups.sites.createdByUser.ListServiceProvisioningErrors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/createdByUser/serviceProvisioningErrors/$count\n  method: get\n  operationId: groups.sites.createdByUser.ServiceProvisioningErrors.GetCount-d41e\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/drive\n  method: get\n  operationId: groups.sites.GetDrive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/drives\n  method: get\n  operationId: groups.sites.ListDrives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/drives/{drive-id}\n  method: get\n  operationId: groups.sites.GetDrives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/drives/$count\n  method: get\n  operationId: groups.sites.drives.GetCount-ba0d\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/externalColumns\n  method: get\n  operationId: groups.sites.ListExternalColumns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group-id}/sites/{site-id}/externalColumns/{columnDefinition-id}\n  method: get\n  operationId: groups.sites.GetExternalColumns\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (741 KB total) ---\n# Full source: https://artifacts.apis.io/sharepoint/agentic-access/sharepoint-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/sharepoint/agentic-access/sharepoint-agentic-access.yml
summary_line: 2047 operations · 843 acting · 6 human-in-the-loop
tags:
- Collaboration
- Document Management
- Enterprise Content Management
- Intranet
- Microsoft
---
