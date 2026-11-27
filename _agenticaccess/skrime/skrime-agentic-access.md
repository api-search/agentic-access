---
acting_count: 0
action_class_counts:
  connected: 86
api_specs:
- filename: skrime-account-api-openapi.yml
  format: yaml
  label: SKRIME Account API
  slug: skrime-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skrime/openapi/skrime-account-api-openapi.yml
- filename: skrime-asn-api-openapi.yml
  format: yaml
  label: SKRIME Asn API
  slug: skrime-asn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skrime/openapi/skrime-asn-api-openapi.yml
- filename: skrime-dedicated-api-openapi.yml
  format: yaml
  label: SKRIME Dedicated API
  slug: skrime-dedicated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skrime/openapi/skrime-dedicated-api-openapi.yml
- filename: skrime-dns-api-openapi.yml
  format: yaml
  label: SKRIME Dns API
  slug: skrime-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skrime/openapi/skrime-dns-api-openapi.yml
- filename: skrime-domain-api-openapi.yml
  format: yaml
  label: SKRIME Domain API
  slug: skrime-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skrime/openapi/skrime-domain-api-openapi.yml
- filename: skrime-instance-api-openapi.yml
  format: yaml
  label: SKRIME Instance API
  slug: skrime-instance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skrime/openapi/skrime-instance-api-openapi.yml
- filename: skrime-ipv4-api-openapi.yml
  format: yaml
  label: SKRIME Ipv4 API
  slug: skrime-ipv4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skrime/openapi/skrime-ipv4-api-openapi.yml
- filename: skrime-ipv6-api-openapi.yml
  format: yaml
  label: SKRIME Ipv6 API
  slug: skrime-ipv6-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skrime/openapi/skrime-ipv6-api-openapi.yml
- filename: skrime-other-api-openapi.yml
  format: yaml
  label: SKRIME Other API
  slug: skrime-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skrime/openapi/skrime-other-api-openapi.yml
- filename: skrime-product-api-openapi.yml
  format: yaml
  label: SKRIME Product API
  slug: skrime-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skrime/openapi/skrime-product-api-openapi.yml
- filename: skrime-proxmox-backup-api-openapi.yml
  format: yaml
  label: SKRIME Proxmox Backup API
  slug: skrime-proxmox-backup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skrime/openapi/skrime-proxmox-backup-api-openapi.yml
- filename: skrime-server-api-openapi.yml
  format: yaml
  label: SKRIME Server API
  slug: skrime-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skrime/openapi/skrime-server-api-openapi.yml
- filename: skrime-ssl-api-openapi.yml
  format: yaml
  label: SKRIME Ssl API
  slug: skrime-ssl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skrime/openapi/skrime-ssl-api-openapi.yml
- filename: skrime-status-api-openapi.yml
  format: yaml
  label: SKRIME Status API
  slug: skrime-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skrime/openapi/skrime-status-api-openapi.yml
- filename: skrime-statuspage-api-openapi.yml
  format: yaml
  label: SKRIME Statuspage API
  slug: skrime-statuspage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skrime/openapi/skrime-statuspage-api-openapi.yml
- filename: skrime-support-api-openapi.yml
  format: yaml
  label: SKRIME Support API
  slug: skrime-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skrime/openapi/skrime-support-api-openapi.yml
- filename: skrime-webspace-api-openapi.yml
  format: yaml
  label: SKRIME Webspace API
  slug: skrime-webspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skrime/openapi/skrime-webspace-api-openapi.yml
