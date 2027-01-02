---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 21
api_specs:
- filename: triorb-collab-api-openapi.yml
  format: yaml
  label: TriOrb Collab API
  slug: triorb-collab-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triorb/openapi/triorb-collab-api-openapi.yml
- filename: triorb-control-api-openapi.yml
  format: yaml
  label: TriOrb Control API
  slug: triorb-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triorb/openapi/triorb-control-api-openapi.yml
- filename: triorb-navigation-api-openapi.yml
  format: yaml
  label: TriOrb Navigation API
  slug: triorb-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triorb/openapi/triorb-navigation-api-openapi.yml
- filename: triorb-status-api-openapi.yml
  format: yaml
  label: TriOrb Status API
  slug: triorb-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triorb/openapi/triorb-status-api-openapi.yml
- filename: triorb-system-api-openapi.yml
  format: yaml
  label: TriOrb System API
  slug: triorb-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triorb/openapi/triorb-system-api-openapi.yml
- filename: triorb-vslam-api-openapi.yml
  format: yaml
  label: TriOrb Vslam API
  slug: triorb-vslam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triorb/openapi/triorb-vslam-api-openapi.yml
consequence_counts:
  read: 21
  safety-critical: 9
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 9
kind: agentic-access
layout: agentic-access
method: generated
name: TriOrb Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /control/drive/run_pos
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /control/drive/run_vel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /control/motor/sleep
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /control/motor/wakeup
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /navigation/drive/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /navigation/task/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /system/error/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /system/reboot/
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /system/shutdown/
operation_count: 49
overview: 'TriOrb exposes 49 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 19 write, and 9 safety-critical.


  9 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TriOrb
provider_slug: triorb
slug: triorb-agentic-access
source_filename: triorb-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/triorb-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 49\n  by_action_class:\n    connected: 21\n    acting: 28\n  by_consequence:\n    read: 21\n    safety-critical: 9\n    write: 19\n  human_in_the_loop_required: 9\noperations:\n- path: /system/version\n  method: get\n  operationId: get_version_system_version_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /system/error\n  method: get\n  operationId: get_error_system_error_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /system/warning\n  method: get\n  operationId: get_warning_system_warning_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /system/error/reset\n  method: post\n  operationId: reset_error_list_system_error_reset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /system/reboot/\n  method: post\n  operationId: delegate_reboot_system_reboot__post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n \
  \   escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /system/restart_amr_pkg/\n  method: post\n  operationId: restart_amr_pkg_system_restart_amr_pkg__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /system/shutdown/\n  method: post\n  operationId: delegate_shutdown_system_shutdown__post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /system/network/connected_wifi\n  method: get\n  operationId: get_connected_wifi_system_network_connected_wifi_get\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /system/network/ip_address\n  method: get\n  operationId: get_ip_address_system_network_ip_address_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /system/health\n  method: get\n  operationId: health_check_system_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/robot/status\n  method: get\n  operationId: get_robot_status_status_robot_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/snr_mux/info\n  method: get\n  operationId: get_snr_mux_info_status_snr_mux_info_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vslam/robot/position\n  method: get\n  operationId: get_robot_position_vslam_robot_position_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vslam/map/list\n  method: get\n  operationId: get_map_list_vslam_map_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vslam/map/fix\n  method: post\n  operationId: fix_map_vslam_map_fix_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vslam/map/fix-status\n\
  \  method: get\n  operationId: get_map_fix_status_vslam_map_fix_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vslam/map/current-map\n  method: get\n  operationId: get_current_executing_vslam_map_vslam_map_current_map_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vslam/map/vslam-load\n  method: post\n  operationId: load_vslam_map_vslam_map_vslam_load_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vslam/map/vslam-save\n  method: post\n  operationId: save_vslam_map_vslam_map_vslam_save_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vslam/map/init\n  method: post\n  operationId: initialize_vslam_map_vslam_map_init_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vslam/camera/active\n  method: get\n  operationId: get_active_camera_vslam_camera_active_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vslam/camera/switch\n  method: post\n  operationId: switch_active_camera_vslam_camera_switch_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /navigation/drive/stop\n  method: post\n  operationId: drive_stop_navigation_drive_stop_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /navigation/drive/pause\n  method: post\n  operationId: drive_pause_navigation_drive_pause_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /navigation/drive/restart\n  method: post\n  operationId: drive_restart_navigation_drive_restart_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /navigation/drive/absolute_pose\n  method: post\n  operationId: drive_absolute_pose_navigation_drive_absolute_pose_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /navigation/drive/set_pos\n  method: post\n  operationId: drive_set_pos_navigation_drive_set_pos_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /navigation/drive/result\n  method: get\n  operationId: drive_result_navigation_drive_result_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /navigation/task/list\n  method: get\n  operationId: get_task_list_navigation_task_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /navigation/task/execute\n  method: post\n  operationId: execute_task_navigation_task_execute_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /navigation/task/stop\n  method: post\n  operationId: stop_task_navigation_task_stop_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /navigation/task/pause\n  method: post\n  operationId: pause_task_navigation_task_pause_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /navigation/task/resume\n  method: post\n  operationId: resume_task_navigation_task_resume_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /navigation/task/status\n  method: get\n  operationId: get_task_status_navigation_task_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /navigation/task/result\n  method: get\n  operationId: nav_result_navigation_task_result_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /control/motor/sleep\n  method: post\n  operationId: set_motor_sleep_control_motor_sleep_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /control/motor/wakeup\n  method: post\n  operationId: wakeup_motors_control_motor_wakeup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /control/drive/run_pos\n  method: post\n  operationId: control_relative_pose_control_drive_run_pos_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n\
  \    audit: required\n- path: /control/drive/run_vel\n  method: post\n  operationId: control_relative_velocity_control_drive_run_vel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /control/drive/run_pos/result\n  method: get\n  operationId: get_relative_pose_result_control_drive_run_pos_result_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collab/group_get\n  method: get\n  operationId: group_get_collab_group_get_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collab/group_rm\n  method: get\n\
  \  operationId: group_rm_collab_group_rm_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collab/group_create\n  method: post\n  operationId: group_create_collab_group_create_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collab/set_bind\n  method: post\n  operationId: set_bind_collab_set_bind_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collab/group_bind\n  method: post\n  operationId: group_bind_collab_group_bind_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collab/group_create_and_bind\n  method: post\n  operationId: group_create_and_bind_collab_group_create_and_bind_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collab/group_remove\n  method: post\n  operationId: group_remove_collab_group_remove_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /collab/run_lifter\n  method: post\n  operationId: run_lifter_collab_run_lifter_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collab/lifter_result\n  method: get\n  operationId: lifter_result_collab_lifter_result_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/triorb/agentic-access/triorb-agentic-access.yml
summary_line: 49 operations · 28 acting · 9 human-in-the-loop
tags:
- Company
- Robotics
- Autonomous Mobile Robots
- Omnidirectional Mobility
- Manufacturing
- Factory Automation
- ROS 2
- Physical AI
- Japan
---
