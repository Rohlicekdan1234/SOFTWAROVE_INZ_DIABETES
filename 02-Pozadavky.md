# 2 Požadavky

Tato kapitola shrnuje požadavky na navrhovaný telemedicínský systém a popisuje, jak s ním budou jednotliví uživatelé pracovat. Úplná specifikace obsahuje přes 130 očíslovaných požadavků a je uložena v samostatném dokumentu `analyza_pozadavku.md`. Zde uvádíme jen ty nejdůležitější, které přímo určují podobu systému, a ostatní stručně shrnujeme. Druhá část kapitoly představuje diagramy případů užití, které ukazují, kdo a jak bude systém používat.

## 2.1 Uživatelé a rozsah systému

Systém má pět typů lidských uživatelů a jeden externí systém. **Pacient** používá mobilní aplikaci ke sběru a prohlížení svých dat a ke komunikaci s lékařem. **Lékař** (diabetolog nebo praktický lékař) ve webovém portálu sleduje přiřazené pacienty, nastavuje jim cílové hodnoty a odesílá data do NIS. **Sestra** má k pacientům podobný přístup jako lékař, zpracovává běžná upozornění a komunikuje s pacienty, ale nemůže měnit léčbu. **Pečovatel** je volitelná role pro rodinného příslušníka, kterého pacient může pověřit sledováním vybraných údajů. **Administrátor** spravuje uživatele a oprávnění, ale ke zdravotním datům přístup nemá. Posledním aktérem je **nemocniční informační systém (NIS)**, se kterým systém vyměňuje data přes standard HL7 FHIR.

Rozsah systému jsme záměrně omezili na sledování pacientů, u kterých už byl DM2 diagnostikován. Systém přebírá glykémie z glukometru a data o aktivitě z telefonu, vyhodnocuje je, upozorňuje na rizika, umožňuje komunikaci mezi pacientem a lékařem a předává data do NIS. Mimo rozsah zůstává řízení inzulinových pump, kontinuální monitorování glukózy (CGM), videokonzultace, elektronické předepisování léků a diagnostika diabetu. CGM a videokonzultace jsou kandidáty pro další verze.

## 2.2 Funkční požadavky

