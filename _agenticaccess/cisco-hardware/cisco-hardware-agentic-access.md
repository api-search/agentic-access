---
acting_count: 479
action_class_counts:
  acting: 479
  connected: 560
api_specs:
- filename: cisco-hardware-devices-api-openapi.yml
  format: yaml
  label: Cisco Hardware Devices API
  slug: cisco-hardware-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-devices-api-openapi.yml
- filename: cisco-hardware-administered-api-openapi.yml
  format: yaml
  label: Cisco Hardware Administered API
  slug: cisco-hardware-administered-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-administered-api-openapi.yml
- filename: cisco-hardware-appliance-api-openapi.yml
  format: yaml
  label: Cisco Hardware Appliance API
  slug: cisco-hardware-appliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-appliance-api-openapi.yml
- filename: cisco-hardware-camera-api-openapi.yml
  format: yaml
  label: Cisco Hardware Camera API
  slug: cisco-hardware-camera-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-camera-api-openapi.yml
- filename: cisco-hardware-campusgateway-api-openapi.yml
  format: yaml
  label: Cisco Hardware Campus Gateway API
  slug: cisco-hardware-campusgateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-campusgateway-api-openapi.yml
- filename: cisco-hardware-cellulargateway-api-openapi.yml
  format: yaml
  label: Cisco Hardware Cellular Gateway API
  slug: cisco-hardware-cellulargateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-cellulargateway-api-openapi.yml
- filename: cisco-hardware-insight-api-openapi.yml
  format: yaml
  label: Cisco Hardware Insight API
  slug: cisco-hardware-insight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-insight-api-openapi.yml
- filename: cisco-hardware-licensing-api-openapi.yml
  format: yaml
  label: Cisco Hardware Licensing API
  slug: cisco-hardware-licensing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-licensing-api-openapi.yml
- filename: cisco-hardware-networks-api-openapi.yml
  format: yaml
  label: Cisco Hardware Networks API
  slug: cisco-hardware-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-networks-api-openapi.yml
- filename: cisco-hardware-organizations-api-openapi.yml
  format: yaml
  label: Cisco Hardware Organizations API
  slug: cisco-hardware-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-organizations-api-openapi.yml
- filename: cisco-hardware-sensor-api-openapi.yml
  format: yaml
  label: Cisco Hardware Sensor API
  slug: cisco-hardware-sensor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-sensor-api-openapi.yml
- filename: cisco-hardware-sm-api-openapi.yml
  format: yaml
  label: Cisco Hardware Sm API
  slug: cisco-hardware-sm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-sm-api-openapi.yml
- filename: cisco-hardware-spaces-api-openapi.yml
  format: yaml
  label: Cisco Hardware Spaces API
  slug: cisco-hardware-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-spaces-api-openapi.yml
- filename: cisco-hardware-switch-api-openapi.yml
  format: yaml
  label: Cisco Hardware Switch API
  slug: cisco-hardware-switch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-switch-api-openapi.yml
- filename: cisco-hardware-wireless-api-openapi.yml
  format: yaml
  label: Cisco Hardware Wireless API
  slug: cisco-hardware-wireless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-wireless-api-openapi.yml
- filename: cisco-hardware-wirelesscontroller-api-openapi.yml
  format: yaml
  label: Cisco Hardware Wireless Controller API
  slug: cisco-hardware-wirelesscontroller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-hardware/openapi/cisco-hardware-wirelesscontroller-api-openapi.yml
