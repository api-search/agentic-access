---
acting_count: 37
action_class_counts:
  acting: 37
  connected: 39
api_specs:
- filename: acerdp-io-account-api-openapi.yml
  format: yaml
  label: AceRDP Account API
  slug: acerdp-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-account-api-openapi.yml
- filename: acerdp-io-add-ons-api-openapi.yml
  format: yaml
  label: AceRDP Add Ons API
  slug: acerdp-io-add-ons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-add-ons-api-openapi.yml
- filename: acerdp-io-billing-api-openapi.yml
  format: yaml
  label: AceRDP Billing API
  slug: acerdp-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-billing-api-openapi.yml
- filename: acerdp-io-catalog-api-openapi.yml
  format: yaml
  label: AceRDP Catalog API
  slug: acerdp-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-catalog-api-openapi.yml
- filename: acerdp-io-diagnostics-api-openapi.yml
  format: yaml
  label: AceRDP Diagnostics API
  slug: acerdp-io-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-diagnostics-api-openapi.yml
- filename: acerdp-io-events-api-openapi.yml
  format: yaml
  label: AceRDP Events API
  slug: acerdp-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-events-api-openapi.yml
- filename: acerdp-io-extra-ip-addresses-api-openapi.yml
  format: yaml
  label: AceRDP Extra IP addresses API
  slug: acerdp-io-extra-ip-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-extra-ip-addresses-api-openapi.yml
- filename: acerdp-io-location-api-openapi.yml
  format: yaml
  label: AceRDP Location API
  slug: acerdp-io-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-location-api-openapi.yml
- filename: acerdp-io-monitoring-api-openapi.yml
  format: yaml
  label: AceRDP Monitoring API
  slug: acerdp-io-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-monitoring-api-openapi.yml
- filename: acerdp-io-new-ip-address-api-openapi.yml
  format: yaml
  label: AceRDP New IP address API
  slug: acerdp-io-new-ip-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-new-ip-address-api-openapi.yml
- filename: acerdp-io-notifications-api-openapi.yml
  format: yaml
  label: AceRDP Notifications API
  slug: acerdp-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-notifications-api-openapi.yml
- filename: acerdp-io-power-api-openapi.yml
  format: yaml
  label: AceRDP Power API
  slug: acerdp-io-power-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-power-api-openapi.yml
- filename: acerdp-io-recovery-api-openapi.yml
  format: yaml
  label: AceRDP Recovery API
  slug: acerdp-io-recovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-recovery-api-openapi.yml
- filename: acerdp-io-security-api-openapi.yml
  format: yaml
  label: AceRDP Security API
  slug: acerdp-io-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-security-api-openapi.yml
- filename: acerdp-io-servers-api-openapi.yml
  format: yaml
  label: AceRDP Servers API
  slug: acerdp-io-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-servers-api-openapi.yml
- filename: acerdp-io-ssh-keys-api-openapi.yml
  format: yaml
  label: AceRDP SSH keys API
  slug: acerdp-io-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-ssh-keys-api-openapi.yml
- filename: acerdp-io-support-api-openapi.yml
  format: yaml
  label: AceRDP Support API
  slug: acerdp-io-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-support-api-openapi.yml
