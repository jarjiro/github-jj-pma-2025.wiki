
Hraukol13 je komplexní Android aplikace navržená pro interaktivní testování znalostí v širokém spektru oborů – od přírodních věd až po historii. Projekt představuje spojení zábavné herní mechaniky s robustním systémem pro správu dat, který uživatelům umožňuje nejen hrát, ale také sledovat svůj dlouhodobý progres.

Průběh hry a uživatelský zážitek
Aplikace provází uživatele celým herním cyklem od personalizovaného vstupu až po detailní analýzu výsledků:

Personalizace: Hned při startu aplikace motivuje hráče k zadání jména, které následně doprovází jeho dosažené úspěchy.
<img width="296" height="117" alt="image" src="https://github.com/user-attachments/assets/2d6efc6c-bf79-4bf0-8c29-ab13455acb23" />


Dynamický herní engine: Díky algoritmu pro míchání otázek (shuffled) je každá herní relace unikátní. Hráč čelí otázkám s různou obtížností, přičemž aplikace okamžitě reaguje na zvolené odpovědi a plynule řídí průběh kvízu.

Komplexní historie: Systém automaticky ukládá každou odehranou hru do lokálního archivu. Uživatel má plnou kontrolu nad svými daty – výsledky může procházet, mazat jednotlivé záznamy nebo kompletně vyčistit historii jedním kliknutím.

Architektura a technologie
Z technického hlediska je Hraukol13 ukázkou moderního vývoje aplikací podle aktuálních standardů Google:

Data pod kontrolou (Room & SQL): Aplikace využívá knihovnu Room pro lokální persistenci dat. To zajišťuje, že otázky i výsledky jsou bezpečně uloženy přímo v zařízení a dostupné i bez připojení k internetu.

Moderní architektura MVVM: Rozdělení aplikace na vrstvy (Model-View-ViewModel) zaručuje, že kód je snadno udržovatelný a odolný vůči chybám (např. při otočení obrazovky zůstávají data díky ViewModelu zachována).

Reaktivní programování: Pomocí LiveData a mechanismu Observer se uživatelské rozhraní automaticky aktualizuje v momentě, kdy dojde ke změně v databázi, což vytváří dojem plynulého a živého prostředí.

Výkon a plynulost: Náročné operace s databází jsou vykonávány asynchronně pomocí Kotlin Coroutines, takže aplikace zůstává bleskově rychlá a nikdy neblokuje hlavní uživatelské vlákno.

Aplikace je doplněna o sadu demo otázek z oblastí chemie, geografie a historie, což umožňuje okamžité testování ihned po instalaci.