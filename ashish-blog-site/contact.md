---
layout: page
title: Contact
lede: Questions, ideas, or a reply to something I wrote? I'd like to hear it.
permalink: /contact/
---
<div class="contact">
{% if site.email != "" %}<a class="row" href="mailto:{{ site.email }}"><span>Email</span><strong>{{ site.email }}</strong></a>{% endif %}
{% if site.linkedin != "" %}<a class="row" href="https://www.linkedin.com/in/{{ site.linkedin }}"><span>LinkedIn</span><strong>linkedin.com/in/{{ site.linkedin }}</strong></a>{% endif %}
{% if site.github != "" %}<a class="row" href="https://github.com/{{ site.github }}"><span>GitHub</span><strong>github.com/{{ site.github }}</strong></a>{% endif %}
</div>