- filename: acerdp-io-webhooks-api-openapi.yml
  format: yaml
  label: AceRDP Webhooks API
  slug: acerdp-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 39
  safety-critical: 3
  write: 32
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: AceRDP Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/servers/{server}/firewall/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/servers/{server}/reset-password
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/servers/{server}/stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/servers/{server}/power
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/webhooks/{webhook}/test
operation_count: 76
overview: 'AceRDP exposes 76 API operations that an AI agent could call, of which 37 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 39 read, 32 write, 2 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AceRDP
provider_slug: acerdp-io
slug: acerdp-io-agentic-access
source_filename: acerdp-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/acerdp-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 76\n  by_action_class:\n    connected: 39\n    acting: 37\n  by_consequence:\n    read: 39\n    write: 32\n    safety-critical: 3\n    physical: 2\n  human_in_the_loop_required: 3\noperations:\n- path: /api/v1/user\n  method: get\n  operationId: getUserProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/balance\n  method: get\n  operationId: getUserBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/transactions\n  method: get\n  operationId: listAllTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transactions/{transaction}\n  method: get\n  operationId: getTransactionDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invoices\n  method: get\n  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invoices/{number}/pdf\n  method: get\n  operationId: downloadAnInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/topups\n  method: post\n  operationId: topUpYourBalance\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/topups/{topup}\n  method: get\n  operationId: getATopUp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/packages\n  method: get\n  operationId: listPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/packages/{package}\n  method: get\n  operationId: getAPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/operating-systems\n  method: get\n  operationId: listOperatingSystems\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/locations\n  method: get\n  operationId: listLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quotes/server\n  method: post\n  operationId: quoteANewServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers\n  method: get\n  operationId: listServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers\n  method: post\n  operationId: createAServer\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{intent}\n  method: get\n  operationId: getAnOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}\n  method: get\n  operationId: getAServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}\n  method: patch\n  operationId: updateAServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}\n  method: delete\n  operationId: deleteAnExpiredServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/credentials\n  method: get\n  operationId: getServerCredentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}/provisioning-status\n  method: get\n  operationId: getProvisioningStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}/reinstall\n  method: post\n\
  \  operationId: reinstallAServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/reset-password\n  method: post\n  operationId: resetThePassword\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/servers/{server}/auto-renew\n  method: post\n  operationId: toggleAutoRenewdeprecated\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/power\n  method: get\n  operationId: getPowerStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}/power\n  method: post\n  operationId: sendAPowerAction\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/start\n  method: post\n  operationId: startAServerdeprecated\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/stop\n  method: post\n  operationId: stopAServerdeprecated\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/servers/{server}/restart\n  method: post\n  operationId: restartAServerdeprecated\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/renewals/due\n  method: get\n  operationId: serversDueForRenewal\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/renewals\n  method: post\n  operationId: renewServers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/renewal-quote\n  method: get\n  operationId: quoteARenewal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}/extend\n  method: post\n  operationId: extendAServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/upgrades\n  method: get\n  operationId: listUpgradeOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}/upgrade\n  method: post\n  operationId: upgradeAServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/addons\n  method: get\n  operationId: listAddOns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}/addons/ram\n  method: post\n  operationId: addRAM\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/addons/storage\n  method: post\n  operationId: addStorage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/extra-ips\n  method: get\n  operationId: listExtraIPAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}/extra-ips\n  method: post\n  operationId: addExtraIPAddresses\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/extra-ips/{ip}\n  method: delete\n  operationId: removeAnExtraIPAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/location\n  method: get\n  operationId: getLocationOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}/location\n  method: post\n  operationId: moveAServer\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/usage\n  method: get\n  operationId: getUsageHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}/firewall\n  method: get\n  operationId: getIPRestrictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}/firewall\n  method: put\n  operationId: replaceIPRestrictions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/firewall/disable\n  method: post\n  operationId: disableIPRestrictions\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/servers/{server}/firewall/rules\n  method: get\n  operationId: getFirewallRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}/firewall/rules\n  method: put\n  operationId: replaceFirewallRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/firewall/defaults\n  method: post\n  operationId: restoreFirewallDefaults\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/firewall/drops\n  method: get\n  operationId: getFirewallDrops\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}/protection\n  method: get\n  operationId: getBruteForceProtection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}/protection\n\
  \  method: put\n  operationId: configureBruteForceProtection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/protection/unblock\n  method: post\n  operationId: unblockAnAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/recovery\n  method: get\n  operationId: getRecoveryStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}/recovery\n\
  \  method: post\n  operationId: startTheRecoveryHour\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/alerts\n  method: get\n  operationId: getAServersAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}/diagnostics\n  method: get\n  operationId: getDiagnosticsState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}/diagnostics\n  method: post\n  operationId: runDiagnostics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/repairs\n  method: post\n  operationId: runARepair\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server}/repairs/auto\n  method: post\n  operationId: fixEverything\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: createAWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{webhook}\n  method: delete\n  operationId: deleteAWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{webhook}/test\n  method: post\n  operationId: sendATestEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{webhook}/deliveries\n  method: get\n  operationId: listDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{webhook}/deliveries/{delivery}/resend\n  method: post\n  operationId: resendADelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/notifications\n  method: get\n  operationId: listNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/notifications/read\n  method: post\n  operationId: markNotificationsAsRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ssh-keys\n  method: get\n  operationId: listSSHKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ssh-keys\n  method: post\n  operationId: addAnSSHKey\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ssh-keys/{sshKey}\n  method: delete\n  operationId: removeAnSSHKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tickets\n  method: get\n  operationId: listTickets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tickets/{ticket}\n  method: get\n  operationId: getATicket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server}/new-ip\n  method: post\n  operationId: getANewIPAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/acerdp-io/agentic-access/acerdp-io-agentic-access.yml
summary_line: 76 operations · 37 acting · 3 human-in-the-loop
tags:
- Company
- Cloud Hosting
- VPS
- Windows RDP
- Virtual Machines
- Infrastructure
- MCP
- Webhook
---
