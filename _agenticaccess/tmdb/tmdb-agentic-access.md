---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 136
api_specs:
- filename: tmdb-account-api-openapi.yml
  format: yaml
  label: The Movie Database Account API
  slug: tmdb-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-account-api-openapi.yml
- filename: tmdb-authentication-api-openapi.yml
  format: yaml
  label: The Movie Database Authentication API
  slug: tmdb-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-authentication-api-openapi.yml
- filename: tmdb-certification-api-openapi.yml
  format: yaml
  label: The Movie Database Certification API
  slug: tmdb-certification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-certification-api-openapi.yml
- filename: tmdb-collection-api-openapi.yml
  format: yaml
  label: The Movie Database Collection API
  slug: tmdb-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-collection-api-openapi.yml
- filename: tmdb-company-api-openapi.yml
  format: yaml
  label: The Movie Database Company API
  slug: tmdb-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-company-api-openapi.yml
- filename: tmdb-configuration-api-openapi.yml
  format: yaml
  label: The Movie Database Configuration API
  slug: tmdb-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-configuration-api-openapi.yml
- filename: tmdb-credit-api-openapi.yml
  format: yaml
  label: The Movie Database Credit API
  slug: tmdb-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-credit-api-openapi.yml
- filename: tmdb-discover-api-openapi.yml
  format: yaml
  label: The Movie Database Discover API
  slug: tmdb-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-discover-api-openapi.yml
- filename: tmdb-find-api-openapi.yml
  format: yaml
  label: The Movie Database Find API
  slug: tmdb-find-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-find-api-openapi.yml
- filename: tmdb-genre-api-openapi.yml
  format: yaml
  label: The Movie Database Genre API
  slug: tmdb-genre-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-genre-api-openapi.yml
- filename: tmdb-guest-session-api-openapi.yml
  format: yaml
  label: The Movie Database Guest Session API
  slug: tmdb-guest-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-guest-session-api-openapi.yml
- filename: tmdb-keyword-api-openapi.yml
  format: yaml
  label: The Movie Database Keyword API
  slug: tmdb-keyword-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-keyword-api-openapi.yml
- filename: tmdb-list-api-openapi.yml
  format: yaml
  label: The Movie Database List API
  slug: tmdb-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-list-api-openapi.yml
- filename: tmdb-movie-api-openapi.yml
  format: yaml
  label: The Movie Database Movie API
  slug: tmdb-movie-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-movie-api-openapi.yml
- filename: tmdb-network-api-openapi.yml
  format: yaml
  label: The Movie Database Network API
  slug: tmdb-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-network-api-openapi.yml
- filename: tmdb-person-api-openapi.yml
  format: yaml
  label: The Movie Database Person API
  slug: tmdb-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-person-api-openapi.yml
- filename: tmdb-review-api-openapi.yml
  format: yaml
  label: The Movie Database Review API
  slug: tmdb-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-review-api-openapi.yml
- filename: tmdb-search-api-openapi.yml
  format: yaml
  label: The Movie Database Search API
  slug: tmdb-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-search-api-openapi.yml
- filename: tmdb-trending-api-openapi.yml
  format: yaml
  label: The Movie Database Trending API
  slug: tmdb-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-trending-api-openapi.yml
- filename: tmdb-tv-api-openapi.yml
  format: yaml
  label: The Movie Database Tv API
  slug: tmdb-tv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-tv-api-openapi.yml
- filename: tmdb-watch-api-openapi.yml
  format: yaml
  label: The Movie Database Watch API
  slug: tmdb-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-watch-api-openapi.yml
