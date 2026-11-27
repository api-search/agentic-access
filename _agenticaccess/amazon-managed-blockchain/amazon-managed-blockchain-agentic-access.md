---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 13
api_specs:
- filename: amazon-managed-blockchain-accessors-api-openapi.yml
  format: yaml
  label: Amazon Managed Blockchain Accessors API
  slug: amazon-managed-blockchain-accessors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-managed-blockchain/openapi/amazon-managed-blockchain-accessors-api-openapi.yml
- filename: amazon-managed-blockchain-invitations-api-openapi.yml
  format: yaml
  label: Amazon Managed Blockchain Invitations API
  slug: amazon-managed-blockchain-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-managed-blockchain/openapi/amazon-managed-blockchain-invitations-api-openapi.yml
- filename: amazon-managed-blockchain-networks-api-openapi.yml
  format: yaml
  label: Amazon Managed Blockchain Networks API
  slug: amazon-managed-blockchain-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-managed-blockchain/openapi/amazon-managed-blockchain-networks-api-openapi.yml
- filename: amazon-managed-blockchain-tags-api-openapi.yml
  format: yaml
  label: Amazon Managed Blockchain Tags API
  slug: amazon-managed-blockchain-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-managed-blockchain/openapi/amazon-managed-blockchain-tags-api-openapi.yml
- filename: amazon-managed-blockchain-operations-api-openapi.yml
  format: yaml
  label: Amazon Managed Blockchain Managed Blockchain Operations API
  slug: amazon-managed-blockchain-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-managed-blockchain/openapi/amazon-managed-blockchain-operations-api-openapi.yml
consequence_counts:
  read: 13
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Managed Blockchain Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 27
overview: 'Amazon Managed Blockchain exposes 27 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 14 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Managed Blockchain
provider_slug: amazon-managed-blockchain
slug: amazon-managed-blockchain-agentic-access
source_filename: amazon-managed-blockchain-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/amazon-managed-blockchain-openapi-original.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    acting: 14\n    connected: 13\n  by_consequence:\n    write: 14\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /accessors\n  method: post\n  operationId: CreateAccessor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accessors\n  method: get\n  operationId: ListAccessors\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/members\n  method: post\n  operationId: CreateMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/members\n  method: get\n  operationId: ListMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks\n  method: post\n  operationId: CreateNetwork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /networks\n  method: get\n  operationId: ListNetworks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/nodes\n  method: post\n  operationId: CreateNode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/nodes\n  method: get\n  operationId: ListNodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/proposals\n  method: post\n  operationId: CreateProposal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/proposals\n  method: get\n  operationId: ListProposals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accessors/{AccessorId}\n  method: delete\n  operationId: DeleteAccessor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accessors/{AccessorId}\n  method: get\n  operationId: GetAccessor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /networks/{networkId}/members/{memberId}\n  method: delete\n  operationId: DeleteMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/members/{memberId}\n  method: get\n  operationId: GetMember\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/members/{memberId}\n  method: patch\n  operationId: UpdateMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /networks/{networkId}/nodes/{nodeId}\n  method: delete\n  operationId: DeleteNode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}/nodes/{nodeId}\n  method: get\n  operationId: GetNode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/nodes/{nodeId}\n  method: patch\n  operationId: UpdateNode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /networks/{networkId}\n  method:\
  \ get\n  operationId: GetNetwork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/proposals/{proposalId}\n  method: get\n  operationId: GetProposal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invitations\n  method: get\n  operationId: ListInvitations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/proposals/{proposalId}/votes\n  method: get\n  operationId: ListProposalVotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks/{networkId}/proposals/{proposalId}/votes\n  method: post\n  operationId: VoteOnProposal\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{resourceArn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{resourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invitations/{invitationId}\n  method: delete\n  operationId: RejectInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{resourceArn}#tagKeys\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-managed-blockchain/agentic-access/amazon-managed-blockchain-agentic-access.yml
summary_line: 27 operations · 14 acting
tags:
- Amazon Web Services
- Blockchain
- Distributed Ledger
- Hyperledger Fabric
- Ethereum
---