Funkční požadavky jsou rozdělené podle pěti komponent systému: mobilní aplikace, webového API, databáze, webového portálu a FHIR integrátoru. Samostatnou skupinu tvoří pravidla pro vyhodnocení dat a generování upozornění. Každý požadavek má identifikátor (např. `FR-MOB-010`) a prioritu podle metody MoSCoW: M (Must, nezbytné), S (Should, důležité), C (Could, žádoucí) a W (Won't, tentokrát ne).

Jádrem celého systému je spolehlivý sběr dat. Hlavní slabinou současného stavu jsou neúplné záznamy a ruční přepisování, proto mají nejvyšší prioritu požadavky na automatický přenos glykémií z glukometru a na to, aby se žádné měření neztratilo ani nezapočítalo dvakrát. Druhou klíčovou oblastí je včasné odhalení rizikových hodnot a třetí bezpečný přístup ke zdravotním datům. V tabulce 2.1 je výběr požadavků, které považujeme za nejdůležitější.

*Tabulka 2.1 – Vybrané klíčové funkční požadavky*

| ID | Požadavek | Priorita |
|---|---|---|
| FR-MOB-010 | Spárování glukometru přes Bluetooth Low Energy (standardní Glucose Profile). | M |
| FR-MOB-011 | Automatické stažení nových měření z glukometru (hodnota, čas, sekvenční číslo). | M |
| FR-MOB-012 | Ochrana proti duplicitnímu importu téhož měření. | M |
| FR-MOB-020 | Import dat o aktivitě z Apple HealthKit a Google Health Connect po udělení oprávnění. | M |
| FR-MOB-044 | Offline režim – uložení měření v telefonu a pozdější synchronizace. | M |
| FR-MOB-050 | Okamžité upozornění pacienta na hypoglykémii s doporučeným postupem. | M |
| FR-API-003 | Řízení přístupu podle rolí; lékař vidí pouze přiřazené pacienty. | M |
| FR-API-008 | Záznam každého přístupu ke zdravotním datům do auditního logu. | M |
| FR-ALR-001 | Vyhodnocení každého nového měření vůči individuálním cílům pacienta do 60 s. | M |
| FR-ALR-005 | Lékař může upravit prahové hodnoty a pravidla pro konkrétního pacienta. | M |
| FR-WEB-010 | Seznam pacientů seřaditelný podle rizika (počet a závažnost otevřených alertů). | M |
| FR-INT-002 | Převod glykémií na FHIR zdroj `Observation` s kódem LOINC a jednotkami UCUM. | M |
| FR-INT-008 | Asynchronní fronta zpráv do NIS se zaručeným doručením a bez duplicit. | M |

Ostatní požadavky na **mobilní aplikaci** doplňují tento základ. Aplikace umožní ruční zadání glykémie jako zálohu pro glukometry bez Bluetooth, přiřazení kontextu měření (nalačno, po jídle apod.) a záznam léků, hmotnosti, krevního tlaku a jídla. Pacientovi zobrazí grafy a základní statistiky, například průměr, podíl hodnot v cílovém rozmezí a počet hypoglykémií. Bude obsahovat připomínky měření a užití léků, zabezpečené zprávy s ošetřujícím týmem, PDF reporty a správu souhlasů se sdílením dat včetně jejich odvolání a exportu vlastních dat. Přihlášení probíhá přes OAuth 2.0 s vícefaktorovým ověřením. Pacient se do systému registruje pomocí aktivačního QR kódu od lékaře.

**Webové API** poskytuje zdokumentované REST rozhraní (OpenAPI 3). Ověřuje uživatele, kontroluje vstupní data (rozsahy, jednotky, čas), přijímá měření v dávkách a omezuje počet požadavků. **Databáze** musí zajistit transakční konzistenci, šifrování dat, neměnný auditní log, pravidelné zálohy a historii změn, takže žádná klinická hodnota se nesmí nevratně přepsat. **Webový portál** kromě přehledu pacientů nabízí detail pacienta s grafy glykémie, aktivity a medikace, frontu alertů k potvrzení a vyřešení, klinické poznámky, komunikaci s pacientem, PDF reporty a ruční odeslání dat do NIS. **FHIR integrátor** kromě odesílání měření umí načíst z NIS demografické údaje, diagnózu, medikaci a poslední hodnotu HbA1c. Při nedostupnosti NIS opakuje odeslání a každou výměnu dat zaznamená do auditu.

Samostatnou skupinu tvoří pravidla **vyhodnocení dat**. Výchozí prahové hodnoty vycházejí z doporučení ADA [3] a lékař je může pro každého pacienta upravit. Upozornění mají čtyři úrovně závažnosti. Ty nejzávažnější se zdravotníkům doručují okamžitě, méně závažné se shrnují do denního přehledu, aby personál nebyl zahlcen (tzv. alert fatigue). Výběr pravidel ukazuje tabulka 2.2.

*Tabulka 2.2 – Vybraná pravidla pro generování upozornění*

| Situace | Výchozí podmínka | Závažnost |
|---|---|---|
| Hypoglykémie 2. stupně | glykémie < 3,0 mmol/l | vysoká |
| Opakované hypoglykémie | ≥ 2 hypoglykémie za 7 dní | vysoká |
| Hypoglykémie 1. stupně | glykémie < 3,9 mmol/l | střední |
| Výrazná hyperglykémie | glykémie > 13,9 mmol/l | střední |
| Výpadek dat | žádné měření déle než 5 dní | nízká |
| Nízká aktivita | < 50 % doporučené týdenní aktivity 2 týdny po sobě | informativní |

Systém přitom neslouží pro tísňové situace. Zdravotníci nemusí reagovat nepřetržitě, a proto aplikace musí pacienta na tuto skutečnost výslovně upozornit a v akutním stavu mu nabídnout volání na linku 155.

## 2.3 Nefunkční požadavky

Systém pracuje se zdravotními údaji, které patří mezi nejcitlivější kategorii osobních dat. Většina nefunkčních požadavků se proto týká bezpečnosti a spolehlivosti. Druhou důležitou oblastí je použitelnost, protože pacienti s DM2 jsou často starší 50 let a nemusí mít s chytrým telefonem velké zkušenosti. Nejdůležitější nefunkční požadavky shrnuje tabulka 2.3.

*Tabulka 2.3 – Vybrané nefunkční požadavky*

| ID | Požadavek | Priorita |
|---|---|---|
| NFR-SEC-001 | Veškerá komunikace šifrována pomocí TLS 1.2+ (preferováno TLS 1.3). | M |
| NFR-SEC-002 | Šifrování dat v klidu na serveru i v telefonu. | M |
| NFR-SEC-003 | Vícefaktorové ověření pro zdravotnický personál. | M |
| NFR-SEC-010 | Push notifikace nesmí obsahovat zdravotní údaje. | M |
| NFR-PERF-005 | Alert vysoké závažnosti doručen personálu do 5 minut od přijetí měření. | M |
| NFR-AVL-001 | Dostupnost API a portálu alespoň 99,5 % měsíčně. | M |
| NFR-AVL-003 | Mobilní aplikace nesmí ztratit žádné měření při výpadku sítě nebo serveru. | M |
| NFR-USA-001 | Aplikace srozumitelná i pro starší pacienty (velké písmo, vysoký kontrast, jednoduché ovládání). | M |

Další nefunkční požadavky se týkají výkonu (95 % požadavků API vyřízeno do 500 ms, dashboard s 500 pacienty načten do 3 s), škálovatelnosti (5 000 pacientů v první fázi, výhledově 50 000) a obnovy po havárii (ztráta dat nejvýše 15 minut, obnova do 4 hodin). Rozhraní musí splňovat přístupnost podle WCAG 2.1 AA, aplikace musí podporovat iOS 16+ a Android 10+ a portál aktuální verze běžných prohlížečů. Z hlediska vývoje požadujeme automatizované testy s pokrytím alespoň 80 % kritické logiky, tedy vyhodnocení alertů a mapování na FHIR, dále CI/CD s oddělenými prostředími a testovací prostředí bez reálných dat pacientů.

## 2.4 Legislativní požadavky a integrace s NIS

Legislativa výrazně ovlivňuje návrh systému. Podle GDPR [8] jsou zdravotní údaje zvláštní kategorií osobních údajů, a proto je nutné provést posouzení vlivu na ochranu osobních údajů (DPIA), uplatnit princip privacy by design a zajistit práva pacienta na přístup k údajům, jejich opravu, výmaz a přenositelnost. Software, který vyhodnocuje zdravotní data a generuje klinická upozornění, bude podle nařízení MDR [9] pravděpodobně zdravotnickým prostředkem třídy IIa. To s sebou nese povinnost řídit rizika podle ISO 14971 a vést vývoj podle IEC 62304. Dále je potřeba respektovat zákon o kybernetické bezpečnosti (směrnice NIS2), předpisy o zdravotnické dokumentaci, zákon č. 325/2021 Sb. o elektronizaci zdravotnictví [4] a požadavek, aby data byla uložena v EU.

Integrace s NIS probíhá podle standardu HL7 FHIR R4 [5]. Interní data se převádějí na standardní FHIR zdroje: pacient na `Patient`, glykémie a údaje o aktivitě na `Observation` s kódy LOINC, rizikové nálezy na `Flag` a souhrnný report na `DiagnosticReport`. Konkrétní profily a kódy bude nutné ověřit s dodavatelem NIS a s českými národními FHIR profily. Kompletní mapovací tabulka je v dokumentu `analyza_pozadavku.md`, kapitola 5.

Dokument s požadavky dále obsahuje omezení a předpoklady projektu, analýzu rizik a jedenáct akceptačních kritérií, podle kterých se ověří splnění klíčových požadavků. Jedno z nich například zní: „při zadání glykémie 2,8 mmol/l se pacientovi okamžitě zobrazí doporučený postup a do 5 minut vznikne na portálu alert vysoké závažnosti“.

## 2.5 Případy užití

Funkční požadavky popisují, *co* má systém umět. Případy užití (use cases) ukazují, *kdo* a *proč* danou funkci používá. Celkem jsme identifikovali 16 hlavních případů užití (UC-01 až UC-16). Kdybychom je všechny i s jejich rozšířeními vložili do jednoho diagramu, byl by nepřehledný. Proto jsme je rozdělili do šesti diagramů: jeden přehledový a pět detailních, každý pro jednu část systému. Toto členění odpovídá architektuře, takže každý diagram může sloužit jako podklad pro vývoj konkrétní komponenty. Všechny diagramy jsou ve složce `usecase_diagramy/`.

V diagramech používáme standardní vztahy jazyka UML. Vztah **«include»** označuje krok, který je vždy součástí jiného případu užití. Například každé měření, ať už přenesené automaticky, nebo zadané ručně, se vždy uloží a vyhodnotí. Vztah **«extend»** označuje volitelné nebo podmíněné chování, u kterého je podmínka uvedena v hranatých závorkách, například `[glykémie < 3,9 mmol/l]`. Lékař a sestra jsou zobecněni do společného aktéra **Zdravotník**, protože většinu činností na portálu vykonávají stejně. Lékař má navíc oprávnění, která se týkají léčby. Glukometr, HealthKit/Health Connect, NIS a časovač jsou v diagramech znázorněny jako externí aktéři se stereotypem.

**Přehled systému** (`usecase_diagramy/uc_00_prehled_systemu.png`) zobrazuje všech 16 případů užití a jejich aktéry na jednom místě. Slouží k rychlé orientaci a ukazuje, že na pacientovi stojí sběr dat, kdežto zdravotníci data zpracovávají. Zároveň ukazuje, že ruční i automatické zadání měření vede ke stejnému vyhodnocení (UC-07).

![Diagram případů užití – přehled systému](usecase_diagramy/uc_00_prehled_systemu.png)

*Obrázek 2.1 – Přehledový diagram případů užití*

**Mobilní aplikace – sběr dat** (`usecase_diagramy/uc_01_mobilni_aplikace_sber_dat.png`) rozpracovává UC-02 až UC-05. Tento diagram je klíčový, protože pokrývá hlavní přínos systému oproti papírovému deníčku. Ukazuje, že automatická synchronizace i ruční zadání vedou ke společnému kroku „Uložení měření glykémie“, jehož součástí je přiřazení kontextu a synchronizace se serverem. Dvě rozšíření zachycují kritické situace: při hypoglykémii aplikace zobrazí doporučený postup a bez připojení uloží data do offline fronty. Tím jsou v diagramu přímo vidět požadavky FR-MOB-050 a NFR-AVL-003.

**Mobilní aplikace – účet, přehled a komunikace** (`usecase_diagramy/uc_02_mobilni_aplikace_ucet_komunikace.png`) zahrnuje registraci pomocí QR kódu, přihlášení s MFA, zobrazení dat a trendů, připomínky, komunikaci s ošetřujícím týmem, reporty a správu souhlasů. Diagram jsme oddělili od sběru dat, protože jde o funkce, které pacient používá méně často a které se týkají hlavně účtu a ochrany dat. Je zde také jediné místo, kde vystupuje pečovatel. Z diagramu je vidět, že registrace vždy zahrnuje udělení souhlasu se zpracováním údajů a že komunikaci lze v akutním stavu rozšířit o volání linky 155.

**Webový portál pro zdravotníky** (`usecase_diagramy/uc_03_webovy_portal.png`) popisuje práci lékaře, sestry a administrátora. Zobecnění na aktéra Zdravotník ukazuje, které činnosti (dashboard, detail pacienta, zpracování alertu, komunikace) mohou dělat obě role. Činnosti, které ovlivňují léčbu nebo dokumentaci, jako nastavení cílových rozmezí, zápis klinické poznámky, zařazení pacienta do programu a odeslání dat do NIS, jsou vyhrazeny lékaři. Administrátor má pouze správu uživatelů, rolí a prohlížení auditního logu, což odpovídá principu nejnižších oprávnění.

**Vyhodnocení dat a alerty** (`usecase_diagramy/uc_04_vyhodnoceni_a_alerty.png`) rozkládá případ UC-07, tedy serverovou logiku bez přímé interakce s uživatelem. Vyhodnocení spouští buď příjem nového měření z mobilní aplikace, nebo časovač při plánované analýze trendů. Každé vyhodnocení vždy zahrnuje deduplikaci, zápis do auditního logu a notifikaci zdravotníků. Push notifikace pacientovi, upozornění pečovatele a eskalace nezpracovaného alertu po 4 hodinách jsou podmíněná rozšíření. Diagram tak ukazuje, jak návrh řeší riziko přehlcení personálu i riziko, že závažný alert zůstane bez reakce.

**Integrace s NIS** (`usecase_diagramy/uc_05_integrace_nis.png`) popisuje FHIR integrátor a případy UC-12 a UC-13. Odeslání dat do NIS vždy zahrnuje identifikaci pacienta, převod na FHIR zdroje a validaci proti profilům. Spustit ho může lékař ručně nebo časovač v pravidelné dávce. Rozšíření „opakované odeslání“ a „přesun do chybové fronty“ zachycují chování při nedostupnosti NIS a ukazují, proč je v těchto případech zapojen administrátor. Opačný směr, tedy import demografických a klinických dat z NIS, lze rozšířit o odběr změn pomocí FHIR Subscription.

Pro tři nejdůležitější případy užití (UC-03 automatická synchronizace glykémií, UC-07 vyhodnocení dat a UC-12 odeslání dat do NIS) jsou v dokumentu `analyza_a_navrh_systemu.md` (kapitola 7.2) podrobně popsány předpoklady, hlavní a alternativní scénáře a výsledek. Tyto scénáře budou sloužit jako výchozí podklad pro testování systému.
