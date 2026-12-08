<!-- .slide: class="section" -->

<header>
    <h1>Vizuální vnímání</h1>
    <p>podvědomé vnímání, Gestalt principy, barvy</p>
</header>

---

# Experiment

<div class="block-center">
  <img src="assets/experiment.png" alt="Experiment – co je na obrázku?" style="height: 780px">
</div>

<span class="note"><a href="https://books.google.cz/books?id=5K07AgAAQBAJ">Johnson J.: Designing with the Mind in Mind, 2013</a>; <a href="https://books.google.cz/books?id=D8XxCwAAQBAJ">Marr D.: Vision, 2010</a></span>

---

# Vizuální vnímání

- lidské oko vnímá ***světlo*** (viditelnou část elektromag. záření)

<div class="block-center">
  <img src="assets/cipky.png" alt="Citlivost fotoreceptorů" style="height: 480px">
</div>

- dva druhy fotoreceptorů:
  - ***čípky*** (cones) -- 3 typy vlnových délek (~ R, ~ G, ~ B)
  - ***tyčinky*** (rods) -- jen intenzita světla (černobílé vidění za šera)

<span class="note"><a href="https://books.google.cz/books?id=5K07AgAAQBAJ">Johnson J.: Designing with the Mind in Mind, 2013</a>; <a href="https://www.ncbi.nlm.nih.gov/books/NBK10850/">Purves D. et al.: Neuroscience, 2001</a></span>

---

# Vizuální vnímání

- zrak je ***dominantní lidský smysl***

<div class="block-center">
  <img src="assets/zrakova-drah.png" alt="Zraková dráha" style="height: 560px">
</div>

- obraz je poslán po zrakových nervech do mozku, který ho ***aktivně dotváří a interpretuje***
  - → vnímání lze ***ovlivnit návrhem UI*** (a také snadno pokazit)

<span class="note">Goldstein E. B.: Sensation and Perception, 5. vyd., 1999</span>

---

# Vizuální vnímání: zpracování

