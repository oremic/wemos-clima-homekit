# Wemos Clima: condizionatore in HomeKit con un Wemos D1 mini

Un **Wemos D1 mini** (ESP8266) montato dentro il condizionatore lo porta in **Apple Casa (HomeKit)** e su una pagina web,
**senza togliere niente**: il telecomando originale continua a funzionare e il Wemos sa sempre se il clima è acceso.

Provato su due condizionatori:

| Condizionatore | Telecomando | Stato |
|---|---|---|
| **Vortis** | telecomando Vortis (codice da 32 bit) | installato e in uso |
| **Lenoir** (famiglia Chigo) | **ZH/LT-01** | installato e in uso |

## A cosa serve

- **HomeKit**: acceso/spento, Caldo, Freddo e **Auto** dall'app Casa, da Siri e dalle automazioni.
  In *Auto* il Wemos regola da solo il clima con una **sonda di temperatura** della stanza.
- **Pagina web** sul Wemos: termostato, modi, ventola, swing, deumidificatore, programmazione oraria, aggiornamenti.
- **Il telecomando resta valido**: il Wemos ascolta i codici del telecomando e aggiorna HomeKit e la pagina.
- **Stato vero**: il Wemos legge un LED (Vortis) o il display (Lenoir), quindi sa se il clima è davvero acceso,
  anche se qualcuno l'ha acceso col telecomando.

## Come funziona

Il ricevitore a infrarossi del condizionatore manda alla scheda un segnale (piedino «segnale»). Il Wemos si collega a
quel filo con **due diodi**:

- **D5 ascolta**: legge i codici del telecomando (diodo con la riga verso il condizionatore, 4,7 kΩ verso 3V3).
- **D6 comanda**: tira il filo verso massa e «parla» al condizionatore come farebbe il telecomando
  (diodo con la riga verso il Wemos). Niente LED infrarosso, niente 38 kHz: il codice va direttamente sul filo.
- **A0 acceso/spento**: tramite una resistenza grande (180–190 kΩ) legge la tensione di un LED o del display.

I diodi fanno sì che Wemos e ricevitore possano solo **abbassare** il filo: nessuno dei due può danneggiare l'altro.

## Materiale

| Pezzo | Quanti | Note |
|---|---|---|
| Wemos D1 mini (ESP8266, 4 MB) | 1 | |
| Diodo 1N4148 | 2 | anche BAT43 |
| Resistenza 4,7 kΩ | 1 | tra D5 e 3V3 |
| Resistenza 180 kΩ (Lenoir) o 190 kΩ (Vortis) | 1 | in serie su A0 |
| Condensatore 1000 µF 10 V | 1 | tra 5V e G del Wemos |
| Condensatore ceramico 100 nF («104») | 1 | solo Lenoir, tra A0 e G (il display lampeggia veloce) |

> ⚠️ **Togli la corrente al condizionatore prima di aprire e saldare.** Dentro c'è la 230 V.
> I connettori interni non si staccano: si salda dietro la scheda o sui fili.

## Vortis

![Schema Vortis](vortis/schema.svg)

| Wemos | In mezzo | Va a |
|---|---|---|
| 5V | — | CN10 «+» (5 V fisso) |
| G | — | CN10 massa (piedino a sinistra) |
| D5 | 1N4148, riga verso CN10 | CN10 «r» (segnale) |
| D6 | 1N4148, riga verso il Wemos | CN10 «r» (segnale) |
| A0 | 190 kΩ | filo **giallo** del cavetto del pannello LED (2 V acceso, 0 V spento) |

Sul Wemos: 1000 µF tra 5V e G, 4,7 kΩ tra D5 e 3V3.

![Dove saldare sul Vortis](vortis/dove_saldare.jpg)

Impostazioni: `clima.tipo` 0, `clima.scala` 510, `clima.soglia_mv` 1000.

## Lenoir

![Schema Lenoir](lenoir/schema.svg)

| Wemos | In mezzo | Va a |
|---|---|---|
| 5V | — | filo **rosso** del connettore della schedina display (+5 V) |
| G | — | filo **giallo** del connettore (massa) |
| D5 | 1N4148, riga verso la schedina | piazzola **2** del ricevitore IR (segnale) |
| D6 | 1N4148, riga verso il Wemos | piazzola **2** del ricevitore IR |
| A0 | 180 kΩ | piazzola **D3** del display (circa 1,7 V acceso, 0,1 V spento) |

