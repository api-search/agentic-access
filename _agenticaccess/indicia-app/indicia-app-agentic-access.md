---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 64
api_specs:
- filename: indicia-app-activity-api-openapi.yml
  format: yaml
  label: Indicia Activity API
  slug: indicia-app-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indicia-app/openapi/indicia-app-activity-api-openapi.yml
- filename: indicia-app-infrastructure-api-openapi.yml
  format: yaml
  label: Indicia Infrastructure API
  slug: indicia-app-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indicia-app/openapi/indicia-app-infrastructure-api-openapi.yml
- filename: indicia-app-intelligence-api-openapi.yml
  format: yaml
  label: Indicia Intelligence API
  slug: indicia-app-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indicia-app/openapi/indicia-app-intelligence-api-openapi.yml
- filename: indicia-app-organizations-api-openapi.yml
  format: yaml
  label: Indicia Organizations API
  slug: indicia-app-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indicia-app/openapi/indicia-app-organizations-api-openapi.yml
- filename: indicia-app-pricing-api-openapi.yml
  format: yaml
  label: Indicia Pricing API
  slug: indicia-app-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indicia-app/openapi/indicia-app-pricing-api-openapi.yml
- filename: indicia-app-socials-api-openapi.yml
  format: yaml
  label: Indicia Socials API
  slug: indicia-app-socials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indicia-app/openapi/indicia-app-socials-api-openapi.yml
- filename: indicia-app-tools-api-openapi.yml
  format: yaml
  label: Indicia Tools API
  slug: indicia-app-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indicia-app/openapi/indicia-app-tools-api-openapi.yml
- filename: indicia-app-unified-api-openapi.yml
  format: yaml
  label: Indicia Unified API
  slug: indicia-app-unified-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indicia-app/openapi/indicia-app-unified-api-openapi.yml
- filename: indicia-app-users-api-openapi.yml
  format: yaml
  label: Indicia Users API
  slug: indicia-app-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indicia-app/openapi/indicia-app-users-api-openapi.yml
