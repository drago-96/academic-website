---
layout: default
permalink: /cv/
title: CV
nav: true
nav_order: 5
cv_pdf: /assets/pdf/Riccardo-Zanotto-CV.pdf
cv_format: rendercv
toc:
  sidebar: left
---

{% comment %}Render the CV directly so these styles stay local to this page.{% endcomment %}
<link rel="stylesheet" href="{{ '/assets/css/al-folio-cv.css' | relative_url }}">
<style>
  .cv ul.list-group {
    list-style: none;
    padding-inline-start: 0;
  }
  .cv .list-group table.table-cv td {
    border-top: 0;
  }
  .cv .date-column {
    transform: none;
  }
  /* Leave room for year ranges when the sidebar narrows the CV. */
  @media (min-width: 576px) {
    .cv .list-group-item .col-sm-2 {
      min-width: 9rem;
    }
    .cv .list-group-item .col-sm-10 {
      flex: 1;
    }
  }
</style>

{% al_folio_cv_render %}
