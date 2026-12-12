# Specifikace webové aplikace: PoE Crafting & Currency Archiv

## 1. Funkční specifikace

### 1.1 Charakteristika funkčností a UseCase diagram

Aplikace slouží jako osobní archiv a plánovač craftovacích postupů pro hru Path of Exile s provozem na straně klienta. Cílem je uchovávat osvědčené postupy napříč ligami, evidovat kroky i spotřebovanou currency a mít možnost data zálohovat.

Hlavní funkčnosti:

- **Správa craftovacích plánů (receptů):** vytvoření nového plánu (název itemu, base item, liga, tagy, poznámky), úprava existujícího plánu, duplikování staršího plánu do nové ligy a smazání záznamu.
- **Správa kroků a currency:** přidávání, úprava, přeřazení a mazání jednotlivých kroků postupu, zápis odhadované i reálně spotřebované currency a automatický součet spotřeby za celý recept.
- **Vyhledávání a filtrování:** fulltextové hledání podle názvu itemu/poznámky a filtrování podle ligy, tagu nebo stavu zpracování.
- **Klientská persistence a zálohování:** automatické ukládání změn do `localStorage` prohlížeče, ruční export všech dat do souboru `.json` a import dat ze souboru `.json` s ověřením struktury.

*UseCase diagram:*

Aktérem je **Hráč**, který provádí správu plánů, správu kroků a currency, filtrování/vyhledávání a export/import dat.

![UseCase Diagram](UseCase_diagram.drawio.png)

### 1.2 Uživatelské role a oprávnění

Protože jde o klientskou aplikaci bez centrálního přihlašování, role definují pracovní režimy uživatele:

- **Hráč (plný režim):** má oprávnění vytvářet, upravovat, duplikovat a mazat plány i kroky, zadávat spotřebu currency, filtrovat, přepínat režimy a provádět export i import JSON záloh.
- **Režim craftování / čtení:** určený při samotném craftování ve hře proti nechtěným úpravám. Uživatel může plány prohlížet, vyhledávat/filtrovat, kopírovat údaje a odškrtávat si průběh kroků, ale nemůže přepisovat strukturu receptu, mazat záznamy ani spouštět import dat.

### 1.3 Uživatelské grafické rozhraní (GUI) a funkčnosti

Rozhraní je navrženo přehledně pro práci na desktopu i pro rychlé nahlédnutí na menším displeji:

- **Horní lišta:** název aplikace, vyhledávací pole, rychlé filtry (liga, stav/tag), přepínač režimu (Plný režim / Režim čtení) a tlačítka pro export/import JSON.
- **Seznam craftovacích plánů:** přehled karet uložených receptů se základními údaji (název itemu, liga, počet kroků, souhrn currency) a tlačítkem pro vytvoření nového plánu.
- **Detail plánu a editor kroků:** zobrazení vybraného plánu, seznam kroků postupu, formulář pro přidání/úpravu kroku a evidenci spotřebované currency, akce pro duplikaci nebo smazání plánu.

*Náčrt rozvržení GUI:*

![Náčrt rozvržení GUI](Wireframe.drawio.png)

## 2. Technická specifikace

### 2.1 Popis tříd a Class diagram

Návrh rozděluje logiku aplikace do několika přehledných tříd, aby každá řešila jen svou část:

- **`CraftStep`:** představuje jeden krok postupu (`id`, `title`, `notes` – např. požadované mody nebo volné prefixy/suffixy, `estimatedCost`, `actualCost`). Umožňuje upravit krok, zapsat náklady a ověřit zadané hodnoty.
- **`CraftPlan`:** představuje celý craftovací recept (`id`, `itemName`, `baseItem`, `league`, `tags`, `notes`, seznam kroků `steps`). Umožňuje přidávat, upravovat a odebírat kroky, spočítat celkovou cenu z kroků a zkopírovat recept do nové ligy.
- **`StorageService`:** stará se o ukládání a načítání dat v `localStorage` prohlížeče a o převod dat do souboru `.json` (export) a zpět ze souboru (import).
- **`PlannerManager`:** řídí seznam receptů, filtrování, vyhledávání, přepínání režimu (úpravy / čtení) a předává data ke zpracování do `StorageService`.

*Class diagram:*

![Class diagram:](ClassDiagram.drawio.png)

### 2.2 Použité technologie a funkčnosti částí aplikace

- **Technologie:** HTML5, CSS3, JavaScript (OOP moduly), React (UI komponenty), Vite (sestavení a lokální vývoj), Web Storage API (`localStorage`), File/JSON zpracování na klientovi, Git pro verzování. Jako možné budoucí rozšíření lze zvážit načítání doplňkových podkladů/obrázků z externích zdrojů.
- **Části aplikace:**
  - *Přehled a filtrace:* zobrazuje filtrovaný seznam plánů a spouští tvorbu nového záznamu.
  - *Detail a správa kroků:* umožňuje editaci postupu craftu a sledování nákladů.
  - *Správa záloh:* řeší stažení JSON zálohy a načtení existující zálohy ze souboru.

### 2.3 Datový logický model

Hlavní datové celky a jejich vztahy:

- **Recept (`CraftPlan` – 1) a kroky (`CraftStep` – 0 až N):** jeden recept na předmět obsahuje nula nebo více seřazených kroků (např. příprava základu, spam currency, bench craft).
- **Krok postupu (`CraftStep`):** obsahuje název kroku, poznámky (např. přijatelné mody, počet volných prefixů nebo suffixů), odhadovanou a reálně spotřebovanou currency. Z kroků se pak sčítají náklady za celý recept.
- **Záloha:** struktura při exportu a importu do souboru JSON, která drží verzi formátu, datum vytvoření a seznam receptů.

### 2.4 Popis architektury a jejích částí

Aplikace běží jako klientská jednostránková aplikace (SPA) a rozděluje logiku do několika přehledných vrstev (inspirováno principem MVC):

- **Zobrazení (View – React komponenty):** vykresluje seznam receptů, filtry, formuláře, detail receptu i kroky a předává uživatelské akce dál.
- **Logika a modely (Model a řízení – OOP třídy):** třídy `CraftPlan`, `CraftStep` a `PlannerManager` drží data receptů, výpočty nákladů, filtrování, režim práce a pravidla úprav odděleně od samotného vzhledu.
- **Ukládání dat (`StorageService` + `localStorage` + JSON):** ukládá aktuální stav v prohlížeči a řeší převod dat do souboru JSON při exportu a jejich načtení zpět při importu.
