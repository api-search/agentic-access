---
acting_count: 39
action_class_counts:
  acting: 39
  connected: 26
api_specs:
- filename: aichili-ai-account-api-openapi.yml
  format: yaml
  label: AI Chili Account API
  slug: aichili-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-account-api-openapi.yml
- filename: aichili-ai-agent-api-openapi.yml
  format: yaml
  label: AI Chili Agent API
  slug: aichili-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-agent-api-openapi.yml
- filename: aichili-ai-assets-api-openapi.yml
  format: yaml
  label: AI Chili Assets API
  slug: aichili-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-assets-api-openapi.yml
- filename: aichili-ai-audio-api-openapi.yml
  format: yaml
  label: AI Chili Audio API
  slug: aichili-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-audio-api-openapi.yml
- filename: aichili-ai-llm-api-openapi.yml
  format: yaml
  label: AI Chili Llm API
  slug: aichili-ai-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-llm-api-openapi.yml
- filename: aichili-ai-router-jobs-api-openapi.yml
  format: yaml
  label: AI Chili Router Jobs API
  slug: aichili-ai-router-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-router-jobs-api-openapi.yml
- filename: aichili-ai-token-gateway-api-openapi.yml
  format: yaml
  label: AI Chili Token Gateway API
  slug: aichili-ai-token-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-token-gateway-api-openapi.yml
- filename: aichili-ai-uploads-api-openapi.yml
  format: yaml
  label: AI Chili Uploads API
  slug: aichili-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-uploads-api-openapi.yml
- filename: aichili-ai-credits-api-openapi.yml
  format: yaml
  label: AI Chili Credits API
  slug: aichili-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-credits-api-openapi.yml
- filename: aichili-ai-generations-api-openapi.yml
  format: yaml
  label: AI Chili Generations API
  slug: aichili-ai-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-generations-api-openapi.yml
- filename: aichili-ai-registry-api-openapi.yml
  format: yaml
  label: AI Chili Registry API
  slug: aichili-ai-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aichili-ai/openapi/aichili-ai-registry-api-openapi.yml
