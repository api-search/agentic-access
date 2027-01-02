---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 71
api_specs:
- filename: mixrank-account-api-openapi.yml
  format: yaml
  label: MixRank Account API
  slug: mixrank-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-account-api-openapi.yml
- filename: mixrank-audience-segments-api-openapi.yml
  format: yaml
  label: MixRank Audience Segments API
  slug: mixrank-audience-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-audience-segments-api-openapi.yml
- filename: mixrank-companies-api-openapi.yml
  format: yaml
  label: MixRank Companies API
  slug: mixrank-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-companies-api-openapi.yml
- filename: mixrank-email-api-openapi.yml
  format: yaml
  label: MixRank Email API
  slug: mixrank-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-email-api-openapi.yml
- filename: mixrank-ios-app-privacy-api-openapi.yml
  format: yaml
  label: MixRank iOS App Privacy API
  slug: mixrank-ios-app-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-ios-app-privacy-api-openapi.yml
- filename: mixrank-ios-apps-api-openapi.yml
  format: yaml
  label: MixRank iOS Apps API
  slug: mixrank-ios-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-ios-apps-api-openapi.yml
- filename: mixrank-ios-developers-api-openapi.yml
  format: yaml
  label: MixRank iOS Developers API
  slug: mixrank-ios-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-ios-developers-api-openapi.yml
- filename: mixrank-ios-rankings-api-openapi.yml
  format: yaml
  label: MixRank iOS Rankings API
  slug: mixrank-ios-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-ios-rankings-api-openapi.yml
- filename: mixrank-ios-sdks-api-openapi.yml
  format: yaml
  label: MixRank iOS SDKs API
  slug: mixrank-ios-sdks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-ios-sdks-api-openapi.yml
- filename: mixrank-play-store-apps-api-openapi.yml
  format: yaml
  label: MixRank Play Store Apps API
  slug: mixrank-play-store-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-play-store-apps-api-openapi.yml
- filename: mixrank-play-store-developers-api-openapi.yml
  format: yaml
  label: MixRank Play Store Developers API
  slug: mixrank-play-store-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-play-store-developers-api-openapi.yml
- filename: mixrank-play-store-rankings-api-openapi.yml
  format: yaml
  label: MixRank Play Store Rankings API
  slug: mixrank-play-store-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-play-store-rankings-api-openapi.yml
- filename: mixrank-play-store-sdks-api-openapi.yml
  format: yaml
  label: MixRank Play Store SDKs API
  slug: mixrank-play-store-sdks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-play-store-sdks-api-openapi.yml
- filename: mixrank-web-tags-api-openapi.yml
  format: yaml
  label: MixRank Web Tags API
  slug: mixrank-web-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-web-tags-api-openapi.yml
- filename: mixrank-websites-api-openapi.yml
  format: yaml
  label: MixRank Websites API
  slug: mixrank-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-websites-api-openapi.yml
