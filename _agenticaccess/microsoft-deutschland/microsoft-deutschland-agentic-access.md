---
acting_count: 8716
action_class_counts:
  acting: 8716
  connected: 9731
api_specs:
- filename: microsoft-deutschland-graph-openapi.yaml
  format: yaml
  label: Microsoft Graph
  slug: microsoft-graph
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-deutschland/openapi/microsoft-deutschland-graph-openapi.yaml
consequence_counts:
  physical: 91
  read: 9731
  safety-critical: 95
  write: 8530
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 95
kind: agentic-access
layout: agentic-access
method: generated
name: Microsoft Deutschland Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /communications/calls/{call-id}/participants/{participant-id}/microsoft.graph.stopHoldMusic
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /deviceManagement/deviceManagementPartners/{deviceManagementPartner-id}/microsoft.graph.terminate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /deviceManagement/managedDevices/{managedDevice-id}/microsoft.graph.disableLostMode
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /deviceManagement/managedDevices/{managedDevice-id}/microsoft.graph.rebootNow
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /deviceManagement/managedDevices/{managedDevice-id}/microsoft.graph.resetPasscode
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /deviceManagement/virtualEndpoint/cloudPCs/{cloudPC-id}/microsoft.graph.reboot
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /drive/items/{driveItem-id}/listItem/permissions/{permission-id}/microsoft.graph.revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /drive/items/{driveItem-id}/permissions/{permission-id}/microsoft.graph.revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /drive/list/items/{listItem-id}/permissions/{permission-id}/microsoft.graph.revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /drive/list/permissions/{permission-id}/microsoft.graph.revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /drive/root/listItem/permissions/{permission-id}/microsoft.graph.revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /drive/root/permissions/{permission-id}/microsoft.graph.revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /drives/{drive-id}/items/{driveItem-id}/listItem/permissions/{permission-id}/microsoft.graph.revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /drives/{drive-id}/items/{driveItem-id}/permissions/{permission-id}/microsoft.graph.revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /drives/{drive-id}/list/items/{listItem-id}/permissions/{permission-id}/microsoft.graph.revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /drives/{drive-id}/list/permissions/{permission-id}/microsoft.graph.revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /drives/{drive-id}/root/listItem/permissions/{permission-id}/microsoft.graph.revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /drives/{drive-id}/root/permissions/{permission-id}/microsoft.graph.revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /groups/{group-id}/drives/{drive-id}/items/{driveItem-id}/listItem/permissions/{permission-id}/microsoft.graph.revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /groups/{group-id}/drives/{drive-id}/items/{driveItem-id}/permissions/{permission-id}/microsoft.graph.revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /groups/{group-id}/drives/{drive-id}/list/items/{listItem-id}/permissions/{permission-id}/microsoft.graph.revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /groups/{group-id}/drives/{drive-id}/list/permissions/{permission-id}/microsoft.graph.revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /groups/{group-id}/drives/{drive-id}/root/listItem/permissions/{permission-id}/microsoft.graph.revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /groups/{group-id}/drives/{drive-id}/root/permissions/{permission-id}/microsoft.graph.revokeGrants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /groups/{group-id}/microsoft.graph.resetUnseenCount
operation_count: 18447
overview: 'Microsoft Deutschland exposes 18447 API operations that an AI agent could call, of which 8716 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9731 read, 8530 write, 91 physical, and 95 safety-critical.


  95 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Microsoft Deutschland
