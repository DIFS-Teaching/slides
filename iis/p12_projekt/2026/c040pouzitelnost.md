# Použitelnost

<span class="grey">Akce a události -- nejčastější srážky bodů (počet týmů z 30):</span>

- **stránkování seznamů chybí**: **19**
  - seznamy se vypisují celé; jednou stránkování jen na klientu (server vrací vše)
- **hierarchie kategorií jen jako plochý seznam** (nebo jen 2 úrovně): **19**
  - typicky ve výběru kategorie ve formuláři tvorby události
- klientská validace formulářů: 7
  - `novalidate` vypíná validaci prohlížeče
- nevhodné typy vstupních polí: telefon jako `text` (→ `type="tel"`), ruční zadávání souřadnic, rodičovská kategorie jako textové pole
- chybějící oznámení o (ne)provedení akce -- událost se nevytvoří a uživatel se nic nedozví
- všechny formuláře na jedné stránce, odhlášení mimo viditelnou oblast

---

# Použitelnost

- navigace v rámci IS -- vím, kde jsem (menu, breadcrumb), routing (ne vše na jedné URL)
- vhodné formulářové prvky (`input type=...`, výběr ze stromu, mapa, kalendář)
- validace vstupních dat -- na klientu ***i*** na serveru
- informace o stavu akcí (vykonává se stále operace? povedla se?)
- stránkování (FE + BE + DB)
- dá se to intuitivně používat (dodán tutoriál/video)

<br>

- ***pochvala:*** propojení s Google kalendářem, import reálných událostí z data.Brno
- vlastní zadání: systémy reálně použitelné v praxi (např. IS pro SOČ na Slovensku)
