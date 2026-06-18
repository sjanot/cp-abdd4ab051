# Cenová ponuka — Integrácia e-fakturácie (SK 2027) so systémom SAP

**Dodávateľ:** Štefan Janoťák / IT-DK (it-dk.sk) — info@it-dk.sk
**Odberateľ:** Miba Sinter Slovakia s.r.o.
Nábrežie Oravy 2222, 026 01 Dolný Kubín · IČO: 00694321 · DIČ: 2020424318 · IČ DPH: SK2020424318
**Dátum:** 18. 06. 2026
**Platnosť ponuky:** 30 dní

---

## 1. Východisková situácia

Od **1. 1. 2027** (zákon č. 385/2025 Z. z., novela zákona o DPH) bude pre tuzemských platiteľov DPH povinná **štruktúrovaná elektronická faktúra** vo formáte **EN 16931 / Peppol BIS 3.0**, doručovaná cez sieť **OpenPeppol** prostredníctvom certifikovaného „digitálneho poštára" (Access Point). Údaje na **Finančnú správu (IS EFA)** odosiela **automaticky poštár**, nie účtovný softvér firmy.

- Lehoty: dodávateľ pri vystavení / max. 15 dní, odberateľ do 5 dní.
- Pokuty za nesplnenie až do **10 000 €**.

**Problém:** Natívny modul SAP pre túto agendu (SAP Document and Reporting Compliance – DRC) je licenčne aj implementačne **veľmi nákladný** (licencie + konzultačná implementácia, rádovo desiatky tisíc €) a viaže firmu na drahý SAP ekosystém. V koncernovom prostredí navyše znamená zásah do centrálnej SAP šablóny, koordináciu s centrálou a dlhý rollout — pre splnenie čisto **slovenskej** zákonnej povinnosti neúmerne ťažký proces.

**Naše riešenie:** Ľahký integračný **konektor (middleware)** medzi SAP a certifikovaným poštárom **ePošťák**, ktorý zabezpečí celý zákonný tok bez nákupu SAP DRC modulu a **bez zásahu do koncernovej SAP šablóny**.

---

## 2. Navrhovaná architektúra

```
                ┌──────────────┐     UBL/Peppol BIS 3.0      ┌──────────────┐
   SAP  ───────▶│   KONEKTOR   │──────── REST API ──────────▶│   ePošťák    │──▶ Peppol sieť
 (faktúry)      │ (middleware) │◀───── stav / potvrdenie ────│ (cert. AP)   │──▶ FS / IS EFA
                └──────────────┘                             └──────────────┘
        ▲   stav doručenia / chyby zapísané späť do SAP / reportu
```

**Tok odoslanej faktúry (outbound):**
1. SAP vystaví faktúru → konektor prevezme dáta (IDoc INVOIC02 / OData / RFC-BAPI / riadený export — podľa verzie SAP).
2. Konektor transformuje na **UBL XML EN 16931 / Peppol BIS 3.0**, validuje schému.
3. Odošle cez **ePošťák REST API** (OAuth2/JWT) → doručenie cez Peppol + **automatický FS reporting**.
4. Stav doručenia / odmietnutia zapíše späť (status do SAP alebo prehľadový dashboard + notifikácia).

**Tok prijatej faktúry (inbound, voliteľné):**
- ePošťák prijme Peppol faktúru → konektor stiahne, zvaliduje a založí do SAP (IDoc inbound / BAPI), odošle 5-dňové potvrdenie.

### Prečo ePošťák ako poštár
- Jediný certifikovaný SK poštár s verejným **integrátorským API cenníkom**: **klientska firma neplatí fix** poplatok, účtuje sa za dokument.
- REST API, UBL XML, Peppol BIS 3.0, AS4, **sandbox zdarma**, ostré účtovanie až od 1. 6. 2027 → **celý vývoj a testovanie prebehne bez nákladov na poštára**.

---

## 3. Rozsah dodávky

