---
layout: page
permalink: /travel/
title: Travel
description: Places I have visited and the stories I brought back.
nav: false
nav_order: 6
map: true
---

{% assign travel_posts = site.posts | where: "travel", true | sort: "date" | reverse %}
{% assign mapped_posts = travel_posts | where_exp: "post", "post.latitude and post.longitude" %}

## Places

<div id="travel-map" class="travel-map" aria-label="Map of visited places"></div>

<script>
  document.addEventListener('DOMContentLoaded', function () {
    const map = L.map('travel-map', { scrollWheelZoom: false }).setView([20, 0], 2);

    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
      attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors',
      maxZoom: 19,
    }).addTo(map);

    const places = {
      type: 'FeatureCollection',
      features: [
        {% for post in mapped_posts %}
        {
          type: 'Feature',
          properties: {
            title: {{ post.title | jsonify }},
            date: {{ post.date | date: "%Y-%m-%d" | jsonify }},
            location: {{ post.location | default: post.title | jsonify }},
            url: {{ post.url | relative_url | jsonify }},
          },
          geometry: { type: 'Point', coordinates: [{{ post.longitude }}, {{ post.latitude }}] },
        }{% unless forloop.last %},{% endunless %}
        {% endfor %}
      ],
    };

    const layer = L.geoJSON(places, {
      onEachFeature: function (feature, marker) {
        const popup = `<strong>${feature.properties.title}</strong><br>${feature.properties.location}<br>${feature.properties.date}<br><a href="${feature.properties.url}">Read the story</a>`;
        marker.bindPopup(popup);
      },
    }).addTo(map);

    if (places.features.length > 0) {
      map.fitBounds(layer.getBounds(), { padding: [30, 30], maxZoom: 5 });
    }
  });
</script>

{% if travel_posts.size > 0 %}
## Journal

<div class="row row-cols-1 row-cols-md-2">
  {% for post in travel_posts %}
  <div class="col mb-4">
    <a href="{{ post.url | relative_url }}" class="post-card">
      <div class="card hoverable h-100">
        {% if post.thumbnail %}
        <img src="{{ post.thumbnail | relative_url }}" class="card-img-top" alt="{{ post.title }}" loading="lazy">
        {% endif %}
        <div class="card-body">
          <h3 class="card-title">{{ post.title }}</h3>
          <p class="card-text">{{ post.description }}</p>
          <p class="post-meta">{{ post.date | date: "%B %Y" }}{% if post.location %} · {{ post.location }}{% endif %}</p>
        </div>
      </div>
    </a>
  </div>
  {% endfor %}
</div>
{% else %}
<p>No travel stories yet.</p>
{% endif %}