consequence_counts:
  read: 71
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MixRank Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 77
overview: 'MixRank exposes 77 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 71 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MixRank
provider_slug: mixrank
slug: mixrank-agentic-access
source_filename: mixrank-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/mixrank-account-api-openapi.yml, openapi/mixrank-audience-segments-api-openapi.yml,\n  openapi/mixrank-companies-api-openapi.yml, openapi/mixrank-email-api-openapi.yml, openapi/mixrank-ios-app-privacy-api-openapi.yml,\n  openapi/mixrank-ios-apps-api-openapi.yml, openapi/mixrank-ios-developers-api-openapi.yml,\n  openapi/mixrank-ios-rankings-api-openapi.yml, openapi/mixrank-ios-sdks-api-openapi.yml, openapi/mixrank-play-store-apps-api-openapi.yml,\n  openapi/mixrank-play-store-developers-api-openapi.yml, openapi/mixrank-play-store-rankings-api-openapi.yml,\n  openapi/mixrank-play-store-sdks-api-openapi.yml, openapi/mixrank-web-tags-api-openapi.yml,\n  openapi/mixrank-websites-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\n\
  summary:\n  operations: 77\n  by_action_class:\n    connected: 71\n    acting: 6\n  by_consequence:\n    read: 71\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /echo\n  method: get\n  operationId: get-echo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: get-usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/segment-preview\n  method: get\n  operationId: get-companies-segment-preview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/segment-preview\n  method: post\n  operationId: post-companies-segment-preview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/segment-query\n  method: get\n  operationId: get-companies-segment-query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/segment-query\n  method: post\n  operationId: post-companies-segment-query\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /person/segment-preview\n  method: get\n  operationId: get-person-segment-preview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /person/segment-preview\n  method: post\n  operationId: post-person-segment-preview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /person/segment-query\n  method: get\n  operationId: get-person-segment-query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /person/segment-query\n  method: post\n  operationId: post-person-segment-query\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /segment-features/{segment}\n  method: get\n  operationId: get-segment-features-segment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /segment-result\n  method: get\n  operationId: get-segment-result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies\n  method: get\n  operationId: get-companies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{company_id}\n  method: get\n  operationId: get-companies-company_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/match\n  method: get\n  operationId: get-companies-match\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{company_id}/employee-metrics\n  method: get\n  operationId: get-companies-company_id-employee-metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{company_id}/employee-metrics/{job_tag_id}/timeseries\n  method: get\n  operationId: get-companies-company_id-employee-metrics-job_tag_id-timeseries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{company_id}/timeseries\n  method: get\n  operationId: get-companies-company_id-timeseries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobtags\n  method: get\n\
  \  operationId: get-jobtags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/prospect\n  method: get\n  operationId: get-email-prospect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/validate\n  method: get\n  operationId: get-email-validate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/validate/bulk-job/{job_id}\n  method: get\n  operationId: get-email-validate-bulk-job-job_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/validate/bulk-job/{job_id}\n  method: delete\n  operationId: delete-email-validate-bulk-job-job_id\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email/validate/bulk-job\n  method: get\n  operationId: get-email-validate-bulk-job\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/validate/bulk-job\n  method: post\n  operationId: post-email-validate-bulk-job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /appstore/privacy/labels\n  method: get\n  operationId: get-appstore-privacy-labels\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/privacy/datatype\n  method: get\n  operationId: get-appstore-privacy-datatype\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/privacy/linkage\n  method: get\n  operationId: get-appstore-privacy-linkage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/privacy/purpose\n  method: get\n  operationId: get-appstore-privacy-purpose\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/ipa/{ipa_id}\n  method: get\n  operationId: get-appstore-ipa-ipa_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/apps\n  method: get\n  operationId: get-appstore-apps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/apps/{app_id}\n  method: get\n  operationId: get-appstore-apps-app_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/apps/{app_id}/rankings\n  method: get\n  operationId: get-appstore-apps-app_id-rankings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/apps/{app_id}/rankings-history\n  method: get\n  operationId: get-appstore-apps-app_id-rankings-history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /appstore/apps/{app_id}/sdks\n  method: get\n  operationId: get-appstore-apps-app_id-sdks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/apps/{app_id}/configs\n  method: get\n  operationId: get-appstore-apps-app_id-configs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/apps/{app_id}/versions\n  method: get\n  operationId: get-appstore-apps-app_id-versions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/apps/{app_id}/iaps\n  method: get\n  operationId: get-appstore-apps-app_id-iaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /appstore/apps/{app_id}/reviews\n  method: get\n  operationId: get-appstore-apps-app_id-reviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/apps/{app_id}/downloads\n  method: get\n  operationId: get-appstore-apps-app_id-downloads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/apps/{app_id}/revenue\n  method: get\n  operationId: get-appstore-apps-app_id-revenue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/developers/{developer_id}/apps\n  method: get\n  operationId: get-appstore-developers-developer_id-apps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/rankings\n  method: get\n  operationId: get-appstore-rankings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/rankings/{container}/{genre}/{country}\n  method: get\n  operationId: get-appstore-rankings-container-genre-country\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/sdks\n  method: get\n  operationId: get-appstore-sdks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/sdks/{sdk_slug}\n  method: get\n  operationId: get-appstore-sdks-sdk_slug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /appstore/sdks/{sdk_slug}/installs\n  method: get\n  operationId: get-appstore-sdks-sdk_slug-installs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/sdks/{sdk_slug}/install-trend\n  method: get\n  operationId: get-appstore-sdks-sdk_slug-install-trend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/sdks/{sdk_slug}/uninstalls\n  method: get\n  operationId: get-appstore-sdks-sdk_slug-uninstalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/sdks/{sdk_slug}/genres\n  method: get\n  operationId: get-appstore-sdks-sdk_slug-genres\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appstore/sdks/{sdk_slug}/versions\n  method: get\n  operationId: get-appstore-sdks-sdk_slug-versions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/apks/{package_name}/{version_id}\n  method: get\n  operationId: get-playstore-apks-package_name-version_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/apps\n  method: get\n  operationId: get-playstore-apps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/apps/{pname}\n  method: get\n  operationId: get-playstore-apps-pname\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/apps/{pname}/images\n  method: get\n  operationId: get-playstore-apps-pname-images\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/apps/{pname}/rankings\n  method: get\n  operationId: get-playstore-apps-pname-rankings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/apps/{pname}/rankings-history\n  method: get\n  operationId: get-playstore-apps-pname-rankings-history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/apps/{pname}/sdks\n  method: get\n  operationId: get-playstore-apps-pname-sdks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/apps/{pname}/namespaces\n  method: get\n  operationId: get-playstore-apps-pname-namespaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/apps/{pname}/versions\n  method: get\n  operationId: get-playstore-apps-pname-versions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/apps/{pname}/versions/{version_code}/apks\n  method: get\n  operationId: get-playstore-apps-pname-versions-version_code-apks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/developers/{developer_id}/apps\n  method: get\n  operationId: get-playstore-developers-developer_id-apps\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/rankings\n  method: get\n  operationId: get-playstore-rankings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/rankings/{container}/{category}/{country}\n  method: get\n  operationId: get-playstore-rankings-container-category-country\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/sdks\n  method: get\n  operationId: get-playstore-sdks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/sdks/{sdk_slug}\n  method: get\n  operationId: get-playstore-sdks-sdk_slug\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/sdks/{sdk_slug}/installs\n  method: get\n  operationId: get-playstore-sdks-sdk_slug-installs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/sdks/{sdk_slug}/install-trend\n  method: get\n  operationId: get-playstore-sdks-sdk_slug-install-trend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/sdks/{sdk_slug}/uninstalls\n  method: get\n  operationId: get-playstore-sdks-sdk_slug-uninstalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/sdks/{sdk_slug}/categories\n  method: get\n  operationId: get-playstore-sdks-sdk_slug-categories\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playstore/sdks/{sdk_slug}/downloads\n  method: get\n  operationId: get-playstore-sdks-sdk_slug-downloads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /web/tags\n  method: get\n  operationId: get-web-tags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /web/tags/{slug}\n  method: get\n  operationId: get-web-tags-slug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /web/tags/{slug}/sites\n  method: get\n  operationId: get-web-tags-slug-sites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /web/sites\n  method: get\n  operationId: get-web-sites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /web/sites/{domain}\n  method: get\n  operationId: get-web-sites-domain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /web/sites/{domain}/tags\n  method: get\n  operationId: get-web-sites-domain-tags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mixrank/agentic-access/mixrank-agentic-access.yml
summary_line: 77 operations · 6 acting
tags:
- Company
- Data
- Technographics
- Firmographics
- People Data
- Mobile App
- SDK Intelligence
- App Store
- Web Technology
- Sales Intelligence
- Data Enrichment
---
