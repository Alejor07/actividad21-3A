---
title: Inicio
layout: home
nav_order: 1
---

# Tecnología Sostenible e Impacto Climático

Bienvenido a este espacio dedicado a las innovaciones tecnológicas que están transformando la transición energética y la protección del medio ambiente.

---

## Últimas noticias

{% for post in site.posts %}
### [{{ post.title }}]({{ post.url | relative_url }})
*Publicado el {{ post.date | date: "%d/%m/%Y" }}* — **Categorías:** {{ post.categories | join: ", " }}

{{ post.excerpt }}

[Leer artículo completo →]({{ post.url | relative_url }})

---
{% endfor %}
