# 1 Úvod

## 1.1 Úvod do problematiky

Diabetes mellitus patří mezi nejrozšířenější chronická onemocnění současnosti. Podle Mezinárodní diabetologické federace (IDF) žije na světě přibližně 589 milionů dospělých s diabetem a jejich počet má do roku 2050 stoupnout až na 853 milionů [1]. V České republice se s diabetem léčí více než milion osob, tedy zhruba každý desátý obyvatel [2]. Naprostou většinu, přibližně 90 % případů, tvoří diabetes mellitus 2. typu (DM2), který úzce souvisí s životním stylem, nadváhou, nedostatkem pohybu a stárnutím populace [1].

Na rozdíl od diabetu 1. typu se DM2 rozvíjí pozvolna a v počátečních fázích často nemá výrazné příznaky. Jeho léčba je dlouhodobá a z velké části závisí na samotném pacientovi. Kromě medikace hrají zásadní roli režimová opatření, především úprava stravy a pravidelná fyzická aktivita. Aby bylo možné léčbu správně nastavit a průběžně upravovat, je nutné pravidelně sledovat hladinu glukózy v krvi (glykémii). Nedostatečně kompenzovaný diabetes vede k závažným dlouhodobým komplikacím, jako je poškození cév, ledvin, očí a nervů, a zvyšuje riziko srdečního infarktu či cévní mozkové příhody [3]. Akutním nebezpečím jsou naopak epizody hypoglykémie, které mohou nastat zejména u pacientů léčených inzulinem nebo některými perorálními antidiabetiky [3].

Péče o pacienty s DM2 tak klade značné nároky jak na pacienty, tak na zdravotnický systém. Diabetologické ambulance a praktičtí lékaři pečují o velký počet pacientů a kapacita personálu je omezená. Zároveň se zdravotnictví postupně digitalizuje: většina pacientů dnes vlastní chytrý telefon, běžně se používají chytré hodinky a fitness náramky měřící pohybovou aktivitu a moderní glukometry umožňují přenos naměřených hodnot přes Bluetooth. V České republice navíc vytváří právní rámec pro elektronické zdravotnictví a telemedicínu zákon č. 325/2021 Sb., o elektronizaci zdravotnictví [4]. Tyto okolnosti otevírají prostor pro telemedicínská řešení, která umožňují sledovat zdravotní stav pacienta na dálku a průběžně, nikoliv pouze při občasné návštěvě ordinace.

## 1.2 Řešený problém

Současná péče o pacienty s DM2 má několik slabých míst. Pacient si glykémii měří glukometrem doma, ale naměřené hodnoty si zapisuje do papírového deníčku, nebo zůstávají pouze v paměti přístroje. Záznamy bývají neúplné, nepřesné a pro lékaře obtížně čitelné. Lékař se k datům dostane typicky až při plánované kontrole, která probíhá zpravidla jednou za tři až šest měsíců. Rizikové stavy, jako opakované hypoglykémie nebo dlouhodobě zvýšené hodnoty glykémie, jsou proto často odhaleny se značným zpožděním.

Dalším problémem je roztříštěnost dat. Údaje o pohybové aktivitě pacienta jsou uloženy v chytrém telefonu nebo hodinkách, ale ošetřující lékař k nim nemá přístup. Nelze tak jednoduše posoudit, jak se změna životního stylu projevuje na kompenzaci diabetu. Naměřené hodnoty se navíc do nemocničního informačního systému (NIS) přepisují ručně, což je časově náročné a náchylné k chybám. Mezi jednotlivými kontrolami chybí i pohodlný a bezpečný komunikační kanál mezi pacientem a lékařem, což může snižovat motivaci pacienta a jeho adherenci k léčbě.

Cílem tohoto projektu je proto navrhnout telemedicínský systém, který tyto problémy řeší. Systém se skládá z mobilní aplikace pro pacienta, zabezpečeného webového API, databáze, webového portálu pro lékaře a integrátoru pro komunikaci s NIS pomocí standardu HL7 FHIR [5]. Mobilní aplikace automaticky přebírá naměřené hodnoty z glukometru a údaje o fyzické aktivitě z telefonu (Health Connect, Apple HealthKit) [6, 7]. Data se bezpečně ukládají na server, kde se průběžně vyhodnocují, a v případě rizikových hodnot systém upozorní pacienta i lékaře. Lékař má k dispozici přehledný portál se svými pacienty, grafy vývoje glykémie a aktivity a vybraná data může bez ručního přepisu předat do NIS. Celé řešení musí zároveň respektovat požadavky na ochranu zdravotních údajů (GDPR) [8], kybernetickou bezpečnost a regulaci zdravotnických prostředků (MDR) [9].

## 1.3 Přehled současných řešení

Na trhu již existuje řada aplikací a platforem pro podporu pacientů s diabetem. Lze je rozdělit do několika skupin.

**Platformy výrobců glukometrů a senzorů.** Výrobci zdravotnických prostředků nabízejí vlastní ekosystémy, například LibreView a aplikaci FreeStyle LibreLink od společnosti Abbott, Dexcom Clarity od společnosti Dexcom, CareLink od Medtronicu nebo aplikace Accu-Chek od společnosti Roche [10–13]. Tato řešení umožňují pohodlný přenos dat a jejich sdílení s lékařem a nabízejí kvalitní vizualizace. Jsou však vázána na zařízení konkrétního výrobce a jsou zaměřena především na kontinuální monitorování glukózy (CGM) a inzulinovou léčbu, tedy hlavně na pacienty s diabetem 1. typu. Většina pacientů s DM2 přitom používá klasické glukometry a CGM senzory jim nebývají běžně hrazeny.

