---
title: 'Firewall rules after redeploy'
taxonomy:
    category:
        - docs
aura:
    pagetype: website
    description: 'How Enscale firewall rules behave after a node redeploy, and how to stop default rules being recreated over your custom changes.'
    metadata:
        keywords: 'Enscale firewall, firewall rules after redeploy, redeploy node, default firewall rules, custom firewall rules, application layer firewall, environment layer, Enscale security, disable default firewall rules, firewall rules reset, Layershift KB'
metadata:
    description: 'How Enscale firewall rules behave after a node redeploy, and how to stop default rules being recreated over your custom changes.'
    'og:url': 'https://www.layershift.com/kb/enscale/security/firewall-rules-after-redeploy'
    'og:type': website
    'og:title': 'Firewall rules after redeploy | Layershift KB'
    'og:description': 'How Enscale firewall rules behave after a node redeploy, and how to stop default rules being recreated over your custom changes.'
    'og:image': 'https://www.layershift.com/kb/user/images/ls-kb.jpg'
    'og:image:type': image/jpeg
    'og:image:width': 1200
    'og:image:height': 630
    'og:author': Layershift
    'article:published_time': '2026-12-10T16:05:59+00:00'
    'article:modified_time': '2026-12-10T16:05:59+00:00'
    'article:author': Layershift
    keywords: 'Enscale firewall, firewall rules after redeploy, redeploy node, default firewall rules, custom firewall rules, application layer firewall, environment layer, Enscale security, disable default firewall rules, firewall rules reset, Layershift KB'
media_order: 'default firewall rules for application layers.png,modified firewal rules and missing default rules for application layers after redeploy.png,modified firewal rules for application layers before redeploy.png,disable default firewall rules and create custom rules at the end of the list.png'
---

When you redeploy a node in an environment layer, the default firewall rules get rebuilt:
![default%20firewall%20rules%20for%20application%20layers](default%20firewall%20rules%20for%20application%20layers.png "default%20firewall%20rules%20for%20application%20layers")

If you modify or remove any of the above rules:
![modified%20firewal%20rules%20for%20application%20layers%20before%20redeploy](modified%20firewal%20rules%20for%20application%20layers%20before%20redeploy.png "modified%20firewal%20rules%20for%20application%20layers%20before%20redeploy")
The default rule gets is recreated as a distinct rule at the end of the list:
![modified%20firewal%20rules%20and%20missing%20default%20rules%20for%20application%20layers%20after%20redeploy](modified%20firewal%20rules%20and%20missing%20default%20rules%20for%20application%20layers%20after%20redeploy.png "modified%20firewal%20rules%20and%20missing%20default%20rules%20for%20application%20layers%20after%20redeploy")

To address this issue, disable the default rules and create custom rules at the end of the list:
![disable%20default%20firewall%20rules%20and%20create%20custom%20rules%20at%20the%20end%20of%20the%20list](disable%20default%20firewall%20rules%20and%20create%20custom%20rules%20at%20the%20end%20of%20the%20list.png "disable%20default%20firewall%20rules%20and%20create%20custom%20rules%20at%20the%20end%20of%20the%20list")