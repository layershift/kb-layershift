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
    'article:published_time': '2026-12-11T16:24:26+00:00'
    'article:modified_time': '2026-12-11T16:24:26+00:00'
    'article:author': Layershift
    keywords: 'BotStopper, web AI firewall, block AI bots, scraper bot protection, AI bot blocking, bot challenge, Block AI rules, always on mode, CPU load trigger, custom rules, User-Agent blocking, GPTBot, ClaudeBot, Layershift KB'
media_order: 'BotStopper default challenge page.png,BotStopper default deny page.png'
---

[Bot traffic](../../../troubleshooting/bots-and-crawlers) comes in different forms: some helpful, some not.

The rise of LLM related bots in particular has had a profound impact on dynamically generated websites running on modestly resourced servers. Unlike search engine spiders, these bots often seek to disguise their identity, may crawl your website from many different source IP addresses at once, and have a cumulatively very high request rate when compared to your normal human visitor traffic volumes.

Consequently, this behaviour can cause server outages and performance issues. Many site owners prefer to block a subset of unwanted traffic from their websites rather than incur the related costs involved in dramatically increase server hardware specifications and/or re-writing a dynamically generated site to a static one.

BotStopper is a Web AI Firewall that allows sites owners to decide which traffic to grant access to their websites, and which to block.

## How it works
Since most unwanted traffic tries to disguise itself to look like a normal human visitor (e.g. using headless browsers, faked user agents, residential IP addresses, and other techniques), traffic which cannot be positively identified as "good" in some way (e.g. search engine spiders use known IP addresses combined with known user agents) has to be "screened".

Upon the very first request to a website, BotStopper performs an analysis: if it cannot identify you as "known good", it briefly displays a challenge page which only a full web browser can complete. Most bot traffic fails this challenge, so is not allowed access to the website.
![BotStopper%20default%20challenge%20page](BotStopper%20default%20challenge%20page.png "BotStopper%20default%20challenge%20page")
A human visitor briefly sees a challenge page, and is then redirected to your website. This only happens on their first request, and is fully automatic. After that, they can browse around your website unhindered.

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

### Disabled
Doesn't load AI Bot block rules
