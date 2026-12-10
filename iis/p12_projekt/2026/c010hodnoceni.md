# Hodnocení projektů

<div class="block-center">
  <img src="assets/histogram.png" alt="Histogram bodů za projekt" style="width: 90%">
</div>

---

# Hodnocení projektů

<br>

1. **Akce a události** -- <span class="grey">Jiří Hynek (~26.26)</span>
1. <span class="grey">Juraj Lazúr (~27.71)</span>
1. <span class="grey">Magdaléna Ondrušková (~25.28)</span>
1. <span class="grey">Pavol Dubovec (~28.09)</span>
1. <span class="grey">Petr Smažinka (~27.52)</span>
1. **Vlastní zadání** -- <span class="grey">Jiří Hynek</span> <strong class="plus">(~30.00)</strong>

<br>

- průměr přes všechny hodnotitele ~27, **většina projektů v pásmu 28–31 bodů**

---

# Akce a události v číslech

<div class="col">

- **30 týmů**, 76 studentů
- průměr **26.1** bodu, medián **27**
  - 30 bodů: 5 týmů
  - 29 bodů: 6 týmů
  - pod 20 bodů: 2 týmy
- průměrně ~9 500 řádků kódu
  - od 2 700 (čisté PHP) po 23 500 (.NET + Angular)

</div>
<div class="col">

- bonusová rozšíření
  - propojení s Google kalendářem: **5 týmů** (+1)
  - import reálných událostí (data.Brno): **1 tým** (+2)
- automatická kontrola
  - bezpečnost (SQL injection, XSS, CSRF, kontrola rolí): bez zásadních problémů
  - hesla v archivu: **6 týmů**

</div>

---

# Co se hodnotilo

1. projekt se povedlo odevzdat (doc.html, zdrojové kódy, URL, video)
2. dokumentace -- ER diagram/návrh DB, instalace, známé problémy, testovací účty
3. zdrojové kódy
   - architektura, členění kódu, použité technologie
   - inicializační skript DB, návrh schématu (cizí klíče, `UNIQUE`)
   - práce s citlivými daty -- hashování hesel, **nepřibalovat `.env` s hesly**
4. splnění případů užití daných zadáním
5. použitelnost
