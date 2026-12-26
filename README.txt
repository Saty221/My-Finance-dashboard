MOJE FINANCIE – PWA

Obsah:
- index.html: aplikácia
- manifest.webmanifest: nastavenia inštalácie
- sw.js: offline cache
- icon-192.png a icon-512.png: ikony

NASADENIE:
Nahraj všetky súbory z tohto priečinka do koreňa statického webu s HTTPS.
Po prvom otvorení stránky počkaj niekoľko sekúnd, aby sa Service Worker zaregistroval a súbory uložili do cache.

iPhone:
1. Otvor URL v Safari.
2. Zdieľať -> Pridať na plochu.
3. Spusť aplikáciu z novej ikony.
4. Otestuj režim lietadlo.

ÚDAJE:
Rozpočet sa ukladá v localStorage tohto prehliadača/aplikácie. Nezdieľa sa so serverom.
Exportuj si zálohu cez tlačidlo Exportovať zálohu. Pri odinštalovaní alebo vymazaní dát môžeš o lokálne údaje prísť.
