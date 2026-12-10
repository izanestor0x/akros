<div align="center">

<img src="img/logo.svg" alt="Logo d'Akros" width="64">

# Akros · Expedicions d'alta muntanya

**El cim, pas a pas.**

Web prototip d'una agència fictícia d'expedicions d'alta muntanya amb guies certificats.

[**→ Veure la web**](https://izanestor0x.github.io/akros/)

![HTML5](https://img.shields.io/badge/HTML5-semàntic-15171A?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-variables-3E5C6E?style=flat-square&logo=css3&logoColor=white)
![Schema.org](https://img.shields.io/badge/Schema.org-microdades-3E5C6E?style=flat-square)
![W3C](https://img.shields.io/badge/W3C-validat-15171A?style=flat-square&logo=w3c&logoColor=white)

<br>

<img src=".github/captura.jpg" alt="Pàgina d'inici d'Akros" width="900">

</div>

---

## Sobre el projecte

Akros és el **Pj1 · Projecte web** del mòdul 0373 *Llenguatges de marques* del CFGS de Desenvolupament d'Aplicacions Web (Institut Francesc Vidal i Barraquer).

L'objectiu de la web és que una persona aficionada a la muntanya pugui consultar les expedicions, veure'n els preus i contactar amb l'agència. És un **prototip**: el disseny és senzill a propòsit i està pensat per anar evolucionant.

> Akros és una empresa fictícia. Les dades de contacte, els preus i les expedicions són d'exemple.

## Pàgines

| Pàgina | Què hi ha |
| --- | --- |
| [Inici](https://izanestor0x.github.io/akros/) | Portada, properes expedicions, com treballem i seus |
| [Expedicions](https://izanestor0x.github.io/akros/expedicions.html) | Aconcagua, Kilimanjaro i Mont Blanc |
| [Aconcagua](https://izanestor0x.github.io/akros/aconcagua.html) | Fitxa de l'expedició amb la taula de l'itinerari |
| [Serveis](https://izanestor0x.github.io/akros/serveis.html) | Què inclou cada expedició |
| [Preus](https://izanestor0x.github.io/akros/preus.html) | Tres plans i lloguer de material |
| [Nosaltres](https://izanestor0x.github.io/akros/nosaltres.html) | Qui som, valors i equip |
| [Paleta](https://izanestor0x.github.io/akros/paleta.html) | Colors de la web |
| [Preguntes freqüents](https://izanestor0x.github.io/akros/faq.html) | Dubtes habituals amb `<details>` |
| [Contacte](https://izanestor0x.github.io/akros/contacte.html) | Formulari amb consentiment |
| [Privadesa](https://izanestor0x.github.io/akros/privadesa.html) | Privadesa, galetes i avís legal |

## Què s'hi treballa

- **HTML5 semàntic**: `header`, `nav`, `main`, `section`, `article`, `aside` i `footer`; un sol `h1` per pàgina i títols en ordre.
- **CSS extern amb variables**: tots els colors, tipografies i mides es canvien des de `:root`, a `css/estil.css`.
- **Disposició amb flex i grid** i disseny **responsive** amb una *media query* per a pantalles de fins a 700 px.
- **Formulari** amb `fieldset`, `legend`, `label`, camps `required` i casella de consentiment enllaçada a la política de privadesa.
- **Taula** de l'itinerari amb `caption`, `thead`, `th` i `td`.
- **SEO i metadades**: `title` i `description` per pàgina, `author`, `viewport` i etiquetes Open Graph.
- **Schema.org** en microdades: `TouristTrip`, `Offer`, `TravelAgency`, `PostalAddress` i `Person`.
- **Accessibilitat bàsica**: enllaç per saltar al contingut, text alternatiu a les imatges i etiquetes a tots els camps.
- **Validació W3C** de l'HTML i el CSS sense errors.

## Paleta

| | Nom | Hex | Ús |
| --- | --- | --- | --- |
| ![](https://img.shields.io/badge/-%20%20%20%20-15171A?style=flat-square) | Tinta | `#15171A` | Text, línies i peu de pàgina |
| ![](https://img.shields.io/badge/-%20%20%20%20-F4F2EE?style=flat-square) | Neu | `#F4F2EE` | Fons clar de les seccions |
| ![](https://img.shields.io/badge/-%20%20%20%20-3E5C6E?style=flat-square) | Glacera | `#3E5C6E` | Enllaços i accent |
| ![](https://img.shields.io/badge/-%20%20%20%20-FFFFFF?style=flat-square) | Blanc | `#FFFFFF` | Fons de la pàgina |

Tipografies: **Georgia** per als títols i **Arial** per al text.

## Estructura

```
akros/
├── index.html
├── expedicions.html
├── aconcagua.html
├── serveis.html
├── preus.html
├── nosaltres.html
├── paleta.html
├── faq.html
├── contacte.html
├── privadesa.html
├── css/
│   └── estil.css
└── img/
    ├── logo.svg
    ├── favicon.svg
    └── mapa-seus.svg
```

## Veure-la en local

No cal instal·lar res: obre `index.html` al navegador, o fes servir l'extensió *Live Server* de VS Code.

## Crèdits

Fotografies d'[Unsplash](https://unsplash.com) (els autors surten al peu de cada pàgina). Logo i mapa fets per a aquest projecte.

---

<div align="center">

Fet per **Izan Estor** · CFGS DAW · 2026

</div>
