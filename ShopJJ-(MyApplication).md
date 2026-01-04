# 🛒 E-Commerce Platforma ShopJJ
ShopJJ je robustní, produkčně orientovaná mobilní aplikace pro systém Android, zaměřená na prodej produktů z oblasti 3D tisku (tiskárny, filamenty, příslušenství). Projekt kombinuje moderní reaktivní programování s architekturou MVVM a plnou integrací cloudového ekosystému Firebase.
# 🌟 Uživatelský zážitek a Flow aplikace
## 🎬 První spuštění a Onboarding
Vstup do aplikace je uvozen krátkým interaktivním AI videem, které uživatele dynamicky seznámí s brandem. Následuje modul pro autentizaci (přihlášení/registrace), který je plně napojen na Firebase Auth. Profily uživatelů jsou vázány na e-mailovou adresu, což zajišťuje persistenci dat napříč zařízeními.


<img width="300"  alt="image" src="https://github.com/user-attachments/assets/b98e7e69-da48-409d-a02b-f9b29e51624d" />
<img width="300"  alt="image" src="https://github.com/user-attachments/assets/d12fa143-440a-4d06-be0c-c6bd3c595a1e" /><img width="300" alt="image" src="https://github.com/user-attachments/assets/3a355d98-bcbc-4d67-b898-bebab3db28ff" />

## 🏠 Inteligentní Dashboard (Hlavní stránka)
Centrální bod aplikace je navržen s důrazem na konverzi a přehlednost:

-**Chytré vyhledávání:** Full-textové vyhledávání s funkcí okamžitého smazání dotazu a inteligentním doporučováním produktů na základě klíčových slov.

-**Dynamický Marketing:** Reklamní bannery a sekce "Populární produkty" jsou synchronizovány v reálném čase přes Firebase Realtime Database.

-**Kategorizace:** Rychlý přístup k segmentům 3D tiskárny, Filamenty a Příslušenství.

-**Navigace:** Spodní navigační panel je dostupný pouze na úvodní obrazovce pro čistý design. Na ostatních podstránkách jej nahrazuje kontextové tlačítko "Zpět"

<img width="300" alt="image" src="https://github.com/user-attachments/assets/af6b6a99-42db-440f-bf1e-3d3116acd1d0" />
<img width="300"  alt="image" src="https://github.com/user-attachments/assets/056549f0-9ffa-40bc-881c-efc2b1d55cee" />


## 🖼️ Detail produktu a interaktivita
Detailní náhled využívá knihovnu PhotoView pro imerzivní prohlížení:

-**Gesta:** Podpora pro pinch-to-zoom a dvojklik pro detailní zkoumání textur (např. kvality tisku).

-**Sociální funkce:** Možnost sdílení textového popisu produktu a přidání do seznamu oblíbených (srdíčko).

-**Specifická logika:** U 3D tiskáren je implementována podmíněná validace – produkt nelze vložit do košíku, dokud uživatel nezvolí variantu (Sestavená vs. Stavebnice).

-**Informace:** Zobrazení ceny, hodnocení, popisu a správa množství (quantity).

<img width="300" alt="image" src="https://github.com/user-attachments/assets/5ae4e9dd-caed-4ffa-bd26-0db4d7534585" />


# 🛒 Košík a Správa objednávek
## 🧺 Systém košíku a oblíbených

-**Synchronizace:** Košík i seznam oblíbených jsou spárovány s unikátním UID uživatele ve Firebase.

-**Notifikace:** Ikona košíku v navigaci obsahuje dynamický odznak (badge) s počtem položek.

-**Limity:** Systém z logistických důvodů omezuje košík na maximálně 20 položek.

-**Kalkulace:** Automatický výpočet daně, dopravy a výsledné sumy v reálném čase.

<img src="https://github.com/user-attachments/assets/88152f8a-8736-47de-90e6-f39f27a96513" width="300">
<img width="300" alt="image" src="https://github.com/user-attachments/assets/8a99d8aa-ddee-46de-b1d2-b94e942348cb" />


## 💳 Objednávkový proces (Checkout)
Při dokončení objednávky probíhá dvoufázové potvrzení:

-**Potvrzovací dialog:** Dotaz, zda si uživatel skutečně přeje objednávku odeslat.

-**Informační okno:** Oznámení o přijetí a možnost přechodu do historie. Stav objednávky je signalizován notifikačním kolečkem v navigaci, které zmizí až po změně stavu (z "Odesláno" na "Dokončeno" nebo "Zrušeno").

## 📜 Historie a správa objednávek
Objednávky jsou ukládány do Firebase Firestore a nabízejí pokročilé funkce:

-**Detail objednávky:** Zobrazení ID, statusu, data, seznamu produktů a digitální účtenky

-**Interakce:** Možnost zaplacení (přepne do statusu "Dokončeno") nebo zrušení objednávky

-**Management:** Hromadné nebo jednotlivé mazání záznamů a pokročilé třídění (podle ceny, času nebo statusu).

<img width="300" alt="image" src="https://github.com/user-attachments/assets/b3f97f35-f9d8-46a4-ac8d-9551a508f585" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/09d0a8ef-57a4-424e-9d68-d073c58e31df" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/ee7ffafc-6079-4960-8272-0c9ca9cd044b" />

# 🛠 Technická Specifikace
## 🏗️ Architektura

-**Repository:** Abstrakce nad Firebase API, zajišťující čistý přístup k datům.

-**Helpery:** Třídy jako ManagmentCart a TinyDB pro lokální serializaci JSON dat v SharedPreferences.

## ☁️ Cloudová Infrastruktura
<img width="651" height="207" alt="image" src="https://github.com/user-attachments/assets/b45b9efa-0823-4395-8c22-0226de6ef0e6" />