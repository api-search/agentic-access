---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 16
api_specs:
- filename: amazon-managed-prometheus-tags-api-openapi.yml
  format: yaml
  label: Amazon Managed Service for Prometheus Tags API
  slug: amazon-managed-prometheus-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-managed-prometheus/openapi/amazon-managed-prometheus-tags-api-openapi.yml
- filename: amazon-managed-prometheus-workspaces-api-openapi.yml
  format: yaml
  label: Amazon Managed Service for Prometheus Workspaces API
  slug: amazon-managed-prometheus-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-managed-prometheus/openapi/amazon-managed-prometheus-workspaces-api-openapi.yml
- filename: amazon-managed-prometheus-anomalydetectors-api-openapi.yml
  format: yaml
  label: Amazon Managed Service for Prometheus Managed Prometheus Anomalydetectors API
  slug: amazon-managed-prometheus-anomalydetectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-managed-prometheus/openapi/amazon-managed-prometheus-anomalydetectors-api-openapi.yml
- filename: amazon-managed-prometheus-logging-api-openapi.yml
  format: yaml
  label: Amazon Managed Service for Prometheus Managed Prometheus Logging API
  slug: amazon-managed-prometheus-logging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-managed-prometheus/openapi/amazon-managed-prometheus-logging-api-openapi.yml
- filename: amazon-managed-prometheus-logging-configuration-api-openapi.yml
  format: yaml
  label: Amazon Managed Service for Prometheus Managed Prometheus Logging Configuration API
  slug: amazon-managed-prometheus-logging-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-managed-prometheus/openapi/amazon-managed-prometheus-logging-configuration-api-openapi.yml
- filename: amazon-managed-prometheus-operations-api-openapi.yml
  format: yaml
  label: Amazon Managed Service for Prometheus Managed Prometheus Operations API
  slug: amazon-managed-prometheus-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-managed-prometheus/openapi/amazon-managed-prometheus-operations-api-openapi.yml
- filename: amazon-managed-prometheus-policy-api-openapi.yml
  format: yaml
  label: Amazon Managed Service for Prometheus Managed Prometheus Policy API
  slug: amazon-managed-prometheus-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-managed-prometheus/openapi/amazon-managed-prometheus-policy-api-openapi.yml
- filename: amazon-managed-prometheus-scrapers-api-openapi.yml
  format: yaml
  label: Amazon Managed Service for Prometheus Managed Prometheus Scrapers API
  slug: amazon-managed-prometheus-scrapers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-managed-prometheus/openapi/amazon-managed-prometheus-scrapers-api-openapi.yml
consequence_counts:
  read: 16
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Managed Service for Prometheus Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 44
overview: 'Amazon Managed Service for Prometheus exposes 44 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 28 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Managed Service for Prometheus
provider_slug: amazon-managed-prometheus
slug: amazon-managed-prometheus-agentic-access
source_filename: amazon-managed-prometheus-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-managed-prometheus-anomalydetectors-api-openapi.yml, openapi/amazon-managed-prometheus-logging-api-openapi.yml,\n  openapi/amazon-managed-prometheus-logging-configuration-api-openapi.yml, openapi/amazon-managed-prometheus-operations-api-openapi.yml,\n  openapi/amazon-managed-prometheus-policy-api-openapi.yml, openapi/amazon-managed-prometheus-scrapers-api-openapi.yml,\n  openapi/amazon-managed-prometheus-tags-api-openapi.yml, openapi/amazon-managed-prometheus-workspaces-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    acting: 28\n    connected: 16\n  by_consequence:\n    write: 28\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n\
  - path: /workspaces/{workspaceId}/anomalydetectors\n  method: post\n  operationId: CreateAnomalyDetector\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/anomalydetectors\n  method: get\n  operationId: ListAnomalyDetectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/anomalydetectors/{anomalyDetectorId}\n  method: put\n  operationId: PutAnomalyDetector\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /workspaces/{workspaceId}/anomalydetectors/{anomalyDetectorId}\n  method: get\n  operationId: DescribeAnomalyDetector\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/anomalydetectors/{anomalyDetectorId}\n  method: delete\n  operationId: DeleteAnomalyDetector\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/logging/query\n  method: post\n  operationId: CreateQueryLoggingConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/logging/query\n  method: get\n  operationId: DescribeQueryLoggingConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/logging/query\n  method: put\n  operationId: UpdateQueryLoggingConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/logging/query\n  method: delete\n  operationId: DeleteQueryLoggingConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scrapers/{scraperId}/logging-configuration\n  method: put\n  operationId: UpdateScraperLoggingConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scrapers/{scraperId}/logging-configuration\n  method: get\n  operationId: DescribeScraperLoggingConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scrapers/{scraperId}/logging-configuration\n  method: delete\n  operationId: DeleteScraperLoggingConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scraperconfiguration\n  method: get\n  operationId: GetDefaultScraperConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/configuration\n  method: get\n  operationId: DescribeWorkspaceConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/configuration\n  method: patch\n  operationId: UpdateWorkspaceConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/policy\n  method: put\n  operationId: PutResourcePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/policy\n  method: get\n  operationId: DescribeResourcePolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/policy\n  method: delete\n  operationId: DeleteResourcePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /scrapers\n  method: post\n  operationId: CreateScraper\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scrapers\n  method: get\n  operationId: ListScrapers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scrapers/{scraperId}\n  method: get\n  operationId: DescribeScraper\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scrapers/{scraperId}\n  method: put\n  operationId: UpdateScraper\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scrapers/{scraperId}\n  method: delete\n  operationId: DeleteScraper\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{resourceArn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{resourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{resourceArn}\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces\n  method: post\n  operationId: CreateWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces\n  method: get\n  operationId: ListWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /workspaces/{workspaceId}\n  method: get\n  operationId: DescribeWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}\n  method: delete\n  operationId: DeleteWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/alias\n  method: post\n  operationId: UpdateWorkspaceAlias\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/alertmanager/definition\n\
  \  method: post\n  operationId: CreateAlertManagerDefinition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/alertmanager/definition\n  method: get\n  operationId: DescribeAlertManagerDefinition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/alertmanager/definition\n  method: put\n  operationId: PutAlertManagerDefinition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /workspaces/{workspaceId}/alertmanager/definition\n  method: delete\n  operationId: DeleteAlertManagerDefinition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/logging\n  method: post\n  operationId: CreateLoggingConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/logging\n  method: get\n  operationId: DescribeLoggingConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /workspaces/{workspaceId}/logging\n  method: put\n  operationId: UpdateLoggingConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/logging\n  method: delete\n  operationId: DeleteLoggingConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/rulegroupsnamespaces\n  method: post\n  operationId: CreateRuleGroupsNamespace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/rulegroupsnamespaces\n  method: get\n  operationId: ListRuleGroupsNamespaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/rulegroupsnamespaces/{name}\n  method: get\n  operationId: DescribeRuleGroupsNamespace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/rulegroupsnamespaces/{name}\n  method: put\n  operationId: PutRuleGroupsNamespace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/rulegroupsnamespaces/{name}\n  method: delete\n  operationId: DeleteRuleGroupsNamespace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-managed-prometheus/agentic-access/amazon-managed-prometheus-agentic-access.yml
summary_line: 44 operations · 28 acting
tags:
- Amazon Web Services
- Containers
- Monitoring
- Observability
- Prometheus
---
