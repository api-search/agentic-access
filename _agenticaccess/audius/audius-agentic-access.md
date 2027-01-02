---
acting_count: 52
action_class_counts:
  acting: 52
  connected: 155
api_specs:
- filename: audius-cid-data-api-openapi.yml
  format: yaml
  label: Audius Cid Data API
  slug: audius-cid-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-cid-data-api-openapi.yml
- filename: audius-coins-api-openapi.yml
  format: yaml
  label: Audius Coins API
  slug: audius-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-coins-api-openapi.yml
- filename: audius-comments-api-openapi.yml
  format: yaml
  label: Audius Comments API
  slug: audius-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-comments-api-openapi.yml
- filename: audius-dashboard-wallet-users-api-openapi.yml
  format: yaml
  label: Audius Dashboard Wallet Users API
  slug: audius-dashboard-wallet-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-dashboard-wallet-users-api-openapi.yml
- filename: audius-developer-apps-api-openapi.yml
  format: yaml
  label: Audius Developer Apps API
  slug: audius-developer-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-developer-apps-api-openapi.yml
- filename: audius-events-api-openapi.yml
  format: yaml
  label: Audius Events API
  slug: audius-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-events-api-openapi.yml
- filename: audius-explore-api-openapi.yml
  format: yaml
  label: Audius Explore API
  slug: audius-explore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-explore-api-openapi.yml
- filename: audius-notifications-api-openapi.yml
  format: yaml
  label: Audius Notifications API
  slug: audius-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-notifications-api-openapi.yml
- filename: audius-playlists-api-openapi.yml
  format: yaml
  label: Audius Playlists API
  slug: audius-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-playlists-api-openapi.yml
- filename: audius-prizes-api-openapi.yml
  format: yaml
  label: Audius Prizes API
  slug: audius-prizes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-prizes-api-openapi.yml
- filename: audius-reactions-api-openapi.yml
  format: yaml
  label: Audius Reactions API
  slug: audius-reactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-reactions-api-openapi.yml
- filename: audius-resolve-api-openapi.yml
  format: yaml
  label: Audius Resolve API
  slug: audius-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-resolve-api-openapi.yml
- filename: audius-rewards-api-openapi.yml
  format: yaml
  label: Audius Rewards API
  slug: audius-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-rewards-api-openapi.yml
- filename: audius-search-api-openapi.yml
  format: yaml
  label: Audius Search API
  slug: audius-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-search-api-openapi.yml
- filename: audius-tips-api-openapi.yml
  format: yaml
  label: Audius Tips API
  slug: audius-tips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-tips-api-openapi.yml
- filename: audius-transactions-api-openapi.yml
  format: yaml
  label: Audius Transactions API
  slug: audius-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-transactions-api-openapi.yml
- filename: audius-users-api-openapi.yml
  format: yaml
  label: Audius Users API
  slug: audius-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-users-api-openapi.yml
- filename: audius-wallet-api-openapi.yml
  format: yaml
  label: Audius Wallet API
  slug: audius-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-wallet-api-openapi.yml
- filename: audius-challenges-api-openapi.yml
  format: yaml
  label: Audius Challenges API
  slug: audius-challenges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-challenges-api-openapi.yml
- filename: audius-fan-club-api-openapi.yml
  format: yaml
  label: Audius Fan Club API
  slug: audius-fan-club-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-fan-club-api-openapi.yml
- filename: audius-tracks-api-openapi.yml
  format: yaml
  label: Audius Tracks API
  slug: audius-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audius/openapi/audius-tracks-api-openapi.yml
