# HA Load Shedding Manager

Gestione automatica dei carichi elettrici per **Home Assistant** con priorità, distacco progressivo e riarmo controllato.

## Funzioni

- Distacco automatico quando il consumo totale supera una soglia.
- Priorità configurabili: `3` viene scollegata prima di `2`, poi `1`.
- A parità di priorità, scollega il dispositivo che sta consumando più watt.
- Riarmo graduale solo dei dispositivi autorizzati.
- Dispositivi critici o riscaldanti esclusi dal riarmo automatico.
- Configurazione dei dispositivi in un unico punto.
- Notifiche persistenti Home Assistant già incluse; Browser Mod, Telegram e buzzer sono opzionali.

## Esempio di logica

| Dispositivo | Priorità | Riarmo automatico |
| --- | ---: | :---: |
| Asciugatrice | 3 | Sì |
| Lavastoviglie | 3 | Sì |
| Lavatrice | 2 | Sì |
| Forno | 1 | No |

In questo esempio, il sistema prova prima a scollegare asciugatrice o lavastoviglie. Se entrambe stanno consumando, viene scollegata quella con assorbimento maggiore. Il forno viene toccato soltanto come ultima possibilità e non viene riacceso automaticamente.

## Sicurezza

Questo progetto non sostituisce le protezioni dell'impianto elettrico o un dispositivo certificato di gestione carichi.

Per forno, piano cottura, stufe elettriche, ferro da stiro, macchina del caffè e altri carichi riscaldanti imposta sempre:

```yaml
'riarmo': false
```

## Installazione

### 1. Abilita i package

In `configuration.yaml`:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

### 2. Copia il package

Copia [`packages/gestione_carichi.yaml`](packages/gestione_carichi.yaml) nella cartella:

```text
/config/packages/
```

### 3. Configura il sensore totale

Dentro `sensor.config_gestione_carichi`, sostituisci:

```yaml
sensore_totale: sensor.potenza_totale_casa
```

con il tuo sensore reale di potenza totale.

### 4. Configura i dispositivi

I dispositivi vengono configurati tutti nello stesso punto:

```yaml
{
  'nome': 'Asciugatrice',
  'switch': 'switch.asciugatrice',
  'potenza': 'sensor.asciugatrice_potenza',
  'priorita': 3,
  'riarmo': true
}
```

Per aggiungere un nuovo dispositivo, aggiungi una sola voce alla lista.

### 5. Riavvia Home Assistant

Dopo il riavvio troverai gli helper per configurare soglie e tempi direttamente dall'interfaccia.

| Helper | Funzione | Default |
| --- | --- | ---: |
| `input_number.carichi_soglia_w` | Soglia che avvia il distacco | 3200 W |
| `input_number.carichi_rientro_w` | Soglia sotto cui concludere il distacco / consentire il riarmo | 2600 W |
| `input_number.carichi_preallarme_sec` | Preallarme prima del primo distacco | 20 s |
| `input_number.carichi_dopo_distacco_sec` | Tempo di assestamento dopo ogni distacco | 45 s |
| `input_number.carichi_cooldown_min` | Pausa prima del riarmo | 5 min |
| `input_number.carichi_min_presa_w` | Potenza minima per considerare un carico attivo | 200 W |
| `input_number.carichi_riarmo_delay_sec` | Attesa fra i riarmi | 25 s |

Infine attiva:

```text
input_boolean.carichi_attivo
```

## Priorità

```text
priorita: 3  -> primo da sacrificare
priorita: 2  -> intermedio
priorita: 1  -> ultimo da scollegare
```

## Notifiche opzionali

Nel package base sono incluse solo le notifiche native Home Assistant. Per integrare Browser Mod, Telegram o un buzzer consulta [`examples/notifiche-opzionali.md`](examples/notifiche-opzionali.md).

## File

```text
packages/gestione_carichi.yaml   Package Home Assistant completo
examples/notifiche-opzionali.md  Esempi di personalizzazione
LICENSE                          Licenza MIT
```

## Licenza

MIT License.
