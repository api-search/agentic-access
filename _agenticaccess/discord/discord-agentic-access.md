---
acting_count: 146
action_class_counts:
  acting: 146
  connected: 104
api_specs:
- filename: discord-interactions-api-openapi.yml
  format: yaml
  label: Discord Interactions API
  slug: discord-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-interactions-api-openapi.yml
- filename: discord-webhook-events-api-openapi.yml
  format: yaml
  label: Discord Webhook Events API
  slug: discord-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-webhook-events-api-openapi.yml
- filename: discord-applications-api-openapi.yml
  format: yaml
  label: Discord Applications API
  slug: discord-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-applications-api-openapi.yml
- filename: discord-channels-api-openapi.yml
  format: yaml
  label: Discord Channels API
  slug: discord-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-channels-api-openapi.yml
- filename: discord-gateway-api-openapi.yml
  format: yaml
  label: Discord Gateway API
  slug: discord-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-gateway-api-openapi.yml
- filename: discord-guilds-api-openapi.yml
  format: yaml
  label: Discord Guilds API
  slug: discord-guilds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-guilds-api-openapi.yml
- filename: discord-invites-api-openapi.yml
  format: yaml
  label: Discord Invites API
  slug: discord-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-invites-api-openapi.yml
- filename: discord-stage-instances-api-openapi.yml
  format: yaml
  label: Discord Stage Instances API
  slug: discord-stage-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-stage-instances-api-openapi.yml
- filename: discord-sticker-packs-api-openapi.yml
  format: yaml
  label: Discord Sticker Packs API
  slug: discord-sticker-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-sticker-packs-api-openapi.yml
- filename: discord-stickers-api-openapi.yml
  format: yaml
  label: Discord Stickers API
  slug: discord-stickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-stickers-api-openapi.yml
- filename: discord-users-api-openapi.yml
  format: yaml
  label: Discord Users API
  slug: discord-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-users-api-openapi.yml
- filename: discord-voice-api-openapi.yml
  format: yaml
  label: Discord Voice API
  slug: discord-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-voice-api-openapi.yml
- filename: discord-webhooks-api-openapi.yml
  format: yaml
  label: Discord Webhooks API
  slug: discord-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-webhooks-api-openapi.yml
- filename: discord-oauth2-api-openapi.yml
  format: yaml
  label: Discord Oauth2 API
  slug: discord-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-oauth2-api-openapi.yml
- filename: discord-lobbies-api-openapi.yml
  format: yaml
  label: Discord Lobbies API
  slug: discord-lobbies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-lobbies-api-openapi.yml
- filename: discord-partner-sdk-api-openapi.yml
  format: yaml
  label: Discord Partner Sdk API
  slug: discord-partner-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-partner-sdk-api-openapi.yml
- filename: discord-skus-api-openapi.yml
  format: yaml
  label: Discord Skus API
  slug: discord-skus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-skus-api-openapi.yml
- filename: discord-soundboard-default-sounds-api-openapi.yml
  format: yaml
  label: Discord Soundboard Default Sounds API
  slug: discord-soundboard-default-sounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-soundboard-default-sounds-api-openapi.yml
