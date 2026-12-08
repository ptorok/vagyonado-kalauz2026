# Vagyonadó-kalauz

Statikus, egyoldalas kalauz a vagyonadóról szóló **2026. évi LXXV. törvényhez** (elfogadva 2026. 11. 24., kihirdetve 2026. 11. 30., hatályos 2026. 12. 31-től) és a kapcsolódó exit adóhoz (2026. évi LXXX. törvény, Szja tv. 65/D–65/F. §, hatályos 2027. 01. 01-től): laikus összefoglaló, adótanácsadói elemzés, bizalmi vagyonkezelés, kalkulátor. Szövegállapot: 2026. 12. 08. Nincs szerver, nincs adatbázis, nincs külső betöltés – minden számítás a látogató böngészőjében fut.

## Fájlok

| Fájl | Mi van benne | Mikor nyúlj hozzá |
|---|---|---|
| `index.html` | A teljes tartalom (I. kalkulátor, II–IV. szöveges fülek), iroda neve, logó, szövegállapot-bélyeg | Szövegmódosítás, arculati változatok (`<html data-…>`) |
| `styles.css` | Kinézet. **Az első blokk az arculat** (színek, betűk, logó mérete) | Színek, betűk cseréje |
| `app.js` | Fülek + kalkulátor. A `RULES` objektum tartalmazza a jogszabályi számokat | Ha a törvény módosul |
| `cegertek.html` + `cegertek.js` | Önálló cégérték-kalkulátor (1. melléklet képlete), saját oldal, kapcsolatfelvételi gombbal | A képlet paraméterei a `cegertek.js` elején; a `tests.html` összeveti a kalauz magjával |
| `tests.html` | Fejlesztői ellenőrzés: a számítási függvények tesztjei | Minden `app.js`-módosítás után nyisd meg |
| `_headers` | HTTP biztonsági fejlécek Netlify / Cloudflare Pages esetén | Nem kell módosítani |
| `logo.png` | A BékésPartners logó (átlátszó háttér) | Cseréhez ugyanezen a néven töltsd fel az újat |
| `hero.jpg` | A fejléc háttérképe – jelenleg a bekespartners.com hero-fotójának tónusaiból generált háttér | **Cseréld le az eredeti hero-fotóra** ugyanezen a néven (ajánlott 1600×640 px, JPEG) |
| `sqn-logo.png` | Az SQN Trust logója a IV. fülön | Cseréhez ugyanezen a néven |
| `logo-kibomlas.gif` | A „kibomlás” animált logó a láblécben (egyszer játszódik le; csökkentett mozgásnál a statikus logó jelenik meg) | Cseréhez ugyanezen a néven |
| `fonts/` | Montserrat és Playfair Display woff2 fájlok + licencek | Nem kell módosítani |

## Arculat beállítása

A build a **bekespartners.com arculatát** követi (mintha a főoldal egy extra füle lenne): rögzített világos (#F0F0F0) márkasáv a logóval, sötét fotós hero (`hero.jpg`) fehér nagybetűs címmel és a négy kulcsadattal a gyakorlati színek vonalával, #323232 szöveg, navy #13407D nagybetűs címek, Montserrat (önállóan hosztolva), szilva (#5A2830) CTA-sáv. A **IV. Bizalmi vagyonkezelés fül az sqntrust.com arculatát** követi: SQN-logó (`sqn-logo.png`), Playfair Display serif címek, SQN-kék #007FB2, ritkított nagybetűs feliratok, vékony vonalak, pala (#39485F) táblázatfejlécek. Az alábbi helyeken módosítható:

1. **Színek, betűk:** `styles.css`, az első `:root{…}` blokk. `--brand` az elsődleges szín (fejléc, gombok), `--brand2` a másodlagos (csík, kis feliratok), `--brand-ink` a fejlécen futó szöveg színe.
2. **Iroda neve, logó, jelmondat:** `index.html`, a `<header class="masthead">` első sorai – a `LOGÓ`, `IRODA NEVE` és `MOTTÓ` megjegyzésnél. A logó: töltsd fel `logo.svg` néven, és vedd ki a megjegyzésjelet az `<img class="logo">` sor körül (navy háttéren a fehér logóváltozat kell).
3. **Fejléc stílusa, sarkok, fülek stb.:** `index.html`, az `<html …>` elem `data-*` attribútumai; a lehetséges értékek a fájl tetején fel vannak sorolva.
4. **Szövegállapot-bélyeg:** jelenleg nincs a fejlécen; az `index.html` fejlécében megjegyzésként ott a minta, ha később kellene.

## Kalkulátor-viselkedés

- **Gyorsbecslő** a hero alatt (`#quick`, `app.js` vége): 5 mező + házas/illetőség; a „Pontos számítás” gomb az értékeket vagyonelemként átemeli a teljes kalkulátorba.

- Üres indulás („Kezdjük” kártya); a példák a „Példa betöltése ▾” legördülőből tölthetők, a mentés/export a „Mentés és export ▾” menüben.
- Mobilon rögzített alsó sáv mutatja a becsült adót; koppintásra az eredménypanelhez görget.
- „Teljes kalauz” fül: a II–IV. fül egy oldalon, görgetve.
- A szakmai szabályok a tervezet szövegével egyeztetve (2026. 10. 20.): kisebbségi diszkont választható, közvetlen + közvetett hányaddal (1. mell. V. b)); halasztott adó becslés hiányában a rejtett tartalék 15 %-a (2. § 14.); közös szülői felügyelet házasságtól függetlenül fele-fele (7. § (4)); névre szóló közös elem csak a nyilvántartott házastársnál 100 % vagy fele-fele (7. § (2) b)); házastárs illetősége külön kérdés; termőföld kivétel az 500 M Ft-os szakértői szabály alól (19. § (3)); értékelési díj csak kötelező értékelésnél (9. § (2) a)).

