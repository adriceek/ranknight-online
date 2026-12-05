RANKNIGHT ONLINE — GitHub Pages balíček

OBSAH
- index.html — aktuálna samostatná stránka Ranknight Online

NASADENIE
1. Rozbaľ tento ZIP.
2. V GitHube otvor nový repozitár `ranknight-online`.
3. Nahraj do koreňa repozitára súbor `index.html` (nie celý nadradený priečinok).
4. V Settings → Pages nastav:
   - Source: Deploy from a branch
   - Branch: main
   - Folder: /(root)
5. Ulož nastavenie a počkaj na dokončenie nasadenia.

OČAKÁVANÁ ADRESA
https://adriceek.github.io/ranknight-online/

DÔLEŽITÉ
Stránka používa existujúci Supabase projekt a jeho verejný publishable kľúč,
ktorý je určený na použitie v prehliadači. Dáta katalógu a odosielanie výsledkov
naďalej závisia od existujúcej Supabase konfigurácie a oprávnení (RLS/RPC).
Tento balíček nemení databázu ani nič nezapisuje do GitHubu.