Sul Wemos: 1000 µF tra 5V e G, 4,7 kΩ tra D5 e 3V3, 100 nF tra A0 e G.

Le piazzole del display (D1…D6) sono pilotate dal chip **TM1628** e lampeggiano molto veloci: serve una piazzola che
resti accesa per tutto il tempo (su questa schedina la D3; quella con le «stelline» che lampeggiano non va bene).
Il condensatore da 100 nF e la media fatta dal firmware rendono la lettura stabile.

![Dove saldare sul Lenoir](lenoir/dove_saldare.jpg)

La schedina display vista davanti, montata sul condizionatore, con il connettore dei fili:

![Schedina display del Lenoir vista davanti](lenoir/schedina_davanti.jpg)

Il connettore visto dal lato dei fili: il **rosso** (+5 V) è il primo filo, quello vicino alla vite; il **giallo**
(massa) è il terzo, dopo il blu.

![Connettore del Lenoir dal lato dei fili](lenoir/connettore_fili.jpg)

![Ricevitore IR del Lenoir](lenoir/ricevitore.jpg)

Impostazioni: `clima.tipo` 1, `clima.scala` 500, `clima.soglia_mv` 500.

## Firmware

Il firmware (Mongoose OS, derivato da [shelly-homekit](https://github.com/mongoose-os-apps/shelly-homekit)) è lo
stesso per tutti e due: `clima.tipo` sceglie il telecomando e **cambia da solo** al primo codice valido ricevuto.
I file sono nella pagina [Releases](../../releases).

**Prima volta (USB)**, col Wemos collegato al computer:

```bash
esptool.py --chip esp8266 write_flash 0x0 clima-casa-0.0.22-seriale.bin
```

Poi il Wemos crea una rete Wi-Fi `clima-XXXXXX`: collegati, apri `http://192.168.33.1` e scegli la rete di casa.
Dalla pagina si aggiunge il clima ad Apple Casa col codice HomeKit.

**Aggiornamenti**: dalla sezione *Firmware* della pagina, oppure caricando lo `.zip`:

```bash
curl -F file=@esp8266-casa-WemosClima-0.0.22.zip http://INDIRIZZO-DEL-WEMOS/update
```

**Impostazioni** (scala e soglia di A0) dalla pagina `/config` o con:

```bash
curl -X POST -d '{"config":{"clima":{"scala":500,"soglia_mv":500}},"save":true}' http://INDIRIZZO-DEL-WEMOS/rpc/Config.Set
```

`scala` = fondo scala di A0 in centesimi di volt (dipende dalla resistenza), `soglia_mv` = sopra questa tensione il
clima è acceso. Nella pagina, *System → Condizionatori compatibili ⓘ* dice quale telecomando ha riconosciuto.

## Compatibili

- **Provati**: Vortis, Lenoir (Chigo, ZH/LT-01).
- **Stesso telecomando ZH/LT-01, non provati**: Eurom, Chigo, Tristar, Tecnomaster, Elgin, Geant, Tekno, Topair, Proma,
  Sumikura, JBS, Turbo Air, Nakatomy, Celestial Air, Ager, Blueway, Airlux e altri
  (elenco da [ESPHome](https://esphome.io/components/climate/climate_ir/) e
  [HeatpumpIR](https://github.com/ToniA/arduino-heatpumpir)).
  Il collegamento cambia da modello a modello: bisogna trovare il segnale del ricevitore IR, 5 V, massa e un LED o una
  piazzola del display che dica se il clima è acceso.

## Protocolli (per chi vuole approfondire)

- **Vortis**: intestazione 9 ms / 4,5 ms, 32 bit (modo, gradi, ventola, tasto acceso/spento, Luna); swing = codice
  corto da 16 bit.
- **Lenoir / ZH/LT-01**: intestazione 6 ms / 7,4 ms, 12 byte dal bit più basso, a coppie (ogni byte seguito dal suo
  inverso). Ogni codice porta tutto lo stato, acceso/spento compreso. Turbo, Air Flow, Sleep e swing sono bit dello
  stesso codice.

## Licenza

Apache 2.0, come shelly-homekit da cui deriva il firmware (vedi [LICENSE](LICENSE)).
