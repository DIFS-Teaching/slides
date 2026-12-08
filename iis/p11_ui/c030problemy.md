<!-- .slide: class="section" -->

<header>
    <h1>Časté problémy</h1>
    <p>co se opakuje v projektech IIS</p>
</header>

---

# Nejčastější problémy v projektech

<div class="block-center">
  <img src="assets/meme-hodnoceni.jpg" alt="Studenti na začátku vs. na konci studia FIT" style="width: 95%">
</div>

<span class="note"><a href="https://www.facebook.com/VUTFITMemes/">https://www.facebook.com/VUTFITMemes/</a></span>

---

# Nejčastější problémy v projektech

<br>

<div class="block-center">
<table>
  <tr><th>problém</th><th>porušená heuristika</th></tr>
  <tr><td>nefunkční UI</td><td>(vše)</td></tr>
  <tr><td>chaotické UI</td><td>1. viditelnost stavu (kde jsem), 4. konzistence</td></tr>
  <tr><td>špatné formulářové vstupy</td><td>5. prevence chyb, 6. rozpoznání místo vybavování, 10. nápověda</td></tr>
  <tr><td>neznámý výsledek operace</td><td>1. viditelnost stavu, 9. náprava chyb</td></tr>
  <tr><td>nepřehledné seznamy, tabulky</td><td>7. flexibilita a efektivita, 6. rozpoznání</td></tr>
  <tr><td>nesouvisející věci</td><td>8. minimalistický design</td></tr>
</table>
</div>

---

# Nefunkční UI

- ***„Informační systém je back-end a API“***
- ***„Doděláme až do ITU...“***

<br>

<div class="block-center">
  <img src="assets/nefunkcni-ui.png" alt="Forbidden, Page not found" style="width: 90%">
</div>

---

# Chaotické UI

<div class="img-right box">
  <img src="assets/chaoticke-ui.jpg" alt="Homer's Web Page" style="width: 860px">
</div>

- ***netuším, co mám dělat***
- ***nevím, kde se nacházím***
- ***chybí navigace***
- ***vše na jedné stránce***<br>
  vs. posloupnost pohledů

---

# Chaotické UI

- ***řešení: použít knihovnu UI komponent***
  - jeden styl pro celý IS
  - responzivní layout
  - navigační prvky -- (hamburger) menu, sidebar, breadcrumb, ...
  - formuláře, tematické vstupy, validace vstupů
  - prvky pro oznámení stavu -- notifikace, toasts, ...
  - tabulky, seznamy s řazením a filtry dat

<br>

