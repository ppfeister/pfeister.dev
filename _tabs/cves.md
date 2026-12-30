---
title: Reserved CVEs
browser_title: CVEs
layout: page
icon: fas fa-shield-halved
order: 0
permalink: /cves/

standalone_cves:
  CVE-2025-24891:
    date: "2025-01-31"
    cvss:
      "3.1": "9.6"

  CVE-2024-51492:
    date: "2024-10-31"
    cvss:
      "3.1": "8.8"

  CVE-2026-41161:
    date: "2026-05-08"
    cvss:
      "4.0": "6.9"
      #"3.1": "5.3" # Accurate, just suppressed
---

{% assign sources = site.posts | map: "cves" | push: page.standalone_cves %}
{% assign ids = "" | split: "," %}

{% for source in sources %}
  {% for entry in source %}
    {% assign id = entry.first | default: entry %}
    {% assign ids = ids | push: id %}
  {% endfor %}
{% endfor %}

{% assign ids = ids | uniq %}
{% assign rows = "" | split: "," %}

{% for id in ids %}
  {% assign parts = id | split: "-" %}
  {% assign year = parts[1] | plus: 0 %}
  {% assign number = parts[2] | plus: 0 %}
  {% assign row = "" | split: "," | push: year | push: number | push: id %}
  {% assign rows = rows | push: row %}
{% endfor %}

{% assign rows = rows | sort %}

<table>
  <thead>
    <tr>
      <th>CVE ID</th>
      <th>Published</th>
      <th>CVSS</th>
      <th>Reference</th>
    </tr>
  </thead>
  <tbody>
    {% for row in rows reversed %}
      {% assign id = row[2] %}
      {% assign article = site.posts | where_exp: "p", "p.cves contains id" | first %}

      {% if article %}
        {% assign url = article.url | relative_url %}
        {% assign published = article.date | date: "%Y-%m-%d" %}
        {% assign score = article.cves[id] %}
        {% if score.first %}
          {% assign score = score.cvss %}
        {% endif %}
      {% else %}
        {% assign url = "https://www.cve.org/CVERecord?id=" | append: id %}
        {% assign published = page.standalone_cves[id].date %}
        {% assign score = page.standalone_cves[id].cvss %}
      {% endif %}

      <tr>
        <td class="text-nowrap font-monospace">
          <a href="{{ url | escape }}">{{ id | escape }}</a>
        </td>
        <td class="text-nowrap">
          {{ published | default: "—" | escape }}
        </td>
        <td>
          {% if score.first %}
            {% for rating in score %}
              <div class="text-nowrap">
                {{ rating[1] | escape }}
                <small>(v{{ rating[0] | escape }})</small>
              </div>
            {% endfor %}
          {% else %}
            {{ score | default: "—" | escape }}
          {% endif %}
        </td>
        <td>
          {% assign product = article.cves[id].product | strip | downcase %}
          {% if product != empty %}[{{ product | escape }}] {% endif %}
          {{ article.title | default: "CVE.org ↗" | escape }}
        </td>
      </tr>
    {% endfor %}
  </tbody>
</table>