consequence_counts:
  physical: 1
  read: 64
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Indicia Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/organizations/{id}/credits
operation_count: 75
overview: 'Indicia exposes 75 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 64 read, 10 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Indicia
provider_slug: indicia-app
slug: indicia-app-agentic-access
source_filename: indicia-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/indicia-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 75\n  by_action_class:\n    connected: 64\n    acting: 11\n  by_consequence:\n    read: 64\n    write: 10\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/info\n  method: get\n  operationId: getInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/activity\n  method: get\n\
  \  operationId: listActivities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/activity/{id}\n  method: get\n  operationId: getActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/activity/{id}\n  method: delete\n  operationId: deleteActivity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search/intelligence/address\n  method: post\n  operationId: searchAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/email\n\
  \  method: post\n  operationId: searchEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/geolocation\n  method: post\n  operationId: geolocateMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search/intelligence/gmail\n  method: post\n  operationId: searchGmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/person\n  method: post\n  operationId: searchPerson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/search/intelligence/phone\n  method: post\n  operationId: searchPhone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/virustotal\n  method: post\n  operationId: virusTotalIntelligence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search/intelligence/web-dbs\n  method: post\n  operationId: searchWebDatabases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/facial/arrests\n  method: post\n  operationId: searchArrestsFace\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/facial\n  method: post\n  operationId: searchFace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/hudsonrock\n  method: post\n  operationId: searchHudsonRock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/horus-stealer\n  method: post\n  operationId: searchHorusStealer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/horus-stealer-pc\n  method: post\n  operationId: searchHorusStealerPc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/horus-stealer-download\n  method: post\n  operationId: downloadHorusStealer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search/intelligence/horus-cards\n  method: post\n  operationId: searchHorusCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/horus-stealer-socials\n  method: post\n  operationId: searchHorusStealerSocials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/horus-forums\n  method: post\n \
  \ operationId: searchHorusForums\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/location-to-bssid\n  method: post\n  operationId: searchLocationToBssid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/wifi-network-map\n  method: post\n  operationId: searchWifiNetworkMap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/wayback\n  method: post\n  operationId: searchWayback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/ransomware\n  method: post\n  operationId: searchRansomware\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/cve\n  method: post\n  operationId: searchCve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/code-search\n  method: post\n  operationId: searchCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/company\n  method: post\n  operationId: searchCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/company-profile\n  method: post\n  operationId: getCompanyProfile\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/intelligence/urlscan\n  method: post\n  operationId: searchUrlscan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/socials/telegram\n  method: post\n  operationId: searchHorusTelegram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/socials/telegram-channel\n  method: post\n  operationId: searchTelegramChannel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/socials/bluesky\n  method: post\n  operationId: searchBluesky\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/search/socials/discord\n  method: post\n  operationId: searchDiscord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/socials/epic\n  method: post\n  operationId: searchEpic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/socials/github\n  method: post\n  operationId: searchGithub\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/socials/github-history\n  method: post\n  operationId: searchGithubHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/socials/instagram\n  method: post\n  operationId:\
  \ searchInstagram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/socials/linkedin\n  method: post\n  operationId: searchLinkedin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/socials/playstation\n  method: post\n  operationId: searchPlaystation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/socials/reddit\n  method: post\n  operationId: searchReddit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/socials/reddit-search\n  method: post\n  operationId: searchRedditArchive\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/socials/reddit-trends\n  method: post\n  operationId: searchRedditTrends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/socials/roblox\n  method: post\n  operationId: searchRoblox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/socials/steam\n  method: post\n  operationId: searchSteam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/socials/tiktok\n  method: post\n  operationId: searchTiktok\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/search/socials/xbox\n  method: post\n  operationId: searchXbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/infrastructure/ipinfo\n  method: post\n  operationId: searchIpInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/infrastructure/dns\n  method: post\n  operationId: searchDns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/infrastructure/shodan\n  method: post\n  operationId: searchShodan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/infrastructure/ai-infra\n  method: post\n  operationId: searchAiInfra\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/infrastructure/virustotal\n  method: post\n  operationId: virusTotalContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search/infrastructure/whois\n  method: post\n  operationId: searchWhois\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/infrastructure/celltower\n  method: post\n  operationId: searchCellTower\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/infrastructure/certificates\n\
  \  method: post\n  operationId: searchCertificates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/infrastructure/cloud-storage\n  method: post\n  operationId: searchCloudStorage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/infrastructure/reverse-ip\n  method: post\n  operationId: searchReverseIp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/infrastructure/leakix\n  method: post\n  operationId: searchLeakix\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/infrastructure/dronebl\n  method: post\n  operationId: searchDronebl\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/infrastructure/onion-lookup\n  method: post\n  operationId: searchOnionLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/unified\n  method: post\n  operationId: searchUnified\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/appstore\n  method: post\n  operationId: searchAppStore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/crypto\n  method: post\n  operationId: analyzeCryptoAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/doublecounter\n  method: post\n  operationId: bypassDoubleCounter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/intelx\n  method: post\n  operationId: downloadIntelxFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/link-resolver\n  method: post\n  operationId: resolveLink\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/virustotal\n  method: post\n  operationId: downloadVirusTotalFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations\n  method: get\n  operationId: listOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{id}\n  method: get\n  operationId: getOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{id}/members\n  method: get\n  operationId: listOrganizationMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{id}/audit-log\n  method: get\n  operationId: getOrganizationAuditLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{id}/cases\n  method: get\n  operationId: listOrganizationCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{id}/credits\n  method: post\n  operationId: sendOrganizationCredits\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/search/socials/username\n  method: post\n  operationId: searchUsername\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/indicia-app/agentic-access/indicia-app-agentic-access.yml
summary_line: 75 operations · 11 acting
tags:
- OSINT
- Investigations
- Data Aggregation
- Cybersecurity
- Open Source
---
