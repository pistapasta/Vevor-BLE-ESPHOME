# Vevor-BLE-ESPHOME

# ESPHome – Riscaldatore a gasolio Vevor (BLE)

Integrazione di un **riscaldatore a gasolio Vevor con Bluetooth (BLE)** in [ESPHome](https://esphome.io).
Consente di controllare e monitorare comodamente il riscaldatore tramite Home Assistant o l'interfaccia web di ESPHome.

**Modifica in italiano + Aggiunta invio dati ESPNOW**

---

## Differenze rispetto a [Bruciatore_BLE](https://github.com/edwardtfn/Bruciatore_BLE)

Questa implementazione utilizza **tre UUID**:

- `fff0` → UUID del servizio (Service UUID)
- `fff1` → Caratteristica (Ricezione, Notify)
- `fff2` → Caratteristica (Invio, Write)

👉 I valori sono definiti nel codice e possono essere modificati se necessario.
Ciò rende la soluzione più flessibile e utilizzabile anche con diverse varianti del modello di riscaldatore.

---

## Funzionalità

- 🔥 Accensione/Spegnimento del riscaldatore
- 🌡️ Temperatura target (modalità automatica)
- 💨 Livelli di ventilazione (modalità manuale)
- 🔄 Cambio modalità: Automatica ↔ Manuale
- 🌬️ Modalità ventilazione
- 🏔️ Modalità alta quota (High Altitude Mode)
- 📊 Sensori:
- Modalità operativa (manuale/automatica) – attualmente supporta il passaggio da manuale ad automatica
- Stato del riscaldatore (incluse le fasi: riscaldamento iniziale, accensione, riscaldamento, ecc.)
- Temperatura ambiente
- Temperatura dell'unità (temperatura esterna del dispositivo)
- Tensione della batteria
- Valore target
- Codice di errore (da E2 a E10, allarme CO)
- Stato dei dati (connessione al riscaldatore)

---

## Commutazione sicura

Il riscaldatore utilizza un **unico comando di commutazione** sia per l'accensione che per lo spegnimento. Pertanto, valgono le seguenti regole:

- Il comando viene inviato solo se lo stato rilevato differisce da quello desiderato. In assenza di conferma, il comando viene ritrasmesso fino a tre volte.
- Durante le fasi di raffreddamento o ventilazione, il comando "Accensione" (On) viene rifiutato.
- Il riavvio dell'ESP non comporta l'attivazione o la disattivazione del riscaldatore.
- Se non si ricevono dati dal riscaldatore per 30 secondi, i valori vengono impostati su "sconosciuto" e i comandi relativi a temperatura e livello di potenza vengono bloccati.

⚠️ Questo dispositivo non costituisce un sistema di sicurezza. Il riscaldatore brucia combustibile: è necessario utilizzare un rilevatore di monossido di carbonio (CO) e non lasciare l'apparecchio incustodito in ambienti in cui ciò possa rappresentare un pericolo. L'utilizzo avviene a proprio rischio e pericolo.

La mappatura della temperatura ambiente e dei codici di errore deriva da [homeassistant-diesel-heater](https://github.com/Spettacolo83/homeassistant-diesel-heater) (licenza MIT).

---

## Requisiti

- Scheda ESP32 (ad es. `esp32dev`)
- [ESPHome](https://esphome.io) installato
- Riscaldatore a gasolio Vevor dotato di Bluetooth (BLE)

---

## Installazione

1. Integra il codice YAML nel tuo progetto ESPHome e inserisci `wifi_ssid` e `wifi_password` nel file `secrets.yaml`.
2. Esegui il flashing sull'ESP32. **Non** è necessario inserire alcun indirizzo MAC.
3. Chiudi l'app del produttore, quindi seleziona **"Cerca riscaldatore"** (Heizung suchen) in Home Assistant o nell'interfaccia web dell'ESP (l'operazione richiede 30 secondi).
4. Se viene rilevato un solo riscaldatore nelle vicinanze, questo verrà configurato automaticamente. In caso contrario, la funzione **"Ricerca riscaldatore"** mostrerà un elenco: inserisci il numero corrispondente nel campo **"Seleziona riscaldatore"** (Heizung waehlen).
5. Il campo **"Indirizzo riscaldatore"** (Heizung Adresse) mostra l'indirizzo attualmente in uso. Tale indirizzo viene memorizzato anche dopo un riavvio; per rimuoverlo, utilizza la funzione **"Dimentica riscaldatore"** (Heizung vergessen). ⚠️ Se ci sono più riscaldatori nelle vicinanze (ad esempio in un campeggio), assicurati di aver selezionato quello giusto. Per individuarlo, la soluzione più sicura consiste nell'alimentare elettricamente solo il proprio dispositivo.

### Indirizzo fisso (opzionale)

Se si conosce l'indirizzo, è possibile inserirlo nella sezione **substitutions**:

```yaml
substitutions:
name: bt-vevor-ble
friendly_name: Diesel_Standheizung
heater_mac: "00:00:00:00:00:00"   # 00:... = ricerca tramite pressione di un tasto
service_uuid: "0000fff0-0000-1000-8000-00805f9b34fb"
char_fff1_uuid: "0000fff1-0000-1000-8000-00805f9b34fb"
char_fff2_uuid: "0000fff2-0000-1000-8000-00805f9b34fb"
```
