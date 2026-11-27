---
acting_count: 0
action_class_counts:
  connected: 82
api_specs:
- filename: dns-coffee-auth-api-openapi.yml
  format: yaml
  label: DNS Coffee Auth API
  slug: dns-coffee-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-auth-api-openapi.yml
- filename: dns-coffee-dnssec-api-openapi.yml
  format: yaml
  label: DNS Coffee Dnssec API
  slug: dns-coffee-dnssec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-dnssec-api-openapi.yml
- filename: dns-coffee-domains-api-openapi.yml
  format: yaml
  label: DNS Coffee Domains API
  slug: dns-coffee-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-domains-api-openapi.yml
- filename: dns-coffee-feeds-api-openapi.yml
  format: yaml
  label: DNS Coffee Feeds API
  slug: dns-coffee-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-feeds-api-openapi.yml
- filename: dns-coffee-ips-api-openapi.yml
  format: yaml
  label: DNS Coffee Ips API
  slug: dns-coffee-ips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-ips-api-openapi.yml
- filename: dns-coffee-nameservers-api-openapi.yml
  format: yaml
  label: DNS Coffee Nameservers API
  slug: dns-coffee-nameservers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-nameservers-api-openapi.yml
- filename: dns-coffee-records-api-openapi.yml
  format: yaml
  label: DNS Coffee Records API
  slug: dns-coffee-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-records-api-openapi.yml
- filename: dns-coffee-search-api-openapi.yml
  format: yaml
  label: DNS Coffee Search API
  slug: dns-coffee-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-search-api-openapi.yml
- filename: dns-coffee-stats-api-openapi.yml
  format: yaml
  label: DNS Coffee Stats API
  slug: dns-coffee-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-stats-api-openapi.yml
- filename: dns-coffee-trends-api-openapi.yml
  format: yaml
  label: DNS Coffee Trends API
  slug: dns-coffee-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-trends-api-openapi.yml
- filename: dns-coffee-zones-api-openapi.yml
  format: yaml
  label: DNS Coffee Zones API
  slug: dns-coffee-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-zones-api-openapi.yml
