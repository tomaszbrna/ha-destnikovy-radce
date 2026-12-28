# Deštníkový rádce

🇨🇿 [Česky](#česky) · 🇬🇧 [English](#english)

# Česky

Zmokneš naposledy. Když má pršet, hlasový asistent ti to řekne už u dveří. A když odejdeš, přijde zpráva na telefon.

## Co umí

- řekne, od kolika hodin má pršet, nebo že prší už teď
- mluví, jen když jsi doma a čidlo u dveří zachytí pohyb
- po odchodu z domova pošle zprávu i s množstvím srážek
- po upozornění několik hodin mlčí

## Instalace

Ťukni na tlačítko, potvrď import a z šablony vytvoř automatizaci:

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ftomaszbrna%2Fha-destnikovy-radce%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftomaszbrna%2Fdestnikovy-radce.yaml)

Nebo v HA otevři **Nastavení → Automatizace a scény → Šablony → Importovat šablonu** a vlož adresu souboru ze složky [`blueprints`](blueprints).

## Nastavení

Vytvoř si pomocníka **Datum a čas** (s datem i časem), šablona si do něj ukládá poslední upozornění. Počasí musí umět hodinovou předpověď.

Do **Co udělat po odchodu** dej:

```yaml
- action: notify.mobile_app_tvuj_telefon
  data:
    title: "{{ titulek }}"
    message: "{{ zprava }}"
```

Napsáno pro Home Assistant 2026.12, na starších verzích nevyzkoušeno.

## Licence

MIT. Vzniklo pro osobní použití s pomocí AI (Claude).

# English

**Umbrella adviser.** Get wet for the last time. When rain is expected, your voice assistant tells you by the door, and your phone gets a message when you leave.

## Features

- says when the rain starts, or that it is raining now
- speaks only when you are at home and the sensor by the door sees motion
- sends a message with the amount of rain after you leave
- stays silent for a few hours after a reminder

## Installation

Click the button, confirm the import and create an automation from the blueprint:

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ftomaszbrna%2Fha-destnikovy-radce%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftomaszbrna%2Fdestnikovy-radce.yaml)

Or open **Settings → Automations & scenes → Blueprints → Import blueprint** and paste the address of the file from [`blueprints`](blueprints).

## Setup

Create a **Date and time** helper with both date and time; the blueprint stores the last reminder in it. The weather entity must offer an hourly forecast.

In **What to do when you leave** put:

```yaml
- action: notify.mobile_app_your_phone
  data:
    title: "{{ titulek }}"
    message: "{{ zprava }}"
```

Written for Home Assistant 2026.12, not tested on older versions.

## Licence

MIT. Made for personal use with the help of AI (Claude).