### Variant A — Odosielanie faktúr (outbound)  *(odporúčaný štart)*
| # | Položka |
|---|---------|
| A1 | Analýza a špecifikácia (verzia SAP, spôsob napojenia, dátový mapping) |
| A2 | Konektor: prevzatie dát zo SAP + transformácia na UBL EN 16931 / Peppol BIS 3.0 |
| A3 | Validácia faktúry (schéma + biznis pravidlá) pred odoslaním |
| A4 | Integrácia na ePošťák REST API (odoslanie + FS reporting) |
| A5 | Spätný zápis stavu (doručené / chyba) + prehľad a notifikácie pri zlyhaní |
| A6 | Testovanie v sandboxe, nasadenie do produkcie, dokumentácia, zaškolenie |

### Variant B — Obojsmerne (outbound + príjem faktúr)  *(odporúčaný pre Miba)*
- Všetko z Variantu A **+** príjem Peppol faktúr a ich automatické založenie do SAP + 5-dňové potvrdenie odberateľa.
- Pre výrobný závod tejto veľkosti (Miba Sinter Slovakia, tržby ~106 mil. €, prášková metalurgia — sintrované komponenty pre motory, prevodovky a tlmiče) je obojsmerný tok prirodzený — vysoký objem prijatých dodávateľských faktúr aj odoslaných faktúr odberateľom.

> **Poznámka k SAP napojeniu:** Závody automotive dodávateľov tejto veľkosti v koncernovom SAP spravidla už používajú **EDI / IDoc INVOIC** voči zákazníkom. Ak je to aj prípad Miba, konektor vie **opätovne využiť existujúci IDoc výstup** zo SAP → minimálny zásah do koncernovej šablóny a nižšia cena vývoja. Overíme pri analýze.

---

## 4. Cenová kalkulácia

> Ceny sú orientačné pre štandardný rozsah; finálna cena sa potvrdí po analýze (A1) podľa verzie SAP (ECC vs. S/4HANA) a zvoleného spôsobu napojenia.

### Jednorazová implementácia
| Položka | Variant A | Variant B |
|---|---:|---:|
| Analýza a špecifikácia | 1 200 € | 1 200 € |
| Vývoj konektora (transformácia + integrácia) | 6 500 € | 10 500 € |
| Validácia, spätný zápis stavu, monitoring | 1 800 € | 2 600 € |
| Testovanie, nasadenie, dokumentácia, zaškolenie | 1 500 € | 2 000 € |
| **Spolu jednorazovo (bez DPH)** | **11 000 €** | **16 300 €** |

### Prevádzka (mesačne)
| Položka | Cena |
|---|---:|
| Podpora, monitoring, legislatívne aktualizácie (SLA) | od **120 €/mes.** |
| Poplatok poštárovi ePošťák (preúčtovanie 1:1) | ~0,06–0,10 € / dokument *(podľa objemu, účtuje ePošťák od 1. 6. 2027)* |

### Porovnanie s natívnym SAP modulom (SAP DRC)

SAP ponúka na túto agendu vlastný modul **SAP Document and Reporting Compliance (DRC)** — predtým eDocument / SAP DRC. Je to plnohodnotné riešenie, ale pre závod veľkosti Miba znamená:

| | SAP DRC (natívny modul) | Náš konektor + ePošťák |
|---|---|---|
| Licencia | Samostatná licencia SAP DRC + Peppol Exchange (ročný poplatok) | Žiadna licencia modulu |
| Implementácia | SAP konzultanti + koordinácia s centrálou, rádovo **desiatky tisíc €** | 16 300 € jednorazovo (Variant B) |
| Zásah do koncernu | Úprava centrálnej SAP šablóny, dlhý rollout | Lokálny, bez zásahu do koncernovej šablóny |
| Poštár / Access Point | SAP Business Network / partner — vyššie poplatky | ePošťák — od 0,06–0,10 €/dokument, klient bez fixu |
| Viazanosť | Viazané na SAP licenčný a upgrade cyklus | Nezávislé, ľahko udržiavateľné |
| Údržba | SAP ročné maintenance (% z licencie) | od 120 €/mes. SLA |

**Záver:** SAP DRC je technicky korektná cesta, ale **predražená** pre potreby Miba — rovnaký zákonný výsledok (Peppol BIS 3.0 + automatický FS reporting) dosiahneme cez ľahký konektor napojený na existujúce dáta/IDoc zo SAP a certifikovaného poštára ePošťák, za zlomok nákladov, bez novej SAP licencie a bez zásahu do koncernovej SAP šablóny.

---

## 5. Nasadenie a prevádzka

