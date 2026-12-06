# QA misia: odhaľ chybu v doprave 🛒

**10–15 minút · jeden súbor · jeden nový test**

E-shop sľubuje: **pri nákupe od 50 € vrátane je doprava zadarmo. Inak stojí 4,90 €.** Dva pripravené testy prechádzajú, ale v aplikácii je chyba. Nájdi ju testom hraničnej hodnoty.

## Tvoja misia

1. V GitKrakene **naklonuj svoj pridelený repozitár**. Pozri si jeho výsledkovú stránku cez odkaz v popise repozitára.
2. V textovom editore otvor **testy.csv**. Doplň jeden test pre nákup presne **50 €**. Zachovaj poradie: `názov,suma,očakávaná doprava`. Čísla píš s desatinnou bodkou.
3. Ulož súbor, prezri **diff**, sprav **Stage → Commit → Push**.
4. Na GitHube otvor **Actions**, počkaj na dokončenie behu a obnov výsledkovú stránku. Over, že report ukazuje tvoj commit. **Červený test môže znamenať, že si práve odhalila chybu!**

Do Discordu pošli odkaz na výsledok a jednu vetu: **čo si očakávala a čo aplikácia spravila?** Pri záseku pošli číslo kroku a znenie chyby.

**Bonus – pull:** na webe GitHubu uprav názov svojho scenára, ulož commit do `main` a cez Pull si ho prevezmi do počítača. Predtým maj všetky lokálne zmeny commitnuté a pushnuté.

<details>
<summary>Nemáš pridelený repozitár?</summary>

Použi **Use this template → Create a new repository**, vyber svoj účet, názov `moj-qa-lab` a Public. V novom repozitári nastav **Settings → Pages → Source: GitHub Actions**. V Actions spusti workflow **QA misia** cez Run workflow. Až potom naklonuj svoj nový repozitár. Odkaz na report nájdeš v súhrne behu.
</details>
