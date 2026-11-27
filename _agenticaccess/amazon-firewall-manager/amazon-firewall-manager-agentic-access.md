---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 21
api_specs:
- filename: amazon-firewall-manager-admin-accounts-api-openapi.yml
  format: yaml
  label: Amazon Firewall Manager Admin Accounts API
  slug: amazon-firewall-manager-admin-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-firewall-manager/openapi/amazon-firewall-manager-admin-accounts-api-openapi.yml
- filename: amazon-firewall-manager-compliance-api-openapi.yml
  format: yaml
  label: Amazon Firewall Manager Compliance API
  slug: amazon-firewall-manager-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-firewall-manager/openapi/amazon-firewall-manager-compliance-api-openapi.yml
- filename: amazon-firewall-manager-member-accounts-api-openapi.yml
  format: yaml
  label: Amazon Firewall Manager Member Accounts API
  slug: amazon-firewall-manager-member-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-firewall-manager/openapi/amazon-firewall-manager-member-accounts-api-openapi.yml
- filename: amazon-firewall-manager-policies-api-openapi.yml
  format: yaml
  label: Amazon Firewall Manager Policies API
  slug: amazon-firewall-manager-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-firewall-manager/openapi/amazon-firewall-manager-policies-api-openapi.yml
- filename: amazon-firewall-manager-resources-api-openapi.yml
  format: yaml
  label: Amazon Firewall Manager Resources API
  slug: amazon-firewall-manager-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-firewall-manager/openapi/amazon-firewall-manager-resources-api-openapi.yml
- filename: amazon-firewall-manager-apps-list-api-openapi.yml
  format: yaml
  label: Amazon Firewall Manager Firewall Manager Apps List API
  slug: amazon-firewall-manager-apps-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-firewall-manager/openapi/amazon-firewall-manager-apps-list-api-openapi.yml
- filename: amazon-firewall-manager-notification-channel-api-openapi.yml
  format: yaml
  label: Amazon Firewall Manager Firewall Manager Notification Channel API
  slug: amazon-firewall-manager-notification-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-firewall-manager/openapi/amazon-firewall-manager-notification-channel-api-openapi.yml
- filename: amazon-firewall-manager-operations-api-openapi.yml
  format: yaml
  label: Amazon Firewall Manager Firewall Manager Operations API
  slug: amazon-firewall-manager-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-firewall-manager/openapi/amazon-firewall-manager-operations-api-openapi.yml
- filename: amazon-firewall-manager-protocols-list-api-openapi.yml
  format: yaml
  label: Amazon Firewall Manager Firewall Manager Protocols List API
  slug: amazon-firewall-manager-protocols-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-firewall-manager/openapi/amazon-firewall-manager-protocols-list-api-openapi.yml
consequence_counts:
  read: 21
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Firewall Manager Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 42
overview: 'Amazon Firewall Manager exposes 42 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read and 21 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Firewall Manager
provider_slug: amazon-firewall-manager
slug: amazon-firewall-manager-agentic-access
source_filename: amazon-firewall-manager-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-firewall-manager-admin-accounts-api-openapi.yml, openapi/amazon-firewall-manager-apps-list-api-openapi.yml,\n  openapi/amazon-firewall-manager-compliance-api-openapi.yml, openapi/amazon-firewall-manager-member-accounts-api-openapi.yml,\n  openapi/amazon-firewall-manager-notification-channel-api-openapi.yml, openapi/amazon-firewall-manager-operations-api-openapi.yml,\n  openapi/amazon-firewall-manager-policies-api-openapi.yml, openapi/amazon-firewall-manager-protocols-list-api-openapi.yml,\n  openapi/amazon-firewall-manager-resources-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    acting: 21\n    connected: 21\n  by_consequence:\n  \
  \  write: 21\n    read: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /#AssociateAdminAccount\n  method: post\n  operationId: AssociateAdminAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DisassociateAdminAccount\n  method: post\n  operationId: DisassociateAdminAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetAdminAccount\n  method: post\n  operationId: GetAdminAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /#ListAdminAccountsForOrganization\n  method: post\n  operationId: ListAdminAccountsForOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutAdminAccount\n  method: post\n  operationId: PutAdminAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteAppsList\n  method: post\n  operationId: DeleteAppsList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetAppsList\n\
  \  method: post\n  operationId: GetAppsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListAppsLists\n  method: post\n  operationId: ListAppsLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutAppsList\n  method: post\n  operationId: PutAppsList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetComplianceDetail\n  method: post\n  operationId: GetComplianceDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListMemberAccounts\n\
  \  method: post\n  operationId: ListMemberAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#DeleteNotificationChannel\n  method: post\n  operationId: DeleteNotificationChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetNotificationChannel\n  method: post\n  operationId: GetNotificationChannel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutNotificationChannel\n  method: post\n  operationId: PutNotificationChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#AssociateThirdPartyFirewall\n  method: post\n  operationId: AssociateThirdPartyFirewall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DisassociateThirdPartyFirewall\n  method: post\n  operationId: DisassociateThirdPartyFirewall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteResourceSet\n  method: post\n  operationId: DeleteResourceSet\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetResourceSet\n  method: post\n  operationId: GetResourceSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetAdminScope\n  method: post\n  operationId: GetAdminScope\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetProtectionStatus\n  method: post\n  operationId: GetProtectionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetThirdPartyFirewallAssociationStatus\n  method: post\n  operationId: GetThirdPartyFirewallAssociationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetViolationDetails\n  method: post\n  operationId: GetViolationDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListAdminsManagingAccount\n  method: post\n  operationId: ListAdminsManagingAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListComplianceStatus\n  method: post\n  operationId: ListComplianceStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /#ListDiscoveredResources\n  method: post\n  operationId: ListDiscoveredResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListResourceSetResources\n  method: post\n  operationId: ListResourceSetResources\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListThirdPartyFirewallFirewallPolicies\n  method: post\n  operationId: ListThirdPartyFirewallFirewallPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#DeletePolicy\n  method: post\n  operationId: DeletePolicy\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetPolicy\n  method: post\n  operationId: GetPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListPolicies\n  method: post\n  operationId: ListPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutPolicy\n  method: post\n  operationId: PutPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /#DeleteProtocolsList\n  method: post\n  operationId: DeleteProtocolsList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetProtocolsList\n  method: post\n  operationId: GetProtocolsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListProtocolsLists\n  method: post\n  operationId: ListProtocolsLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutProtocolsList\n  method: post\n  operationId: PutProtocolsList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#BatchAssociateResource\n  method: post\n  operationId: BatchAssociateResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#BatchDisassociateResource\n  method: post\n  operationId: BatchDisassociateResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#TagResource\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UntagResource\n  method: post\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListResourceSets\n  method: post\n  operationId: ListResourceSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutResourceSet\n  method: post\n  operationId: PutResourceSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListTagsForResource\n  method: post\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/amazon-firewall-manager/agentic-access/amazon-firewall-manager-agentic-access.yml
summary_line: 42 operations · 21 acting
tags:
- Amazon Web Services
- Compliance
- Firewall
- Network Security
- Security
---