consequence_counts:
  read: 155
  safety-critical: 1
  write: 51
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Audius Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /users/{id}/grants/{address}
operation_count: 207
overview: 'Audius exposes 207 API operations that an AI agent could call, of which 52 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 155 read, 51 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Audius
provider_slug: audius
slug: audius-agentic-access
source_filename: audius-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/audius-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 207\n  by_action_class:\n    connected: 155\n    acting: 52\n  by_consequence:\n    read: 155\n    write: 51\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /challenges/undisbursed\n  method: get\n  operationId: Get Undisbursed Challenges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /challenges/undisbursed/{user_id}\n  method: get\n  operationId: Get Undisbursed Challenges For User\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /comments/unclaimed_id\n  method: get\n  operationId: Get unclaimed comment ID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /comments\n  method: post\n  operationId: Create Comment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /comments/{comment_id}\n  method: get\n  operationId: Get Comment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /comments/{comment_id}\n  method: put\n  operationId: Update Comment\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /comments/{comment_id}\n  method: delete\n  operationId: Delete Comment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /comments/{comment_id}/react\n  method: post\n  operationId: React to Comment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /comments/{comment_id}/react\n  method: delete\n  operationId: Unreact to Comment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /comments/{comment_id}/pin\n  method: post\n  operationId: Pin Comment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /comments/{comment_id}/pin\n  method: delete\n  operationId: Unpin Comment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /comments/{comment_id}/report\n  method: post\n  operationId: Report Comment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /comments/{comment_id}/replies\n  method: get\n  operationId: Get Comment Replies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developer-apps\n  method: post\n  operationId: Create Developer App\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /developer-apps/{address}\n  method: get\n  operationId: Get Developer App\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developer-apps/{address}\n  method: delete\n  operationId: Delete Developer App\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /developer-apps/{address}\n  method: put\n  operationId: Update Developer App\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /developer-apps/{address}/register-api-key\n  method: post\n  operationId: Register Developer App API Key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /developer-apps/{address}/access-keys/deactivate\n  method: post\n  operationId: Deactivate Developer App Access Key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /developer-apps/{address}/access-keys\n\
  \  method: post\n  operationId: Create Developer App Access Key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard_wallet_users\n  method: get\n  operationId: Bulk get dashboard wallet users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: Get Bulk Events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/all\n  method: get\n  operationId: Get All Events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/entity\n  method: get\n  operationId: Get Entity Events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/unclaimed_id\n  method: get\n  operationId: Get unclaimed event ID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /explore/best-selling\n  method: get\n  operationId: Get Best Selling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playlists\n  method: get\n  operationId: Get Bulk Playlists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /playlists\n  method: post\n  operationId: Create Playlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /playlists/search\n  method: get\n  operationId: Search Playlists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playlists/trending\n  method: get\n  operationId: Get Trending Playlists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playlists/{playlist_id}\n  method: get\n  operationId: Get Playlist\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playlists/{playlist_id}\n  method: put\n  operationId: Update Playlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /playlists/{playlist_id}\n  method: delete\n  operationId: Delete Playlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /playlists/{playlist_id}/access-info\n  method: get\n  operationId: Get Playlist Access Info\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playlists/{playlist_id}/tracks\n  method: get\n  operationId: Get Playlist Tracks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playlists/{playlist_id}/favorites\n  method: post\n  operationId: Favorite Playlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /playlists/{playlist_id}/favorites\n  method: delete\n  operationId: Unfavorite Playlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /playlists/{playlist_id}/favorites\n  method: get\n  operationId: Get Users From Playlist Favorites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playlists/{playlist_id}/reposts\n  method: post\n  operationId: Repost Playlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /playlists/{playlist_id}/reposts\n  method: delete\n  operationId: Unrepost Playlist\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /playlists/{playlist_id}/reposts\n  method: get\n  operationId: Get Users From Playlist Reposts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playlists/{playlist_id}/shares\n  method: post\n  operationId: Share Playlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /resolve\n  method: get\n  operationId: Resolve\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tips\n  method: get\n  operationId: Get Tips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks\n  method: get\n  operationId: Get Bulk Tracks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks\n  method: post\n  operationId: Create Track\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tracks/download_counts\n  method: get\n  operationId:\
  \ Get Track Download Counts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/inspect\n  method: get\n  operationId: Inspect Tracks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/recent-premium\n  method: get\n  operationId: Get Recent Premium Tracks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/recommended\n  method: get\n  operationId: Get Recommended Tracks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/recommended/{version}\n  method: get\n  operationId: Get\
  \ Recommended Tracks With Version\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/feeling-lucky\n  method: get\n  operationId: Get Feeling Lucky Tracks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/recent-comments\n  method: get\n  operationId: Get Tracks With Recent Comments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/most-shared\n  method: get\n  operationId: Get Most Shared Tracks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/usdc-purchase\n\
  \  method: get\n  operationId: Get Trending USDC Purchase Tracks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/usdc-purchase/{version}\n  method: get\n  operationId: Get Trending USDC Purchase Tracks With Version\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/search\n  method: get\n  operationId: Search Tracks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/trending\n  method: get\n  operationId: Get Trending Tracks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/trending/winners\n\
  \  method: get\n  operationId: Get Trending Winners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/trending/{version}\n  method: get\n  operationId: Get Trending Tracks With Version\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/trending/ids\n  method: get\n  operationId: Get Trending Track IDs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/trending/ids/{version}\n  method: get\n  operationId: Get Trending Tracks IDs With Version\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/trending/underground\n\
  \  method: get\n  operationId: Get Underground Trending Tracks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/trending/underground/winners\n  method: get\n  operationId: Get Trending Underground Winners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/trending/underground/{version}\n  method: get\n  operationId: Get Underground Trending Tracks With Version\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}\n  method: get\n  operationId: Get Track\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}\n  method: put\n  operationId: Update Track\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tracks/{track_id}\n  method: delete\n  operationId: Delete Track\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tracks/{track_id}/download_count\n  method: get\n  operationId: Get Track Download Count\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n\
  \    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}/access-info\n  method: get\n  operationId: Get Track Access Info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}/comment_count\n  method: get\n  operationId: Get Track Comment Count\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}/comment_notification_setting\n  method: get\n  operationId: Get Track Comment Notification Setting\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}/comments\n  method: get\n  operationId: Get Track Comments\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}/favorites\n  method: get\n  operationId: Get Users From Favorites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}/favorites\n  method: post\n  operationId: Favorite Track\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tracks/{track_id}/favorites\n  method: delete\n  operationId: Unfavorite Track\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    -\
  \ write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tracks/{track_id}/remixes\n  method: get\n  operationId: Get Track Remixes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}/remixing\n  method: get\n  operationId: Get Track Remix Parents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}/reposts\n  method: get\n  operationId: Get Users From Reposts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}/reposts\n\
  \  method: post\n  operationId: Repost Track\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tracks/{track_id}/reposts\n  method: delete\n  operationId: Unrepost Track\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tracks/{track_id}/download\n  method: get\n  operationId: Download Track\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}/inspect\n\
  \  method: get\n  operationId: Inspect Track\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}/stems\n  method: get\n  operationId: Get Track Stems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}/shares\n  method: post\n  operationId: Share Track\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tracks/{track_id}/downloads\n  method: post\n  operationId: Record Track Download\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n \
  \   - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tracks/{track_id}/stream\n  method: get\n  operationId: Stream Track\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}/top_listeners\n  method: get\n  operationId: Get Track Top Listeners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: get\n  operationId: Get Bulk Users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: post\n  operationId: Create User\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/address\n  method: get\n  operationId: Get User IDs by Addresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/handle/{handle}\n  method: get\n  operationId: Get User by Handle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/handle/{handle}/tracks\n  method: get\n  operationId: Get Tracks by User Handle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /users/handle/{handle}/tracks/ai_attributed\n  method: get\n  operationId: Get AI Attributed Tracks by User Handle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/search\n  method: get\n  operationId: Search Users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/verify_token\n  method: get\n  operationId: Verify ID Token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}\n  method: get\n  operationId: Get User\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /users/{id}\n  method: put\n  operationId: Update User\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{id}/albums\n  method: get\n  operationId: Get Albums by User\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}/developer-apps\n  method: get\n  operationId: Get Developer Apps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}/authorized_apps\n  method: get\n  operationId: Get Authorized Apps\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grantees/{address}/users\n  method: get\n  operationId: Get Grantee Users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}/balance/history\n  method: get\n  operationId: Get User Balance History\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}/challenges\n  method: get\n  operationId: Get User Challenges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}/coins\n  method: get\n  operationId: Get User Coins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /users/{id}/coins/{mint}\n  method: get\n  operationId: Get User Coin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallet/{walletId}/coins\n  method: get\n  operationId: Get Wallet Coins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}/collectibles\n  method: get\n  operationId: Get User Collectibles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}/comments\n  method: get\n  operationId: Get User Comments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}/connected_wallets\n  method:\
  \ get\n  operationId: Get connected wallets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}/favorites\n  method: get\n  operationId: Get User Favorites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}/followers\n  method: get\n  operationId: Get Followers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}/follow\n  method: post\n  operationId: Follow User\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /users/{id}/follow\n  method: delete\n  operationId: Unfollow User\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{id}/grants\n  method: post\n  operationId: Create Grant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (54 KB total) ---\n# Full source: https://artifacts.apis.io/audius/agentic-access/audius-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/audius/agentic-access/audius-agentic-access.yml
summary_line: 207 operations · 52 acting · 1 human-in-the-loop
tags:
- Music
- Streaming
- Decentralized
- Web3
- Open Source
- Blockchain
- Audio
---
