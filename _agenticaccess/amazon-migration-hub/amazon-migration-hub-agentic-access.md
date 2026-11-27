---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 4
api_specs:
- filename: amazon-migration-hub-aws-migration-hub-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub AWS Migration Hub API
  slug: amazon-migration-hub-aws-migration-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-aws-migration-hub-api-openapi.yml
- filename: amazon-migration-hub-operations-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Operations API
  slug: amazon-migration-hub-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-operations-api-openapi.yml
- filename: amazon-migration-hub-source-resource-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Source Resource API
  slug: amazon-migration-hub-source-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-source-resource-api-openapi.yml
- filename: amazon-migration-hub-applications-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Applications API
  slug: amazon-migration-hub-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-applications-api-openapi.yml
- filename: amazon-migration-hub-environments-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Environments API
  slug: amazon-migration-hub-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-environments-api-openapi.yml
- filename: amazon-migration-hub-home-region-control-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Home Region Control API
  slug: amazon-migration-hub-home-region-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-home-region-control-api-openapi.yml
- filename: amazon-migration-hub-migrationworkflow-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Migrationworkflow API
  slug: amazon-migration-hub-migrationworkflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-migrationworkflow-api-openapi.yml
- filename: amazon-migration-hub-routes-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Routes API
  slug: amazon-migration-hub-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-routes-api-openapi.yml
- filename: amazon-migration-hub-services-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Services API
  slug: amazon-migration-hub-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-services-api-openapi.yml
- filename: amazon-migration-hub-tags-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Tags API
  slug: amazon-migration-hub-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-tags-api-openapi.yml
- filename: amazon-migration-hub-template-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Template API
  slug: amazon-migration-hub-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-template-api-openapi.yml
- filename: amazon-migration-hub-workflowstep-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Workflowstep API
  slug: amazon-migration-hub-workflowstep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-workflowstep-api-openapi.yml
- filename: amazon-migration-hub-workflowstepgroup-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Workflowstepgroup API
  slug: amazon-migration-hub-workflowstepgroup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-workflowstepgroup-api-openapi.yml
- filename: amazon-migration-hub-resource-policy-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Resource Policy API
  slug: amazon-migration-hub-resource-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-resource-policy-api-openapi.yml
consequence_counts:
  read: 4
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Migration Hub Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Amazon Migration Hub exposes 23 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 19 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Migration Hub
provider_slug: amazon-migration-hub
slug: amazon-migration-hub-agentic-access
source_filename: amazon-migration-hub-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-migration-hub-aws-migration-hub-api-openapi.yml, openapi/amazon-migration-hub-operations-api-openapi.yml,\n  openapi/amazon-migration-hub-source-resource-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    acting: 19\n    connected: 4\n  by_consequence:\n    write: 19\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /#AssociateCreatedArtifact\n  method: post\n  operationId: AssociateCreatedArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /#DisassociateCreatedArtifact\n  method: post\n  operationId: DisassociateCreatedArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListCreatedArtifacts\n  method: post\n  operationId: ListCreatedArtifacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#AssociateDiscoveredResource\n  method: post\n  operationId: AssociateDiscoveredResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DisassociateDiscoveredResource\n  method: post\n  operationId: DisassociateDiscoveredResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListDiscoveredResources\n  method: post\n  operationId: ListDiscoveredResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateProgressUpdateStream\n  method: post\n  operationId: CreateProgressUpdateStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteProgressUpdateStream\n  method: post\n  operationId: DeleteProgressUpdateStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListProgressUpdateStreams\n  method: post\n  operationId: ListProgressUpdateStreams\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeApplicationState\n  method: post\n  operationId: DescribeApplicationState\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListApplicationStates\n  method: post\n  operationId: ListApplicationStates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#DescribeMigrationTask\n  method: post\n  operationId: DescribeMigrationTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ImportMigrationTask\n  method: post\n  operationId: ImportMigrationTask\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListMigrationTasks\n  method: post\n  operationId: ListMigrationTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#NotifyApplicationState\n  method: post\n  operationId: NotifyApplicationState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#NotifyMigrationTaskState\n  method: post\n  operationId: NotifyMigrationTaskState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#PutResourceAttributes\n  method: post\n  operationId: PutResourceAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#NotifyApplicationState\n  method: post\n  operationId: NotifyApplicationState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#NotifyMigrationTaskState\n  method: post\n  operationId: NotifyMigrationTaskState\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListMigrationTaskUpdates\n  method: post\n  operationId: ListMigrationTaskUpdates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#AssociateSourceResource\n  method: post\n  operationId: AssociateSourceResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /#DisassociateSourceResource\n  method: post\n  operationId: DisassociateSourceResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListSourceResources\n  method: post\n  operationId: ListSourceResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/amazon-migration-hub/agentic-access/amazon-migration-hub-agentic-access.yml
summary_line: 23 operations · 19 acting
tags:
- Amazon Web Services
- Migration
- Cloud Migration
- Cloud
---
