# Mini zadanie: môj prvý Git projekt

**Čas:** približne 20–30 minút. **Potrebuješ:** GitHub účet, GitKraken a textový editor. Programovať nemusíš; stačí upravovať textové súbory.

Cieľom je vytvoriť si vlastný repozitár a vedieť vysvetliť, kde je tvoja zmena po uložení súboru, po commite a po pushnutí.

## 1. Vytvor si vlastný repozitár na GitHube

Otvor [vzorový repozitár](https://github.com/stano-pekarovic/wta-25-git-mini-zadanie). Nad súbormi vyber **Use this template → Create a new repository**.

- **Owner:** vyber svoj GitHub účet.
- **Repository name:** zadaj `moj-git-trening`.
- **Visibility:** vyber **Public**, aby si výsledok mohla zdieľať odkazom.
- Ponechaj kopírovanie iba predvolenej vetvy; „Include all branches“ netreba zapínať.
- Potvrď **Create repository from template**.

**Kontrola:** adresa nového repozitára obsahuje `github.com/TVOJE-MENO/moj-git-trening`. Vidíš v ňom README, zadanie a ostatné súbory. Vytvorenie zo šablóny je vytvorenie tvojho samostatného repozitára.

## 2. Naklonuj svoj repozitár do počítača

Na stránke **svojho nového repozitára** otvor **Code → HTTPS** a skopíruj adresu. V GitKrakene použi **Clone**, vlož túto adresu a vyber priečinok v počítači.

Otvoriť máš `moj-git-trening`, nie spoločný kurzový repozitár `wta-25` ani Stankovu šablónu. V adrese remote `origin` musí byť tvoje GitHub používateľské meno.

**Kontrola:** v počítači nájdeš rovnaké súbory ako na GitHube a GitKraken zobrazuje históriu na vetve `main`.

## 3. Prvý vlastný commit: popíš svoj projekt

V textovom editore otvor lokálny `README.md`. V časti **Môj projekt** nahraď oba texty „DOPLŇ…“ vlastnými vetami. Časť **Moja reflexia** zatiaľ nechaj tak. Súbor ulož.

V GitKrakene si otvor diff a skontroluj, že vidíš práve svoje dve úpravy. Priprav zmeny cez **Stage**, zadaj správu napríklad `Doplnenie popisu projektu` a vytvor **Commit**.

Ešte pred pushnutím sa pozri na GitHub. Po obnovení stránky tam tvoje dve vety zatiaľ nebudú. Teraz sprav **Push** a stránku obnov znova.

**Kontrola:** vety sú už na GitHube. Vieš povedať, prečo samotné uloženie súboru ani commit nestačili?

## 4. Druhý vlastný commit: doplň checklist

Prečítaj si [PODKLADY.md](PODKLADY.md). Ide o modelový príklad; nie je k nemu živá aplikácia. Navrhuješ testy, nemusíš ich vykonávať.

V lokálnom `testy.md` doplň tri rozpracované testy. Pri každom uveď **kroky** a **očakávaný výsledok** podľa podkladov. Prvý test už má ukážkové kroky, ktoré môžeš spresniť.

Súbor ulož a v GitKrakene prezri diff. Potom sprav **Stage → Commit → Push**. Použi správu, ktorá vystihuje zmenu, napríklad `Doplnenie troch testov prihlasenia`.

**Kontrola:** na GitHube vidíš doplnené testy a v histórii dva svoje samostatné commity s rôznymi správami.

## 5. Zmena z GitHubu späť do počítača

Najprv over, že GitKraken neukazuje žiadne rozpracované zmeny a oba tvoje commity sú pushnuté. Počas tohto kroku už lokálne súbory neupravuj.

Na webe GitHubu vo **svojom repozitári** otvor `README.md` a klikni na ceruzku na úpravu súboru. V časti **Moja reflexia** nahraď „DOPLŇ…“ jednou vetou o tom, ako sa ti pracovalo.

Cez **Commit changes** ulož úpravu priamo do vetvy `main`, so správou napríklad `Pridanie reflexie z GitHubu`.

Pozri sa do lokálneho `README.md`: veta tam ešte nie je. V GitKrakene sprav **Pull**. Súbor znovu otvor alebo v editore načítaj aktuálnu verziu z disku.

**Kontrola:** veta je teraz aj v počítači a v GitKrakene vidíš tretí vlastný commit. Týmto si nasimulovala zmenu vytvorenú na inom počítači.

## Hotovo, keď…

- máš pod svojím účtom repozitár `moj-git-trening`,
- README obsahuje tvoj popis, cieľ aj reflexiu,
- `testy.md` obsahuje tri doplnené testy,
- v histórii sú aspoň tri tvoje commity navyše k počiatočnému commitu zo šablóny,
- súbory v počítači zodpovedajú tým na GitHube a GitKraken neukazuje necommitnuté zmeny.

Tento kontrolný zoznam nemusíš upravovať ani commitovať.

## Odovzdanie

Do nášho Discord kanála pošli **odkaz na svoj repozitár** a jednu krátku vetu: *Čím sa líši commit od push?*

Ak si sa zasekla, pošli číslo kroku a znenie chyby alebo screenshot. Aj rozpracované zadanie je dobrý podklad na otázky na ďalšej lekcii. Pomôcť môže aj [POMOC.md](POMOC.md).

**Dobrovoľný bonus:** pridaj štvrtý test pre odhlásenie ako ďalší malý commit a pushni ho.
