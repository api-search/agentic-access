---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 2
api_specs:
- filename: amazon-cloud9-environments-api-openapi.yml
  format: yaml
  label: Amazon Cloud9 Environments API
  slug: amazon-cloud9-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloud9/openapi/amazon-cloud9-environments-api-openapi.yml
- filename: amazon-cloud9-environment-membership-api-openapi.yml
  format: yaml
  label: Amazon Cloud9 Cloud9 Environment Membership API
  slug: amazon-cloud9-environment-membership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloud9/openapi/amazon-cloud9-environment-membership-api-openapi.yml
- filename: amazon-cloud9-operations-api-openapi.yml
  format: yaml
  label: Amazon Cloud9 Cloud9 Operations API
  slug: amazon-cloud9-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloud9/openapi/amazon-cloud9-operations-api-openapi.yml
consequence_counts:
  read: 2
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Cloud9 Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Amazon Cloud9 exposes 13 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Cloud9
provider_slug: amazon-cloud9
slug: amazon-cloud9-agentic-access
source_filename: amazon-cloud9-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-cloud9-environment-membership-api-openapi.yml, openapi/amazon-cloud9-environments-api-openapi.yml,\n  openapi/amazon-cloud9-operations-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 11\n    connected: 2\n  by_consequence:\n    write: 11\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /#CreateEnvironmentMembership\n  method: post\n  operationId: CreateEnvironmentMembership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /#DeleteEnvironmentMembership\n  method: post\n  operationId: DeleteEnvironmentMembership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeEnvironmentMemberships\n  method: post\n  operationId: DescribeEnvironmentMemberships\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateEnvironmentMembership\n  method: post\n  operationId: UpdateEnvironmentMembership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteEnvironment\n  method: post\n  operationId: DeleteEnvironment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeEnvironments\n  method: post\n  operationId: DescribeEnvironments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListEnvironments\n  method: post\n  operationId: ListEnvironments\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateEnvironment\n  method: post\n  operationId: UpdateEnvironment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateEnvironmentEC2\n  method: post\n  operationId: CreateEnvironmentEC2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeEnvironmentStatus\n  method: post\n  operationId: DescribeEnvironmentStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListTagsForResource\n  method: post\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#TagResource\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UntagResource\n  method: post\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-cloud9/agentic-access/amazon-cloud9-agentic-access.yml
summary_line: 13 operations · 11 acting
tags:
- Amazon Web Services
- Cloud9
- IDE
- Development
- Browser-Based
- Developer Tools
---
