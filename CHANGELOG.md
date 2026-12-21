# Changelog

## 0.1.5

- Výchozí složky jsou místní. Pro zachování vlastních cest nastavte před spuštěním `CEZ_OUTPUT_DIR` i `CEZ_PENDING_DIR` a ověřte je přes `cez_status`. Starší soubory zůstanou na původním místě.
- Ukládání a přehled souborů vyžadují absolutní cesty mimo OneDrive.
- Před kopírováním se kontroluje kódování i obsah. Prázdné soubory, nulové bajty a běžné HTML přihlašovací stránky se nekopírují. Kontrola nenahrazuje ověření dat v CSV.

## 0.1.4

- odmítá při denním souhrnu interval začínající před půlnocí, protože bez rozdělení nelze jeho energii správně přiřadit ke dnům;
- přidává regresní kontrolu překročení půlnoci.