consequence_counts:
  physical: 1
  read: 26
  safety-critical: 2
  write: 36
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: AI Chili Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/me/api-key
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/me/api-key/rotate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/generations/{job_id}/cancel
operation_count: 65
overview: 'AI Chili exposes 65 API operations that an AI agent could call, of which 39 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read, 36 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AI Chili
provider_slug: aichili-ai
slug: aichili-ai-agentic-access
source_filename: aichili-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/aichili-ai-openapi.yml, openapi/aichili-ai-platform-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 65\n  by_action_class:\n    connected: 26\n    acting: 39\n  by_consequence:\n    read: 26\n    write: 36\n    physical: 1\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /registry\n  method: get\n  operationId: listVideoModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits\n  method: get\n  operationId: getCreditBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /generations/plan\n  method: post\n  operationId: planVideoGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generations\n  method: post\n  operationId: createVideoGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generations/{jobId}\n  method: get\n  operationId: getVideoGeneration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/registry\n  method:\
  \ get\n  operationId: get_registry_v1_registry_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generations/plan\n  method: post\n  operationId: plan_generation_v1_generations_plan_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations\n  method: post\n  operationId: create_generation_v1_generations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations\n  method: get\n  operationId:\
  \ list_generations_v1_generations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generations/{job_id}\n  method: get\n  operationId: get_generation_v1_generations__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generations/{job_id}/cancel\n  method: post\n  operationId: cancel_generation_v1_generations__job_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credits\n  method: get\n  operationId: get_credits_v1_credits_get\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credits/ledger\n  method: get\n  operationId: list_ledger_v1_credits_ledger_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/uploads/presign\n  method: post\n  operationId: presign_upload_v1_uploads_presign_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{asset_id}/parts\n  method: post\n  operationId: sign_parts_v1_uploads__asset_id__parts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{asset_id}/complete\n  method: post\n  operationId: complete_upload_v1_uploads__asset_id__complete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets\n  method: get\n  operationId: list_assets_v1_assets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets/{asset_id}\n  method: delete\n  operationId: delete_asset_v1_assets__asset_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audio/speech\n  method: post\n  operationId: create_audio_speech_v1_audio_speech_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audio/transcriptions\n  method: post\n  operationId: create_audio_transcription_v1_audio_transcriptions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audio/voices/clone\n  method: post\n  operationId: create_audio_voice_clone_v1_audio_voices_clone_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audio/voices/{voice_id}\n  method: delete\n  operationId: delete_audio_voice_v1_audio_voices__voice_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/llm/models\n  method: get\n  operationId: get_llm_models_v1_llm_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/llm/chat/completions\n  method: post\n  operationId: create_chat_completion_v1_llm_chat_completions_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: list_token_models_v1_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages/count_tokens\n  method: post\n  operationId: count_messages_tokens_v1_messages_count_tokens_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages\n  method: post\n  operationId: create_anthropic_message_v1_messages_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/completions\n  method: post\n  operationId: create_openai_chat_completion_v1_chat_completions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/responses\n  method: post\n  operationId: create_openai_response_v1_responses_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/images/generations\n  method: post\n  operationId: create_openai_image_generation_v1_images_generations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/voice/speech\n  method: post\n  operationId: create_gateway_voice_speech_v1_voice_speech_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/videos/generations\n  method: post\n  operationId: create_gateway_video_generation_v1_videos_generations_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/videos/{video_id}\n  method: get\n  operationId: get_gateway_video_generation_v1_videos__video_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/music/generations\n  method: post\n  operationId: create_gateway_music_generation_v1_music_generations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/music/generations/{music_id}\n  method: get\n  operationId: get_gateway_music_generation_v1_music_generations__music_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generation\n  method: get\n  operationId: get_token_generation_by_query_v1_generation_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generation/{generation_id}\n  method: get\n  operationId: get_token_generation_by_path_v1_generation__generation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: get_me_v1_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/age-confirmation\n  method: post\n  operationId: confirm_age_v1_me_age_confirmation_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/route-priority\n  method: put\n  operationId: set_route_priority_v1_me_route_priority_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/stack-mode\n  method: patch\n  operationId: set_stack_mode_v1_me_stack_mode_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/me/referral\n  method: get\n  operationId: get_referral_v1_me_referral_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/referral/claim\n  method: post\n  operationId: claim_referral_v1_me_referral_claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/api-key\n  method: get\n  operationId: get_api_key_v1_me_api_key_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/api-key\n  method: delete\n  operationId: revoke_api_key_v1_me_api_key_delete\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/me/api-key/rotate\n  method: post\n  operationId: rotate_api_key_v1_me_api_key_rotate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/me/token-usage.csv\n  method: get\n  operationId: get_token_usage_csv_v1_me_token_usage_csv_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/sessions\n  method: post\n  operationId:\
  \ create_agent_session_v1_agent_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/sessions\n  method: get\n  operationId: list_agent_sessions_v1_agent_sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/sessions/{session_id}\n  method: get\n  operationId: get_agent_session_v1_agent_sessions__session_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/sessions/{session_id}\n  method: delete\n  operationId: delete_agent_session_v1_agent_sessions__session_id__delete\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/sessions/{session_id}/messages\n  method: post\n  operationId: post_agent_message_v1_agent_sessions__session_id__messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/sessions/{session_id}/approvals\n  method: post\n  operationId: post_agent_approval_v1_agent_sessions__session_id__approvals_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/sessions/{session_id}/voices\n  method: get\n  operationId: list_agent_voices_v1_agent_sessions__session_id__voices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/sessions/{session_id}/voices\n  method: post\n  operationId: change_agent_voice_v1_agent_sessions__session_id__voices_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/sessions/{session_id}/voices/sample\n  method: get\n  operationId: get_agent_voice_sample_v1_agent_sessions__session_id__voices_sample_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/sessions/{session_id}/route-priority\n  method: put\n  operationId: choose_agent_film_priority_v1_agent_sessions__session_id__route_priority_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/sessions/{session_id}/stack-mode\n  method: put\n  operationId: choose_agent_stack_mode_v1_agent_sessions__session_id__stack_mode_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/sessions/{session_id}/cancel\n\
  \  method: post\n  operationId: cancel_agent_session_v1_agent_sessions__session_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/router/picks\n  method: post\n  operationId: create_picks_v1_router_picks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/router/jobs\n  method: post\n  operationId: create_job_v1_router_jobs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/router/jobs/{job_id}\n  method: get\n  operationId: get_job_v1_router_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/router/jobs/{job_id}/cancel\n  method: post\n  operationId: cancel_job_v1_router_jobs__job_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/router/jobs/{job_id}/result\n  method: get\n  operationId: get_result_v1_router_jobs__job_id__result_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/router/jobs/{job_id}/events\n  method: get\n  operationId: stream_job_v1_router_jobs__job_id__events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/aichili-ai/agentic-access/aichili-ai-agentic-access.yml
summary_line: 65 operations · 39 acting · 2 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Video Generation
- Generative AI
- Talking Avatars
- MCP
- Media
---