provider_slug: microsoft-deutschland
slug: microsoft-deutschland-agentic-access
source_filename: microsoft-deutschland-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: generated\nsource: openapi/microsoft-deutschland-graph-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18447\n  by_action_class:\n    connected: 9731\n    acting: 8716\n  by_consequence:\n    read: 9731\n    write: 8530\n    physical: 91\n    safety-critical: 95\n  human_in_the_loop_required: 95\noperations:\n- path: /admin\n  method: get\n  operationId: admin.admin.GetAdmin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin\n  method: patch\n  operationId: admin.admin.UpdateAdmin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/configurationManagement/configurationDrifts\n  method: get\n  operationId: admin.configurationManagement.ListConfigurationDrifts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/configurationManagement/configurationDrifts/{configurationDrift-id}\n  method: get\n  operationId: admin.configurationManagement.GetConfigurationDrifts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/configurationManagement/configurationDrifts/$count\n  method: get\n  operationId: admin.configurationManagement.configurationDrifts.GetCount-b132\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/configurationManagement/configurationMonitoringResults\n  method: get\n  operationId: admin.configurationManagement.ListConfigurationMonitoringResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/configurationManagement/configurationMonitoringResults/{configurationMonitoringResult-id}\n  method: get\n  operationId: admin.configurationManagement.GetConfigurationMonitoringResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/configurationManagement/configurationMonitoringResults/$count\n  method: get\n  operationId: admin.configurationManagement.configurationMonitoringResults.GetCount-0ec6\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/configurationManagement/configurationMonitors\n  method: get\n  operationId: admin.configurationManagement.ListConfigurationMonitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/configurationManagement/configurationMonitors\n  method: post\n  operationId: admin.configurationManagement.CreateConfigurationMonitors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/configurationManagement/configurationMonitors/{configurationMonitor-id}\n  method: get\n  operationId: admin.configurationManagement.GetConfigurationMonitors\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/configurationManagement/configurationMonitors/{configurationMonitor-id}\n  method: patch\n  operationId: admin.configurationManagement.UpdateConfigurationMonitors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/configurationManagement/configurationMonitors/{configurationMonitor-id}\n  method: delete\n  operationId: admin.configurationManagement.DeleteConfigurationMonitors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /admin/configurationManagement/configurationMonitors/{configurationMonitor-id}/baseline\n  method: get\n  operationId: admin.configurationManagement.configurationMonitors.GetBaseline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/configurationManagement/configurationMonitors/$count\n  method: get\n  operationId: admin.configurationManagement.configurationMonitors.GetCount-e65d\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/configurationManagement/configurationSnapshotJobs\n  method: get\n  operationId: admin.configurationManagement.ListConfigurationSnapshotJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/configurationManagement/configurationSnapshotJobs/{configurationSnapshotJob-id}\n\
  \  method: get\n  operationId: admin.configurationManagement.GetConfigurationSnapshotJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/configurationManagement/configurationSnapshotJobs/{configurationSnapshotJob-id}\n  method: delete\n  operationId: admin.configurationManagement.DeleteConfigurationSnapshotJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/configurationManagement/configurationSnapshots\n  method: get\n  operationId: admin.configurationManagement.ListConfigurationSnapshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /admin/configurationManagement/configurationSnapshots/{configurationBaseline-id}\n  method: get\n  operationId: admin.configurationManagement.GetConfigurationSnapshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/edge\n  method: get\n  operationId: admin.GetEdge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/edge\n  method: patch\n  operationId: admin.UpdateEdge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/edge\n  method: delete\n  operationId: admin.DeleteEdge\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/edge/internetExplorerMode\n  method: get\n  operationId: admin.edge.GetInternetExplorerMode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/edge/internetExplorerMode\n  method: patch\n  operationId: admin.edge.UpdateInternetExplorerMode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/edge/internetExplorerMode\n  method: delete\n  operationId: admin.edge.DeleteInternetExplorerMode\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/edge/internetExplorerMode/siteLists\n  method: get\n  operationId: admin.edge.internetExplorerMode.ListSiteLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/edge/internetExplorerMode/siteLists\n  method: post\n  operationId: admin.edge.internetExplorerMode.CreateSiteLists\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}\n\
  \  method: get\n  operationId: admin.edge.internetExplorerMode.GetSiteLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}\n  method: patch\n  operationId: admin.edge.internetExplorerMode.UpdateSiteLists\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}\n  method: delete\n  operationId: admin.edge.internetExplorerMode.DeleteSiteLists\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/microsoft.graph.publish\n  method: post\n  operationId: admin.edge.internetExplorerMode.siteLists.browserSiteList.publish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/sharedCookies\n  method: get\n  operationId: admin.edge.internetExplorerMode.siteLists.ListSharedCookies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/sharedCookies\n  method: post\n  operationId: admin.edge.internetExplorerMode.siteLists.CreateSharedCookies\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/sharedCookies/{browserSharedCookie-id}\n  method: get\n  operationId: admin.edge.internetExplorerMode.siteLists.GetSharedCookies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/sharedCookies/{browserSharedCookie-id}\n  method: patch\n  operationId: admin.edge.internetExplorerMode.siteLists.UpdateSharedCookies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/sharedCookies/{browserSharedCookie-id}\n  method: delete\n  operationId: admin.edge.internetExplorerMode.siteLists.DeleteSharedCookies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/sharedCookies/$count\n  method: get\n  operationId: admin.edge.internetExplorerMode.siteLists.sharedCookies.GetCount-0de2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/sites\n\
  \  method: get\n  operationId: admin.edge.internetExplorerMode.siteLists.ListSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/sites\n  method: post\n  operationId: admin.edge.internetExplorerMode.siteLists.CreateSites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/sites/{browserSite-id}\n  method: get\n  operationId: admin.edge.internetExplorerMode.siteLists.GetSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/sites/{browserSite-id}\n  method: patch\n  operationId: admin.edge.internetExplorerMode.siteLists.UpdateSites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/sites/{browserSite-id}\n  method: delete\n  operationId: admin.edge.internetExplorerMode.siteLists.DeleteSites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/edge/internetExplorerMode/siteLists/{browserSiteList-id}/sites/$count\n\
  \  method: get\n  operationId: admin.edge.internetExplorerMode.siteLists.sites.GetCount-da97\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/edge/internetExplorerMode/siteLists/$count\n  method: get\n  operationId: admin.edge.internetExplorerMode.siteLists.GetCount-d3d6\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange\n  method: get\n  operationId: admin.GetExchange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange\n  method: patch\n  operationId: admin.UpdateExchange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange\n  method: delete\n  operationId: admin.DeleteExchange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/mailboxes\n  method: get\n  operationId: admin.exchange.ListMailboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/mailboxes\n  method: post\n  operationId: admin.exchange.CreateMailboxes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/mailboxes/{mailbox-id}\n  method: get\n  operationId: admin.exchange.GetMailboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/mailboxes/{mailbox-id}\n  method: patch\n  operationId: admin.exchange.UpdateMailboxes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/mailboxes/{mailbox-id}\n  method: delete\n  operationId: admin.exchange.DeleteMailboxes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders\n  method: get\n  operationId: admin.exchange.mailboxes.ListFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders\n  method: post\n  operationId: admin.exchange.mailboxes.CreateFolders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}\n  method: get\n  operationId: admin.exchange.mailboxes.GetFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}\n  method: patch\n  operationId: admin.exchange.mailboxes.UpdateFolders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}\n  method: delete\n  operationId: admin.exchange.mailboxes.DeleteFolders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}/childFolders\n\
  \  method: get\n  operationId: admin.exchange.mailboxes.folders.ListChildFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}/childFolders\n  method: post\n  operationId: admin.exchange.mailboxes.folders.CreateChildFolders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}/childFolders/{mailboxFolder-id1}\n  method: get\n  operationId: admin.exchange.mailboxes.folders.GetChildFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}/childFolders/{mailboxFolder-id1}\n  method: patch\n  operationId: admin.exchange.mailboxes.folders.UpdateChildFolders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}/childFolders/{mailboxFolder-id1}\n  method: delete\n  operationId: admin.exchange.mailboxes.folders.DeleteChildFolders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}/childFolders/{mailboxFolder-id1}/items\n\
  \  method: get\n  operationId: admin.exchange.mailboxes.folders.childFolders.ListItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}/childFolders/{mailboxFolder-id1}/items/{mailboxItem-id}\n  method: get\n  operationId: admin.exchange.mailboxes.folders.childFolders.GetItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}/childFolders/{mailboxFolder-id1}/items/{mailboxItem-id}\n  method: delete\n  operationId: admin.exchange.mailboxes.folders.childFolders.DeleteItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}/childFolders/{mailboxFolder-id1}/items/$count\n  method: get\n  operationId: admin.exchange.mailboxes.folders.childFolders.items.GetCount-de79\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}/childFolders/{mailboxFolder-id1}/items/microsoft.graph.delta()\n  method: get\n  operationId: admin.exchange.mailboxes.mailbox.folders.mailboxFolder.childFolders.mailboxFolder.items.delta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}/childFolders/$count\n  method: get\n  operationId: admin.exchange.mailboxes.folders.childFolders.GetCount-268c\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}/childFolders/microsoft.graph.delta()\n  method: get\n  operationId: admin.exchange.mailboxes.mailbox.folders.mailboxFolder.childFolders.delta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}/items\n  method: get\n  operationId: admin.exchange.mailboxes.folders.ListItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}/items/{mailboxItem-id}\n  method: get\n  operationId: admin.exchange.mailboxes.folders.GetItems\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}/items/{mailboxItem-id}\n  method: delete\n  operationId: admin.exchange.mailboxes.folders.DeleteItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}/items/$count\n  method: get\n  operationId: admin.exchange.mailboxes.folders.items.GetCount-d4b5\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/{mailboxFolder-id}/items/microsoft.graph.delta()\n\
  \  method: get\n  operationId: admin.exchange.mailboxes.mailbox.folders.mailboxFolder.items.delta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/$count\n  method: get\n  operationId: admin.exchange.mailboxes.folders.GetCount-0a5e\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/mailboxes/{mailbox-id}/folders/microsoft.graph.delta()\n  method: get\n  operationId: admin.exchange.mailboxes.mailbox.folders.delta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/mailboxes/{mailbox-id}/microsoft.graph.createImportSession\n  method: post\n  operationId: admin.exchange.mailboxes.mailbox.createImportSession\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/mailboxes/{mailbox-id}/microsoft.graph.exportItems\n  method: post\n  operationId: admin.exchange.mailboxes.mailbox.exportItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/mailboxes/$count\n  method: get\n  operationId: admin.exchange.mailboxes.GetCount-490f\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/tracing\n\
  \  method: get\n  operationId: admin.exchange.GetTracing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/tracing\n  method: patch\n  operationId: admin.exchange.UpdateTracing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/tracing\n  method: delete\n  operationId: admin.exchange.DeleteTracing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/tracing/messageTraces\n  method:\
  \ get\n  operationId: admin.exchange.tracing.ListMessageTraces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/tracing/messageTraces\n  method: post\n  operationId: admin.exchange.tracing.CreateMessageTraces\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/tracing/messageTraces/{exchangeMessageTrace-id}\n  method: get\n  operationId: admin.exchange.tracing.GetMessageTraces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/tracing/messageTraces/{exchangeMessageTrace-id}\n  method: patch\n  operationId:\
  \ admin.exchange.tracing.UpdateMessageTraces\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/tracing/messageTraces/{exchangeMessageTrace-id}\n  method: delete\n  operationId: admin.exchange.tracing.DeleteMessageTraces\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/exchange/tracing/messageTraces/{exchangeMessageTrace-id}/microsoft.graph.getDetailsByRecipient(recipientAddress='{recipientAddress}')\n  method: get\n  operationId: admin.exchange.tracing.messageTraces.exchangeMessageTrace.getDetailsByRecipient\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/exchange/tracing/messageTraces/$count\n  method: get\n  operationId: admin.exchange.tracing.messageTraces.GetCount-b699\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/microsoft365Apps\n  method: get\n  operationId: admin.GetMicrosoft365Apps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/microsoft365Apps\n  method: patch\n  operationId: admin.UpdateMicrosoft365Apps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /admin/microsoft365Apps\n  method: delete\n  operationId: admin.DeleteMicrosoft365Apps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (6822 KB total) ---\n# Full source: https://artifacts.apis.io/microsoft-deutschland/agentic-access/microsoft-deutschland-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/microsoft-deutschland/agentic-access/microsoft-deutschland-agentic-access.yml
summary_line: 18447 operations · 8716 acting · 95 human-in-the-loop
tags:
- Company
- Microsoft
- Cloud
- Enterprise
- Germany
---