- T/930 (2026. 10. 28.) szerinti kiegészítések a kalkulátorokban: negatív saját tőke = 0 (1. mell. V. a)); egyszerűsített értékelés ST ≤ 100 M Ft-nál (`simp` mező, 15. § (9)); a kisebbségi teszthez a Ptk. szerinti közeli hozzátartozók hányada is összeszámítandó (`rel` mező, 1. mell. V. d)); külföldi ingatlantartó cégnél az ingatlanhoz kapcsolódó tartozás levonható (`hdebt`, 18. §); egyezményi beszámítás = a külföldi vagyonra (tartozásai és a mentes sáv levonása után) jutó adó (11. §, 12. § (2) c)); részvényeknél nincs 2026-os átlagár-választás (39. §). A §-hivatkozások (HTML `span.ref` és JS `ref()`) 2026. 10. 28-tól a T/930 számozását követik (a tervezethez képest: 2–14. § → +3, 15–35. § → +4, 1. § (4)–(6) → 4. §, 12. § (9) → 18. §, 1. mell. V. b)/c) → V. d)/e)).

- 2026. 10. 28. – három független felülvizsgálat (adójogi a T/930 normaszövege ellen, matematikai, technikai-biztonsági) utáni javítások: egyezményi beszámítás a 12. § (2) c) szerint (fix 1 Mrd, a külföldi helyi adó a levonást csökkenti – nem kétszeres); kisebbségi diszkont csak az 1. mell. I–III. szerinti értékre; egyszerűsített értékelés = beszámoló szerinti ST; értékelési díj levonhatósága a kötelező értékeléshez kötve (`mand` mező), nem az 500 M-hoz; `re_udulo` típus (NAV-modell), `re_egy` modell nélkül; külföldi cégnél 75%-os ingatlanos feltétel (`ivt`); `co_val` típus; `jointc` tartozás a kapcsolt elem megosztását követi; induló cég évszám-őr; indexálás egész/fél év; negatív összegek nullára vágva a számításban és a sanitizerben; prototípus-kulcsú id-k kizárva; hashchange-navigáció; általános print-szabályok; mobil kulcsadatok 2×2 rács; ktab ARIA + nyílbillentyűk; frame-busting.

- **2026. 12. 08. – átállás a kihirdetett törvényre (2026. évi LXXV. tv.)**, szakaszonkénti egyeztetéssel a benyújtott javaslathoz képest. A kalkulátorban: 1,5%-os sáv 99 Mrd Ft adóalaptól (`RULES.TOP`); a 28. § szerinti vagyonrész / kapcsoltsági kör számítás (BVK-nként `s1`, `s2`, `s1p` vagyonrendelő-mezők; a régi `lnk`/`ord` mezőket a betöltés átfordítja); örökölt haszonélvezet (`ufinh`, `ufsh`, 26. § (6)–(7)); részletvételi tartozás (`inst`); házastársak közös tartozása a vagyonelemet követi (10. § (1), (4)); KSH megyei átlagáras (`ksh`) és hirdetési áras (`ads`) ingatlanérték 20 M Ft-ig (21. § (4)–(5)), NAV-modell csak lakás/üdülő/telek; jelentős felújítás 30%; külföldi ingatlannál a NAV által közzétett index az elsődleges; rejtett tartalék 500 M Ft alatt választás szerint mellőzve (1. mell. 4. b)); innovatív növekedési társaság bekerülési értéken (`inno`, `cost`, 15. § (11)); módszeregyeztetési díj levonása (`mfee`, 33. § (5)); átszámozott §-hivatkozások (33–39. § → 34–35., 38–42. §; 1. melléklet arab számozás; 5. § pontjai). A szövegekben: új változáskövető táblázat (T/930 → törvény), új 10/C. pont az exit adóról, átírt IV. fül. A `tests.html` várt értékei frissítve (99 Mrd-os sávhatár).