consequence_counts:
  read: 136
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: The Movie Database (TMDB) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 152
overview: 'The Movie Database (TMDB) exposes 152 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 136 read and 16 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The Movie Database (TMDB)
provider_slug: tmdb
slug: tmdb-agentic-access
source_filename: tmdb-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: generated\nsource: openapi/tmdb-account-api-openapi.yml, openapi/tmdb-authentication-api-openapi.yml, openapi/tmdb-certification-api-openapi.yml,\n  openapi/tmdb-collection-api-openapi.yml, openapi/tmdb-company-api-openapi.yml, openapi/tmdb-configuration-api-openapi.yml,\n  openapi/tmdb-credit-api-openapi.yml, openapi/tmdb-discover-api-openapi.yml, openapi/tmdb-find-api-openapi.yml,\n  openapi/tmdb-genre-api-openapi.yml, openapi/tmdb-guest-session-api-openapi.yml, openapi/tmdb-keyword-api-openapi.yml,\n  openapi/tmdb-list-api-openapi.yml, openapi/tmdb-movie-api-openapi.yml, openapi/tmdb-network-api-openapi.yml,\n  openapi/tmdb-person-api-openapi.yml, openapi/tmdb-review-api-openapi.yml, openapi/tmdb-search-api-openapi.yml,\n  openapi/tmdb-trending-api-openapi.yml, openapi/tmdb-tv-api-openapi.yml, openapi/tmdb-watch-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A\
  \ governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 152\n  by_action_class:\n    connected: 136\n    acting: 16\n  by_consequence:\n    read: 136\n    write: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /3/account/{account_id}\n  method: get\n  operationId: account-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/account/{account_id}/favorite\n  method: post\n  operationId: account-add-favorite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/account/{account_id}/watchlist\n  method: post\n  operationId:\
  \ account-add-to-watchlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/account/{account_id}/favorite/movies\n  method: get\n  operationId: account-get-favorites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/account/{account_id}/favorite/tv\n  method: get\n  operationId: account-favorite-tv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/account/{account_id}/lists\n  method: get\n  operationId: account-lists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /3/account/{account_id}/rated/movies\n  method: get\n  operationId: account-rated-movies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/account/{account_id}/rated/tv\n  method: get\n  operationId: account-rated-tv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/account/{account_id}/rated/tv/episodes\n  method: get\n  operationId: account-rated-tv-episodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/account/{account_id}/watchlist/movies\n  method: get\n  operationId: account-watchlist-movies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /3/account/{account_id}/watchlist/tv\n  method: get\n  operationId: account-watchlist-tv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/authentication\n  method: get\n  operationId: authentication-validate-key\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/authentication/guest_session/new\n  method: get\n  operationId: authentication-create-guest-session\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/authentication/token/new\n  method: get\n  operationId: authentication-create-request-token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /3/authentication/session/new\n  method: post\n  operationId: authentication-create-session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/authentication/session/convert/4\n  method: post\n  operationId: authentication-create-session-from-v4-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/authentication/token/validate_with_login\n  method: post\n  operationId: authentication-create-session-from-login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/authentication/session\n  method: delete\n  operationId: authentication-delete-session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/certification/movie/list\n  method: get\n  operationId: certification-movie-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/certification/tv/list\n  method: get\n  operationId: certifications-tv-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /3/collection/{collection_id}\n  method: get\n  operationId: collection-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/collection/{collection_id}/images\n  method: get\n  operationId: collection-images\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/collection/{collection_id}/translations\n  method: get\n  operationId: collection-translations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/company/{company_id}\n  method: get\n  operationId: company-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/company/{company_id}/alternative_names\n\
  \  method: get\n  operationId: company-alternative-names\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/company/{company_id}/images\n  method: get\n  operationId: company-images\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/configuration\n  method: get\n  operationId: configuration-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/configuration/countries\n  method: get\n  operationId: configuration-countries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/configuration/jobs\n  method: get\n  operationId: configuration-jobs\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/configuration/languages\n  method: get\n  operationId: configuration-languages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/configuration/primary_translations\n  method: get\n  operationId: configuration-primary-translations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/configuration/timezones\n  method: get\n  operationId: configuration-timezones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/credit/{credit_id}\n  method: get\n  operationId: credit-details\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/discover/movie\n  method: get\n  operationId: discover-movie\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/discover/tv\n  method: get\n  operationId: discover-tv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/find/{external_id}\n  method: get\n  operationId: find-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/genre/movie/list\n  method: get\n  operationId: genre-movie-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/genre/tv/list\n  method: get\n  operationId:\
  \ genre-tv-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/guest_session/{guest_session_id}/rated/movies\n  method: get\n  operationId: guest-session-rated-movies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/guest_session/{guest_session_id}/rated/tv\n  method: get\n  operationId: guest-session-rated-tv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/guest_session/{guest_session_id}/rated/tv/episodes\n  method: get\n  operationId: guest-session-rated-tv-episodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/keyword/{keyword_id}\n  method: get\n\
  \  operationId: keyword-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/keyword/{keyword_id}/movies\n  method: get\n  operationId: keyword-movies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/list/{list_id}/add_item\n  method: post\n  operationId: list-add-movie\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/list/{list_id}/item_status\n  method: get\n  operationId: list-check-item-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /3/list/{list_id}/clear\n  method: post\n  operationId: list-clear\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/list\n  method: post\n  operationId: list-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/list/{list_id}\n  method: delete\n  operationId: list-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/list/{list_id}\n  method: get\n  operationId: list-details\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/list/{list_id}/remove_item\n  method: post\n  operationId: list-remove-movie\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/movie/changes\n  method: get\n  operationId: changes-movie-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/now_playing\n  method: get\n  operationId: movie-now-playing-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/popular\n  method: get\n  operationId:\
  \ movie-popular-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/top_rated\n  method: get\n  operationId: movie-top-rated-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/upcoming\n  method: get\n  operationId: movie-upcoming-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/{movie_id}\n  method: get\n  operationId: movie-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/{movie_id}/account_states\n  method: get\n  operationId: movie-account-states\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/{movie_id}/alternative_titles\n  method: get\n  operationId: movie-alternative-titles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/{movie_id}/changes\n  method: get\n  operationId: movie-changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/{movie_id}/credits\n  method: get\n  operationId: movie-credits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/{movie_id}/external_ids\n  method: get\n  operationId: movie-external-ids\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /3/movie/{movie_id}/images\n  method: get\n  operationId: movie-images\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/{movie_id}/keywords\n  method: get\n  operationId: movie-keywords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/latest\n  method: get\n  operationId: movie-latest-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/{movie_id}/lists\n  method: get\n  operationId: movie-lists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/{movie_id}/recommendations\n  method: get\n  operationId: movie-recommendations\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/{movie_id}/release_dates\n  method: get\n  operationId: movie-release-dates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/{movie_id}/reviews\n  method: get\n  operationId: movie-reviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/{movie_id}/similar\n  method: get\n  operationId: movie-similar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/{movie_id}/translations\n  method: get\n  operationId: movie-translations\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/{movie_id}/videos\n  method: get\n  operationId: movie-videos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/{movie_id}/watch/providers\n  method: get\n  operationId: movie-watch-providers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/movie/{movie_id}/rating\n  method: post\n  operationId: movie-add-rating\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/movie/{movie_id}/rating\n  method: delete\n  operationId: movie-delete-rating\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/network/{network_id}\n  method: get\n  operationId: network-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/network/{network_id}/alternative_names\n  method: get\n  operationId: details-copy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/network/{network_id}/images\n  method: get\n  operationId: alternative-names-copy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/person/changes\n\
  \  method: get\n  operationId: changes-people-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/person/popular\n  method: get\n  operationId: person-popular-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/person/{person_id}\n  method: get\n  operationId: person-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/person/{person_id}/changes\n  method: get\n  operationId: person-changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/person/{person_id}/combined_credits\n  method: get\n  operationId: person-combined-credits\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/person/{person_id}/external_ids\n  method: get\n  operationId: person-external-ids\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/person/{person_id}/images\n  method: get\n  operationId: person-images\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/person/latest\n  method: get\n  operationId: person-latest-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/person/{person_id}/movie_credits\n  method: get\n  operationId: person-movie-credits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/person/{person_id}/tv_credits\n  method: get\n  operationId: person-tv-credits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/person/{person_id}/tagged_images\n  method: get\n  operationId: person-tagged-images\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/person/{person_id}/translations\n  method: get\n  operationId: translations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/review/{review_id}\n  method: get\n  operationId: review-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/search/collection\n\
  \  method: get\n  operationId: search-collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/search/company\n  method: get\n  operationId: search-company\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/search/keyword\n  method: get\n  operationId: search-keyword\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/search/movie\n  method: get\n  operationId: search-movie\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/search/multi\n  method: get\n  operationId: search-multi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/search/person\n  method: get\n  operationId: search-person\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/search/tv\n  method: get\n  operationId: search-tv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/trending/all/{time_window}\n  method: get\n  operationId: trending-all\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/trending/movie/{time_window}\n  method: get\n  operationId: trending-movies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/trending/person/{time_window}\n  method:\
  \ get\n  operationId: trending-people\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/trending/tv/{time_window}\n  method: get\n  operationId: trending-tv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/changes\n  method: get\n  operationId: changes-tv-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/airing_today\n  method: get\n  operationId: tv-series-airing-today-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/on_the_air\n  method: get\n  operationId: tv-series-on-the-air-list\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/popular\n  method: get\n  operationId: tv-series-popular-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/top_rated\n  method: get\n  operationId: tv-series-top-rated-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}\n  method: get\n  operationId: tv-series-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/account_states\n  method: get\n  operationId: tv-series-account-states\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /3/tv/{series_id}/aggregate_credits\n  method: get\n  operationId: tv-series-aggregate-credits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/alternative_titles\n  method: get\n  operationId: tv-series-alternative-titles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/changes\n  method: get\n  operationId: tv-series-changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/content_ratings\n  method: get\n  operationId: tv-series-content-ratings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/credits\n\
  \  method: get\n  operationId: tv-series-credits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/episode_groups\n  method: get\n  operationId: tv-series-episode-groups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/external_ids\n  method: get\n  operationId: tv-series-external-ids\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/images\n  method: get\n  operationId: tv-series-images\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/keywords\n  method: get\n  operationId: tv-series-keywords\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/latest\n  method: get\n  operationId: tv-series-latest-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/lists\n  method: get\n  operationId: lists-copy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/recommendations\n  method: get\n  operationId: tv-series-recommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/reviews\n  method: get\n  operationId: tv-series-reviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/screened_theatrically\n  method: get\n  operationId: tv-series-screened-theatrically\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/similar\n  method: get\n  operationId: tv-series-similar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/translations\n  method: get\n  operationId: tv-series-translations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/videos\n  method: get\n  operationId: tv-series-videos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /3/tv/{series_id}/watch/providers\n  method: get\n  operationId: tv-series-watch-providers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/rating\n  method: post\n  operationId: tv-series-add-rating\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/tv/{series_id}/rating\n  method: delete\n  operationId: tv-series-delete-rating\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /3/tv/{series_id}/season/{season_number}\n\
  \  method: get\n  operationId: tv-season-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/season/{season_number}/account_states\n  method: get\n  operationId: tv-season-account-states\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/{series_id}/season/{season_number}/aggregate_credits\n  method: get\n  operationId: tv-season-aggregate-credits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /3/tv/season/{season_id}/changes\n  method: get\n  operationId: tv-season-changes-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at\
  \ 32 KB (37 KB total) ---\n# Full source: https://artifacts.apis.io/tmdb/agentic-access/tmdb-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/tmdb/agentic-access/tmdb-agentic-access.yml
summary_line: 152 operations · 16 acting
tags:
- Catalog
- Discovery
- Entertainment
- Image
- Media
- Metadata
- Movies
- People
- Recommendations
- Reviews
- Search
- Streaming
- Trending
- TV
- Video
- Watch Providers
---
