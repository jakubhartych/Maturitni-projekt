# Maturitní práce – 2. kontrolní bod (stav k 18. 12. 2026 byl následně doplněn o poznámky z 1.1. 2027)

> **Poznámka k aktuálnímu stavu:** Tento dokument zachycuje průběžný stav mého projektu před fyzickým přepojením kabelů u hlavního O2 routeru. Části označené jako neshody propojení aktualizuji hned, jakmile bude možné do domácí sítě zasáhnout, aniž by se odpojila celá domácnost. Sekce s automatizací stále čeká na finální ověřený výpis z `automations.yaml`.

## 3. Návrh a popis síťové infrastruktury

Druhá etapa maturitního projektu navazuje na úplný začátek, kdy šlo hlavně o to, aby se celý hardware vůbec rozběhl a Home Assistant se dal otevřít v prohlížeči. V této fázi jsem se ale začal mnohem víc soustředit na to, jak je celý systém zapojený v síti, jak ho udržet přehledný a bezpečný a jak připravit první skutečnou automatizaci. Hned na začátku se přitom ukázalo, že u chytré domácnosti zdaleka nejde jen o psaní YAML souborů – mnohem víc času a přemýšlení mi nakonec zabralo síťové prostředí a provozní věci kolem.

V mém testovacím prostředí doma jsem zvolil kaskádovou topologii, kdy za stávající domácí router od poskytovatele připojuji vlastní projektový směrovač MikroTik:

`O2 router → switch → MikroTik (192.168.88.1) → Raspberry Pi 400 / Home Assistant (192.168.88.253)`

Důvod, proč tam ten MikroTik vlastně mám, je docela praktický. Nechci riskovat, že při testování pravidel, adresace nebo IoT zařízení omylem rozhodím běžnou domácí síť, na které jsou připojení ostatní členové rodiny. MikroTik mi funguje jako vlastní lokální brána pro adresní rozsah `192.168.88.0/24`. Díky němu mám experimentální provoz oddělený a do budoucna si na něm můžu snadněji vyzkoušet další síťovou segmentaci. Centrální jednotka Raspberry Pi 400 se systémem Home Assistant OS (HAOS 18.5, Core 2026.12.2) má v této síti pevnou adresu `192.168.88.253`, takže ji nemusím po každém restartu hledat a snadno se k ní připojuji při ladění integrací i ESPHome.

### 3.1 Dvojitý NAT, DNS a proč jsem teď odložil aktualizace

Jak už to ale v praxi bývá, kaskáda dvou routerů za sebou s sebou přinesla nepříjemný vedlejší efekt v podobě dvojitého NATu (Network Address Translation). V praxi to znamená, že data z mé sítě za MikroTikem prochází překladem adres dvakrát – nejdřív na MikroTiku a potom znovu na O2 routeru. V kombinaci s tím, jak se teď chová lokální DNS, to začalo dělat problémy hlavně při komunikaci směrem ven. Konkrétně se mi to projevuje tak, že některé HTTPS aktualizace a doplňky v Home Assistantu neprojdou tak, jak by měly.

Tady jsem se musel rozhodnout jako člověk, který se snaží řešit projekt zodpovědně a zároveň doma neotravovat rodiče na konci roku přepichováním kabelů u hlavního routeru. Kdybych se do toho pustil narychlo a něco by se nepovedlo, odpojím celé domácnosti internet. Proto jsem toto omezení záměrně nechal být jako známý technický limit, ke kterému se vrátím v klidu:

* **Co funguje bez problémů:** Všechno, co běží lokálně. Dostanu se do webového rozhraní Home Assistantu, můžu pracovat s ESPHome Builderem i s místními automatizacemi a nepotřebuji k tomu cloud.
* **Co je zatím pozastavené:** Stahování částí aktualizací a některé kontroly, které vyžadují bezchybnou odchozí HTTPS komunikaci.
* **Aktualizace (1. 1. 2027):** Fyzické přepojení u hlavního O2 routeru zatím neproběhlo, síťová konfigurace ale byla ověřena a exporty (`mikrotik_18_12.rsc`, `mikrotik_config.rsc`) jsou uložené v `network/` po znecitlivění klíčů. Průběh a poučení jsou shrnuty v `postmortems/zpetne-okenko-2-kontrolni-bod.md`.

## 4. Zabezpečení systému, správa repozitáře a pořádek v datech

Během práce na druhém kontrolním bodě mi došlo, že bezpečnost není jen o tom nastavit firewall na routeru, ale i o docela obyčejném pořádku v účtech, heslech a souborech. Kdybych v tom měl chaos, snadno bych někam nahrál citlivé údaje nebo bych za pár týdnů nevěděl, která verze konfigurace je vlastně aktuální.

Co se týče samotného Home Assistantu, přístup je chráněný uživatelskými účty a do další fáze plánuji dotáhnout ještě bezpečnější přístup přes HTTPS, reverse proxy nebo VPN, aby člověk nespoléhal jen na nešifrovaný lokální provoz. V tuto chvíli jsem se ale zaměřil hlavně na to, abych si dal do pořádku základy v repozitáři na GitHubu.

