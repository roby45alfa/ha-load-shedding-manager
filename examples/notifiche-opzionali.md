# Notifiche opzionali

Il package base utilizza `persistent_notification.create`, disponibile in Home Assistant senza installazioni aggiuntive.

Le integrazioni sotto sono esempi da aggiungere alle automazioni solo se già presenti nella propria installazione.

## Browser Mod

Dopo un distacco puoi aggiungere un popup, sostituendo `INSERISCI_BROWSER_ID` con l'ID del tuo browser registrato:

```yaml
- action: browser_mod.popup
  continue_on_error: true
  data:
    browser_id:
      - INSERISCI_BROWSER_ID
    title: "🔌 Distacco effettuato"
    timeout: 10000
    content:
      type: markdown
      content: |
        Spento: **{{ target['nome'] }}**
        Priorità: **{{ target['priorita'] }}**
        Assorbimento: {{ target['w'] | round(0) }} W
```

Non pubblicare il proprio `browser_id` in un repository pubblico.

## Telegram

Dopo il distacco puoi aggiungere:

```yaml
- action: notify.telegram_text
  continue_on_error: true
  data:
    message: |
      🔌 DISTACCO CARICHI

      Ho scollegato: {{ target['nome'] }}
      Priorità: {{ target['priorita'] }}
      Assorbimento: {{ target['w'] | round(0) }} W
```

Il nome del servizio `notify.telegram_text` dipende dalla configurazione personale.

## Buzzer

Prima del distacco:

```yaml
- action: script.buzzer_preallarme
  continue_on_error: true
```

Subito prima di spegnere il dispositivo:

```yaml
- action: script.buzzer_distacco
  continue_on_error: true
```

All'inizio del riarmo:

```yaml
- action: script.buzzer_ripristino
  continue_on_error: true
```
