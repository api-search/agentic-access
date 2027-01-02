---
acting_count: 35
action_class_counts:
  acting: 35
  connected: 22
api_specs:
- filename: vozora-io-account-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Account API
  slug: vozora-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-account-api-openapi.yml
- filename: vozora-io-backups-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Backups API
  slug: vozora-io-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-backups-api-openapi.yml
- filename: vozora-io-billing-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Billing API
  slug: vozora-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-billing-api-openapi.yml
- filename: vozora-io-buckets-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Buckets API
  slug: vozora-io-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-buckets-api-openapi.yml
- filename: vozora-io-dns-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Dns API
  slug: vozora-io-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-dns-api-openapi.yml
- filename: vozora-io-firewall-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Firewall API
  slug: vozora-io-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-firewall-api-openapi.yml
- filename: vozora-io-firewalls-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Firewalls API
  slug: vozora-io-firewalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-firewalls-api-openapi.yml
- filename: vozora-io-images-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Images API
  slug: vozora-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-images-api-openapi.yml
- filename: vozora-io-networks-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Networks API
  slug: vozora-io-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-networks-api-openapi.yml
- filename: vozora-io-plans-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Plans API
  slug: vozora-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-plans-api-openapi.yml
- filename: vozora-io-servers-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Servers API
  slug: vozora-io-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-servers-api-openapi.yml
- filename: vozora-io-snapshots-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Snapshots API
  slug: vozora-io-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-snapshots-api-openapi.yml
- filename: vozora-io-ssh-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Ssh API
  slug: vozora-io-ssh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-ssh-api-openapi.yml
- filename: vozora-io-storage-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Storage API
  slug: vozora-io-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-storage-api-openapi.yml
- filename: vozora-io-volumes-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Volumes API
  slug: vozora-io-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-volumes-api-openapi.yml
consequence_counts:
  read: 22
  safety-critical: 6
  write: 29
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: Bankside Technology Ltd Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /dns/zones/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /servers/{id}/backups/{backup}/restore
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /servers/{id}/firewalls
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /servers/{id}/power
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /servers/{id}/resize
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /storage/key/rotate
operation_count: 57
overview: 'Bankside Technology Ltd exposes 57 API operations that an AI agent could call, of which 35 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 29 write, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bankside Technology Ltd
provider_slug: vozora-io
slug: vozora-io-agentic-access
source_filename: vozora-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/vozora-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 57\n  by_action_class:\n    connected: 22\n    acting: 35\n  by_consequence:\n    read: 22\n    write: 29\n    safety-critical: 6\n  human_in_the_loop_required: 6\noperations:\n- path: /account\n  method: get\n  operationId: account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing\n  method: get\n  operationId: billing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - billing:read\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /plans\n  method: get\n  operationId: plans_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - servers:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images\n  method: get\n  operationId: images_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - servers:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers\n  method: get\n  operationId: servers_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - servers:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers\n  method: post\n  operationId: servers_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - servers:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{id}\n  method: get\n  operationId: servers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - servers:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{id}\n  method: delete\n  operationId: servers_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - servers:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{id}/power\n  method: post\n  operationId: servers_power\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - servers:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n\
  \      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /servers/{id}/resize\n  method: post\n  operationId: servers_resize\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - servers:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /servers/{id}/reinstall\n  method: post\n  operationId: servers_reinstall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - servers:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{id}/firewalls\n  method: put\n\
  \  operationId: servers_set_firewalls\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - servers:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /servers/{id}/reverse-dns\n  method: get\n  operationId: servers_reverse_dns_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - servers:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{id}/reverse-dns\n  method: put\n  operationId: servers_reverse_dns_set\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - servers:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /servers/{id}/backups\n  method: get\n  operationId: backups_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - servers:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{id}/backups\n  method: post\n  operationId: backups_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - servers:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{id}/backups/daily\n  method: put\n  operationId: backups_set_daily\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - servers:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{id}/backups/{backup}/restore\n  method: post\n  operationId: backups_restore\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - servers:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /servers/{id}/backups/{backup}\n  method: delete\n  operationId: backups_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - servers:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ssh-keys\n  method: get\n  operationId: ssh_keys_list\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ssh_keys:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ssh-keys\n  method: post\n  operationId: ssh_keys_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ssh_keys:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ssh-keys/{name}\n  method: get\n  operationId: ssh_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ssh_keys:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ssh-keys/{name}\n  method: delete\n  operationId: ssh_keys_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ssh_keys:write\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /firewalls\n  method: get\n  operationId: firewalls_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - firewalls:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /firewalls\n  method: post\n  operationId: firewalls_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - firewalls:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /firewalls/{name}\n  method: get\n  operationId: firewalls_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - firewalls:read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /firewalls/{name}\n  method: delete\n  operationId: firewalls_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - firewalls:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /firewalls/{name}/rules\n  method: post\n  operationId: firewall_rules_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - firewalls:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /firewalls/{name}/rules/{rule}\n  method: delete\n  operationId: firewall_rules_delete\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - firewalls:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks\n  method: get\n  operationId: networks_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - networks:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks\n  method: post\n  operationId: networks_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - networks:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{id}\n  method: get\n  operationId: networks_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - networks:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{id}\n  method: delete\n  operationId: networks_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - networks:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{id}/servers/{server}\n  method: put\n  operationId: networks_attach\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - networks:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{id}/servers/{server}\n  method: delete\n  operationId: networks_detach\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - networks:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /volumes\n  method: get\n  operationId: volumes_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - volumes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /volumes\n  method: post\n  operationId: volumes_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - volumes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /volumes/{id}\n  method: get\n  operationId: volumes_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - volumes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /volumes/{id}\n  method: delete\n  operationId: volumes_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - volumes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /volumes/{id}/server\n  method: put\n  operationId: volumes_attach\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - volumes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /volumes/{id}/server\n  method: delete\n  operationId: volumes_detach\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - volumes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /snapshots\n  method: get\n  operationId: snapshots_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - volumes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /volumes/{id}/snapshots\n  method: post\n  operationId: snapshots_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - volumes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /snapshots/{id}\n  method: delete\n  operationId: snapshots_delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - volumes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dns/zones\n  method: get\n  operationId: dns_zones_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - dns:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns/zones\n  method: post\n  operationId: dns_zones_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - dns:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dns/zones/{id}\n  method: get\n  operationId: dns_zones_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - dns:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns/zones/{id}\n  method: delete\n  operationId: dns_zones_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - dns:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dns/zones/{id}/records/{type}/{name}\n  method: put\n  operationId: dns_records_set\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - dns:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dns/zones/{id}/records/{type}/{name}\n\
  \  method: delete\n  operationId: dns_records_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - dns:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets\n  method: get\n  operationId: buckets_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - storage:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets\n  method: post\n  operationId: buckets_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - storage:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets/{id}\n \
  \ method: get\n  operationId: buckets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - storage:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{id}\n  method: patch\n  operationId: buckets_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - storage:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets/{id}\n  method: delete\n  operationId: buckets_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - storage:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /storage/key\n\
  \  method: get\n  operationId: storage_key_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - storage_keys:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storage/key/rotate\n  method: post\n  operationId: storage_key_rotate\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - storage_keys:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/vozora-io/agentic-access/vozora-io-agentic-access.yml
summary_line: 57 operations · 35 acting · 6 human-in-the-loop
tags:
- Hosting
- VPS
- United Kingdom
- Cloud
- Infrastructure
---