Konektor sa nasadzuje **on-premise — priamo v infraštruktúre Miba**, ako Docker kontajner / VM vedľa systému SAP.

- **Citlivé dáta neopúšťajú sieť Miba.** Smerom von ide len hotová Peppol XML faktúra cez šifrované HTTPS spojenie na API poštára ePošťák. Žiadne fakturačné ani finančné dáta sa neukladajú u dodávateľa ani na externom cloude.
- **Napojenie na SAP v rámci internej siete (LAN)** — bez vystavovania SAP do internetu.
- **Požiadavky na prostredie (poskytne Miba):** 1 VM / kontajner — cca 2 vCPU, 4 GB RAM, ~20 GB disk, Linux + Docker; odchádzajúce HTTPS (443) na ePošťák; sieťový prístup ku SAP.
- **Alternatíva:** ak Miba prevádzkuje **S/4HANA na RISE (cloud)** alebo centrálny koncernový SAP, konektor nasadíme do toho istého cloud tenantu (Azure/AWS) alebo do lokálnej DMZ závodu — logika ostáva rovnaká.

> Presné umiestnenie sa potvrdí v analýze (A1) podľa toho, kde a ako beží SAP (lokálny on-prem ECC vs. centrálny S/4HANA RISE).

---

## 6. Bezpečnosť

- **Dáta zostávajú u Miba** — konektor beží v ich sieti, dodávateľ nemá prístup k produkčným dátam.
- **Šifrovaná komunikácia** — TLS/HTTPS pri spojení na ePošťák; voči SAP interné zabezpečené protokoly.
- **Autentifikácia API** — OAuth2 / JWT voči ePošťáku; prístupové tajomstvá uložené bezpečne (env / secrets vault), nikdy v kóde ani v repozitári.
- **Najmenšie potrebné oprávnenia** — servisné konto do SAP len na čítanie/zápis faktúr, nič nad rámec.
- **Auditná stopa** — log každej odoslanej/prijatej faktúry a jej stavu (kedy, čo, výsledok) pre dohľadateľnosť a kontrolu FS.
- **Validácia pred odoslaním** — schéma EN 16931 + biznis pravidlá, aby sa von nedostala chybná faktúra.
- **GDPR / zhoda** — minimalizácia dát, žiadne zbytočné kopírovanie; spracovanie ostáva v rámci Miba. FS reporting zabezpečuje certifikovaný poštár (ePošťák).
- **Zálohovanie a obnova** — konfigurácia a fronta dokladov zálohované, pri výpadku poštára automatické opakovanie odoslania (retry).

---

## 7. Harmonogram

| Fáza | Trvanie |
|---|---|
| Analýza a špecifikácia | 1 týždeň |
| Vývoj a interné testy (sandbox ePošťák) | 3–5 týždňov (podľa variantu) |
| Akceptačné testy + nasadenie | 1–2 týždne |
| **Celkovo** | **5–8 týždňov** |

Vzhľadom na účinnosť od 1. 1. 2027 odporúčame štart implementácie najneskôr v **3. kvartáli 2026** (rezerva na testovanie naprieč reálnymi odberateľmi a prípadnú koordináciu s koncernom).

---

## 8. Predpoklady a poznámky
- Odporúčaný rozsah: **Variant B (obojsmerne)**. Predpokladaný objem **do 1 000 dokladov/mes.** → poplatok poštárovi ~0,10 €/dokument. Pri vyššom reálnom objeme klesá jednotková cena (0,08 € nad 1 000, 0,06 € nad 2 000).
- Cena vychádza z napojenia na jednu inštanciu SAP a štandardný typ faktúry (tuzemské B2B). Cezhraničné / vnútrokoncernové / špecifické doklady po dohode.
- Odberateľ zabezpečí prístup k SAP (testovacie prostredie + údaje pre napojenie) a registráciu u poštára ePošťák.
- Konečné potvrdenie: **FS reporting (IS EFA) je súčasťou API toku ePošťák** — overíme písomne pri analýze.
- Ceny sú bez DPH.

---

## 9. Ďalší krok
Po odsúhlasení rozsahu spustíme **analýzu (A1)**, ktorej výstupom je presná technická špecifikácia a fixná cena implementácie.

*Kontakt: Štefan Janoťák — info@it-dk.sk*