<style>
.reveal .mem-grid { display: grid; grid-template-columns: auto 9rem 1fr 9rem 1fr 9rem 1fr; grid-template-rows: auto auto auto auto auto auto; margin-top: 3.5rem; font-size: 2.1rem; line-height: 1.35; }
.reveal .mem-grid > div { padding: 0 1.4rem; }
.reveal .mem-grid .mg-bg { grid-row: 1 / 7; background: white; border: 3px solid #bbb; border-radius: 12px; padding: 0; }
.reveal .mem-grid .mg-t { padding-top: 1.4rem; font-weight: bold; font-size: 2.5rem; color: var(--colorEmp); }
.reveal .mem-grid .mg-en { color: #888; font-style: italic; font-size: 1.6rem; padding-bottom: .8rem; }
.reveal .mem-grid .mg-v { font-weight: bold; padding-top: .5rem; padding-bottom: .5rem; border-top: 1px solid #eee; }
.reveal .mem-grid .mg-d { padding-top: .5rem; padding-bottom: .5rem; border-top: 1px solid #eee; }
.reveal .mem-grid .mg-a { color: #888; padding-top: .5rem; padding-bottom: 1.4rem; border-top: 1px solid #eee; }
.reveal .mem-grid .mg-ico { display: flex; align-items: center; gap: 1rem; min-height: 64px; }
.reveal .mem-grid .mg-ico svg { flex: 0 0 auto; }
.reveal .mem-grid .mg-lab { grid-column: 1; align-self: center; text-align: right; color: #888; font-size: 1.6rem; padding: 0 .8rem 0 0; }
.reveal .mem-grid .mg-arrow { grid-row: 1 / 7; display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center; font-size: 1.5rem; color: #666; padding: 0; }
.reveal .mem-grid .mg-arrow .ar { font-size: 3.5rem; line-height: 1.1; color: #999; }
.reveal .mem-grid .mg-arrow .ar + .ar, .reveal .mem-grid .mg-arrow br + .ar { margin-top: 1rem; }
</style>

- lidský mozek je schopný zpracovat pouze ***zlomek informací*** -- většina se ztratí cestou

<div class="mem-grid">
  <div class="mg-lab" style="grid-row:3">doba</div>
  <div class="mg-lab" style="grid-row:4">kapacita</div>
  <div class="mg-lab" style="grid-row:5">zpracování</div>
  <div class="mg-lab" style="grid-row:6">analogie</div>
  <div class="mg-arrow" style="grid-column:2"><span class="ar">→</span>oko</div>
  <div class="mg-bg" style="grid-column:3"></div>
  <div class="mg-t" style="grid-column:3; grid-row:1">obrazová paměť</div>
  <div class="mg-en" style="grid-column:3; grid-row:2">iconic memory</div>
  <div class="mg-v" style="grid-column:3; grid-row:3">~ stovky ms</div>
  <div class="mg-v" style="grid-column:3; grid-row:4">celý obraz</div>
  <div class="mg-d" style="grid-column:3; grid-row:5">podvědomé, shlukování do celků</div>
  <div class="mg-a" style="grid-column:3; grid-row:6"><span class="mg-ico"><svg viewBox="0 0 80 80" width="64" height="64" fill="none" stroke="#888" stroke-width="3" stroke-linejoin="round" stroke-linecap="round"><rect x="14" y="14" width="52" height="52" rx="5"/><line x1="26" y1="6" x2="26" y2="14"/><line x1="26" y1="66" x2="26" y2="74"/><line x1="6" y1="26" x2="14" y2="26"/><line x1="66" y1="26" x2="74" y2="26"/><line x1="40" y1="6" x2="40" y2="14"/><line x1="40" y1="66" x2="40" y2="74"/><line x1="6" y1="40" x2="14" y2="40"/><line x1="66" y1="40" x2="74" y2="40"/><line x1="54" y1="6" x2="54" y2="14"/><line x1="54" y1="66" x2="54" y2="74"/><line x1="6" y1="54" x2="14" y2="54"/><line x1="66" y1="54" x2="74" y2="54"/><rect x="26" y="26" width="28" height="7"/><rect x="26" y="37" width="28" height="7"/><rect x="26" y="48" width="28" height="7"/></svg><span>„obrazové registry“</span></span></div>
  <div class="mg-arrow" style="grid-column:4"><span class="ar">→</span>pozornost</div>
  <div class="mg-bg" style="grid-column:5"></div>
  <div class="mg-t" style="grid-column:5; grid-row:1">krátkodobá paměť</div>
  <div class="mg-en" style="grid-column:5; grid-row:2">short-term memory</div>
  <div class="mg-v" style="grid-column:5; grid-row:3">~ desítky s</div>
  <div class="mg-v" style="grid-column:5; grid-row:4">7 ± 2, spíše ~4 objekty</div>
  <div class="mg-d" style="grid-column:5; grid-row:5">vědomé, přiřazení významu</div>
  <div class="mg-a" style="grid-column:5; grid-row:6"><span class="mg-ico"><svg viewBox="0 0 104 56" width="104" height="56" fill="none" stroke="#888" stroke-width="3" stroke-linejoin="round" stroke-linecap="round"><path d="M3 6 H101 V48 H56 V42 H48 V48 H3 Z"/><rect x="10" y="14" width="16" height="16"/><rect x="32" y="14" width="16" height="16"/><rect x="54" y="14" width="16" height="16"/><rect x="76" y="14" width="16" height="16"/><line x1="10" y1="40" x2="10" y2="46"/><line x1="18" y1="40" x2="18" y2="46"/><line x1="26" y1="40" x2="26" y2="46"/><line x1="34" y1="40" x2="34" y2="46"/><line x1="42" y1="40" x2="42" y2="46"/><line x1="50" y1="40" x2="50" y2="46"/><line x1="58" y1="40" x2="58" y2="46"/><line x1="66" y1="40" x2="66" y2="46"/><line x1="74" y1="40" x2="74" y2="46"/><line x1="82" y1="40" x2="82" y2="46"/><line x1="90" y1="40" x2="90" y2="46"/><line x1="98" y1="40" x2="98" y2="46"/></svg><span>„RAM“</span></span></div>
  <div class="mg-arrow" style="grid-column:6"><span class="ar">→</span>opakování<span class="ar">←</span>vybavení</div>
  <div class="mg-bg" style="grid-column:7"></div>
  <div class="mg-t" style="grid-column:7; grid-row:1">dlouhodobá paměť</div>
  <div class="mg-en" style="grid-column:7; grid-row:2">long-term memory</div>
  <div class="mg-v" style="grid-column:7; grid-row:3">trvalá</div>
  <div class="mg-v" style="grid-column:7; grid-row:4">velká</div>
  <div class="mg-d" style="grid-column:7; grid-row:5">uchování významu</div>
  <div class="mg-a" style="grid-column:7; grid-row:6"><span class="mg-ico"><svg viewBox="0 0 64 80" width="52" height="64" fill="none" stroke="#888" stroke-width="3" stroke-linejoin="round" stroke-linecap="round"><rect x="4" y="4" width="56" height="72" rx="6"/><circle cx="32" cy="32" r="20"/><circle cx="32" cy="32" r="4"/><path d="M50 66 L40 46"/><circle cx="50" cy="66" r="3"/></svg><span>„HDD“</span></span></div>
</div>

<span class="note"><a href="https://books.google.cz/books?id=qWER8Im-WYIC">Few S.: Information Dashboard Design, 2006</a>; <a href="https://doi.org/10.1037/h0043158">Miller 1956</a>; <a href="https://doi.org/10.1017/S0140525X01003922">Cowan 2001</a>; <a href="https://doi.org/10.1037/h0093759">Sperling 1960</a>; <a href="https://doi.org/10.1037/h0049234">Peterson 1959</a></span>

---

# Vizuální vnímání: vědomé vs. podvědomé

<style>
.reveal pre.fives .highlight-red.visible { font-weight: 900; -webkit-text-stroke: 2px currentColor; }
</style>

- ***Kolik číslic 5 obsahuje posloupnost čísel?***

<pre class="fives" style="font-size: 150%; text-align: center; color: #999; box-shadow: none; background: none; font-weight: bold">
246098724<span class="fragment highlight-red" data-fragment-index="1">5</span>1872491274982407986429874209
7982472498723987391239807189<span class="fragment highlight-red" data-fragment-index="1">5</span>278629723
98671237<span class="fragment highlight-red" data-fragment-index="1">5</span>39713082378<span class="fragment highlight-red" data-fragment-index="1">5</span>13792376363278926
09282308210882<span class="fragment highlight-red" data-fragment-index="1">5</span>0912368323012112<span class="fragment highlight-red" data-fragment-index="1">5</span>023082
</pre>

<ul>
  <li>člověk podvědomě rozpozná jednotlivé objekty, které poté začne <em><strong>vědomě sekvenčně procházet</strong></em> (počet čísel zpracovaných zároveň ~ velikost krátkodobé paměti)</li>
  <li class="fragment" data-fragment-index="1">člověk <em><strong>podvědomě</strong></em> rozpozná dva typy objektů (intenzita, tvar, ...) -- má tendenci <em><strong>shlukovat</strong></em> (zjednodušovat obraz)</li>
  <li class="fragment" data-fragment-index="1">vědomě pak spočítá jen vybrané objekty 5 (již celkem rychlé)</li>
</ul>


<span class="note"><a href="https://books.google.cz/books?id=qWER8Im-WYIC">Few S.: Information Dashboard Design, 2006</a></span>
---

# Atributy podvědomého vnímání

<div class="block-center">
  <img src="assets/atributy-podvedomi.png" alt="Atributy podvědomého vnímání" style="width: 85%">
</div>

- dále pak např. zakřivení, směr pohybu, ...
- ***umožňuje zrychlit vizuální vnímání***

<span class="note"><a href="https://books.google.cz/books?id=qWER8Im-WYIC">Few S.: Information Dashboard Design, 2006</a>; Ware C.: Information Visualization: Perception for Design, 2004</span>

---

# Gestaltismus

- psychologická disciplína, Německo, 1912
- zkoumá ***podvědomé vnímání tvarů*** člověkem (*die Gestalt* ~ tvar)

<br>

- definovala některá pravidla („zákony“ ~ *law of ...*):

<div class="block-center">
  <img src="assets/gestalt.png" alt="Gestalt" style="height: 480px">
</div>

<span class="note"><a href="https://commons.wikimedia.org/wiki/File:Gestalt.svg">Valessio: Gestalt.svg</a>, Wikimedia Commons, <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></span>

---

# Pravidlo jednoduchosti

- *the law of simplicity*, také *law of Prägnanz* (něm. stručnost, výstižnost)

<br>

- omezená velikost krátkodobé paměti
  - → člověk se naráz soustředí na omezený počet objektů
  - → ***tendence zjednodušovat***
  - → shlukování objektů do větších logických celků

<br>

<div class="block-center">
  <img src="assets/jednoduchost.png" alt="Shlukování objektů" style="width: 75%">
</div>

---

# Pravidlo jednoduchosti

<div class="img-right">
  <img src="assets/experiment-dashboard.png" alt="Nástroj pro anotaci dashboardů" style="width: 900px">
</div>

- ***Experiment***
  - ***251*** studentů FITu, ***130*** vzorků dashboardů
  - každý student dostal ***20*** vzorků dashboardů

<br>

- [zadání...](http://www.fit.vutbr.cz/~ihynek/dashboards/doku.php?id=iis:2016)
  - dle vlastního uvážení vyznačte logické celky

---

# Pravidlo jednoduchosti

- ***Výsledek***
  - 95.5% uživatelů se průměrně shodovalo v logické hodnotě pixelu (je/není zde region)
  - „heatmapy“ -- vyšší intenzita (větší p výskytu regionu)

<br>

<div class="block-center">
  <img src="assets/heatmapy.png" alt="Heatmapy" style="width: 85%">
</div>

<span class="note">Hynek J.: Impact of Subjective Visual Perception on Automatic Evaluation of Dashboard Design, 2019. <a href="https://www.fit.vut.cz/study/phd-thesis-file/906/906.pdf">PDF...</a></span>

---

# Pravidlo jednoduchosti

- ***explicitně ohraničené*** widgety -- velká shoda

<br>

<div class="block-center">
  <img src="assets/jednoduchost-ohranicene.png" alt="Ohraničené widgety" style="width: 95%">
</div>

---

# Pravidlo jednoduchosti

- widgety ***bez ohraničení*** -- vyšší entropie, ale stále velká shoda -- ***proč?***

<br>

<div class="block-center">
  <img src="assets/jednoduchost-neohranicene.png" alt="Neohraničené widgety" style="width: 90%">
</div>

---

# Pravidlo blízkosti

- *the law of proximity*

<br>

<div class="block-center">
  <img src="assets/blizkost.png" alt="Pravidlo blízkosti" style="width: 80%">
</div>

<br>

- tendence shlukovat na základě ***vzdálenosti mezi objekty***

---

# Pravidlo blízkosti

- zvýraznění vertikálního a horizontálního směru

<br>

<div class="block-center">
  <img src="assets/blizkost-smer.png" alt="Zvýraznění směru" style="height: 680px">
</div>

---

# Pravidlo blízkosti

- je vhodné si to uvědomit při seskupování objektů
- příklad: odpovědní formulář náchylný na chyby:

<div class="block-center">
  <img src="assets/blizkost-formular.png" alt="Odpovědní formulář" style="height: 560px">
</div>

- roli hraje rovněž pravidlo podobnosti

---

# Pravidlo blízkosti ve formuláři

<div style="margin: 1rem 5%;">
<div style="display: flex; justify-content: center; gap: 1rem; background: #f4f4f4;">
  <iframe src="assets/examples/blizkost-formular.html?v=bad" style="width: 800px; height: 670px; border: none;"></iframe>
  <iframe class="fragment" data-fragment-index="1" src="assets/examples/blizkost-formular.html?v=good" style="width: 800px; height: 670px; border: none;"></iframe>
</div>
</div>

<div class="note"><a href="assets/examples/blizkost-formular.html">zdroj</a></div>

---

# Pravidlo podobnosti

- *the law of similarity*

<div class="block-center">
  <img src="assets/podobnost.png" alt="Pravidlo podobnosti" style="width: 80%">
</div>

<br>

- tendence seskupovat blízké objekty mající ***podobné vlastnosti*** (barva, velikost, tvar, orientace)
- má mnohdy ***větší váhu než pravidlo blízkosti***

---

# Pravidlo podobnosti

<div class="block-center">
  <img src="assets/podobnost-2.png" alt="Pravidlo podobnosti" style="height: 800px">
</div>

---

# Pravidlo podobnosti v tabulce

<div style="margin: 1rem 5%;">
<div style="display: flex; justify-content: center; gap: 1rem; background: #f4f4f4;">
  <iframe src="assets/examples/podobnost-tabulka.html?v=bad" style="width: 800px; height: 520px; border: none;"></iframe>
  <iframe class="fragment" data-fragment-index="1" src="assets/examples/podobnost-tabulka.html?v=good" style="width: 800px; height: 520px; border: none;"></iframe>
</div>
</div>

<ul>
  <li class="fragment" data-fragment-index="1">stejný význam (stav, akce, odkaz) ⇒ <em><strong>stejný vzhled</strong></em> ⇒ skupiny vidíme na první pohled</li>
  <li class="fragment" data-fragment-index="1">pozor: podobnost seskupuje <em><strong>sloupce</strong></em> -- řádky musí držet pohromadě blízkost (úzká tabulka) a zebra</li>
</ul>

<div class="note"><a href="assets/examples/podobnost-tabulka.html">zdroj</a></div>

---

# Barva

<div class="img-right" style="margin-top: 3rem">
  <img src="assets/barva-hsl.png" alt="Sytost a jas" style="width: 800px">
</div>

- barvu můžeme popsat také pomocí 3 atributů (HSL model):
  - ***tón/odstín*** (*hue*) -- zelená, modrá, červená, ...
  - ***sytost*** (*saturation*)
  - ***jas*** (*lightness*)

<br>

- na stránce je vhodné:
  - zvolit ***jeden***, maximálně dva odstíny
  - měnit ***intenzitu barvy*** (sytost a jas)
    - nízká intenzita -- většina prvků na stránce
    - vysoká intenzita -- prvky, které chceme zdůraznit

---

# Barva

- barevné odlišení objektů by mělo mít ***nějaký význam***

<div class="block-center">
  <img src="assets/mapa-evropy.png" alt="Politická mapa Evropy" style="height: 720px">
</div>

<span class="note"><a href="http://seccionsociais.blogspot.com/2015/10/maps-of-europe-and-spain.html">http://seccionsociais.blogspot.com/2015/10/maps-of-europe-and-spain.html</a></span>

---

# Význam barevného odlišení

- pokud bude vše intenzivní barvou, ztratíme možnost využít tento atribut podvědomého vnímání (např. ***zdůraznění důležité informace***)

<div class="block-center">
  <img src="assets/vyznam-barvy.png" alt="Intenzivní vs. tlumené barvy" style="height: 640px">
</div>

<span class="note"><a href="https://books.google.cz/books?id=qWER8Im-WYIC">Few S.: Information Dashboard Design, 2006</a></span>


---

# Význam barevného odlišení v UI

<div style="margin: 1rem 5%;">
<div style="display: flex; justify-content: center; gap: 1rem; background: #f4f4f4;">
  <iframe src="assets/examples/barva-dlazdice.html?v=bad" style="width: 800px; height: 360px; border: none;"></iframe>
  <iframe class="fragment" data-fragment-index="1" src="assets/examples/barva-dlazdice.html?v=good" style="width: 800px; height: 360px; border: none;"></iframe>
</div>
</div>

<ul>
  <li><em><strong>Které číslo vyžaduje pozornost?</strong></em></li>
  <li class="fragment" data-fragment-index="1">vysoká intenzita barvy jen pro <em><strong>výjimky</strong></em> (chyba, upozornění), ostatní tlumeně</li>
  <li class="fragment" data-fragment-index="1">⚠ barvu doplnit <em><strong>ikonou nebo textem</strong></em> (barvoslepost, viz dále)</li>
</ul>

<div class="note"><a href="assets/examples/barva-dlazdice.html">zdroj</a></div>

---

# Barvoslepost

- daltonismus (červeno-zelená), cca ***8 % mužů*** a 0,4 % žen (evropská populace)
- problém rozlišovat některé odstíny barev
  - [příklady...](http://www.colourblindawareness.org/colour-blindness/types-of-colour-blindness/)

<div style="display: grid; grid-template-columns: auto 70%; grid-template-rows: 1fr 1fr; column-gap: 1.5rem; justify-content: center; align-items: center; margin: 1rem 0;">
  <div style="text-align: right;">běžné vidění</div>
  <img src="assets/barvoslepost.png" alt="Barvy při běžném vidění (nahoře) a při deuteranopii (dole)" style="grid-row: 1 / 3; grid-column: 2; width: 100%; margin: 0;">
  <div style="text-align: right;">deuteranopie<br><small>(simulace)</small></div>
</div>

- při vizualizaci je nutné uvažovat tento problém
  - ***není vhodné uvažovat barevný odstín jako dimenzi grafu***
  - dobrou vizualizaci lze převést do odstínů šedi

<span class="note"><a href="https://books.google.cz/books?id=qWER8Im-WYIC">Few S.: Information Dashboard Design, 2006</a>; <a href="https://doi.org/10.1364/JOSAA.29.000313">Birch J.: JOSA A, 2012</a></span>

---

# Subjektivní vnímání barev

<div class="block-center">
  <img src="assets/saty.jpg" alt="Bílo-zlaté, nebo modro-černé šaty?" style="height: 780px">
</div>

<span class="note">foto: C. Bleasdale, 2015 (<a href="https://en.wikipedia.org/wiki/The_dress">The dress</a>); <a href="https://doi.org/10.1016/j.cub.2015.04.053">Lafer-Sousa R. et al.: Current Biology, 2015</a></span>

---

# Subjektivní vnímání barev

- každý člověk může barvy interpretovat jinak...

<div class="block-center">
  <img src="assets/saty-varianty.jpg" alt="Šaty – varianty" style="height: 620px">
</div>

- nemá smysl si moc hrát se vzhledem prostřednictvím barevného odstínu

<span class="note">foto: C. Bleasdale, 2015 (<a href="https://en.wikipedia.org/wiki/The_dress">The dress</a>); <a href="https://doi.org/10.1016/j.cub.2015.04.053">Lafer-Sousa R. et al.: Current Biology, 2015</a></span>

---

# Kontrast

- člověk vnímá barvu ***v souvislosti s jejím okolím***

<div class="block-center">
  <img src="assets/kontrast-1.png" alt="Šedé čtverce na přechodu" style="width: 60%">
</div>

<br>

- ...má tedy smysl zajistit dostatečný ***kontrast***, jinak může dojít ke zhoršení čitelnosti
  - [WCAG 2.2](https://www.w3.org/TR/WCAG22/): kontrastní poměr textu a pozadí alespoň ***4,5 : 1*** ([AA, 1.4.3](https://www.w3.org/TR/WCAG22/#contrast-minimum)), resp. ***7 : 1*** ([AAA, 1.4.6](https://www.w3.org/TR/WCAG22/#contrast-enhanced))
  - nástroje: [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/), Chrome DevTools (Inspect → Accessibility)

---

# Kontrast textu

<div style="margin: 1rem 2%;">
<div style="display: flex; justify-content: center; gap: 1rem; background: #f4f4f4;">
  <iframe src="assets/examples/kontrast-formular.html?v=bad" style="width: 540px; height: 500px; border: none;"></iframe>
  <iframe class="fragment" data-fragment-index="1" src="assets/examples/kontrast-formular.html?v=good" style="width: 540px; height: 500px; border: none;"></iframe>
  <iframe class="fragment" data-fragment-index="2" src="assets/examples/kontrast-formular.html?v=best" style="width: 540px; height: 500px; border: none;"></iframe>
</div>
</div>

<ul>
  <li class="fragment" data-fragment-index="1">sytá barva ≠ dostatečný kontrast -- rozhoduje <em><strong>jas</strong></em> textu vůči pozadí; stačí <em><strong>ztmavit</strong></em> odstín, cíl ≥ <em><strong>4,5 : 1</strong></em></li>
  <li class="fragment" data-fragment-index="2">nejlépe <em><strong>neutrální</strong></em> UI a barva jen pro to, co vyžaduje pozornost (viz význam barevného odlišení)</li>
</ul>

<div class="note"><a href="https://www.w3.org/TR/WCAG22/#contrast-minimum">WCAG 2.2, 1.4.3</a>; <a href="assets/examples/kontrast-formular.html">zdroj</a></div>

---

# Přístupnost (accessibility, a11y)

- UI musí být použitelné i pro uživatele s ***omezením*** -- zrakovým (barvoslepost, slabozrakost, nevidomí), motorickým, kognitivním, ...
  - i ***situační*** omezení: slunce na displeji, ovládání jednou rukou, bez myši
  - u webů veřejné správy ***povinnost*** (zákon č. 99/2019 Sb.), standard [WCAG 2.2](https://www.w3.org/TR/WCAG22/)

<br>

- ***základní zásady:***
  - nespoléhat ***jen na barvu*** -- doplnit ikonu nebo text (chyba ≠ jen červený rámeček)
  - dostatečný ***kontrast*** (4.5:1), škálovatelné písmo (`rem`), funkční zoom na 200 %
  - ***`<label>`*** u každého vstupu, ***`alt`*** u obrázků
  - ***ovládání klávesnicí*** -- `Tab`, viditelný `:focus`, sémantické HTML (`<button>`, ne `<div onclick>`)

<br>

- ***nástroje:*** Lighthouse a *Rendering → Emulate vision deficiencies* (Chrome DevTools), [WAVE](https://wave.webaim.org/)

---

# Pravidlo návaznosti

- *the law of continuity*

<br>

<div class="block-center">
  <img src="assets/navaznost.png" alt="Pravidlo návaznosti" style="width: 80%">
</div>

<br>

- tendence intuitivně dokreslovat objekty, které se nacházejí ***v podobném směru***

---

# Pravidlo návaznosti

<div class="block-center">
  <img src="assets/navaznost-2.png" alt="Pravidlo návaznosti – příklady" style="height: 780px">
</div>

<span class="note"><a href="https://books.google.cz/books?id=5K07AgAAQBAJ">Johnson J.: Designing with the Mind in Mind, 2013</a></span>

---

# Pravidlo návaznosti v posuvném seznamu

<div style="margin: 1rem 5%;">
<div style="display: flex; justify-content: center; gap: 1rem; background: #f4f4f4;">
  <iframe src="assets/examples/navaznost-karty.html?v=bad" style="width: 800px; height: 440px; border: none;"></iframe>
  <iframe class="fragment" data-fragment-index="1" src="assets/examples/navaznost-karty.html?v=good" style="width: 800px; height: 440px; border: none;"></iframe>
</div>
</div>

<ul class="fragment" data-fragment-index="1">
  <li>uříznutou kartu oko „dokreslí“ a hledá <em><strong>pokračování</strong></em> ⇒ uživatel pozná, že lze posouvat</li>
  <li>podobně: posuvník, časová osa, kroky průvodce spojené čarou</li>
</ul>

<div class="note"><a href="assets/examples/navaznost-karty.html">zdroj</a></div>

---

# Pravidlo uzavření

- *the law of closure*

<br>

<div class="block-center">
  <img src="assets/uzavreni.png" alt="Pravidlo uzavření" style="width: 80%">
</div>

<br>

- tendence seskupovat objekty tak, aby představovaly nějaký ***uzavřený tvar***

---

# Pravidlo uzavření

<div class="block-center">
  <img src="assets/uzavreni-2.png" alt="Kanizsův trojúhelník" style="height: 780px">
</div>

<span class="note"><a href="https://books.google.cz/books?id=5K07AgAAQBAJ">Johnson J.: Designing with the Mind in Mind, 2013</a></span>

---

# Pravidlo uzavření v tabulce

<div style="margin: 1rem 5%;">
<div style="display: flex; justify-content: center; gap: 1rem; background: #f4f4f4;">
  <iframe src="assets/examples/uzavreni-tabulka.html?v=bad" style="width: 800px; height: 520px; border: none;"></iframe>
  <iframe class="fragment" data-fragment-index="1" src="assets/examples/uzavreni-tabulka.html?v=good" style="width: 800px; height: 520px; border: none;"></iframe>
</div>
</div>

<ul class="fragment" data-fragment-index="1">
  <li>buňky i celou tabulku vnímáme jako <em><strong>uzavřené</strong></em> i bez svislých čar a rámečku</li>
  <li>⇒ většinu rámů lze <em><strong>vypustit</strong></em> (viz dále: rušivé elementy)</li>
</ul>

<div class="note"><a href="assets/examples/uzavreni-tabulka.html">zdroj</a></div>

---

# Problém rušivých elementů

- uživatel s UI často pracuje ***každý den*** ⇒ vše, co nenese informaci, ***zdržuje a unavuje***

<div class="block-center">
  <img src="assets/rusive-cary.png" alt="Zbytečné rámy a čáry v grafu a tabulce" style="height: 560px">
</div>

- cíl: maximalizovat podíl ***datových pixelů*** (*data-ink ratio*) -- odstranit vše zbytečné, zbytek ***utlumit***

<span class="note"><a href="https://books.google.cz/books?id=qWER8Im-WYIC">Few S.: Information Dashboard Design, 2006</a>; <a href="https://books.google.cz/books?id=qmjNngEACAAJ">Tufte E. R.: The Visual Display of Quantitative Information</a></span>

---

# Datové vs. nedatové pixely

- ***nedatové pixely*** -- nenesou žádnou užitečnou informaci (dekorace, čáry, pozadí, ...)

<div class="block-center">
  <img src="assets/data-ink.png" alt="Poměr datových pixelů" style="height: 560px">
</div>

- založeno na podílu: *data-ink ratio*<br>
  Tufte E. R.: [The Visual Display of Quantitative Information](https://books.google.cz/books?id=qmjNngEACAAJ)

<span class="note"><a href="https://books.google.cz/books?id=qWER8Im-WYIC">Few S.: Information Dashboard Design, 2006</a></span>

---

# Postupné zjednodušení stránky

<div class="r-stack" style="margin-top: 1rem;">
  <iframe src="assets/examples/zjednoduseni-tabulka.html?step=0" style="width: 1500px; height: 720px; border: none; background: #f4f4f4;"></iframe>
  <iframe class="fragment" data-fragment-index="1" src="assets/examples/zjednoduseni-tabulka.html?step=1" style="width: 1500px; height: 720px; border: none; background: #f4f4f4;"></iframe>
  <iframe class="fragment" data-fragment-index="2" src="assets/examples/zjednoduseni-tabulka.html?step=2" style="width: 1500px; height: 720px; border: none; background: #f4f4f4;"></iframe>
  <iframe class="fragment" data-fragment-index="3" src="assets/examples/zjednoduseni-tabulka.html?step=3" style="width: 1500px; height: 720px; border: none; background: #f4f4f4;"></iframe>
  <iframe class="fragment" data-fragment-index="4" src="assets/examples/zjednoduseni-tabulka.html?step=4" style="width: 1500px; height: 720px; border: none; background: #f4f4f4;"></iframe>
</div>

<div class="note"><a href="https://books.google.cz/books?id=qWER8Im-WYIC">Few S.: Information Dashboard Design, 2006</a>; <a href="assets/examples/zjednoduseni-tabulka.html">zdroj</a></div>

---

# 3D efekty v grafech

<div style="margin: 1rem 2%;">
<div style="display: flex; justify-content: center; gap: 1rem; background: #f4f4f4;">
  <iframe src="assets/examples/3d-graf.html?v=bad" style="width: 790px; height: 560px; border: none;"></iframe>
  <div style="position: relative; flex: none; width: 790px; height: 560px;">
    <iframe class="fragment" data-fragment-index="1" src="assets/examples/3d-graf.html?v=good" style="position: absolute; left: 0; top: 0; width: 790px; height: 560px; border: none; margin: 0;"></iframe>
    <iframe class="fragment" data-fragment-index="2" src="assets/examples/3d-graf.html?v=good&values" style="position: absolute; left: 0; top: 0; width: 790px; height: 560px; border: none; margin: 0;"></iframe>
  </div>
</div>
</div>

<ul>
  <li><em><strong>Kolik je v lednu? Je březen nad 60?</strong></em></li>
  <li class="fragment" data-fragment-index="2">mřížka je na zadní stěně, sloupec vpředu ⇒ hodnotu <em><strong>nelze přesně odečíst</strong></em></li>
</ul>

<div class="note"><a href="https://books.google.cz/books?id=qWER8Im-WYIC">Few S.: Information Dashboard Design, 2006</a>; <a href="assets/examples/3d-graf.html">zdroj</a></div>

---

# Pravidlo předchozí zkušenosti

<div class="block-center">
  <div style="position: relative; height: 780px">
    <img src="assets/experiment.png" alt="Experiment – co je na obrázku?" style="height: 780px; margin: 0">
    <svg class="fragment" viewBox="0 0 1096 878" style="position: absolute; left: 0; top: 0; width: 100%; height: 100%">
      <ellipse cx="700" cy="420" rx="260" ry="175" fill="none" stroke="crimson" stroke-width="8" stroke-dasharray="24 12"/>
      <text x="700" y="215" text-anchor="middle" font-size="56" font-weight="bold" fill="crimson" stroke="white" stroke-width="10" paint-order="stroke">dalmatin</text>
    </svg>
  </div>
</div>

<span class="note">foto: <a href="https://doi.org/10.1167/15.9.8">R. C. James</a>; <a href="https://books.google.cz/books?id=5K07AgAAQBAJ">Johnson J.: Designing with the Mind in Mind, 2013</a>; <a href="https://books.google.cz/books?id=D8XxCwAAQBAJ">Marr D.: Vision, 2010</a></span>

---

# Pravidlo předchozí zkušenosti

- *law of past experience* -- vlastnosti ***intuitivně očekáváme*** podle ***předchozí zkušenosti***

<div style="margin: 1rem 2%;">
<div style="display: flex; justify-content: center; gap: 1rem; background: #f4f4f4;">
  <iframe src="assets/examples/predchozi-zkusenost-pruvodce.html?v=bad" style="width: 790px; height: 410px; border: none;"></iframe>
  <iframe class="fragment" data-fragment-index="1" src="assets/examples/predchozi-zkusenost-pruvodce.html?v=good" style="width: 790px; height: 410px; border: none;"></iframe>
</div>
</div>

<ul>
  <li><em><strong>Klikejte rychle na „Další“ až do odeslání.</strong></em></li>
  <li class="fragment" data-fragment-index="1">ruka si pamatuje <em><strong>polohu</strong></em> tlačítka ⇒ stejná akce vždy na <em><strong>stejném místě</strong></em></li>
  <li class="fragment" data-fragment-index="1">respektovat <em><strong>konvence platformy</strong></em> (např. pořadí OK / Zrušit ve Windows vs. macOS)</li>
</ul>

<div class="note"><a href="https://books.google.cz/books?id=5K07AgAAQBAJ">Johnson J.: Designing with the Mind in Mind, 2013</a>; <a href="assets/examples/predchozi-zkusenost-pruvodce.html">zdroj</a></div>

---

# Kontext

- sémantika je datům přiřazována na základě ***kontextu***, v kterém jsou zobrazeny (podobně jako u barev)

<br>

<div class="block-center">
  <img src="assets/kontext.png" alt="THE CAT" style="width: 70%">
</div>

<br>

<p style="text-align: center">
  <strong>Fold</strong> napkins. <strong>Polish</strong> silverware. <strong>Wash</strong> dishes.<br>
  vs.<br>
  <strong>French</strong> napkins. <strong>Polish</strong> silverware. <strong>German</strong> dishes.
</p>

<span class="note"><a href="https://books.google.cz/books?id=5K07AgAAQBAJ">Johnson J.: Designing with the Mind in Mind, 2013</a></span>

---

# Cíl uživatele

<ul>
  <li><em><strong>Nacházejí se na obrázku nůžky?</strong></em></li>
  <li class="fragment" data-fragment-index="1"><em><strong>Nacházely se na předchozím obrázku kleště? Jaké další nářadí obrázek obsahoval?</strong></em></li>
</ul>

<div class="r-stack">
  <img class="fragment fade-out" data-fragment-index="1" src="assets/naradi.png" alt="Nářadí" style="width: 70%">
  <img class="fragment" data-fragment-index="1" src="assets/naradi-filtr.png" alt="Zapamatovány jen nůžky" style="width: 62%">
</div>

<ul>
  <li>uživatel často vnímá data <em><strong>za účelem nalezení nějaké informace</strong></em></li>
  <li class="fragment">data nesouvisející s aktuálním cílem jsou filtrována → při návrhu rozhraní je <em><strong>nutné rozumět cílům uživatele</strong></em></li>
</ul>

<span class="note"><a href="https://books.google.cz/books?id=5K07AgAAQBAJ">Johnson J.: Designing with the Mind in Mind, 2013</a></span>

---

# Kachna

<div class="block-center">
  <img src="assets/kachna.jpg" alt="Gumová kachnička" style="height: 780px">
</div>

---

# Bod zaostření vs. periferní vidění

- rozlišení se od bodu zaostření směrem k periferiím vidění výrazně snižuje

<br>

<div class="block-center">
  <img src="assets/periferni-rozliseni.png" alt="Rozlišení v periferním vidění" style="height: 640px">
</div>

<span class="note"><a href="https://books.google.cz/books?id=5K07AgAAQBAJ">Johnson J.: Designing with the Mind in Mind, 2013</a></span>

---

# Žlutá a slepá skvrna

<div style="display: flex; justify-content: center; align-items: flex-end; gap: 2rem; margin-top: 2.5rem;">
  <div style="position: relative;">
    <img src="assets/sitnice-skvrny.jpg" alt="Sítnice se žlutou a slepou skvrnou" style="height: 490px; max-width: none; margin: 0;">
    <strong style="position: absolute; left: 0; top: -1.3em;">žlutá skvrna</strong>
    <strong style="position: absolute; right: 0; top: -1.3em;">slepá skvrna</strong>
  </div>
  <img src="assets/receptory.png" alt="Hustota čípků a tyčinek na sítnici" style="height: 490px; max-width: none; margin: 0;">
</div>

- ***žlutá skvrna*** -- nejvyšší koncentrace čípků ⇒ ostré a barevné vidění jen v ***malé části*** zorného pole
- ***slepá skvrna*** -- vyústění zrakového nervu, ***žádné fotoreceptory*** -- mozek místo „dokreslí“ z okolí

<span class="note"><a href="https://books.google.cz/books?id=5K07AgAAQBAJ">Johnson J.: Designing with the Mind in Mind, 2013</a></span>

---

# Vyzkoušejte si slepou skvrnu

<div style="display: flex; justify-content: center; align-items: center; gap: 1000px; height: 420px; margin-top: 1rem;">
  <span style="font-size: 160px; font-weight: bold; line-height: 1;">+</span>
  <span style="display: inline-block; width: 90px; height: 90px; border-radius: 50%; background: #333;"></span>
</div>

<ul>
  <li><em><strong>zavřete levé oko</strong></em>, pravým se dívejte na <em><strong>křížek</strong></em> a pomalu se přibližujte nebo vzdalujte</li>
  <li>v určité vzdálenosti <em><strong>tečka zmizí</strong></em> -- její obraz dopadá na slepou skvrnu</li>
</ul>

<span class="note"><a href="https://books.google.cz/books?id=5K07AgAAQBAJ">Johnson J.: Designing with the Mind in Mind, 2013</a></span>

---

# Kam zobrazit chybu

<div style="margin: 1rem 2%;">
<div style="display: flex; justify-content: center; gap: 1rem; background: #f4f4f4;">
  <iframe src="assets/examples/chyba-formular.html?v=bad" style="width: 790px; height: 500px; border: none;"></iframe>
  <iframe class="fragment" data-fragment-index="1" src="assets/examples/chyba-formular.html?v=good" style="width: 790px; height: 500px; border: none;"></iframe>
</div>
</div>

<ul>
  <li><em><strong>Klikněte na „Odeslat“. Odeslalo se to?</strong></em></li>
  <li class="fragment" data-fragment-index="1">pohled je u tlačítka ⇒ hláška mimo bod zaostření <em><strong>není vidět</strong></em> -- chybu ukázat <em><strong>u pole</strong></em> a u tlačítka</li>
</ul>

<div class="note"><a href="https://books.google.cz/books?id=5K07AgAAQBAJ">Johnson J.: Designing with the Mind in Mind, 2013</a>; <a href="assets/examples/chyba-formular.html">zdroj</a></div>

---

# Periferní vidění

- periferní vidění je velmi ***citlivé na pohyb*** (dané evolucí)

<div class="block-center">
  <img src="assets/periferni-pohyb.jpg" alt="Periferní vidění" style="height: 560px">
</div>

- pohyby/blikání snadno rozptýlí uživatele<br>
  → použít ***pouze pro důležité upozornění uživatele*** (kritická hodnota)

<span class="note"><a href="https://books.google.cz/books?id=5K07AgAAQBAJ">Johnson J.: Designing with the Mind in Mind, 2013</a>; <a href="https://books.google.cz/books?id=_shGBQAAQBAJ">Lindsay, P., Norman, D.: Human Information Processing, 2013</a></span>

---

# Pohyb v UI

<div style="margin: 1rem 2%; background: #f4f4f4; display: flex; justify-content: center;">
  <div style="position: relative; width: 1200px; height: 480px;">
    <iframe class="fragment fade-out" data-fragment-index="1" src="assets/examples/periferni-pohyb.html?v=bad" style="position: absolute; left: 0; top: 0; width: 1200px; height: 480px; border: none; margin: 0;"></iframe>
    <iframe class="fragment" data-fragment-index="1" src="assets/examples/periferni-pohyb.html?v=good" style="position: absolute; left: 0; top: 0; width: 1200px; height: 480px; border: none; margin: 0;"></iframe>
  </div>
</div>

<ul>
  <li><em><strong>Co vyžaduje pozornost?</strong></em></li>
  <li class="fragment" data-fragment-index="1">pohyb přitáhne pohled i z periferie ⇒ jen pro <em><strong>kritické upozornění</strong></em>, nic jiného se nehýbe</li>
  <li class="fragment" data-fragment-index="1">respektovat nastavení <code>prefers-reduced-motion</code></li>
</ul>

<div class="note"><a href="https://books.google.cz/books?id=5K07AgAAQBAJ">Johnson J.: Designing with the Mind in Mind, 2013</a>; <a href="assets/examples/periferni-pohyb.html">zdroj</a></div>

---

# Rozmístění prvků na obrazovce

- uživatel přehlédne ***celek***, pak ***skenuje*** -- text bez struktury typicky ve tvaru písmene ***F***

<div class="block-center">
  <img src="assets/rozmisteni.png" alt="Důležitost oblastí obrazovky" style="height: 460px">
</div>

- ***důležité informace do důležitých oblastí*** -- vlevo nahoře, začátky nadpisů a řádků
- navigaci nechat na ***očekávaném místě*** (předchozí zkušenost), ale nesmí ***převážit obsah***
- strukturovat text -- nadpisy, odrážky, klíčová slova na začátek ⇒ skenování vede k podstatnému

<span class="note"><a href="https://books.google.cz/books?id=qWER8Im-WYIC">Few S.: Information Dashboard Design, 2006</a>; <a href="https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content-discovered/">Nielsen J., 2006</a>; <a href="https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/">Pernice K., 2017</a></span>

---

# Fittsův zákon

- čas zaměření cíle roste se ***vzdáleností*** <i>D</i> a klesá s ***velikostí*** <i>W</i> cíle

<p style="text-align: center; font-family: serif; font-size: 120%"><i>T</i> = <i>a</i> + <i>b</i> · log<sub>2</sub>(1 + <i>D</i> / <i>W</i>)</p>

<svg viewBox="0 0 1500 380" style="width: 1500px; height: 380px; display: block; margin: 0.5rem auto; font-family: inherit;">
  <defs><marker id="fa" markerWidth="12" markerHeight="12" refX="10" refY="6" orient="auto"><path d="M0,0 L12,6 L0,12 Z" fill="#888"/></marker></defs>
  <g transform="translate(60,70)"><path d="M0,0 L0,40 L11,30 L19,48 L26,45 L18,27 L32,27 Z" fill="#333"/></g>
  <line x1="110" y1="95" x2="1240" y2="95" stroke="#888" stroke-width="3" stroke-dasharray="12 8" marker-end="url(#fa)"/>
  <text x="680" y="80" text-anchor="middle" font-size="36" fill="#555"><tspan font-style="italic">D</tspan> velké</text>
  <rect x="1255" y="75" width="40" height="40" fill="#999"/>
  <text x="1275" y="160" text-anchor="middle" font-size="36" fill="#555"><tspan font-style="italic">W</tspan> malé</text>
  <text x="1340" y="105" font-size="36" font-weight="bold" fill="#b3261e">pomalé</text>
  <g transform="translate(60,250)"><path d="M0,0 L0,40 L11,30 L19,48 L26,45 L18,27 L32,27 Z" fill="#333"/></g>
  <line x1="110" y1="275" x2="400" y2="275" stroke="#888" stroke-width="3" stroke-dasharray="12 8" marker-end="url(#fa)"/>
  <text x="255" y="260" text-anchor="middle" font-size="36" fill="#555"><tspan font-style="italic">D</tspan> malé</text>
  <rect x="415" y="215" width="220" height="120" rx="8" fill="#999"/>
  <text x="525" y="370" text-anchor="middle" font-size="36" fill="#555"><tspan font-style="italic">W</tspan> velké</text>
  <text x="680" y="285" font-size="36" font-weight="bold" fill="#1a7f37">rychlé</text>
</svg>

- časté akce = ***velká tlačítka blízko*** místa, kde uživatel pracuje; destruktivní akce ***dál***

<span class="note"><a href="https://lawsofux.com/">https://lawsofux.com/</a>; <a href="https://books.google.cz/books?id=5K07AgAAQBAJ">Johnson J.: Designing with the Mind in Mind, 2013</a></span>

---

# Fittsův zákon v UI

<div style="margin: 1rem 2%;">
<div style="display: flex; justify-content: center; gap: 1rem; background: #f4f4f4;">
  <iframe src="assets/examples/fitts-radky.html?v=bad" style="width: 790px; height: 440px; border: none;"></iframe>
  <iframe class="fragment" data-fragment-index="1" src="assets/examples/fitts-radky.html?v=good" style="width: 790px; height: 440px; border: none;"></iframe>
</div>
</div>

<ul>
  <li><em><strong>Zaškrtněte „změna stavu“.</strong></em></li>
  <li class="fragment" data-fragment-index="1">klikací je celý řádek / celý <code>&lt;label&gt;</code> ⇒ větší <i>W</i>, rychlejší a přesnější zásah</li>
</ul>

<div class="note"><a href="https://lawsofux.com/">https://lawsofux.com/</a>; <a href="assets/examples/fitts-radky.html">zdroj</a></div>

---

# Hickův zákon

- čas rozhodnutí roste s ***počtem voleb*** <i>n</i>: <i>T</i> = <i>b</i> · log<sub>2</sub>(<i>n</i> + 1)

<div style="margin: 1rem 2%;">
<div style="display: flex; justify-content: center; gap: 1rem; background: #f4f4f4;">
  <iframe src="assets/examples/hick-menu.html?v=bad" style="width: 790px; height: 640px; border: none;"></iframe>
  <iframe class="fragment" data-fragment-index="1" src="assets/examples/hick-menu.html?v=good" style="width: 790px; height: 640px; border: none;"></iframe>
</div>
</div>

<ul>
  <li class="fragment" data-fragment-index="1"><em><strong>seskupit</strong></em> související volby, nejčastější nahoru a zvýraznit</li>
  <li class="fragment" data-fragment-index="1">pokročilé volby skrýt (<em>progressive disclosure</em>), destruktivní akci oddělit</li>
</ul>

<div class="note"><a href="https://lawsofux.com/">https://lawsofux.com/</a>; <a href="https://books.google.cz/books?id=5K07AgAAQBAJ">Johnson J., 2013</a>; <a href="assets/examples/hick-menu.html">zdroj</a></div>

---

# Uživatel na prvním místě

- s uživateli pracovat ***od počátku*** a ***opakovaně*** -- návrh zaměřený na člověka

<svg viewBox="0 0 1400 540" style="width: 1300px; height: 500px; display: block; margin: 0.5rem auto; font-family: inherit;">
  <defs><marker id="ua" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#999"/></marker></defs>
  <path class="fragment" data-fragment-index="1" d="M921,98 A470,195 0 0 1 1136,197" fill="none" stroke="#999" stroke-width="5" marker-end="url(#ua)"/>
  <path class="fragment" data-fragment-index="2" d="M1136,343 A470,195 0 0 1 921,442" fill="none" stroke="#999" stroke-width="5" marker-end="url(#ua)"/>
  <path class="fragment" data-fragment-index="3" d="M479,442 A470,195 0 0 1 264,343" fill="none" stroke="#999" stroke-width="5" marker-end="url(#ua)"/>
  <path class="fragment" data-fragment-index="4" d="M264,197 A470,195 0 0 1 479,98" fill="none" stroke="#999" stroke-width="5" marker-end="url(#ua)"/>
  <g>
    <rect x="510" y="20" width="380" height="110" rx="14" fill="white" stroke="#555" stroke-width="3"/>
    <text x="700" y="67" text-anchor="middle" font-size="36" font-weight="bold" fill="#333">1. pochopit uživatele</text>
    <text x="700" y="109" text-anchor="middle" font-size="34" fill="#555">a kontext použití</text>
  </g>
  <g class="fragment" data-fragment-index="1">
    <rect x="980" y="215" width="380" height="110" rx="14" fill="white" stroke="#555" stroke-width="3"/>
    <text x="1170" y="262" text-anchor="middle" font-size="36" font-weight="bold" fill="#333">2. stanovit</text>
    <text x="1170" y="304" text-anchor="middle" font-size="34" fill="#555">požadavky</text>
  </g>
  <g class="fragment" data-fragment-index="2">
    <rect x="510" y="410" width="380" height="110" rx="14" fill="white" stroke="#555" stroke-width="3"/>
    <text x="700" y="457" text-anchor="middle" font-size="36" font-weight="bold" fill="#333">3. navrhnout</text>
    <text x="700" y="499" text-anchor="middle" font-size="34" fill="#555">a prototypovat</text>
  </g>
  <g class="fragment" data-fragment-index="3">
    <rect x="40" y="215" width="380" height="110" rx="14" fill="white" stroke="#555" stroke-width="3"/>
    <text x="230" y="262" text-anchor="middle" font-size="36" font-weight="bold" fill="#333">4. otestovat</text>
    <text x="230" y="304" text-anchor="middle" font-size="34" fill="#555">s uživateli</text>
  </g>
  <text class="fragment" data-fragment-index="4" x="700" y="284" text-anchor="middle" font-size="40" font-weight="bold" fill="#b3261e">↻ opakovat</text>
</svg>

<ul>
  <li class="fragment" data-fragment-index="5">na odhalení většiny problémů stačí test s <em><strong>5 uživateli</strong></em> ⇒ testovat <em><strong>často a v malém</strong></em></li>
</ul>

<p class="fragment" data-fragment-index="6" style="text-align: center;"><em><strong>UI může být navržené dle design principů. Pokud ho však uživatelé nepřijmou<br>
a budou s ním pracovat neradi, jeho význam bude ztrácet smysl.</strong></em></p>

<span class="note"><a href="https://www.iso.org/standard/77520.html">ISO 9241-210:2019</a>; <a href="https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/">Nielsen J.: Why You Only Need to Test with 5 Users, 2000</a></span>

---

# Nielsenových 10 heuristik použitelnosti

<div style="display: flex; gap: 4rem">
<div style="flex: 1">

1. ***viditelnost stavu systému***<br><span class="grey">uživatel ví, co se děje (načítání, výsledek)</span>
2. ***shoda se skutečným světem***<br><span class="grey">jazyk a pojmy uživatele, ne interní ID</span>
3. ***kontrola a svoboda uživatele***<br><span class="grey">zpět, zrušit, opravit</span>
4. ***konzistence a standardy***<br><span class="grey">stejné věci vypadají a fungují stejně</span>
5. ***prevence chyb***<br><span class="grey">vhodné vstupy, potvrzení nevratných akcí</span>

</div>
<div style="flex: 1">

6. ***rozpoznání místo vybavování***<br><span class="grey">výběr ze seznamu místo psaní z paměti</span>
7. ***flexibilita a efektivita***<br><span class="grey">filtry, řazení, zkratky pro zkušené</span>
8. ***estetický a minimalistický design***<br><span class="grey">nic nesouvisejícího</span>
9. ***rozpoznání a náprava chyb***<br><span class="grey">srozumitelná chybová hláška s návodem</span>
10. ***nápověda a dokumentace***<br><span class="grey">nápověda přímo u položek</span>

</div>
</div>

<span class="note"><a href="https://www.nngroup.com/articles/ten-usability-heuristics/">Nielsen J.: 10 Usability Heuristics for User Interface Design, 1994</a></span>
