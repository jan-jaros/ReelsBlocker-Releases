# Oprávnění, soukromí a omezení

## Oprávnění

APK nedeklaruje **žádné** oprávnění, tedy ani přístup k internetu. Jediný zvláštní přístup je služba přístupnosti, kterou ručně zapíná uživatel.

- Přijímá události výhradně z balíčku `com.instagram.android`.
- Dotazuje se na seznam technických názvů prvků (resource ID). Texty ani popisky nečte.
- Umí jediný zásah: vrátit zpět (šipka Zpět nebo záložka Domů v Instagramu, nouzově systémové Zpět).
- Nemá schopnost provádět gesta, pořizovat snímky ani zachytávat klávesy.

## Data

V telefonu zůstává nastavení, stav časového zámku, osolený hash PINu a nouzového kódu a denní počty zablokování podle typu. Zálohování do cloudu je vypnuté. Odinstalace vše smaže.

## Rizika, o kterých je dobré vědět

- Android technicky dovoluje službě přístupnosti číst obsah aktivního okna. Omezení na Instagram je dané konfigurací a kódem aplikace, systém ho neizoluje.
- Některé bankovní aplikace mohou na zapnutou službu přístupnosti upozornit nebo odmítnout spuštění.
- Při systémovém Zpět existuje krátký okamžik, kdy ho při současném přepnutí může dostat jiná aplikace.

## Omezení

- Verze označená jako beta nebyla ověřena se skutečným Instagramem.
- Aktualizace Instagramu může detekci rozbít.
- Strict Mode je překážka proti impulzivnímu vypnutí, ne bezpečnostní zámek. Jde obejít odinstalací, smazáním dat nebo vypnutím přístupnosti.
- Hardcore Mode s rolí Device Owner není součástí veřejného APK.
