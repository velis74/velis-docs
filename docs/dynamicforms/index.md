---
layout: home
title: DynamicForms — Vue 3 forms, Vuetify inputs, dialogs and data grid
description: DynamicForms is a set of Vue 3 libraries for reactive forms and validation, Vuetify inputs, promise-based dialogs, a data grid with responsive row layouts, record filtering and FastAPI viewsets.

hero:
  name: "DynamicForms"
  text: "Vue form ecosystem"
  tagline: A collection of packages for building dynamic, schema-driven forms in Vue 3.
  image:
    src: /images/dynamicforms-logo.png
    alt: DynamicForms

features:
  - title: vue-forms
    details: The core DynamicForms package. Define form structure as data, get fully functional forms with
             validation, layout, and field types out of the box.
    link: /dynamicforms/vue-forms/
    linkText: Read docs
  - title: vuetify-inputs
    details: Visual input components for DynamicForms built on Vuetify. Provides a rich set of field types
             including text, select, date, file upload, rich text editor, and more.
    link: /dynamicforms/vuetify-inputs/
    linkText: Read docs
  - title: vuetify-modal-form-kit
    details: A Vue 3 + Vuetify 3 library for programmatic and template-based dialogs. Open dialogs from code
             with a promise-based API, embed forms in modals, and manage complex dialog flows with ease.
    link: /dynamicforms/vuetify-modal-form-kit/
    linkText: Read docs
  - title: vue-grid
    details: A Vue 3 data grid with responsive row layouts. Each row is a CSS grid card whose layout follows
             the container width, from a single table line to a multi-line card. Virtual scrolling, sorting,
             filtering, row selection and custom cell renderers.
    link: /dynamicforms/vue-grid/
    linkText: Read docs
  - title: fastapi-viewsets
    details: Django REST Framework–style viewsets for FastAPI, Celery and Vue/TypeScript. Full-stack
             ViewSet library with Python mixins for FastAPI on the backend and TypeScript bindings for Vue.
    link: /dynamicforms/fastapi-viewsets/
    linkText: Read docs
  - title: translatable
    details: Translatable strings for the DynamicForms libraries. Each library declares English defaults; the
             application connects its own translation function (vue-i18n, i18next or any t) once per library.
    link: /dynamicforms/translatable
    linkText: Read docs
  - title: filtering
    details: Filter records from a search text such as walk:<30min transfers:<=1. A platform-agnostic JSON
             filter format, a parser, descriptions in the user's language, and executors for memory, Django ORM,
             adorm and fastapi-viewsets lists, in Python and TypeScript.
    link: /dynamicforms/filtering/
    linkText: Read docs
---

## About DynamicForms

DynamicForms is an open-source ecosystem for building complex forms in Vue 3 applications.
Instead of writing repetitive form markup, you describe your form as a schema — DynamicForms
renders it, validates it, and handles submission for you.

### Packages

| Package | Description | Docs |
| --- | --- | --- |
| [vue-forms](/dynamicforms/vue-forms/) | Core form rendering and validation | [Docs](/dynamicforms/vue-forms/) |
| [vuetify-inputs](/dynamicforms/vuetify-inputs/) | Vuetify-based visual input components | [Docs](/dynamicforms/vuetify-inputs/) |
| [vuetify-modal-form-kit](/dynamicforms/vuetify-modal-form-kit/) | Programmatic dialog & modal form management | [Docs](/dynamicforms/vuetify-modal-form-kit/) |
| [vue-grid](/dynamicforms/vue-grid/) | Vue 3 data grid with responsive row layouts and virtual scrolling | [Docs](/dynamicforms/vue-grid/) |
| [fastapi-viewsets](/dynamicforms/fastapi-viewsets/) | Full-stack viewsets for FastAPI and Vue/TypeScript | [Docs](/dynamicforms/fastapi-viewsets/) |
| [translatable](/dynamicforms/translatable) | Connects the libraries' built-in strings to the application's translations | [Docs](/dynamicforms/translatable) |
| [filtering](/dynamicforms/filtering/) | Search text to JSON filter, descriptions and executors (memory, Django, adorm, fastapi-viewsets) | [Docs](/dynamicforms/filtering/) |