consequence_counts:
  physical: 17
  read: 560
  safety-critical: 22
  write: 440
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 22
kind: agentic-access
layout: agentic-access
method: generated
name: Cisco Hardware Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /administered/identities/me/api/keys/{suffix}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /devices/{serial}/reboot
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /devices/{serial}/wireless/radio/overrides
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /networks/{networkId}/appliance/umbrella/protection
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /networks/{networkId}/appliance/vlans/settings
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /networks/{networkId}/sm/devices/reboot
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /networks/{networkId}/sm/devices/shutdown
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /networks/{networkId}/switch/accessControlLists
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /networks/{networkId}/switch/stormControl
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /networks/{networkId}/wireless/ssids/{number}/eapOverride
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /networks/{networkId}/wireless/ssids/{number}/overrides
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /organizations/{organizationId}/admins/{adminId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /organizations/{organizationId}/appliance/security/intrusion/policies/{policyId}/ruleGroups/overrides/declare
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /organizations/{organizationId}/appliance/security/intrusion/policies/{policyId}/ruleGroups/{ruleGroupId}/override
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /organizations/{organizationId}/appliance/security/intrusion/policies/{policyId}/ruleGroups/{ruleGroupId}/override
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /organizations/{organizationId}/appliance/security/intrusion/policies/{policyId}/rules/overrides/declare
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /organizations/{organizationId}/appliance/security/intrusion/policies/{policyId}/rules/{ruleId}/override
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /organizations/{organizationId}/appliance/security/intrusion/policies/{policyId}/rules/{ruleId}/override
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /organizations/{organizationId}/appliance/security/intrusion/ruleGroups/overrides/{overrideId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /organizations/{organizationId}/appliance/security/intrusion/rules/overrides/{overrideId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /organizations/{organizationId}/devices/packetCapture/captures/{captureId}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /organizations/{organizationId}/integrations/xdr/networks/disable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /devices/{serial}/liveTools/wakeOnLan
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /devices/{serial}/sensor/commands
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /networks/{networkId}/appliance/interfaces/l3
operation_count: 1039
overview: 'Cisco Hardware exposes 1039 API operations that an AI agent could call, of which 479 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 560 read, 440 write, 17 physical, and 22 safety-critical.


  22 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Cisco Hardware
provider_slug: cisco-hardware
slug: cisco-hardware-agentic-access
source_filename: cisco-hardware-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/cisco-hardware-administered-api-openapi.yml, openapi/cisco-hardware-appliance-api-openapi.yml,\n  openapi/cisco-hardware-camera-api-openapi.yml, openapi/cisco-hardware-campusgateway-api-openapi.yml,\n  openapi/cisco-hardware-cellulargateway-api-openapi.yml, openapi/cisco-hardware-devices-api-openapi.yml,\n  openapi/cisco-hardware-insight-api-openapi.yml, openapi/cisco-hardware-licensing-api-openapi.yml,\n  openapi/cisco-hardware-networks-api-openapi.yml, openapi/cisco-hardware-organizations-api-openapi.yml,\n  openapi/cisco-hardware-sensor-api-openapi.yml, openapi/cisco-hardware-sm-api-openapi.yml,\n  openapi/cisco-hardware-spaces-api-openapi.yml, openapi/cisco-hardware-switch-api-openapi.yml,\n  openapi/cisco-hardware-wireless-api-openapi.yml, openapi/cisco-hardware-wirelesscontroller-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance\
  \ starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 1039\n  by_action_class:\n    connected: 560\n    acting: 479\n  by_consequence:\n    read: 560\n    write: 440\n    safety-critical: 22\n    physical: 17\n  human_in_the_loop_required: 22\noperations:\n- path: /administered/identities/me\n  method: get\n  operationId: getAdministeredIdentitiesMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /administered/identities/me/api/keys\n  method: get\n  operationId: getAdministeredIdentitiesMeApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /administered/identities/me/api/keys/generate\n  method: post\n  operationId: generateAdministeredIdentitiesMeApiKeys\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /administered/identities/me/api/keys/{suffix}/revoke\n  method: post\n  operationId: revokeAdministeredIdentitiesMeApiKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /devices/{serial}/appliance/dhcp/subnets\n  method: get\n  operationId: getDeviceApplianceDhcpSubnets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/{serial}/appliance/interfaces/ports/update\n\
  \  method: post\n  operationId: createDeviceApplianceInterfacesPortsUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /devices/{serial}/appliance/interfaces/ports/{number}\n  method: put\n  operationId: updateDeviceApplianceInterfacesPort\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /devices/{serial}/appliance/performance\n  method: get\n  operationId: getDeviceAppliancePerformance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /devices/{serial}/appliance/prefixes/delegated\n  method: get\n  operationId: getDeviceAppliancePrefixesDelegated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/{serial}/appliance/prefixes/delegated/vlanAssignments\n  method: get\n  operationId: getDeviceAppliancePrefixesDelegatedVlanAssignments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/{serial}/appliance/radio/settings\n  method: get\n  operationId: getDeviceApplianceRadioSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/{serial}/appliance/radio/settings\n  method: put\n  operationId: updateDeviceApplianceRadioSettings\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /devices/{serial}/appliance/uplinks/settings\n  method: get\n  operationId: getDeviceApplianceUplinksSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/{serial}/appliance/uplinks/settings\n  method: put\n  operationId: updateDeviceApplianceUplinksSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /devices/{serial}/appliance/vmx/authenticationToken\n  method: post\n  operationId: createDeviceApplianceVmxAuthenticationToken\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/clients/{clientId}/security/events\n  method: get\n  operationId: getNetworkApplianceClientSecurityEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/connectivityMonitoringDestinations\n  method: get\n  operationId: getNetworkApplianceConnectivityMonitoringDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/connectivityMonitoringDestinations\n  method: put\n  operationId: updateNetworkApplianceConnectivityMonitoringDestinations\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/contentFiltering\n  method: get\n  operationId: getNetworkApplianceContentFiltering\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/contentFiltering\n  method: put\n  operationId: updateNetworkApplianceContentFiltering\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/contentFiltering/categories\n\
  \  method: get\n  operationId: getNetworkApplianceContentFilteringCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/devices/redundancy\n  method: put\n  operationId: updateNetworkApplianceDevicesRedundancy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/devices/redundancy/swap\n  method: post\n  operationId: createNetworkApplianceDevicesRedundancySwap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/firewall/cellularFirewallRules\n  method: get\n  operationId: getNetworkApplianceFirewallCellularFirewallRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/firewall/cellularFirewallRules\n  method: put\n  operationId: updateNetworkApplianceFirewallCellularFirewallRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/firewall/firewalledServices\n  method: get\n  operationId: getNetworkApplianceFirewallFirewalledServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/firewall/firewalledServices/{service}\n  method: get\n  operationId: getNetworkApplianceFirewallFirewalledService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/firewall/firewalledServices/{service}\n  method: put\n  operationId: updateNetworkApplianceFirewallFirewalledService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/firewall/inboundCellularFirewallRules\n  method: get\n  operationId: getNetworkApplianceFirewallInboundCellularFirewallRules\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/firewall/inboundCellularFirewallRules\n  method: put\n  operationId: updateNetworkApplianceFirewallInboundCellularFirewallRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/firewall/inboundFirewallRules\n  method: get\n  operationId: getNetworkApplianceFirewallInboundFirewallRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/firewall/inboundFirewallRules\n  method: put\n  operationId: updateNetworkApplianceFirewallInboundFirewallRules\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/firewall/l3FirewallRules\n  method: get\n  operationId: getNetworkApplianceFirewallL3FirewallRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/firewall/l3FirewallRules\n  method: put\n  operationId: updateNetworkApplianceFirewallL3FirewallRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/firewall/l7FirewallRules\n\
  \  method: get\n  operationId: getNetworkApplianceFirewallL7FirewallRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/firewall/l7FirewallRules\n  method: put\n  operationId: updateNetworkApplianceFirewallL7FirewallRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/firewall/l7FirewallRules/applicationCategories\n  method: get\n  operationId: getNetworkApplianceFirewallL7FirewallRulesApplicationCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/firewall/multicastForwarding\n\
  \  method: put\n  operationId: updateNetworkApplianceFirewallMulticastForwarding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/firewall/oneToManyNatRules\n  method: get\n  operationId: getNetworkApplianceFirewallOneToManyNatRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/firewall/oneToManyNatRules\n  method: put\n  operationId: updateNetworkApplianceFirewallOneToManyNatRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/firewall/oneToOneNatRules\n  method: get\n  operationId: getNetworkApplianceFirewallOneToOneNatRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/firewall/oneToOneNatRules\n  method: put\n  operationId: updateNetworkApplianceFirewallOneToOneNatRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/firewall/portForwardingRules\n  method: get\n  operationId: getNetworkApplianceFirewallPortForwardingRules\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/firewall/portForwardingRules\n  method: put\n  operationId: updateNetworkApplianceFirewallPortForwardingRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/firewall/settings\n  method: get\n  operationId: getNetworkApplianceFirewallSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/firewall/settings\n  method: put\n  operationId: updateNetworkApplianceFirewallSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/interfaces/l3\n  method: post\n  operationId: createNetworkApplianceInterfacesL3\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/interfaces/l3/{interfaceId}\n  method: put\n  operationId: updateNetworkApplianceInterfacesL3\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/interfaces/l3/{interfaceId}\n  method: delete\n  operationId: deleteNetworkApplianceInterfacesL3\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/ports\n  method: get\n  operationId: getNetworkAppliancePorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/ports/{portId}\n  method: get\n  operationId: getNetworkAppliancePort\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/ports/{portId}\n  method: put\n  operationId: updateNetworkAppliancePort\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/prefixes/delegated/statics\n  method: get\n  operationId: getNetworkAppliancePrefixesDelegatedStatics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/prefixes/delegated/statics\n  method: post\n  operationId: createNetworkAppliancePrefixesDelegatedStatic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/prefixes/delegated/statics/{staticDelegatedPrefixId}\n  method: get\n  operationId: getNetworkAppliancePrefixesDelegatedStatic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/prefixes/delegated/statics/{staticDelegatedPrefixId}\n  method: put\n  operationId: updateNetworkAppliancePrefixesDelegatedStatic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/prefixes/delegated/statics/{staticDelegatedPrefixId}\n\
  \  method: delete\n  operationId: deleteNetworkAppliancePrefixesDelegatedStatic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/rfProfiles\n  method: get\n  operationId: getNetworkApplianceRfProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/rfProfiles\n  method: post\n  operationId: createNetworkApplianceRfProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /networks/{networkId}/appliance/rfProfiles/{rfProfileId}\n  method: put\n  operationId: updateNetworkApplianceRfProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/rfProfiles/{rfProfileId}\n  method: delete\n  operationId: deleteNetworkApplianceRfProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/rfProfiles/{rfProfileId}\n  method: get\n  operationId: getNetworkApplianceRfProfile\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/sdwan/internetPolicies\n  method: put\n  operationId: updateNetworkApplianceSdwanInternetPolicies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/security/events\n  method: get\n  operationId: getNetworkApplianceSecurityEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/security/httpsInspection\n  method: put\n  operationId: updateNetworkApplianceSecurityHttpsInspection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/security/intrusion\n  method: get\n  operationId: getNetworkApplianceSecurityIntrusion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/security/intrusion\n  method: put\n  operationId: updateNetworkApplianceSecurityIntrusion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/security/malware\n  method: get\n  operationId: getNetworkApplianceSecurityMalware\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/security/malware\n  method: put\n  operationId: updateNetworkApplianceSecurityMalware\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/settings\n  method: get\n  operationId: getNetworkApplianceSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/settings\n  method: put\n  operationId: updateNetworkApplianceSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/singleLan\n  method: get\n  operationId: getNetworkApplianceSingleLan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/singleLan\n  method: put\n  operationId: updateNetworkApplianceSingleLan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/ssids\n  method: get\n  operationId: getNetworkApplianceSsids\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/ssids/{number}\n  method: get\n  operationId: getNetworkApplianceSsid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/ssids/{number}\n  method: put\n  operationId: updateNetworkApplianceSsid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/staticRoutes\n  method: get\n  operationId: getNetworkApplianceStaticRoutes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /networks/{networkId}/appliance/staticRoutes\n  method: post\n  operationId: createNetworkApplianceStaticRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/staticRoutes/{staticRouteId}\n  method: get\n  operationId: getNetworkApplianceStaticRoute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/staticRoutes/{staticRouteId}\n  method: put\n  operationId: updateNetworkApplianceStaticRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/staticRoutes/{staticRouteId}\n  method: delete\n  operationId: deleteNetworkApplianceStaticRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/trafficShaping\n  method: get\n  operationId: getNetworkApplianceTrafficShaping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/trafficShaping\n  method: put\n  operationId: updateNetworkApplianceTrafficShaping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/trafficShaping/customPerformanceClasses\n  method: get\n  operationId: getNetworkApplianceTrafficShapingCustomPerformanceClasses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/trafficShaping/customPerformanceClasses\n  method: post\n  operationId: createNetworkApplianceTrafficShapingCustomPerformanceClass\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/trafficShaping/customPerformanceClasses/{customPerformanceClassId}\n\
  \  method: get\n  operationId: getNetworkApplianceTrafficShapingCustomPerformanceClass\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/trafficShaping/customPerformanceClasses/{customPerformanceClassId}\n  method: put\n  operationId: updateNetworkApplianceTrafficShapingCustomPerformanceClass\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/trafficShaping/customPerformanceClasses/{customPerformanceClassId}\n  method: delete\n  operationId: deleteNetworkApplianceTrafficShapingCustomPerformanceClass\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/trafficShaping/rules\n  method: put\n  operationId: updateNetworkApplianceTrafficShapingRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/appliance/trafficShaping/rules\n  method: get\n  operationId: getNetworkApplianceTrafficShapingRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/trafficShaping/uplinkBandwidth\n  method: get\n  operationId: getNetworkApplianceTrafficShapingUplinkBandwidth\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/appliance/trafficShaping/uplinkBandwidth\n  method: put\n  operationId: updateNetworkApplianceTrafficShapingUplinkBandwidth\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (338 KB total) ---\n# Full source: https://artifacts.apis.io/cisco-hardware/agentic-access/cisco-hardware-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/cisco-hardware/agentic-access/cisco-hardware-agentic-access.yml
summary_line: 1039 operations · 479 acting · 22 human-in-the-loop
tags:
- Hardware
- Infrastructure
- Networking
- Router
- Switches
---
