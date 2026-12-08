# Souboj mozků – vývojová verze 0.1
Lokální ukázka: spusťte `python -m http.server 8000` v této složce a otevřete http://localhost:8000. Bez konfigurace je dostupný trénink a místní editor. Data jsou v prohlížeči.

Online prototyp (zatím neověřený): vytvořte NOVÝ projekt Supabase, spusťte setup.sql v SQL Editoru, povolte anonymní přihlášení i vytváření nových uživatelů. Učitele vytvořte ručně v Authentication > Users a jeho UUID vložte do SQL: `insert into arena.teachers(uid) values ('UUID');`. Pouhé vytvoření účtu nedává učitelská oprávnění. Do config.js vložte URL projektu a veřejný publishable/anon klíč, nikdy service_role. Nahrajte soubory do nového repozitáře a zapněte Pages z hlavní větve a kořene. Pro souboje použijte oddělené prohlížeče nebo zařízení.

Rozpracované: import/export, osobní kódy, QR, sdílení, správa dostupnosti, odvety online, historie, obnova relace, nastavitelné pořadí a kritéria, maximální čas, bezpečnostní audit, omezení zneužití a úklid. Online verze používá dotazování každou sekundu, nikoli Realtime. SQL nebylo spuštěno na živé databázi. Nepoužívejte zatím pro skutečná žákovská data. Lokální ukázka není bezpečnostní model online hry.
