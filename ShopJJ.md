# 🛒 E-Commerce Platforma ShopJJ
ShopJJ je robustní, produkčně orientovaná mobilní aplikace pro systém Android, zaměřená na prodej produktů z oblasti 3D tisku (tiskárny, filamenty, příslušenství). Projekt kombinuje moderní reaktivní programování s architekturou MVVM a plnou integrací cloudového ekosystému Firebase.
# 🌟 Uživatelský zážitek a Flow aplikace
## 🎬 První spuštění a Onboarding
Vstup do aplikace je uvozen krátkým interaktivním AI videem, které uživatele dynamicky seznámí s brandem. Následuje modul pro autentizaci (přihlášení/registrace), který je plně napojen na Firebase Auth. Profily uživatelů jsou vázány na e-mailovou adresu, což zajišťuje persistenci dat napříč zařízeními.
![Screenshot_2026-01-04-21-23-38-656_com example myapplication](https://github.com/user-attachments/assets/a2b63dcf-7c7c-4da1-be70-915d14c99f1e)

## 🏠 Inteligentní Dashboard (Hlavní stránka)
Centrální bod aplikace je navržen s důrazem na konverzi a přehlednost:
-Chytré vyhledávání: Full-textové vyhledávání s funkcí okamžitého smazání dotazu a inteligentním doporučováním produktů na základě klíčových slov.
-Dynamický Marketing: Reklamní bannery a sekce "Populární produkty" jsou synchronizovány v reálném čase přes Firebase Realtime Database.Kategorizace: Rychlý přístup k segmentům 3D tiskárny, Filamenty a Příslušenství.
-Navigace: Spodní naviga
ční panel je dostupný pouze na úvodní obrazovce pro čistý design. Na ostatních podstránkách jej nahrazuje kontextové tlačítko "Zpět"
## 🖼️ Detail produktu a interaktivita
Detailní náhled využívá knihovnu PhotoView pro imerzivní prohlížení:
-Gesta: Podpora pro pinch-to-zoom a dvojklik pro detailní zkoumání textur (např. kvality tisku).
-Sociální funkce: Možnost sdílení textového popisu produktu a přidání do seznamu oblíbených (srdíčko).
-Specifická logika: U 3D tiskáren je implementována podmíněná validace – produkt nelze vložit do košíku, dokud uživatel nezvolí variantu (Sestavená vs. Stavebnice).
-Informace: Zobrazení ceny, hodnocení, popisu a správa množství (quantity).
# 🛒 Košík a Správa objednávek
## 🧺 Systém košíku a oblíbených
-Synchronizace: Košík i seznam oblíbených jsou spárovány s unikátním UID uživatele ve Firebase.
-Notifikace: Ikona košíku v navigaci obsahuje dynamický odznak (badge) s počtem položek.
-Limity: Systém z logistických důvodů omezuje košík na maximálně 20 položek.
-Kalkulace: Automatický výpočet daně, dopravy a výsledné sumy v reálném čase.
![Screenshot_2026-01-04-21-23-38-656_com example myapplication](https://github.com/user-attachments/assets/88152f8a-8736-47de-90e6-f39f27a96513)

## 💳 Objednávkový proces (Checkout)
Při dokončení objednávky probíhá dvoufázové potvrzení:
-Potvrzovací dialog: Dotaz, zda si uživatel skutečně přeje objednávku odeslat.
-Informační okno: Oznámení o přijetí a možnost přechodu do historie. Stav objednávky je signalizován notifikačním kolečkem v navigaci, které zmizí až po změně stavu (z "Odesláno" na "Dokončeno" nebo "Zrušeno").
## 📜 Historie a správa objednávek
Objednávky jsou ukládány do Firebase Firestore a nabízejí pokročilé funkce:
-Detail objednávky: Zobrazení ID, statusu, data, seznamu produktů a digitální účtenky
-Interakce: Možnost zaplacení (přepne do statusu "Dokončeno") nebo zrušení objednávky
-Management: Hromadné nebo jednotlivé mazání záznamů a pokročilé třídění (podle ceny, času nebo statusu).
# 🛠 Technická Specifikace
## 🏗️ Architektura
-Repository: Abstrakce nad Firebase API, zajišťující čistý přístup k datům.
-Helpery: Třídy jako ManagmentCart a TinyDB pro lokální serializaci JSON dat v SharedPreferences.
## ☁️ Cloudová Infrastruktura
<img width="651" height="207" alt="image" src="https://github.com/user-attachments/assets/b45b9efa-0823-4395-8c22-0226de6ef0e6" />