V aktuální fázi je na účtu správce plně aktivní dvoufaktorové ověření (2FA pomocí aplikace TOTP), zatímco zabezpečený přístup přes HTTPS (např. Let's Encrypt nebo vlastní certifikát) je dočasně odložen a systém běží lokálně přes http://homeassistant.local:8123 z důvodu omezení stávající kaskádové sítě s dvojitým NATem. Starší záznamy relací pro https://homeassistant.local/ v přehledu obnovovacích tokenů jsou již neaktuální a nasazení plnohodnotného šifrovaného přístupu bude dořešeno po úpravě síťové topologie nebo prostřednictvím VPN tunelu.

### 4.1 Úklid na GitHubu a proč mi pomohl GitHub Desktop

Na začátku jsem měl soubory v repozitáři naházené prakticky v jedné hromadě v kořenové složce. Postupně přibývaly fotky, poznámky a konfigurace, až to přestávalo být přehledné. Rozhodl jsem se proto celý repozitář předělat do rozumnější struktury: rozdělil jsem věci do složek `config/`, `network/`, `cad/` a `docs/`, přejmenoval jsem mediální soubory tak, aby dávaly smysl a neobsahovaly zbytečnou diakritiku, a v `README.md` i dalších dokumentech jsem opravil relativní cesty, aby zase fungovaly všechny odkazy.

Velkou pomocí mi při tom byl GitHub Desktop. Upřímně, s Gitem jsem měl ze školy spíš horší zkušenosti, kdy práce ve víc lidech nebo různé chyby v editoru často končily zmatkem. Tady jsem ale v přehledném zobrazení rozdílů (diff) vždycky hned viděl, co se přesunulo, co se smazalo a jestli jsem někde nenechal překlep. Taky jsem si při tom uvědomil důležitou věc z hlediska bezpečnosti: když člověk omylem nahraje do Gitu heslo nebo šifrovací klíč, nestačí ho v dalším commitu jen smazat, protože v historii repozitáře zůstane. I proto chci u konfiguračních souborů důsledně používat `secrets.yaml` a odkazy přes `!secret`.

### 4.2 Třídění starších podkladů ze začátku projektu

V průběhu práce se mi nahromadila i spousta souborů z úplného začátku projektu, které je potřeba postupně roztřídit a zkontrolovat, jestli v nich nejsou hesla nebo klíče:

* **`network/`** – fotky hardwaru, kabeláže, paměťových karet a síťových schémat (tady ještě přibude fotka routeru),
* **`docs/`** – textová dokumentace k jednotlivým kontrolním bodům v Markdownu,
* **`config/`** – konfigurační soubory a exporty očistěné od citlivých údajů,
* **`cad/`** – 3D modely a podklady pro případné kryty nebo držáky.

## 5. Konfigurace koncového zařízení Raspberry Pi Pico W (ESPHome)

Aby projekt nezůstal jen u serveru bez reálného výstupu, používám jako koncové zařízení desku Raspberry Pi Pico W (`rp2`, `board: rpipicow`) spravovanou přes ESPHome Builder (verze 2026.11.3). Líbí se mi na ní, že je levná, dobře dostupná a dá se snadno ovládat po lokální síti přímo z Home Assistantu, aniž by potřebovala cloud výrobce.

V základní konfiguraci mám nastavené pojmenování uzlu (`name: rppicow-moje`, `friendly_name: RPPicoW moje`), jednoduché logování přes `logger`, šifrované nativní API (`api.encryption.key`), bezdrátové aktualizace přes `ota`, připojení k Wi-Fi spolu se záložním hotspotem (`ap` a `captive_portal`) a nakonec ovládání vestavěné LED přes `output` a `switch`. Ten záložní hotspot je super pojistka – kdyby se mi deska z nějakého důvodu nepřipojila k hlavní Wi-Fi, pořád si vytvoří vlastní síť, přes kterou se k ní můžu dostat.

Při procházení YAMLu se mi ale ukázala i jedna typická chyba začátečníka: pod sekcí `ota:` mi zůstal prázdný řádek `encryption:` bez skutečného klíče. ESPHome pak při validaci právem protestuje, takže ten řádek musím buď odstranit, nebo tam doplnit platný šifrovací klíč. Stejně tak si chci ještě dát pozor na názvy entit (aby v nich zbytečně nebyla podtržítka tam, kde to není nutné) a přesunout heslo záložního hotspotu z otevřeného textu do `!secret`.

## 6. Návrh a implementace první automatizace

U druhého kontrolního bodu jsem chvilku váhal, co se vlastně dá považovat za nejjednodušší rozumnou automatizaci a jestli to u obhajoby projde. V Home Assistantu má každá automatizace stejný základ: nějaký spouštěč (trigger), volitelnou podmínku (condition) a akci (action). Jako první krok mi dává největší smysl čistě lokální spínání palubní LED na Raspberry Pi Pico W (například podle západu slunce nebo na ruční spuštění při testu) spojené se zápisem do logbooku.

Není to sice žádný složitý scénář pro celý dům, ale svůj účel splní perfektně: ověří, že Home Assistant dokáže lokálně vyhodnotit podmínku, poslat povel po síti na Pico W a fyzicky rozsvítit LED – a to všechno bez internetu a bez cloudu. Nastavení `mode: single` pak hlídá, aby se stejná automatizace nespouštěla víckrát přes sebe, kdyby přišlo víc podnětů najednou.

### 6.1 Ukázka kódu automatizace

V `config/automations.yaml` je aktuálně výchozí položka pro kontrolu startu systému:

```yaml
- id: maturita_haos_startup_check
  alias: "Maturita - kontrola startu HAOS"
  description: "Zapíše do záznamu událostí, že Home Assistant naběhl a YAML automatizace fungují."
  triggers:
    - trigger: homeassistant
      event: start
  actions:
    - action: logbook.log
      data:
        name: "Maturita"
        message: "HAOS start OK - automatizace z automations.yaml jsou aktivní."
  mode: single
```

Návrh cílové lokální automatizace pro Raspberry Pi Pico W (zatím v přípravě / k ověření entity):

```yaml
- id: "maturita_pico_w_led_lokalni_test"
  alias: "Maturita – lokální spínání LED na Pico W"
  description: "Ověřovací automatizace pro 2. kontrolní bod: lokální akce a zápis do logbooku."
  mode: single
  trigger:
    - platform: sun
      event: sunset
      offset: "-00:15:00"
  condition: []
  action:
    - action: switch.turn_on
      target:
        entity_id: switch.rppicow_moje_palubni_led
    - action: logbook.log
      data:
        name: "Maturita"
        message: "Lokální automatizace sepla LED na Pico W."
```

## 7. Průběh řešení, chyby a zátěž v praxi (deníkový přehled)

Když se teď zpětně podívám na to, kolik práce za druhým kontrolním bodem reálně je, je zajímavé, že většinu času nezabralo samotné psaní textu. Mnohem víc energie šlo do drobných věcí okolo: přejmenování souborů, opravování rozbitých cest v Markdownu, zjišťování, proč nejdou aktualizace, proč mi ESPHome hází chybu na prázdném řádku nebo jak vlastně funguje normostrana a co všechno má být součástí dokumentace.

Abych to měl přehledně na jednom místě, shrnul jsem hlavní problémy, na které jsem zatím narazil, a jak jsem k nim přistoupil:

* **Kaskáda routerů a dvojitý NAT:** Zjistil jsem, že právě tohle mi komplikuje odchozí DNS a HTTPS aktualizace. Nechtěl jsem ale narychlo rozbíjet domácí síť, takže řešení odkládám na vhodný čas a zatím jedu lokálně.
* **Nepořádek v původní struktuře repozitáře:** Musel jsem všechny fotky i texty přetřídit do podsložek `config/`, `network/`, `cad/` a `docs/` a opravit odkazy v `README.md` i dokumentech pro 1. bod.
* **Ladění ESPHome a práce s tajemstvími:** Narazil jsem na prázdné `encryption:` u OTA a uvědomil jsem si, že si musím mnohem víc hlídat hesla a klíče v YAML souborech před jejich nahráním na GitHub.
* **Nejistota kolem rozsahu a automatizace:** Zpočátku jsem si nebyl jistý, co všechno psát do 7–8 normostran a jestli obyčejné rozsvícení LED na Pico W stačí jako první automatizace. Nakonec mi došlo, že poctivý popis reálného stavu, chyb a postupů má mnohem větší hodnotu než obecná omáčka.

| Oblast | Aktuální stav | Poznámka / další krok |
| :--- | :--- | :--- |
| Repozitář a struktura | Hotovo | Složky `config/`, `network/`, `cad/`, `docs/` a opravené cesty |
| Síťová kaskáda (O2 + MikroTik) | S limitem | Dvojitý NAT / DNS; exporty v `network/`, přepojení k O2 (domácí router) v pořádku |
| 1\. automatizace | Připravena | finální výpis v `config/automations.yaml` |

## 8. Závěr a plán do 3. kontrolního bodu

Celkově mám z druhého kontrolního bodu dobrý pocit hlavně v tom, že projekt stojí na reálně funkčním lokálním základu a v repozitáři už je konečně pořádek. Nesnažím se skrývat, že síťová kaskáda s dvojitým NATem mě v nijak neopmezuje, ale mám to pojmenované a vím, jak na to navázat. Do 3. kontrolního bodu mě teď zatím zůstává v plánu doplnění výsledků do dokumentů, přidání fotky routeru do `network/`, dočištění a zabezpečení zbylých starších souborů, vložení finálního kódu automatizace a navázání přehlednějším dashboardem v Home Assistantu.