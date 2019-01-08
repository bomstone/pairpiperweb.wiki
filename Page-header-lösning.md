## Lösningar för att skapa sidhuvud gemensamt för samtliga sidor/appar
**Funktionalitet: **
* Meny för att skifta mellan appar

Variant 1:
ny app som main page

{% extends "mainpage/main.html" %}
{% block content %}{% endblock %}



Variant 2 (bättre):
base.html i root/pairpiperweb

root/pairpiperweb/templates/pairpiperweb/base.html