- [Bootstrap](https://getbootstrap.com/), [Material Design](https://m3.material.io/), [PrimeFaces](https://www.primefaces.org/), [Ant Design](https://ant.design/), ...

---

# Nepřehledné seznamy a tabulky

- chybějící ***stránkování***
- chybějící ***vyhledávání, filtry, řazení***

<br>

<div style="display: flex; align-items: center; gap: 3rem">
  <img src="assets/meme-sprava.png" alt="Meme" style="height: 520px">
  <div>
    <p><em><strong>„spravovat uživatele?“</strong></em></p>
    <p>...</p>
    <p><em><strong>„zadejte id uživatele pro zobrazení uživatele“</strong></em></p>
  </div>
</div>

---

# Seznam objednávek

<div style="margin: 1rem 2%;">
<div style="display: flex; justify-content: center; gap: 1rem; background: #f4f4f4;">
  <iframe src="assets/examples/seznam-objednavek.html?v=bad" style="width: 790px; height: 620px; border: none;"></iframe>
  <iframe class="fragment" data-fragment-index="1" src="assets/examples/seznam-objednavek.html?v=good" style="width: 790px; height: 620px; border: none;"></iframe>
</div>
</div>

<ul>
  <li><em><strong>Najděte objednávky zákazníka Novák. Která je nejdražší?</strong></em></li>
  <li class="fragment" data-fragment-index="1">vyhledávání, řazení kliknutím na záhlaví, stránkování ⇒ úkol na pár sekund</li>
</ul>

<div class="note"><a href="assets/examples/seznam-objednavek.html">zdroj</a></div>

---

# Seznamy a tabulky v UI knihovně

- ***filtry, řazení, editace položek***

<div class="block-center">
  <img src="assets/tabulky-ui.png" alt="Tabulky s filtry a editací" style="height: 740px">
</div>

<span class="note"><a href="https://primeng.org/">https://primeng.org/</a></span>

---

# Špatné formulářové vstupy

<div class="img-right box">
  <img src="assets/vstup-telefon.png" alt="Zadání telefonního čísla otočným číselníkem" style="height: 560px">
</div>

- ***`type="text"`***
  - *„napište roli uživatele“*
  - *„napište datum a čas“*
- ***chybějící nápověda položek***
  - *„napište jména kategorie???“*
  - *„napište ID kategorie!!!“*
  - *„napište zeměpisné souřadnice incidentu“*
- ***„nekonečný“ select***

<span class="note"><a href="https://www.boredpanda.com/funny-worst-input-fields/">https://www.boredpanda.com/funny-worst-input-fields/</a></span>

---

# Špatné formulářové vstupy

- ***řešení:***
  - HTML5 ***`<input type="...">`*** -- `date`, `datetime-local`, `email`, `tel`, `number`, `range`, `color`, ...
    - [MDN: input types](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#input_types)
  - ***`<select>`*** pro výběr z pevné množiny, ***`<datalist>`*** pro našeptávání
  - ***`<label>`*** u každé položky, nápověda k formátu (`placeholder`, popisek)
  - ***validace*** v prohlížeči (`required`, `min`, `max`, `pattern`) -- ***a vždy také na serveru!***
  - ***UI knihovna*** -- kalendáře, vyhledávací selecty, stromy, ...

---

# Formulářové vstupy v HTML5

<div style="margin: 1rem 2%;">
<div style="display: flex; justify-content: center; gap: 1rem; background: #f4f4f4;">
  <iframe src="assets/examples/vstupy-formular.html?v=bad" style="width: 790px; height: 520px; border: none;"></iframe>
  <iframe class="fragment" data-fragment-index="1" src="assets/examples/vstupy-formular.html?v=good" style="width: 790px; height: 520px; border: none;"></iframe>
</div>
</div>

<ul>
  <li><em><strong>Vyplňte platnost do 31. 12. a e-mail, pak Uložit.</strong></em></li>
  <li class="fragment" data-fragment-index="1"><code>select</code>, <code>date</code>, <code>number</code>, <code>email</code> ⇒ méně psaní, nelze zadat nesmysl, kontrola už v prohlížeči (a <em><strong>vždy i na serveru</strong></em>)</li>
</ul>

<div class="note"><a href="assets/examples/vstupy-formular.html">zdroj</a></div>

---

# Formulářové vstupy v UI knihovně

<div style="display: flex; justify-content: center; align-items: flex-start; gap: 3rem; margin-top: 2rem">
  <img src="assets/input-kalendar.png" alt="Kalendář" style="height: 400px" class="box">
  <div style="display: flex; flex-direction: column; gap: 2rem; align-items: center">
    <img src="assets/input-hodnoceni.png" alt="Hodnocení" style="height: 50px">
    <img src="assets/input-select.png" alt="Select s vyhledáváním" style="height: 260px" class="box">
  </div>
  <img src="assets/input-strom.png" alt="Stromový select" style="height: 500px" class="box">
</div>

<span class="note"><a href="https://primeng.org/">https://primeng.org/</a></span>

---

# Nejasný výsledek operace

<div style="display: flex; gap: 3rem;">
<div style="flex: 1;">

- ***po stisknutí submit se neprovede nic***
- ***zmizí vše, co jsem 10 minut zadával***
- ***nejasná hláška, debuggovací výpisy***
- ***nezobrazí se progress bar***
- ***výjimky***

<div style="display: flex; align-items: flex-start; gap: 1.5rem; margin-top: 1.5rem;">
  <img src="assets/chyba.png" alt="Sorry, something went wrong" style="height: 250px; max-width: none;">
  <img src="assets/chyba-vyjimka.png" alt="Výjimka zobrazená uživateli" style="width: 600px; max-width: none;" class="box">
</div>

</div>
<div class="fragment" style="flex: 1;">

- ***řešení:***
  - informace o ***probíhající operaci***
    - spinner, progress bar
    - zakázat tlačítko (zabrání dvojímu odeslání)
  - informace o ***výsledku***
    - toast, notifikace
    - ***srozumitelná zpráva*** -- co se stalo a co má uživatel dělat
    - při chybě ***nezahazovat*** vyplněná data

</div>
</div>

---

# Zpětná vazba o výsledku operace

<div style="margin: 1rem 2%;">
<div style="display: flex; justify-content: center; gap: 1rem; background: #f4f4f4;">
  <iframe src="assets/examples/zpetna-vazba-ulozit.html?v=bad" style="width: 790px; height: 510px; border: none;"></iframe>
  <iframe class="fragment" data-fragment-index="1" src="assets/examples/zpetna-vazba-ulozit.html?v=good" style="width: 790px; height: 510px; border: none;"></iframe>
</div>
</div>

<ul>
  <li><em><strong>Klikněte dvakrát rychle na „Uložit“. Pak zapněte výpadek sítě a zkuste to znovu.</strong></em></li>
  <li class="fragment" data-fragment-index="1">spinner + zakázané tlačítko ⇒ žádné dvojí odeslání; výsledek jako toast</li>
  <li class="fragment" data-fragment-index="1">při chybě srozumitelná zpráva a vyplněná data zůstanou</li>
</ul>

<div class="note"><a href="assets/examples/zpetna-vazba-ulozit.html">zdroj</a></div>

---

# Nesouvisející věci

<style>
  .reveal .ducks { display: flex; flex-direction: column; justify-content: space-around; height: 720px; }
  .reveal .duck { height: 140px; max-width: none; transform: rotate(var(--r)); }
  .reveal .duck.spin { animation: duck-spin linear infinite; }
  .reveal .duck.spin-rev { animation: duck-spin linear infinite reverse; }
  @keyframes duck-spin { from { transform: rotate(var(--r)); } to { transform: rotate(calc(var(--r) + 360deg)); } }
</style>

<div style="display: flex; justify-content: center; align-items: center; gap: 3rem; margin-top: 2rem;">
  <div class="ducks">
    <img class="duck spin" src="assets/kachnicka.png" alt="" style="--r: -110deg; animation-duration: 6s;">
    <img class="duck spin-rev" src="assets/kachnicka.png" alt="" style="--r: -30deg; animation-duration: 5.5s;">
    <img class="duck spin-rev" src="assets/kachnicka.png" alt="" style="--r: 25deg; animation-duration: 4s;">
    <img class="duck spin" src="assets/kachnicka.png" alt="" style="--r: -20deg; animation-duration: 8s;">
  </div>
  <div style="position: relative;">
    <img src="assets/rickroll.gif" alt="You got Rick Rolled" style="height: 720px; max-width: none; display: block;">
    <img src="assets/risitas.gif" alt="" style="position: absolute; left: -40px; top: -40px; width: 290px; max-width: none; transform: rotate(160deg);">
    <img src="assets/risitas.gif" alt="" style="position: absolute; right: -50px; bottom: 110px; width: 300px; max-width: none; transform: rotate(-22deg);">
  </div>
  <div class="ducks">
    <img class="duck spin-rev" src="assets/kachnicka.png" alt="" style="--r: 20deg; animation-duration: 5s;">
    <img class="duck spin" src="assets/kachnicka.png" alt="" style="--r: -75deg; animation-duration: 4.5s;">
    <img class="duck spin" src="assets/kachnicka.png" alt="" style="--r: 35deg; animation-duration: 7s;">
    <img class="duck spin-rev" src="assets/kachnicka.png" alt="" style="--r: -15deg; animation-duration: 3s;">
  </div>
</div>

<span class="note"><a href="https://walter.fit.vutbr.cz">https://walter.fit.vutbr.cz</a></span>

---

# Před odevzdáním projektu zkontrolujte

<div style="display: flex; gap: 4rem; font-size: 85%">
<div style="flex: 1">

- ***celek***
  - ☐ jednotný vzhled (UI knihovna), responzivní layout
  - ☐ navigace -- vím, kde jsem a kam můžu jít
  - ☐ každá role vidí jen to, co potřebuje
- ***seznamy a tabulky***
  - ☐ stránkování, vyhledávání, filtry, řazení
  - ☐ akce (detail, editace, smazání) přímo u položky
- ***formuláře***
  - ☐ vhodné typy vstupů (`date`, `select`, `number`, ...)
  - ☐ popisky, nápověda k formátu
  - ☐ validace na klientu ***i na serveru***

</div>
<div style="flex: 1">

- ***výsledek operace***
  - ☐ spinner / progress u delších operací
  - ☐ zpráva o úspěchu i chybě
  - ☐ při chybě se neztratí vyplněná data
  - ☐ potvrzení před smazáním
- ***chyby***
  - ☐ žádné výjimky, stack trace ani debug výpisy
  - ☐ vlastní stránka 403/404
  - ☐ prázdné seznamy mají srozumitelný text
- ***nic navíc***
  - ☐ žádné nesouvisející dekorace a animace

</div>
</div>