**Univerzální diabetické aplikace.** Do této skupiny patří například mySugr [14] nebo platforma Glooko (dříve také Diasend) [15], které podporují zařízení více výrobců a slouží jako elektronický deník glykémií, stravy a medikace. Jejich výhodou je jednoduchost a dostupnost pro pacienta. Propojení s lékařem je ale často omezené nebo dostupné jen v placené verzi, údaje o fyzické aktivitě nejsou vždy plně využity a chybí napojení na informační systémy českých zdravotnických zařízení.

**Obecné zdravotní a fitness aplikace.** Služby jako Apple Health, Google Health Connect, Samsung Health nebo aplikace výrobců chytrých hodinek shromažďují údaje o pohybu, spánku či tepové frekvenci a některé umožňují ruční zadání glykémie [6, 7]. Nejsou však navrženy pro klinické použití, nevyhodnocují data z pohledu diabetologa a nemají vazbu na ošetřujícího lékaře.

**Telemedicínské programy a pilotní projekty.** V zahraničí i v České republice probíhají programy vzdáleného monitorování pacientů s chronickými onemocněními, které jsou často provozovány konkrétní nemocnicí nebo zdravotní pojišťovnou. Bývají ale vázány na jedno pracoviště, na konkrétní technické řešení a jejich integrace s NIS je obvykle proprietární.

Z přehledu vyplývá, že existující řešení pokrývají jednotlivé části problému, ale žádné z nich neřeší celou situaci pacienta s DM2 léčeného v české ambulantní nebo nemocniční péči. Chybí řešení, které by bylo nezávislé na výrobci glukometru, propojovalo glykémii s pohybovou aktivitou, poskytovalo lékaři průběžný přehled s automatickým upozorněním na rizikové hodnoty a zároveň umožňovalo standardizovaný přenos dat do NIS pomocí HL7 FHIR. Právě tuto mezeru se snaží vyplnit systém navržený v tomto projektu.

## Seznam zdrojů

[1] INTERNATIONAL DIABETES FEDERATION. *IDF Diabetes Atlas*. 11th edition. Brussels: International Diabetes Federation, 2025. Dostupné z: https://diabetesatlas.org/resources/idf-diabetes-atlas [cit. 2026-12-01].

[2] ÚSTAV ZDRAVOTNICKÝCH INFORMACÍ A STATISTIKY ČR. *Diabetes mellitus v České republice* [prezentace]. Konference Národního zdravotnického informačního portálu, Praha, 11. 12. 2024. Dostupné z: https://www.nzip.cz/data/media/konference-nzip-12-2024/2024-12-11-10-benesova.pdf [cit. 2026-12-01].

[3] AMERICAN DIABETES ASSOCIATION PROFESSIONAL PRACTICE COMMITTEE. Standards of Care in Diabetes—2025. *Diabetes Care*. 2025, roč. 48, Supplement 1. Dostupné z: https://diabetesjournals.org/care/issue/48/Supplement_1 [cit. 2026-12-01].

[4] Zákon č. 325/2021 Sb., o elektronizaci zdravotnictví. In: *Sbírka zákonů České republiky*. 2021. Dostupné z: https://www.e-sbirka.cz/sb/2021/325 [cit. 2026-12-01].

[5] HL7 INTERNATIONAL. *HL7 FHIR Release 4 (v4.0.1)* [online]. 2019. Dostupné z: https://hl7.org/fhir/R4/ [cit. 2026-12-01].

[6] GOOGLE. *Health Connect* [online]. Android Developers. Dostupné z: https://developer.android.com/health-and-fitness/guides/health-connect [cit. 2026-12-01].

[7] APPLE. *HealthKit* [online]. Apple Developer Documentation. Dostupné z: https://developer.apple.com/documentation/healthkit [cit. 2026-12-01].

[8] Nařízení Evropského parlamentu a Rady (EU) 2016/679 ze dne 27. dubna 2016 o ochraně fyzických osob v souvislosti se zpracováním osobních údajů a o volném pohybu těchto údajů (obecné nařízení o ochraně osobních údajů). *Úřední věstník Evropské unie*. L 119, 4. 5. 2016. Dostupné z: https://eur-lex.europa.eu/eli/reg/2016/679/oj [cit. 2026-12-01].

[9] Nařízení Evropského parlamentu a Rady (EU) 2017/745 ze dne 5. dubna 2017 o zdravotnických prostředcích. *Úřední věstník Evropské unie*. L 117, 5. 5. 2017. Dostupné z: https://eur-lex.europa.eu/eli/reg/2017/745/oj [cit. 2026-12-01].

[10] ABBOTT. *LibreView* [online]. Dostupné z: https://www.libreview.com [cit. 2026-12-01].

[11] DEXCOM. *Dexcom Clarity* [online]. Dostupné z: https://clarity.dexcom.com [cit. 2026-12-01].

[12] MEDTRONIC. *CareLink* [online]. Dostupné z: https://carelink.minimed.eu [cit. 2026-12-01].

[13] ROCHE DIABETES CARE. *Accu-Chek* [online]. Dostupné z: https://www.accu-chek.com [cit. 2026-12-01].

[14] MYSUGR. *mySugr – diabetes app* [online]. Dostupné z: https://www.mysugr.com [cit. 2026-12-01].

[15] GLOOKO. *Glooko* [online]. Dostupné z: https://www.glooko.com [cit. 2026-12-01].