consequence_counts:
  physical: 1
  read: 104
  safety-critical: 2
  write: 143
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Discord Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /invites/{code}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth2/token/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /channels/{channel_id}/send-soundboard-sound
operation_count: 250
overview: 'Discord exposes 250 API operations that an AI agent could call, of which 146 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 104 read, 143 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Discord
provider_slug: discord
slug: discord-agentic-access
source_filename: discord-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/discord-applications-api-openapi.yml, openapi/discord-channels-api-openapi.yml,\n  openapi/discord-gateway-api-openapi.yml, openapi/discord-guilds-api-openapi.yml, openapi/discord-interactions-api-openapi.yml,\n  openapi/discord-invites-api-openapi.yml, openapi/discord-lobbies-api-openapi.yml, openapi/discord-oauth2-api-openapi.yml,\n  openapi/discord-partner-sdk-api-openapi.yml, openapi/discord-skus-api-openapi.yml, openapi/discord-soundboard-default-sounds-api-openapi.yml,\n  openapi/discord-stage-instances-api-openapi.yml, openapi/discord-sticker-packs-api-openapi.yml,\n  openapi/discord-stickers-api-openapi.yml, openapi/discord-users-api-openapi.yml, openapi/discord-voice-api-openapi.yml,\n  openapi/discord-webhook-events-api-openapi.yml, openapi/discord-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point\
  \ for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 250\n  by_action_class:\n    connected: 104\n    acting: 146\n  by_consequence:\n    read: 104\n    write: 143\n    physical: 1\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /applications/@me\n  method: get\n  operationId: get_my_application\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/@me\n  method: patch\n  operationId: update_my_application\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}\n  method: get\n  operationId:\
  \ get_application\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}\n  method: patch\n  operationId: update_application\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/activity-instances/{instance_id}\n  method: get\n  operationId: applications_get_activity_instance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}/attachment\n  method: post\n  operationId: upload_application_attachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - activities.invites.write\n    - activities.read\n    - activities.write\n    - applications.builds.read\n    - applications.builds.upload\n    - applications.commands\n    - applications.commands.permissions.update\n    - applications.commands.update\n    - applications.entitlements\n    - applications.store.update\n    - bot\n    - connections\n    - dm_channels.read\n    - email\n    - gdm.join\n    - guilds\n    - guilds.join\n    - guilds.members.read\n    - identify\n    - messages.read\n    - openid\n    - relationships.read\n    - role_connections.write\n    - rpc\n    - rpc.activities.write\n    - rpc.notifications.read\n    - rpc.screenshare.read\n    - rpc.screenshare.write\n    - rpc.video.read\n    - rpc.video.write\n    - rpc.voice.read\n    - rpc.voice.write\n    - voice\n    - webhook.incoming\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /applications/{application_id}/commands\n  method: get\n  operationId: list_application_commands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - applications.commands.update\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}/commands\n  method: put\n  operationId: bulk_set_application_commands\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - applications.commands.update\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/commands\n  method: post\n  operationId: create_application_command\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - applications.commands.update\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/commands/{command_id}\n  method: get\n  operationId: get_application_command\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - applications.commands.update\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}/commands/{command_id}\n  method: delete\n  operationId: delete_application_command\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - applications.commands.update\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/commands/{command_id}\n\
  \  method: patch\n  operationId: update_application_command\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - applications.commands.update\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/emojis\n  method: get\n  operationId: list_application_emojis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}/emojis\n  method: post\n  operationId: create_application_emoji\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /applications/{application_id}/emojis/{emoji_id}\n  method: get\n  operationId: get_application_emoji\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}/emojis/{emoji_id}\n  method: delete\n  operationId: delete_application_emoji\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/emojis/{emoji_id}\n  method: patch\n  operationId: update_application_emoji\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/entitlements\n  method: get\n  operationId: get_entitlements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - applications.entitlements\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}/entitlements\n  method: post\n  operationId: create_entitlement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/entitlements/{entitlement_id}\n  method: get\n  operationId: get_entitlement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - applications.entitlements\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}/entitlements/{entitlement_id}\n  method: delete\n  operationId: delete_entitlement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - applications.entitlements\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/entitlements/{entitlement_id}/consume\n  method: post\n  operationId: consume_entitlement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - applications.entitlements\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/guilds/{guild_id}/commands\n\
  \  method: get\n  operationId: list_guild_application_commands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - applications.commands.update\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}/guilds/{guild_id}/commands\n  method: put\n  operationId: bulk_set_guild_application_commands\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - applications.commands.update\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/guilds/{guild_id}/commands\n  method: post\n  operationId: create_guild_application_command\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - applications.commands.update\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/guilds/{guild_id}/commands/permissions\n  method: get\n  operationId: list_guild_application_command_permissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - applications.commands.permissions.update\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}/guilds/{guild_id}/commands/{command_id}\n  method: get\n  operationId: get_guild_application_command\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - applications.commands.update\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}/guilds/{guild_id}/commands/{command_id}\n  method: delete\n  operationId: delete_guild_application_command\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - applications.commands.update\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/guilds/{guild_id}/commands/{command_id}\n  method: patch\n  operationId: update_guild_application_command\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - applications.commands.update\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/guilds/{guild_id}/commands/{command_id}/permissions\n  method: get\n  operationId: get_guild_application_command_permissions\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - applications.commands.permissions.update\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}/guilds/{guild_id}/commands/{command_id}/permissions\n  method: put\n  operationId: set_guild_application_command_permissions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - applications.commands.permissions.update\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/role-connections/metadata\n  method: get\n  operationId: get_application_role_connections_metadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}/role-connections/metadata\n\
  \  method: put\n  operationId: update_application_role_connections_metadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}\n  method: get\n  operationId: get_channel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channel_id}\n  method: delete\n  operationId: delete_channel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}\n  method: patch\n  operationId: update_channel\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/followers\n  method: post\n  operationId: follow_channel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/invites\n  method: get\n  operationId: list_channel_invites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channel_id}/invites\n  method: post\n  operationId: create_channel_invite\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/messages\n  method: get\n  operationId: list_messages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channel_id}/messages\n  method: post\n  operationId: create_message\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/messages/bulk-delete\n  method: post\n  operationId: bulk_delete_messages\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/messages/pins\n  method: get\n  operationId: list_pins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channel_id}/messages/pins/{message_id}\n  method: put\n  operationId: create_pin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/messages/pins/{message_id}\n  method: delete\n  operationId: delete_pin\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/messages/{message_id}\n  method: get\n  operationId: get_message\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channel_id}/messages/{message_id}\n  method: delete\n  operationId: delete_message\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/messages/{message_id}\n  method: patch\n  operationId: update_message\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/messages/{message_id}/crosspost\n  method: post\n  operationId: crosspost_message\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/messages/{message_id}/reactions\n  method: delete\n  operationId: delete_all_message_reactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /channels/{channel_id}/messages/{message_id}/reactions/{emoji_name}\n  method: get\n  operationId: list_message_reactions_by_emoji\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channel_id}/messages/{message_id}/reactions/{emoji_name}\n  method: delete\n  operationId: delete_all_message_reactions_by_emoji\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/messages/{message_id}/reactions/{emoji_name}/@me\n  method: put\n  operationId: add_my_message_reaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/messages/{message_id}/reactions/{emoji_name}/@me\n  method: delete\n  operationId: delete_my_message_reaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/messages/{message_id}/reactions/{emoji_name}/{user_id}\n  method: delete\n  operationId: delete_user_message_reaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/messages/{message_id}/threads\n\
  \  method: post\n  operationId: create_thread_from_message\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/permissions/{overwrite_id}\n  method: put\n  operationId: set_channel_permission_overwrite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/permissions/{overwrite_id}\n  method: delete\n  operationId: delete_channel_permission_overwrite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/pins\n  method: get\n  operationId: deprecated_list_pins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channel_id}/pins/{message_id}\n  method: put\n  operationId: deprecated_create_pin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/pins/{message_id}\n  method: delete\n  operationId: deprecated_delete_pin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/polls/{message_id}/answers/{answer_id}\n  method: get\n  operationId: get_answer_voters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channel_id}/polls/{message_id}/expire\n  method: post\n  operationId: poll_expire\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/recipients/{user_id}\n  method: put\n  operationId: add_group_dm_user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/recipients/{user_id}\n  method: delete\n  operationId: delete_group_dm_user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/send-soundboard-sound\n  method: post\n  operationId: send_soundboard_sound\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/thread-members\n\
  \  method: get\n  operationId: list_thread_members\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channel_id}/thread-members/@me\n  method: put\n  operationId: join_thread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/thread-members/@me\n  method: delete\n  operationId: leave_thread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/thread-members/{user_id}\n\
  \  method: get\n  operationId: get_thread_member\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channel_id}/thread-members/{user_id}\n  method: put\n  operationId: add_thread_member\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/thread-members/{user_id}\n  method: delete\n  operationId: delete_thread_member\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/threads\n\
  \  method: post\n  operationId: create_thread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/threads/archived/private\n  method: get\n  operationId: list_private_archived_threads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channel_id}/threads/archived/public\n  method: get\n  operationId: list_public_archived_threads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channel_id}/threads/search\n  method: get\n  operationId: thread_search\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channel_id}/typing\n  method: post\n  operationId: trigger_typing_indicator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/users/@me/threads/archived/private\n  method: get\n  operationId: list_my_private_archived_threads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channel_id}/voice-status\n  method: put\n  operationId: update_voice_channel_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channel_id}/webhooks\n  method: get\n  operationId: list_channel_webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channel_id}/webhooks\n  method: post\n  operationId: create_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gateway\n  method: get\n  operationId: get_gateway\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gateway/bot\n  method: get\n  operationId: get_bot_gateway\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guilds/templates/{code}\n  method: get\n  operationId: get_guild_template\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guilds/{guild_id}\n  method: get\n  operationId: get_guild\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guilds/{guild_id}\n  method: patch\n  operationId: update_guild\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /guilds/{guild_id}/audit-logs\n  method: get\n  operationId: list_guild_audit_log_entries\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guilds/{guild_id}/auto-moderation/rules\n  method: get\n  operationId: list_auto_moderation_rules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guilds/{guild_id}/auto-moderation/rules\n  method: post\n  operationId: create_auto_moderation_rule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /guilds/{guild_id}/auto-moderation/rules/{rule_id}\n  method: get\n  operationId: get_auto_moderation_rule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /guilds/{guild_id}/auto-moderation/rules/{rule_id}\n  method: delete\n  operationId: delete_auto_moderation_rule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /guilds/{guild_id}/auto-moderation/rules/{rule_id}\n  method: patch\n  operationId: update_auto_moderation_rule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (82 KB total) ---\n# Full source: https://artifacts.apis.io/discord/agentic-access/discord-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/discord/agentic-access/discord-agentic-access.yml
summary_line: 250 operations · 146 acting · 2 human-in-the-loop
tags:
- Discord
- Chat
- Communications
- Gaming
- Messaging
- Social
- Video
- Voice
- Real-Time
---
