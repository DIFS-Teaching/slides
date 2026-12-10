# Splnění případů užití

<span class="grey">Akce a události -- nejčastěji chybějící nebo neúplné (počet týmů z 30):</span>

- **správa vlastního profilu** registrovaného uživatele: **19**
- **tvorba uživatele administrátorem**: 9
- **potvrzení úhrady vstupného** správcem události: 9
  - potvrzovat mohl jen admin/moderátor, nebo dokonce sám účastník
- **úprava (správa) události** po jejím vytvoření: 7
- moderování komentářů: 4, hodnocení události: 4 (jednou i opakovaně týmž uživatelem)

<br>

- ***„Nepodařilo se mi otestovat“*** -- chybějící testovací data nebo nepoužitelné formuláře
  - co nejde vyzkoušet (ani to není ve videu), nelze uznat

---

# Splnění případů užití

Neznalost (nedomyšlení) domény:

- unikátní název události -- proč?
- kapacita místnosti, pak *neomezená* kapacita události, pak ještě kapacita typů vstupenek
- tvořím událost → zjistím, že chybí místo → přidám místo → ***formulář události je pryč***
- schválení kategorie na 3. úrovni hierarchie → kategorie zmizí → událost nejde schválit
- nevalidovaná data místa konání (PSČ, souřadnice, otevírací doba vs. datum)
- hierarchie kategorií jako pevný enum o 2 úrovních
