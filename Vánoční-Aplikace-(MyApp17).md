
Vánoční Aplikace je interaktivní Android projekt, který do mobilních zařízení přenáší atmosféru štědrovečerního rozbalování dárků. Aplikace kombinuje hravý herní prvek s praktickou správou „získaných“ předmětů a nabízí uživatelům digitální zážitek z objevování překvapení pod stromečkem.

Funkční zážitek a logika
Hlavní aktivita aplikace je rozdělena do tří intuitivních sekcí propojených skrze boční navigační menu (Navigation Drawer). Dominantou aplikace je interaktivní modul pro rozbalování dárků, kde uživatel pomocí jediného kliknutí generuje náhodné předměty z předdefinovaného seznamu – od praktických dárků, jako je Kniha o Kotlinu, až po klasiky v podobě Ponožek s losem.

Získané dárky se neztrácejí; aplikace obsahuje modul historie, který v reálném čase vypisuje seznam všech dříve „rozbalených“ předmětů. Pokud je seznam prázdný, aplikace uživatele motivačně vybízí k návratu do hlavní sekce. Pro úplný přehled o možnostech aplikace slouží seznam přání, kde si uživatel může prohlédnout veškerý dostupný obsah, který lze v simulaci získat.

Technické zpracování
Ačkoliv je téma aplikace odlehčené, její vnitřní architektura stojí na moderních a robustních technologiích:

Persistentní úložiště DataStore: Na rozdíl od běžných řešení využívá aplikace Jetpack DataStore (Preferences) s podporou asynchronních datových proudů Flow. To zaručuje, že se seznam dárků bezpečně uloží do paměti zařízení a je okamžitě dostupný i po úplném restartu aplikace.

Moderní navigace: Implementace Navigation Component umožňuje hladké přechody mezi fragmenty a zajišťuje konzistentní chování aplikace podle standardů Material Designu od Googlu.

<img width="301" height="540" alt="image" src="https://github.com/user-attachments/assets/f595bc62-8d0c-42b4-a7ce-0c3a336788d9" />