## Élesítés a bekespartners.com-ra (2026-10-31-től)

Az oldal a `https://www.bekespartners.com/vagyonado-kalauz2026/` alatt fut, önálló statikus mappaként (nem WordPress-oldal). **Egyetlen forrás ez a GitHub-repó**: élesítéskor a repó teljes tartalmát kell a szerver `vagyonado-kalauz2026/` mappájába másolni, felülírva a régit (`index.html`, `cegertek.html`, `styles.css`, `app.js`, `cegertek.js`, `logo.png`, `hero.jpg`, `logo-kibomlas.gif`, `sqn-logo.png`, `fonts/`). A `tests.html` és a `README.md` nem kell az éles mappába. Ha a szerver kézzel módosított fájlt tartalmaz (pl. a főmenü linkjei), azt előbb a repóba kell visszavezetni, különben a következő élesítés felülírja.

A fejléc, a page-top sáv, a szolgáltatás-oldalmenü és a lábléc a főoldal mása (container 1140 px, fejléc 77 px, page-top 230/180 px, oldalmenü 255 px). A logó, a page-top fotó és a PrimeGlobal-logó közvetlenül a `www.bekespartners.com/wp-content/...` alól töltődik (a CSP `img-src` ezt engedi); ha nem érhető el, a helyi `logo.png` és `hero.jpg` jelenik meg, a PrimeGlobal-logó elmarad. Ha a WordPress-téma képeinek útvonala változik, az `index.html` és a `cegertek.html` fejlécében, page-top szabályában (`styles.css`, `.page-top`) és láblécében kell átírni.

**Ismert, örökölt akadálymentességi eltérés:** az oldalmenü fehér felirata a szürke (#B7B7B7) gombokon (2,0:1) és a lábléc TAX / LEGAL / FOUNDATION színei a világosszürke háttéren (1,7–2,9:1) a főoldal arculatából jönnek, és nem érik el a WCAG AA 4,5:1 kontrasztot. Javítás egy helyen: `styles.css` → `--sb-grey:#767676` (és a lábléc színei); ezt a főoldalon is érdemes egyszerre megtenni.

## Tartalom módosítása

- A II–IV. fül szövege az `index.html` megfelelő `<section>` elemében van; a `§`-hivatkozások `<span class="ref">…</span>` jelöléssel.
- A jogszabályi számok (mentes sáv, kulcsok, a 99 Mrd Ft-os adóalap-sávhatár, tárgyév, értékhatárok) az `app.js` elején, a `RULES` objektumban vannak (a `cegertek.js` elején külön). **Ha ezek változnak, kézzel frissíteni kell** az `index.html` II. fülének („Kit és mit érint”) „Mennyit kell fizetni?” táblázatát és grafikonját, a fejléc kulcsadatait, majd a `tests.html` várt értékeit.

## Jogszabályi hivatkozások (kattintható §-ok)

Minden `<span class="ref">…</span>` hivatkozás automatikusan linkké válik (`app.js`, `LAWS` objektum): az előtag nélküli §-ok a vagyonadó-törvényre (2026. évi LXXV. tv., `LAWS.draft.url` = njt.jog.gov.hu), az `Itv.`, `Ptk.`, `Szja tv.`, `Art.` előtagú hivatkozások a megfelelő törvényre mutatnak (`#SZ<szám>` horgonnyal), a `T/930` jelölés a benyújtott javaslatra (parlament.hu). Egy `span.ref`-en belül ne keverj több törvényt: a vesszővel elválasztott részek közül csak az előtaggal kezdődő kap más célt.

## Biztonsági és adatvédelmi tulajdonságok

- Content-Security-Policy: csak saját fájlok töltődnek, inline script és style tiltva.
- Nincs külső betűtípus, nincs analitika, nincs süti, semmilyen adat nem hagyja el a böngészőt.
- A kalkulátor adatai alapból csak a lapfül bezárásáig élnek (`sessionStorage`); a látogató opt-in módon kérheti a tartós tárolást, és egy gombbal törölheti.
- Minden betöltött fájl (mentett kalkuláció) fehérlistás szűrésen megy át; minden megjelenített szöveg HTML-escape-elt.
- A hosztolt változatra a `_headers` fájl szerinti fejléceket érdemes rátenni (GitHub Pages-en ez nem lehetséges – ott a HTML-ben lévő CSP él, a HSTS-t a GitHub adja).

## Ajánlott hoszting

Külön, süti nélküli aldomainen (pl. `vagyonado.iroda.hu`), nem a főoldal útvonalán. Így egy esetleges jövőbeli hiba sem érhet el semmilyen bejelentkezett munkamenetet.
