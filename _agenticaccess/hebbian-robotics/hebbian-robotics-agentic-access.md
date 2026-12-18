---
acting_count: 80
action_class_counts:
  acting: 80
  connected: 106
api_specs:
- filename: hebbian-robotics-cloud-management-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Cloud management API
  slug: hebbian-robotics-cloud-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-cloud-management-api-openapi.yml
- filename: hebbian-robotics-health-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Health API
  slug: hebbian-robotics-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-health-api-openapi.yml
- filename: hebbian-robotics-trace-archives-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Trace Archives API
  slug: hebbian-robotics-trace-archives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-trace-archives-api-openapi.yml
- filename: hebbian-robotics-version-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Version API
  slug: hebbian-robotics-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-version-api-openapi.yml
- filename: hebbian-robotics-account-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Account API
  slug: hebbian-robotics-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-account-api-openapi.yml
- filename: hebbian-robotics-cameras-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Cameras API
  slug: hebbian-robotics-cameras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-cameras-api-openapi.yml
- filename: hebbian-robotics-client-timings-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Client Timings API
  slug: hebbian-robotics-client-timings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-client-timings-api-openapi.yml
- filename: hebbian-robotics-controllers-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Controllers API
  slug: hebbian-robotics-controllers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-controllers-api-openapi.yml
- filename: hebbian-robotics-fleet-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Fleet API
  slug: hebbian-robotics-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-fleet-api-openapi.yml
- filename: hebbian-robotics-robot-corrections-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Robot Corrections API
  slug: hebbian-robotics-robot-corrections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-robot-corrections-api-openapi.yml
- filename: hebbian-robotics-robot-records-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Robot Records API
  slug: hebbian-robotics-robot-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-robot-records-api-openapi.yml
- filename: hebbian-robotics-robots-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Robots API
  slug: hebbian-robotics-robots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-robots-api-openapi.yml
- filename: hebbian-robotics-workspaces-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Workspaces API
  slug: hebbian-robotics-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-workspaces-api-openapi.yml
