
Magická Koule je hravá Android aplikace, která do digitální podoby převádí populární věšteckou pomůcku pro rychlé rozhodování.

Funkcionalita a uživatelské rozhraní
Aplikace poskytuje čisté a minimalistické rozhraní, které uživatele přímo vybízí k interakci. Hlavním cílem je simulovat náhodné rozhodovací procesy:

Inteligentní interakce: Uživatel položí otázku typu „ano/ne“ a systém pomocí algoritmu náhodného výběru vygeneruje jednu z jedenácti osudových odpovědí. Ty jsou pečlivě rozděleny na kladné, neutrální a záporné, aby pokryly celé spektrum možných scénářů.

<img width="377" height="359" alt="image" src="https://github.com/user-attachments/assets/186412a1-6609-4a33-b9bc-d269720af456" />

Validace a automatizace: Aplikace dbá na logiku průchodu – obsahuje kontrolu prázdného vstupu, která uživatele pomocí decentního oznámení (Toast) upozorní na chybějící otázku. Po každém úspěšném „věštění“ navíc automaticky vyčistí vstupní pole, čímž připraví aplikaci pro další dotaz bez zbytečných kroků navíc.

Technické zpracování
Responzivní design: Použití ConstraintLayoutu zaručuje, že grafické prvky aplikace (vstupní pole, tlačítko a vizuální odpověď) zůstanou správně zarovnané a vizuálně atraktivní na široké škále zařízení, od malých telefonů až po velké tablety.

Efektivní logika v Kotlinu: K výběru odpovědí je využita kolekce List v kombinaci s výkonným generátorem náhodných čísel z knihovny kotlin.random.Random, což zajišťuje skutečnou nepředvídatelnost výsledků.

<img width="250" height="213" alt="image" src="https://github.com/user-attachments/assets/62987157-5bf2-449f-81d0-0881898b72d8" />
