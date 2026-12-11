---
title: BotStopper
taxonomy:
    category:
        - docs
aura:
    pagetype: website
    description: 'BotStopper is a web AI firewall that challenges visitors to stop scraper bots. Learn about triggering modes and Block AI rules: Aggressive, Moderate, Permissive.'
    metadata:
        keywords: 'BotStopper, web AI firewall, block AI bots, scraper bot protection, AI bot blocking, bot challenge, Block AI rules, always on mode, CPU load trigger, custom rules, User-Agent blocking, GPTBot, ClaudeBot, Layershift KB'
metadata:
    description: 'BotStopper is a web AI firewall that challenges visitors to stop scraper bots. Learn about triggering modes and Block AI rules: Aggressive, Moderate, Permissive.'
    'og:url': 'https://www.layershift.com/kb/managed-vps/security/botstopper'
    'og:type': website
    'og:title': 'BotStopper | Layershift KB'
    'og:description': 'BotStopper is a web AI firewall that challenges visitors to stop scraper bots. Learn about triggering modes and Block AI rules: Aggressive, Moderate, Permissive.'
    'og:image': 'https://www.layershift.com/kb/user/images/ls-kb.jpg'
    'og:image:type': image/jpeg
    'og:image:width': 1200
    'og:image:height': 630
    'og:author': Layershift
    'article:published_time': '2026-12-11T14:15:40+00:00'
    'article:modified_time': '2026-12-11T14:15:40+00:00'
    'article:author': Layershift
    keywords: 'BotStopper, web AI firewall, block AI bots, scraper bot protection, AI bot blocking, bot challenge, Block AI rules, always on mode, CPU load trigger, custom rules, User-Agent blocking, GPTBot, ClaudeBot, Layershift KB'
---

BotStopper is a Web AI Firewall Utility that challenges visitors in order to protect upstream resources from scraper bots.

## Triggering
While in _Always on_ mode BotStopper will check all the requests with generic User-Agents.  
When CPU load is used, you can specify a threshold for the 1 minute CPU load average under which all requests will be allowed through BotStopper.  
!!! CPU load mode will allow visitors to access the website without any interruption when the system CPU load is less than the specified threshold  
!!!  
!!! Custom Rules are evaluated before the CPU load based triggering rule

## Block AI rules 
This feature has 4 options, each influencing how BotStopper will handle requests from known AI bots.

### Aggressive
Block requests from a wide range of known AI bot User-Agents, like: ChatGPT, Claude, MistralAI, Perplexity, Amazonbot, Bytespider, DuckAssist, Facebook/Meta, Google-CloudVertexBot, GoogleOther, GoogleOther-Image, GoogleOther-Video, Semrush, TikTokSpider, etc

Block AI search bots like: OAI-SearchBot, Claude-SearchBot, PerplexityBot, meta-webindexer

### Moderate
Block requests from a wide range of known AI bot User-Agents, like: Amazonbot, Bytespider, Claude-Web, DuckAssist, Facebook/Meta, Google-CloudVertexBot, GoogleOther, GoogleOther-Image, GoogleOther-Video, Perplexity-User, Semrush, TikTokSpider, etc

Block GPTBot and ClaudeBot

**Allow** OAI-SearchBot, PerplexityBot, ChatGPT-User, MistralAI-User and Perplexity-User

### Permissive
Block requests from a wide range of known AI bot User-Agents, like: Amazonbot, Bytespider, Claude-Web, DuckAssist, Facebook/Meta, Google-CloudVertexBot, GoogleOther, GoogleOther-Image, GoogleOther-Video, Perplexity-User, Semrush, TikTokSpider, etc

**Allow** OAI-SearchBot, GPTBot, PerplexityBot, ChatGPT-User, MistralAI-User and Perplexity-User

#### Disabled
Doesn't load AI Bot block rules
