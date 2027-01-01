# Zpětné okénko – 2. kontrolní bod (síťová infrastruktura a přechod na automatizace)

- **Datum zápisu:** 1. 1. 2027
- **Navazuje na:** 2. kontrolní bod (termín 18. 12. 2026)
- **Stav:** Uzavřeno, znecitlivěné exporty uloženy v `network/`, zahájen 3. kontrolní bod (YAML automatizace v HAOS).

## 1. Kontext a cíl rozšíření
Tento dokument slouží jako samostatné doplnění dokumentace kontrolního bodu. Zachytává reálný průběh ověřování sítě, porovnání exportů routeru MikroTik a bezpečnostní úpravy před verzováním v GitHubu.

## 2. Topologie a ověřený stav
- **Brána O2 (LAN 1):** připojena na `ether1` routeru MikroTik RB951Ui-2HnD (`10.0.1.26/24`, stav DHCP klienta `bound`).
- **Raspberry Pi (HAOS):** připojeno na `ether2` (`192.168.88.253`).
- **Konektivita:** ověřený přístup do WAN, překlad DNS i dostupnost repozitářů/registrů (včetně GitHubu).

## 3. Exporty konfigurace a bezpečnost
- Porovnané soubory: `network/mikrotik_18_12.rsc` a `network/mikrotik_config.rsc`.
- Konfigurace jsou věcně shodné (drobné rozdíly v čase exportu a řazení).
- Před commitem byl znecitlivěn předsdílený klíč Wi-Fi (`wpa2-pre-shared-key=<REDACTED>`).
- Citlivé artefakty (`.backup`, `.key`, `.pem`, případně tajemství) jsou vyřazeny přes `.gitignore`.

## 4. Hlavní poučení (retrospectiva)
- Počáteční potíže nesouvisely s chybným exportem konfigurace, ale s fyzickým zapojením a ověřením stavů rozhraní.
- Samostatný zápis incidentů a rozhodnutí v `docs/postmortems/` šetří čas při obhajobě i při dalším ladění.

## 5. Navazující stav (3. kontrolní bod)
- V `automations.yaml` je zavedena a aktivována úvodní automatizace `maturita_haos_startup_check` pro ověření načítání YAML a zápisu do logu.
