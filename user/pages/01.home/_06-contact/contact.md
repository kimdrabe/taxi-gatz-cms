---
title: Kontakt
heading: 'Wir sind für Sie da'
form_title: 'Schreiben Sie uns'

form:
  name: contact-form
  fields:
    name:
      type: text
      label: 'Name *'
      placeholder: 'Ihr Name'
      validate:
        required: true
    email:
      type: email
      label: 'E-Mail *'
      placeholder: 'ihre@email.de'
      validate:
        required: true
    phone:
      type: tel
      label: Telefon
      placeholder: '02206 ...'
    service:
      type: select
      label: 'Leistung *'
      placeholder: 'Bitte wählen...'
      options:
        Taxi: Taxi
        Mietwagen: Mietwagen
        Krankentransporte: Krankentransporte
        Schülerfahrten: Schülerfahrten
        KiTa-Fahrten: KiTa-Fahrten
        Flughafenfahrten: Flughafenfahrten
        Bahnhofsfahrten: Bahnhofsfahrten
        Kurierfahrten: Kurierfahrten
        Fernfahrten: Fernfahrten
        Dialysefahrten: Dialysefahrten
        sonstiges: Sonstiges
      validate:
        required: true
    message:
      type: textarea
      label: 'Nachricht *'
      placeholder: 'Ihre Nachricht an uns...'
      validate:
        required: true
    privacy:
      type: checkbox
      label: 'Ich stimme der <a href="/datenschutz">Datenschutzerklärung</a> zu. *'
      validate:
        required: true

  buttons:
    submit:
      type: submit
      value: 'Nachricht senden'

  process:
    - email:
        from: '{{ form.value.email }}'
        to: '{{ config.themes["taxi-gatz"].contact.email }}'
        subject: '[Kontaktformular] {{ form.value.service }}'
        body: '{% include "forms/data.html.twig" %}'
    - save:
        file: 'user-data/contact/{{ filename }}.txt'
    - message: 'Vielen Dank für Ihre Nachricht! Wir werden uns zeit bei Ihnen melden.'
    - display: thankyou
---