consequence_counts:
  read: 86
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SKRIME Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 86
overview: 'SKRIME exposes 86 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 86 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SKRIME
provider_slug: skrime
slug: skrime-agentic-access
source_filename: skrime-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/skrime-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 86\n  by_action_class:\n    connected: 86\n  by_consequence:\n    read: 86\n  human_in_the_loop_required: 0\noperations:\n- path: /account/user\n  method: get\n  operationId: get_account_user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/auditlog\n  method: get\n  operationId: get_account_auditlog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/notifications\n  method: get\n  operationId:\
  \ get_account_notifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/charge\n  method: get\n  operationId: get_account_charge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/transactions\n  method: get\n  operationId: get_account_transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/affiliate\n  method: get\n  operationId: get_account_affiliate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/counters\n  method: get\n  operationId: get_account_counters\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product/all\n  method: get\n  operationId: get_product_all\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product/search\n  method: get\n  operationId: get_product_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product/single\n  method: get\n  operationId: get_product_single\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product/status\n  method: get\n  operationId: get_product_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product/rights\n  method: get\n\
  \  operationId: get_product_rights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product/renew\n  method: get\n  operationId: get_product_renew\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product/log\n  method: get\n  operationId: get_product_log\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /server/pricelist\n  method: get\n  operationId: get_server_pricelist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /server/os\n  method: get\n  operationId: get_server_os\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /server/novnc\n  method: get\n  operationId: get_server_novnc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /server/network\n  method: get\n  operationId: get_server_network\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /server/ddos\n  method: get\n  operationId: get_server_ddos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /server/firewall\n  method: get\n  operationId: get_server_firewall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /server/statistic\n  method: get\n  operationId: get_server_statistic\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /server/backup\n  method: get\n  operationId: get_server_backup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dedicated/information\n  method: get\n  operationId: get_dedicated_information\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dedicated/network\n  method: get\n  operationId: get_dedicated_network\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instance/statistic\n  method: get\n  operationId: get_instance_statistic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /instance/whitelist\n  method: get\n  operationId: get_instance_whitelist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instance/virtualserver\n  method: get\n  operationId: get_instance_virtualserver\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webspace/pricelist\n  method: get\n  operationId: get_webspace_pricelist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webspace/login\n  method: get\n  operationId: get_webspace_login\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domain/pricelist\n  method:\
  \ get\n  operationId: get_domain_pricelist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domain/nameserver\n  method: get\n  operationId: get_domain_nameserver\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domain/dns\n  method: get\n  operationId: get_domain_dns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domain/dnssec\n  method: get\n  operationId: get_domain_dnssec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domain/contact\n  method: get\n  operationId: get_domain_contact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns/zone\n  method: get\n  operationId: get_dns_zone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns/dnssec\n  method: get\n  operationId: get_dns_dnssec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ssl/pricelist\n  method: get\n  operationId: get_ssl_pricelist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ssl/download\n  method: get\n  operationId: get_ssl_download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proxmox-backup/pricelist\n  method: get\n  operationId: get_proxmox-backup_pricelist\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ipv4/pricelist\n  method: get\n  operationId: get_ipv4_pricelist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ipv4/network\n  method: get\n  operationId: get_ipv4_network\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ipv4/blacklist\n  method: get\n  operationId: get_ipv4_blacklist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ipv6/pricelist\n  method: get\n  operationId: get_ipv6_pricelist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /ipv6/network\n  method: get\n  operationId: get_ipv6_network\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ipv6/rpki\n  method: get\n  operationId: get_ipv6_rpki\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ipv6/loa\n  method: get\n  operationId: get_ipv6_loa\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asn/pricelist\n  method: get\n  operationId: get_asn_pricelist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asn/org-check\n  method: get\n  operationId: get_asn_org-check\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asn/contact-check\n  method: get\n  operationId: get_asn_contact-check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asn/mnt-check\n  method: get\n  operationId: get_asn_mnt-check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asn/document\n  method: get\n  operationId: get_asn_document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asn/single\n  method: get\n  operationId: get_asn_single\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asn/network\n  method:\
  \ get\n  operationId: get_asn_network\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asn/rpki\n  method: get\n  operationId: get_asn_rpki\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asn/loa\n  method: get\n  operationId: get_asn_loa\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/pricelist\n  method: get\n  operationId: get_status_pricelist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/nodes\n  method: get\n  operationId: get_status_nodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /status/page\n  method: get\n  operationId: get_status_page\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/group\n  method: get\n  operationId: get_status_group\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/monitor\n  method: get\n  operationId: get_status_monitor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/monitor-config\n  method: get\n  operationId: get_status_monitor-config\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/detail\n  method: get\n  operationId: get_status_detail\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/report\n  method: get\n  operationId: get_status_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/agent\n  method: get\n  operationId: get_status_agent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/notification\n  method: get\n  operationId: get_status_notification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/maintenance\n  method: get\n  operationId: get_status_maintenance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /status/incident\n  method: get\n  operationId: get_status_incident\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/incident-detail\n  method: get\n  operationId: get_status_incident-detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/announcement\n  method: get\n  operationId: get_status_announcement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/allow-domain\n  method: get\n  operationId: get_status_allow-domain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/badge\n  method: get\n\
  \  operationId: get_status_badge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/push\n  method: get\n  operationId: get_status_push\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statuspage/overview\n  method: get\n  operationId: get_statuspage_overview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statuspage/monitor\n  method: get\n  operationId: get_statuspage_monitor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statuspage/incidents\n  method: get\n  operationId: get_statuspage_incidents\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statuspage/incident\n  method: get\n  operationId: get_statuspage_incident\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statuspage/maintenance\n  method: get\n  operationId: get_statuspage_maintenance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statuspage/proxmox\n  method: get\n  operationId: get_statuspage_proxmox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /support/service\n  method: get\n  operationId: get_support_service\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /support/preview\n  method: get\n  operationId: get_support_preview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /support/download\n  method: get\n  operationId: get_support_download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /other/country\n  method: get\n  operationId: get_other_country\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /other/whois\n  method: get\n  operationId: get_other_whois\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /other/network\n  method: get\n  operationId: get_other_network\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /other/iban\n  method: get\n  operationId: get_other_iban\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /other/uuid\n  method: get\n  operationId: get_other_uuid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/skrime/agentic-access/skrime-agentic-access.yml
summary_line: 86 operations
tags:
- Company
- Cloud
- Hosting
- Infrastructure
- EU
---