consequence_counts:
  physical: 6
  read: 106
  safety-critical: 4
  write: 70
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Hebbian Robotics Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/account/api-tokens/{token_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/account/api-tokens/{token_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/robots/{robot_id}/jobs/compile
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/robots/{robot_id}/jobs/compile
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/cameras/{camera_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/cameras/{camera_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/organizer/purchase-claims
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase-claims/redeem
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/robots/{robot_id}/job-runs/{id}/input
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/robots/{robot_id}/job-runs/{id}/input
operation_count: 186
overview: 'Hebbian Robotics exposes 186 API operations that an AI agent could call, of which 80 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 106 read, 70 write, 6 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hebbian Robotics
provider_slug: hebbian-robotics
slug: hebbian-robotics-agentic-access
source_filename: hebbian-robotics-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/hebbian-robotics-rua-hosted-openapi.yml, openapi/hebbian-robotics-rua-server-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 186\n  by_action_class:\n    connected: 106\n    acting: 80\n  by_consequence:\n    read: 106\n    write: 70\n    safety-critical: 4\n    physical: 6\n  human_in_the_loop_required: 4\noperations:\n- path: /v1/account\n  method: get\n  operationId: account_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/api-tokens\n  method: get\n  operationId: list_account_tokens\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/api-tokens\n  method: post\n  operationId: create_account_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/api-tokens/{token_id}\n  method: delete\n  operationId: revoke_account_token\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/arms/{arm_id}/controller-enrollment\n  method: post\n  operationId: issueControllerPairingCode\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cameras\n  method: get\n  operationId: list_registered_cameras\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cameras\n  method: post\n  operationId: create_registered_camera\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cameras/{camera_id}\n  method: get\n  operationId: get_registered_camera\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cameras/{camera_id}\n  method: put\n  operationId: replace_registered_camera\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cameras/{camera_id}/revisions/{revision}\n  method: get\n  operationId: get_registered_camera_revision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/client-timings\n  method: post\n  operationId: report_client_timing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/controllers/{controller_id}/configuration\n  method: get\n  operationId: get_group_configuration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/controllers/{controller_id}/configuration\n  method: put\n  operationId: apply_group_configuration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/controllers/{controller_id}/configuration/maintenance\n  method: delete\n  operationId: release_group_maintenance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/controllers/{controller_id}/configuration/maintenance\n  method: post\n  operationId: reserve_group_maintenance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/controllers/{controller_id}/configuration/maintenance/controller-update\n  method: post\n  operationId: reserve_controller_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/controllers/{controller_id}/configuration/status\n\
  \  method: get\n  operationId: get_group_configuration_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/controllers/{controller_id}/configuration/verify\n  method: post\n  operationId: verify_group_configuration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fleet/controllers\n  method: get\n  operationId: list_controllers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fleet/controllers/{controller_id}\n  method: delete\n  operationId: retire_controller\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fleet/controllers/{controller_id}\n  method: get\n  operationId: get_controller\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fleet/controllers/{controller_id}\n  method: put\n  operationId: apply_controller\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fleet/controllers/{controller_id}/cameras/{role}/publish-token\n  method: post\n  operationId: createFleetCameraPublishToken\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fleet/controllers/{controller_id}/configuration/history\n  method: get\n  operationId: listConfigurationRevisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fleet/controllers/{controller_id}/configuration/storage-status\n  method: get\n  operationId: getConfigurationStorageStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fleet/trace-archives/{controller}\n  method: get\n  operationId: list_archived_traces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /v1/fleet/trace-archives/{controller}/{trace}\n  method: get\n  operationId: download_archived_trace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fleet/trace-index\n  method: get\n  operationId: searchMotorTraceIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizer/inventory\n  method: get\n  operationId: listOrganizerInventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizer/purchase-claims\n  method: post\n  operationId: issuePurchaseClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchase-claims/redeem\n  method: post\n  operationId: redeemPurchaseClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robot-corrections\n  method: get\n  operationId: list_robot_corrections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robot-corrections\n  method: post\n  operationId: record_robot_correction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robot-records/{robot_id}/related\n  method: get\n  operationId: list_related_robots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots\n  method: get\n  operationId: list_robots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}\n  method: get\n  operationId: get_robot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/alias\n  method: put\n  operationId: set_robot_alias\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/cameras\n  method: get\n  operationId: list_cameras\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/cameras/{name}\n  method: get\n  operationId: get_camera\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/capabilities\n  method: get\n  operationId: get_server_capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/commands\n  method: post\n  operationId: submit_command_http\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/controller\n  method: get\n  operationId: get_controller_group\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/controller/reconnect\n  method: post\n  operationId: reconnect_controller_group\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/events\n  method: get\n  operationId: stream_events\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/history/changes\n  method: get\n  operationId: stream_history_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/history/events\n  method: post\n  operationId: record_agent_history_event_http\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/history/search\n  method: post\n  operationId: search_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/robots/{robot_id}/history/tasks/{id}/events/{after}\n  method: get\n  operationId: read_task_history_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/instance\n  method: get\n  operationId: get_server_instance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/job-runs\n  method: post\n  operationId: submit_job_run_http\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/job-runs/latest\n  method: get\n  operationId: get_latest_job_run\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/job-runs/{id}\n  method: get\n  operationId: inspect_run\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/job-runs/{id}/cancel\n  method: post\n  operationId: cancel_job_run_http\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/job-runs/{id}/completion\n  method: get\n  operationId: wait_job_run_completion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/job-runs/{id}/images\n\
  \  method: get\n  operationId: get_job_camera_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/job-runs/{id}/input\n  method: post\n  operationId: send_job_input_http\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/job-runs/{id}/trace\n  method: get\n  operationId: inspect_execution_trace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/jobs/compile\n  method: post\n  operationId: compile_job\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/robots/{robot_id}/jobs/compiled/import\n  method: post\n  operationId: import_compiled_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/jobs/compiled/{id}\n  method: get\n  operationId: inspect_compiled_job\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/media/access-token\n  method: get\n  operationId:\
  \ get_room_access\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/media/camera-publish-token\n  method: post\n  operationId: camera_publish_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/media/local-cameras\n  method: get\n  operationId: list_local_preview_cameras\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/media/phone-invites\n  method: post\n  operationId: phone_invite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/media/shared-cameras\n  method: get\n  operationId: list_shared_cameras\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/media/status\n  method: get\n  operationId: get_media_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/model/{arm}/{asset}\n  method: get\n  operationId: get_robot_model_asset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/observations\n  method: post\n  operationId: capture_observation_http\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/operations/{id}\n  method: get\n  operationId: get_operation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/operations/{id}/completion\n  method: post\n  operationId: wait_operation_http\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/pose_previews\n  method: post\n  operationId: preview_poses\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/recording/enabled\n  method: get\n  operationId: get_recording_enabled\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/recording/status\n  method: get\n  operationId: recording_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/recordings\n  method: get\n  operationId: list_recordings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/recordings/{path}\n  method: delete\n  operationId: delete_recording\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/recordings/{path}\n  method: get\n  operationId: get_recording_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/robot\n  method: get\n  operationId: describe_robot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/run\n  method: get\n  operationId: get_live_run\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/run/events\n  method: post\n  operationId:\
  \ record_run_event_http\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/run/spans\n  method: post\n  operationId: record_run_spans_http\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/session\n  method: get\n  operationId: get_session\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/session/connect\n  method: post\n  operationId: connect_to_robot_http\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/session/connections/{connection_id}/live\n  method: get\n  operationId: stream_connection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/session/disconnect\n  method: post\n  operationId: disconnect_from_robot_http\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/session/end\n  method: post\n  operationId:\
  \ end_session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/session/search\n  method: post\n  operationId: search_sessions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/{robot_id}/state\n  method: get\n  operationId: get_state\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/traces\n  method: get\n  operationId: list_traces\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/{robot_id}/traces/{id}\n  method: get\n  operationId: get_trace_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspace-invites/redeem\n  method: post\n  operationId: redeemWorkspaceInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces\n  method: get\n  operationId: list_workspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces\n  method: post\n  operationId: create_workspace\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/arms\n  method: get\n  operationId: list_workspace_arms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspace_id}/arms\n  method: post\n  operationId: assign_workspace_arm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/email-invites\n  method: post\n  operationId: inviteWorkspaceEmail\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/invites\n  method: post\n  operationId: issueWorkspaceInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspace_id}/members\n  method: post\n  operationId: update_workspace_member\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: get_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: get\n  operationId: account_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/api-tokens\n  method: get\n  operationId: list_account_tokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/api-tokens\n  method: post\n  operationId: create_account_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/account/api-tokens/{token_id}\n  method: delete\n  operationId: revoke_account_token\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/cameras\n  method: get\n  operationId: list_registered_cameras\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cameras\n  method: post\n  operationId: create_registered_camera\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/cameras/{camera_id}\n  method: get\n  operationId: get_registered_camera\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cameras/{camera_id}\n  method: put\n  operationId: replace_registered_camera\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cameras/{camera_id}/revisions/{revision}\n  method: get\n  operationId: get_registered_camera_revision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/client-timings\n  method: post\n  operationId: report_client_timing\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/controllers/{controller_id}/configuration\n  method: get\n  operationId: get_group_configuration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/controllers/{controller_id}/configuration\n  method: put\n  operationId: apply_group_configuration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (53 KB total) ---\n# Full source: https://artifacts.apis.io/hebbian-robotics/agentic-access/hebbian-robotics-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/hebbian-robotics/agentic-access/hebbian-robotics-agentic-access.yml
summary_line: 186 operations · 80 acting · 4 human-in-the-loop
tags:
- Company
- Robotics
- Artificial Intelligence
- AI Agents
- Physical AI
- Robot Control
- Machine Learning
- Open Source
- Y Combinator
---
