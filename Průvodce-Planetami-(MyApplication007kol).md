Průvodce Planetami je vzdělávací Android aplikace, která funguje jako interaktivní encyklopedie naší sluneční soustavy.

Funkcionalita a uživatelský scénář
Aplikace využívá osvědčený návrhový vzor „Seznam a Detail“, který uživateli umožňuje plynule přecházet mezi přehledem vesmírných těles a jejich podrobným popisem:

Interaktivní seznam: Uživatel má na výběr z klíčových planet sluneční soustavy (např. Mars, Jupiter, Saturn). Rozhraní je navrženo tak, aby bylo snadno rozšiřitelné o další tělesa.

Detailní náhled: Po výběru konkrétní planety aplikace dynamicky vygeneruje stránku s podrobnými informacemi o její velikosti, složení či vzdálenosti od Slunce.

Intuitivní pohyb: Díky integrované správě historie navigace se uživatel může kdykoliv snadno vrátit k seznamu, aniž by ztratil kontext prohlížení.

Technické zpracování a architektura
Modulární UI (Fragmenty): Uživatelské rozhraní je rozděleno do samostatných bloků (ListFragment a DetailFragment).

Čistá komunikace přes rozhraní: Namísto přímé závislosti mezi komponentami využívá aplikace vlastní interface OnPlanetSelectedListener. Tím je zajištěno, že fragmenty spolu komunikují skrze aktivitu.

Průvodce Planetami tak představuje ideální technický základ pro jakoukoli aplikaci založenou na prohlížení katalogových dat.
<img width="257" height="139" alt="image" src="https://github.com/user-attachments/assets/fcfd9cb2-5c2f-4a74-8ea7-b85206d7a602" />
<img width="274" height="148" alt="image" src="https://github.com/user-attachments/assets/3990a23d-8790-4bfd-a59e-d2e884d160fe" />