consequence_counts:
  read: 82
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DNS Coffee Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 82
overview: 'DNS Coffee exposes 82 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 82 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DNS Coffee
provider_slug: dns-coffee
slug: dns-coffee-agentic-access
source_filename: dns-coffee-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/dns-coffee-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 82\n  by_action_class:\n    connected: 82\n  by_consequence:\n    read: 82\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/auth/validate\n  method: get\n  operationId: auth-validate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dnssec/zones\n  method: get\n  operationId: dnssec-zones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domains/{domain}\n  method: get\n  operationId:\
  \ domain-info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domains/{domain}/child-nameservers\n  method: get\n  operationId: domain-child-nameservers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domains/{domain}/dnssec\n  method: get\n  operationId: domain-dnssec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domains/{domain}/nameservers/archive\n  method: get\n  operationId: domain-nameservers-archive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domains/{domain}/nameservers/current\n  method: get\n  operationId: domain-nameservers-current\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domains/{domain}/neighbors\n  method: get\n  operationId: domain-neighbors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domains/{domain}/records\n  method: get\n  operationId: domain-records\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/domains/counts/{date}\n  method: get\n  operationId: feed-domains-counts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/domains/moved/{date}\n  method: get\n  operationId: feed-domains-moved\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/domains/new/{date}\n  method: get\n  operationId: feed-domains-new\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/domains/new/{date}/truly-new\n  method: get\n  operationId: feed-domains-truly-new\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/domains/old/{date}\n  method: get\n  operationId: feed-domains-old\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/history\n  method: get\n  operationId: feed-history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/ips/counts/{date}\n  method: get\n  operationId: feed-ips-counts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/ips/moved/{date}\n  method: get\n  operationId: feed-ips-moved\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/ips/new/{date}\n  method: get\n  operationId: feed-ips-new\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/ips/old/{date}\n  method: get\n  operationId: feed-ips-old\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/latest\n  method:\
  \ get\n  operationId: feed-latest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/nameservers/counts/{date}\n  method: get\n  operationId: feed-nameservers-counts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/nameservers/moved/{date}\n  method: get\n  operationId: feed-nameservers-moved\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/nameservers/new/{date}\n  method: get\n  operationId: feed-nameservers-new\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/nameservers/old/{date}\n  method: get\n  operationId: feed-nameservers-old\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/search\n  method: get\n  operationId: feed-search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/trends\n  method: get\n  operationId: feed-trends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ip/{ip}\n  method: get\n  operationId: ip-info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ip/{ip}/nameservers/archive\n  method: get\n  operationId: ip-nameservers-archive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/ip/{ip}/nameservers/count\n  method: get\n  operationId: ip-nameservers-count\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ip/{ip}/nameservers/current\n  method: get\n  operationId: ip-nameservers-current\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ip/{ip}/nameservers/top\n  method: get\n  operationId: ip-nameservers-top\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ip/{ip}/zonecount\n  method: get\n  operationId: ip-zonecount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ip/{ip}/{prefixlen}\n\
  \  method: get\n  operationId: ip-subnet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ip/{ip}/{prefixlen}/blocks\n  method: get\n  operationId: ip-subnet-blocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nameservers/movers\n  method: get\n  operationId: nameservers-movers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nameservers/top\n  method: get\n  operationId: nameservers-top\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nameservers/{nameserver}\n  method: get\n  operationId: nameserver-info\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nameservers/{nameserver}/counts\n  method: get\n  operationId: nameserver-counts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nameservers/{nameserver}/domains/archive\n  method: get\n  operationId: nameserver-domains-archive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nameservers/{nameserver}/domains/current\n  method: get\n  operationId: nameserver-domains-current\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nameservers/{nameserver}/history\n  method: get\n  operationId: nameserver-history\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nameservers/{nameserver}/ipv4/archive\n  method: get\n  operationId: nameserver-ipv4-archive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nameservers/{nameserver}/ipv4/current\n  method: get\n  operationId: nameserver-ipv4-current\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nameservers/{nameserver}/ipv6/archive\n  method: get\n  operationId: nameserver-ipv6-archive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nameservers/{nameserver}/ipv6/current\n  method: get\n  operationId: nameserver-ipv6-current\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nameservers/{nameserver}/parent\n  method: get\n  operationId: nameserver-parent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nameservers/{nameserver}/related/same-parent\n  method: get\n  operationId: nameserver-related-same-parent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nameservers/{nameserver}/related/shared-domains\n  method: get\n  operationId: nameserver-related-shared-domains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nameservers/{nameserver}/related/shared-ip\n  method:\
  \ get\n  operationId: nameserver-related-shared-ip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nameservers/{nameserver}/zones/archive\n  method: get\n  operationId: nameserver-zones-archive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nameservers/{nameserver}/zones/current\n  method: get\n  operationId: nameserver-zones-current\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/random\n  method: get\n  operationId: random-domain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/records/stats\n  method: get\n  operationId: records-stats\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/root\n  method: get\n  operationId: root-info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/domains\n  method: get\n  operationId: search-domains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/nameservers\n  method: get\n  operationId: search-nameservers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/prefixes/available/{prefix}\n  method: get\n  operationId: search-prefixes-available\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/prefixes/taken/{prefix}\n  method: get\n  operationId: search-prefixes-taken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats\n  method: get\n  operationId: stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats/internet\n  method: get\n  operationId: stats-internet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats/ip-history\n  method: get\n  operationId: stats-ip-history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats/ips/top\n \
  \ method: get\n  operationId: stats-ips-top\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats/ips/unreachable\n  method: get\n  operationId: stats-ips-unreachable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats/tld-activity\n  method: get\n  operationId: stats-tld-activity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats/zones\n  method: get\n  operationId: stats-zones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/trends/strings\n  method: get\n  operationId: trends-strings\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/trends/terms\n  method: get\n  operationId: trends-terms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/zones\n  method: get\n  operationId: zone-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/zones/graveyard\n  method: get\n  operationId: zone-graveyard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/zones/stats\n  method: get\n  operationId: zone-index-stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/zones/trending\n\
  \  method: get\n  operationId: zone-trending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/zones/{zone}\n  method: get\n  operationId: zone-info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/zones/{zone}/dnssec\n  method: get\n  operationId: zone-dnssec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/zones/{zone}/dnssec/history\n  method: get\n  operationId: zone-dnssec-history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/zones/{zone}/domains\n  method: get\n  operationId: zone-domains\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/zones/{zone}/history\n  method: get\n  operationId: zone-history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/zones/{zone}/imports\n  method: get\n  operationId: zone-imports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/zones/{zone}/nameservers/archive\n  method: get\n  operationId: zone-nameservers-archive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/zones/{zone}/nameservers/current\n  method: get\n  operationId: zone-nameservers-current\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/zones/{zone}/records\n  method: get\n  operationId: zone-records\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/zones/{zone}/soa\n  method: get\n  operationId: zone-soa\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/zones/{zone}/trends\n  method: get\n  operationId: zone-trends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/dns-coffee/agentic-access/dns-coffee-agentic-access.yml
summary_line: 82 operations
tags:
- DNS
- Domain Names
- Domains
- Zone Files
- Nameservers
- Research
---
