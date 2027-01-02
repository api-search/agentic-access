---
acting_count: 59
action_class_counts:
  acting: 59
api_specs:
- filename: serpbase-dev-ajio-api-openapi.yml
  format: yaml
  label: SerpBase Ajio API
  slug: serpbase-dev-ajio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-ajio-api-openapi.yml
- filename: serpbase-dev-amazon-api-openapi.yml
  format: yaml
  label: SerpBase Amazon API
  slug: serpbase-dev-amazon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-amazon-api-openapi.yml
- filename: serpbase-dev-apple-api-openapi.yml
  format: yaml
  label: SerpBase Apple API
  slug: serpbase-dev-apple-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-apple-api-openapi.yml
- filename: serpbase-dev-bing-api-openapi.yml
  format: yaml
  label: SerpBase Bing API
  slug: serpbase-dev-bing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-bing-api-openapi.yml
- filename: serpbase-dev-duckduckgo-api-openapi.yml
  format: yaml
  label: SerpBase Duckduckgo API
  slug: serpbase-dev-duckduckgo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-duckduckgo-api-openapi.yml
- filename: serpbase-dev-ebay-api-openapi.yml
  format: yaml
  label: SerpBase eBay API
  slug: serpbase-dev-ebay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-ebay-api-openapi.yml
- filename: serpbase-dev-flipkart-api-openapi.yml
  format: yaml
  label: SerpBase Flipkart API
  slug: serpbase-dev-flipkart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-flipkart-api-openapi.yml
- filename: serpbase-dev-google-api-openapi.yml
  format: yaml
  label: SerpBase Google API
  slug: serpbase-dev-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-google-api-openapi.yml
- filename: serpbase-dev-myntra-api-openapi.yml
  format: yaml
  label: SerpBase Myntra API
  slug: serpbase-dev-myntra-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-myntra-api-openapi.yml
- filename: serpbase-dev-reddit-api-openapi.yml
  format: yaml
  label: SerpBase Reddit API
  slug: serpbase-dev-reddit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-reddit-api-openapi.yml
- filename: serpbase-dev-tiktok-api-openapi.yml
  format: yaml
  label: SerpBase Tiktok API
  slug: serpbase-dev-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-tiktok-api-openapi.yml
- filename: serpbase-dev-walmart-api-openapi.yml
  format: yaml
  label: SerpBase Walmart API
  slug: serpbase-dev-walmart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-walmart-api-openapi.yml
- filename: serpbase-dev-web-api-openapi.yml
  format: yaml
  label: SerpBase Web API
  slug: serpbase-dev-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-web-api-openapi.yml
- filename: serpbase-dev-x-api-openapi.yml
  format: yaml
  label: SerpBase X API
  slug: serpbase-dev-x-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-x-api-openapi.yml
- filename: serpbase-dev-youtube-api-openapi.yml
  format: yaml
  label: SerpBase YouTube API
  slug: serpbase-dev-youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-youtube-api-openapi.yml
- filename: serpbase-dev-zillow-api-openapi.yml
  format: yaml
  label: SerpBase Zillow API
  slug: serpbase-dev-zillow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-zillow-api-openapi.yml
consequence_counts:
  write: 59
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SerpBase Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 59
overview: 'SerpBase exposes 59 API operations that an AI agent could call, of which 59 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 59 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SerpBase
provider_slug: serpbase-dev
slug: serpbase-dev-agentic-access
source_filename: serpbase-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/serpbase-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 59\n  by_action_class:\n    acting: 59\n  by_consequence:\n    write: 59\n  human_in_the_loop_required: 0\noperations:\n- path: /ajio/product\n  method: post\n  operationId: ajio_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /amazon/autocomplete\n  method: post\n  operationId: amazon_autocomplete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /amazon/product\n  method: post\n  operationId: amazon_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /amazon/reviews\n  method: post\n  operationId: amazon_reviews\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /amazon/search\n  method: post\n  operationId: amazon_search\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apple/product\n  method: post\n  operationId: apple_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bing/search\n  method: post\n  operationId: bing_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /duckduckgo/search\n  method: post\n  operationId:\
  \ duckduckgo_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ebay/product\n  method: post\n  operationId: ebay_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ebay/search\n  method: post\n  operationId: ebay_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flipkart/product\n\
  \  method: post\n  operationId: flipkart_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/ai_mode\n  method: post\n  operationId: google_ai_mode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/autocomplete\n  method: post\n  operationId: google_autocomplete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /google/books\n  method: post\n  operationId: google_books_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/finance\n  method: post\n  operationId: google_finance_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/image/search\n  method: post\n  operationId: google_images_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/images\n  method: post\n  operationId: google_images_search__alias_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/jobs\n  method: post\n  operationId: google_jobs_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/maps/detail\n  method: post\n  operationId: google_maps_place\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/maps/reviews\n  method: post\n  operationId: google_maps_reviews\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/maps/search\n  method: post\n  operationId: google_maps_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/news\n  method: post\n  operationId: google_news_search__alias_1\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/news/search\n  method: post\n  operationId: google_news_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/patents/detail\n  method: post\n  operationId: google_patents_detail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/play/app\n  method: post\n  operationId:\
  \ google_play_app\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/play/search\n  method: post\n  operationId: google_play_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/product/offers\n  method: post\n  operationId: google_shopping_search__alias_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /google/resolve\n  method: post\n  operationId: google_resolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/scholar\n  method: post\n  operationId: google_scholar_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/search\n  method: post\n  operationId: google_web_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/shopping\n  method: post\n  operationId: google_shopping_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/trends\n  method: post\n  operationId: google_trends\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/trends/autocomplete\n  method: post\n  operationId: google_trends_autocomplete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/trends/trending\n  method: post\n  operationId: google_trends_trending\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/videos\n  method: post\n  operationId: google_videos_search__alias_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google/videos/search\n  method: post\n  operationId: google_videos_search\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google_autocomplete\n  method: post\n  operationId: google_autocomplete__alias_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google_books\n  method: post\n  operationId: google_books_search__alias_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google_finance\n  method:\
  \ post\n  operationId: google_finance_search__alias_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google_jobs\n  method: post\n  operationId: google_jobs_search__alias_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /google_scholar\n  method: post\n  operationId: google_scholar_search__alias_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /google_shopping\n  method: post\n  operationId: google_shopping_search__alias_2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /myntra/product\n  method: post\n  operationId: myntra_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /myntra/search\n  method: post\n  operationId: myntra_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reddit/post\n  method: post\n  operationId: reddit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reddit/search\n  method: post\n  operationId: reddit_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tiktok/post\n  method: post\n  operationId: tiktok_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tiktok/profile\n  method: post\n  operationId: tiktok_profile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tiktok/search\n  method: post\n  operationId: tiktok_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /walmart/autocomplete\n  method: post\n  operationId: walmart_autocomplete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /walmart/product\n  method: post\n  operationId: walmart_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /walmart/search\n  method: post\n  operationId: walmart_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /web/crawl\n  method: post\n  operationId: web_crawl\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /web/scrape\n  method: post\n  operationId: web_scrape\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /web/user-agent\n  method: post\n  operationId: web_user_agent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x/post\n  method: post\n  operationId: x_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /youtube/search\n  method: post\n  operationId: youtube_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /youtube/transcripts\n  method: post\n  operationId: youtube_transcripts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /zillow/search\n  method: post\n\
  \  operationId: zillow_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/serpbase-dev/agentic-access/serpbase-dev-agentic-access.yml
summary_line: 59 operations · 59 acting
tags:
- SERP
- Google
- Data API
---
