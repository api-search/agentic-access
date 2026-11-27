---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 28
api_specs:
- filename: kaitoi-io-account-api-openapi.yml
  format: yaml
  label: Kaitoi Labs Account API
  slug: kaitoi-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaitoi-io/openapi/kaitoi-io-account-api-openapi.yml
- filename: kaitoi-io-files-api-openapi.yml
  format: yaml
  label: Kaitoi Labs Files API
  slug: kaitoi-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaitoi-io/openapi/kaitoi-io-files-api-openapi.yml
- filename: kaitoi-io-node-types-api-openapi.yml
  format: yaml
  label: Kaitoi Labs Node Types API
  slug: kaitoi-io-node-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaitoi-io/openapi/kaitoi-io-node-types-api-openapi.yml
- filename: kaitoi-io-projects-api-openapi.yml
  format: yaml
  label: Kaitoi Labs Projects API
  slug: kaitoi-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaitoi-io/openapi/kaitoi-io-projects-api-openapi.yml
- filename: kaitoi-io-runs-api-openapi.yml
  format: yaml
  label: Kaitoi Labs Runs API
  slug: kaitoi-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaitoi-io/openapi/kaitoi-io-runs-api-openapi.yml
- filename: kaitoi-io-storyboards-api-openapi.yml
  format: yaml
  label: Kaitoi Labs Storyboards API
  slug: kaitoi-io-storyboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaitoi-io/openapi/kaitoi-io-storyboards-api-openapi.yml
- filename: kaitoi-io-templates-api-openapi.yml
  format: yaml
  label: Kaitoi Labs Templates API
  slug: kaitoi-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaitoi-io/openapi/kaitoi-io-templates-api-openapi.yml
- filename: kaitoi-io-timelines-api-openapi.yml
  format: yaml
  label: Kaitoi Labs Timelines API
  slug: kaitoi-io-timelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaitoi-io/openapi/kaitoi-io-timelines-api-openapi.yml
consequence_counts:
  read: 28
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kaitoi Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 50
overview: 'Kaitoi Labs exposes 50 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read and 22 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kaitoi Labs
provider_slug: kaitoi-io
slug: kaitoi-io-agentic-access
source_filename: kaitoi-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/kaitoi-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 50\n  by_action_class:\n    connected: 28\n    acting: 22\n  by_consequence:\n    read: 28\n    write: 22\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/account/credits\n  method: get\n  operationId: account.getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects\n  method: post\n  operationId: projects.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects\n  method: get\n  operationId: projects.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{project_id}\n  method: get\n  operationId: projects.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{project_id}\n  method: patch\n  operationId: projects.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{project_id}\n  method: delete\n  operationId: projects.delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{project_id}/metadata\n  method: patch\n  operationId: projects.updateMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{project_id}/graph\n  method: get\n  operationId: projects.getGraph\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{project_id}/graph/nodes/{node_id}\n  method: get\n  operationId: projects.getGraphNode\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{project_id}/document\n  method: get\n  operationId: projects.getDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{project_id}/document\n  method: put\n  operationId: projects.replaceDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{project_id}/document\n  method: patch\n  operationId: projects.patchDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{project_id}/spend\n  method: get\n  operationId: projects.getSpend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates\n  method: get\n  operationId: templates.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{template_id}\n  method: get\n  operationId: templates.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{template_id}/endpoints\n  method: get\n  operationId: templates.listEndpoints\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{template_id}/endpoints/{endpoint_id}/docs\n  method: get\n  operationId: templates.getEndpointDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{template_id}/endpoints/{endpoint_id}/runs\n  method: post\n  operationId: templates.run\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{template_id}/endpoints/{endpoint_id}/runs/{task_id}\n  method: get\n  operationId: templates.getRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{template_id}/endpoints/{endpoint_id}/runs/{task_id}/events/stream\n  method: get\n  operationId: templates.streamRunEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/files\n  method: post\n  operationId: files.upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/files/uploads\n  method: post\n  operationId: files.createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/files/uploads/{upload_id}/complete\n  method: post\n  operationId: files.completeUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/files/uploads/{upload_id}\n  method: delete\n  operationId: files.abortUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/files/{file_id}\n  method: get\n  operationId: files.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/files/{file_id}\n  method: delete\n  operationId: files.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/files/{file_id}/download-url\n  method: get\n  operationId: files.getDownloadUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/runs/estimate\n  method: post\n  operationId: runs.estimate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/runs\n  method:\
  \ post\n  operationId: runs.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/runs/{run_id}\n  method: get\n  operationId: runs.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/runs/{run_id}/apply-to-project\n  method: post\n  operationId: runs.applyOutputsToProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/runs/{run_id}/cancel\n  method: post\n  operationId: runs.cancel\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/runs/{run_id}/events\n  method: get\n  operationId: runs.listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/runs/{run_id}/events/stream\n  method: get\n  operationId: runs.streamEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/node-types\n  method: get\n  operationId: nodeTypes.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/node-type-thumbnails/{node_type}\n \
  \ method: get\n  operationId: nodeTypes.getThumbnail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/node-types/{node_type}\n  method: get\n  operationId: nodeTypes.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/storyboards/schema/kaitoi-storyboard-document.v1\n  method: get\n  operationId: storyboards.getSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/storyboards/validate\n  method: post\n  operationId: storyboards.validate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/storyboards/to-timeline\n  method: post\n  operationId:\
  \ storyboards.toTimeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{project_id}/storyboard\n  method: get\n  operationId: projects.getStoryboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{project_id}/storyboard\n  method: put\n  operationId: projects.updateStoryboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/timelines/schema/kaitoi-timeline-document.v1\n\
  \  method: get\n  operationId: timelines.getSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/timelines/validate\n  method: post\n  operationId: timelines.validate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/timelines/export/otio\n  method: post\n  operationId: timelines.exportOtio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/timelines/import/otio/parse\n  method: post\n  operationId: timelines.parseOtio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/timelines/import/otio\n  method: post\n  operationId: timelines.importOtio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{project_id}/timeline\n  method: get\n  operationId: projects.getTimeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{project_id}/timeline\n  method: put\n  operationId: projects.updateTimeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{project_id}/timeline/export/otio\n  method: get\n  operationId: projects.exportTimelineOtio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kaitoi-io/agentic-access/kaitoi-io-agentic-access.yml
summary_line: 50 operations · 22 acting
tags:
- AI production
- Creative Platform
- Studio workspace
- Core API
- Advertising tools
- Integration
---
