---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 22
api_specs:
- filename: appdome-api-account-maintenance-api-openapi.yml
  format: yaml
  label: Appdome API Account Maintenance API
  slug: appdome-api-account-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdome/openapi/appdome-api-account-maintenance-api-openapi.yml
- filename: appdome-api-team-management-api-openapi.yml
  format: yaml
  label: Appdome API Team Management API
  slug: appdome-api-team-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdome/openapi/appdome-api-team-management-api-openapi.yml
- filename: appdome-api-user-management-api-openapi.yml
  format: yaml
  label: Appdome API User Management API
  slug: appdome-api-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdome/openapi/appdome-api-user-management-api-openapi.yml
- filename: appdome-app-validation-api-openapi.yml
  format: yaml
  label: Appdome App Validation API
  slug: appdome-app-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdome/openapi/appdome-app-validation-api-openapi.yml
- filename: appdome-device-match-api-openapi.yml
  format: yaml
  label: Appdome Device Match API
  slug: appdome-device-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdome/openapi/appdome-device-match-api-openapi.yml
- filename: appdome-secure-certificate-api-openapi.yml
  format: yaml
  label: Appdome Secure Certificate API
  slug: appdome-secure-certificate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdome/openapi/appdome-secure-certificate-api-openapi.yml
- filename: appdome-tasks-api-openapi.yml
  format: yaml
  label: Appdome Tasks API
  slug: appdome-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdome/openapi/appdome-tasks-api-openapi.yml
consequence_counts:
  read: 22
  safety-critical: 1
  write: 30
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Appdome Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /myCompany/users/{userId}/refreshToken
operation_count: 53
overview: 'Appdome exposes 53 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 30 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Appdome
provider_slug: appdome
slug: appdome-agentic-access
source_filename: appdome-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/appdome-api-account-maintenance-api-openapi.yml, openapi/appdome-api-team-management-api-openapi.yml,\n  openapi/appdome-api-user-management-api-openapi.yml, openapi/appdome-app-validation-api-openapi.yml,\n  openapi/appdome-device-match-api-openapi.yml, openapi/appdome-secure-certificate-api-openapi.yml,\n  openapi/appdome-tasks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 53\n  by_action_class:\n    connected: 22\n    acting: 31\n  by_consequence:\n    read: 22\n    write: 30\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /events\n  method: get\n  operationId: getEvents\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fusion_set/compare\n  method: get\n  operationId: getFusionSetCompare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fusion_set/{fusionSetId}/export-json\n  method: get\n  operationId: getFusionSetByFusionSetIdExportJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fusion_set_history\n  method: get\n  operationId: getFusionSetHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /my-library-apps\n  method: delete\n  operationId: deleteMyLibraryApps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /my-library-apps\n  method: get\n  operationId: getMyLibraryApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /refreshApiToken\n  method: post\n  operationId: postRefreshApiToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /release_fs/{fs_id}\n  method: post\n  operationId: postReleaseFsByFsId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions-limit\n  method: get\n  operationId: getSessionsLimit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /myCompany/teams\n  method: post\n  operationId: postMyCompanyTeams\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /myCompany/teams\n  method: get\n  operationId: getMyCompanyTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /myCompany/teams/{teamId}\n  method: get\n  operationId: getMyCompanyTeamsByTeamId\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /myCompany/teams/{teamId}\n  method: put\n  operationId: putMyCompanyTeamsByTeamId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /myCompany/teams/{teamId}\n  method: delete\n  operationId: deleteMyCompanyTeamsByTeamId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /myCompany/teams/{teamId}/removeUserFromTeam\n  method: put\n  operationId: putMyCompanyTeamsByTeamIdRemoveUserFromTeam\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /myCompany/teams/{teamId}/updateUserEntitlements\n  method: put\n  operationId: putMyCompanyTeamsByTeamIdUpdateUserEntitlements\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /myCompany/events\n  method: get\n  operationId: getMyCompanyEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /myCompany/users\n  method: post\n  operationId: postMyCompanyUsers\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /myCompany/users\n  method: get\n  operationId: getMyCompanyUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /myCompany/users/{userId}\n  method: get\n  operationId: getMyCompanyUsersByUserId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /myCompany/users/{userId}\n  method: put\n  operationId: putMyCompanyUsersByUserId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /myCompany/users/{userId}\n  method: delete\n  operationId: deleteMyCompanyUsersByUserId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /myCompany/users/{userId}/blockUser\n  method: put\n  operationId: putMyCompanyUsersByUserIdBlockUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /myCompany/users/{userId}/refreshToken\n  method: post\n  operationId: postMyCompanyUsersByUserIdRefreshToken\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /validation/upload\n  method: post\n  operationId: postValidationUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /validation/{appId}/status\n  method: get\n  operationId: getValidationByAppIdStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/devicematch/compare\n  method: post\n  operationId: postV1DevicematchCompare\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/devicematch/discover\n  method: post\n  operationId: postV1DevicematchDiscover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/certificate\n  method: get\n  operationId: getTasksByTaskIdCertificate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/certificate-json\n  method: get\n  operationId: getTasksByTaskIdCertificateJson\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify-certificate\n  method: post\n  operationId: postVerifyCertificate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Amazon upload link>\n  method: put\n  operationId: putAmazon upload link>\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /build-to-test#autoDev\n  method: post\n  operationId: postBuildToTest#autoDev\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /build-to-test#build\n  method: post\n  operationId: postBuildToTest#build\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /build-to-test#context\n  method: post\n  operationId: postBuildToTest#context\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /build-to-test#privateSign\n  method: post\n  operationId: postBuildToTest#privateSign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /build-to-test#sign\n  method: post\n  operationId: postBuildToTest#sign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pwappload\n  method: post\n  operationId: postPwappload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks#appdomeTest\n  method: post\n  operationId: postTasks#appdomeTest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks#autoDev\n  method: post\n  operationId: postTasks#autoDev\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks#build\n  method: post\n  operationId: postTasks#build\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks#context\n  method: post\n  operationId: postTasks#context\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks#privateSign\n  method: post\n  operationId: postTasks#privateSign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks#sign\n  method: post\n  operationId: postTasks#sign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{parent_task_id}/deploy_script\n  method:\
  \ get\n  operationId: getTasksByParentTaskIdDeployScript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/appdome-test-result\n  method: get\n  operationId: getTasksByTaskIdAppdomeTestResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/output#buildApp\n  method: get\n  operationId: getTasksByTaskIdOutput#buildApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/output#obfuscationMapping\n  method: get\n  operationId: getTasksByTaskIdOutput#obfuscationMapping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/status\n\
  \  method: get\n  operationId: getTasksByTaskIdStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /upload\n  method: post\n  operationId: postUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /upload-link\n  method: get\n  operationId: getUploadLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /upload-using-link\n  method: post\n  operationId: postUploadUsingLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /upload/{app_id}/status\n  method: get\n  operationId: getUploadByAppIdStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/appdome/agentic-access/appdome-agentic-access.yml
summary_line: 53 operations · 31 acting · 1 human-in-the-loop
tags:
- Company
- Mobile App Security
- Mobile App Defense
- DevSecOps
- Application Security
- Mobile
- CI/CD
- App Signing
- Fraud Prevention
- Code Signing
- Developer Tools
---
