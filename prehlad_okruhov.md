# Prehľad okruhov – Bezpečnosť informačných a komunikačných systémov

Komplexný študijný materiál pre prípravu na štátnice. Každý pojem obsahuje vysvetlenie **čo to je** a **ako to funguje**, aby sa o ňom dalo dlhšie rozprávať.

---

## 4.1. Základné princípy počítačovej bezpečnosti

### Počítačová bezpečnosť – definícia
**Čo to je:** Disciplína, ktorá sa zaoberá ochranou počítačových aktív (HW, SW, dáta, firmvér, komunikácia) pred hrozbami.
**Ako to funguje:** Podľa NIST je to ochrana automatizovaného informačného systému s cieľom zachovať **integritu, dostupnosť a dôvernosť** zdrojov. Realizuje sa kombináciou technických opatrení (šifrovanie, firewally, autentifikácia) a organizačných (politiky, školenia, audit).

### CIA triáda – 3 kľúčové ciele

#### Confidentiality (Dôvernosť)
**Čo to je:** Princíp, ktorý zabezpečuje, že informácie sú dostupné iba autorizovaným osobám.
**Ako to funguje:** Obmedzuje prístup k informáciám pomocou šifrovania, autentifikácie a autorizácie. Delí sa na:
- **Data Confidentiality** – súkromné/dôverné dáta nie sú prístupné neoprávneným osobám.
- **Privacy** – jednotlivec rozhoduje, aké informácie o ňom môžu byť zhromažďované a komu sprístupnené.
**Nástroje:** šifrovanie (AES, RSA), autentifikácia (heslo, MFA), autorizácia (ACL, RBAC), fyzická kontrola prístupu (zámky, biometria).

#### Integrity (Integrita)
**Čo to je:** Princíp, ktorý zaručuje, že dáta nie sú neoprávnene zmenené alebo zničené.
**Ako to funguje:** Použitím hashov, digitálnych podpisov a kontrolných súčtov sa overuje, že dáta neboli pozmenené. Delí sa na:
- **Data Integrity** – dáta sú menené len autorizovaným spôsobom.
- **System Integrity** – systém funguje korektne, bez neoprávnenej manipulácie.
**Nástroje:** kontrolné súčty (SHA-256, MD5), digitálne podpisy, zálohovanie, verzionovanie.

#### Availability (Dostupnosť)
**Čo to je:** Princíp, ktorý zaručuje, že systém a dáta sú dostupné autorizovaným používateľom v čase potreby.
**Ako to funguje:** Pomocou redundancie hardvéru, load balancingu a ochrany pred DoS útokmi sa zabezpečí, že služba nepadne. Strata dostupnosti = prerušenie prístupu k informáciám.
**Nástroje:** UPS (záložné zdroje), redundantné servery, load balancery, ochrana proti DDoS, fyzická ochrana.

### Rozšírené koncepty

#### Autenticita
**Čo to je:** Vlastnosť, že informácia/entita je pravá a overiteľná.
**Ako to funguje:** Overujeme, že odosielateľ je naozaj ten, za koho sa vydáva, a že obsah je pôvodný. Realizuje sa cez digitálne podpisy (kryptografické dôkazy autorstva) a certifikáty.

#### Zodpovednosť (Accountability)
**Čo to je:** Vlastnosť, že každú akciu v systéme vieme spätne priradiť konkrétnemu používateľovi.
**Ako to funguje:** Cez audit logy, ktoré uchovávajú časové pečiatky, identifikátory používateľov a vykonané akcie. Pri incidente sa dá rekonštruovať, kto čo urobil.

#### Anonymita
**Čo to je:** Vlastnosť, že záznam alebo transakcia nie sú priradené konkrétnemu jednotlivcovi.
**Ako to funguje:** Pomocou techník, ktoré skrývajú totožnosť:
- **Agregácia** – kombinácia dát viacerých používateľov (priemery, počty).
- **Mixácia** – spájanie dát viacerých strán do nerozložiteľných zložiek.
- **Proxy** – dôveryhodný agent, ktorý nahrádza identitu (Tor).
- **Pseudonym** – používateľ vystupuje pod náhradným menom.

### Základná terminológia

#### Aktívum
**Čo to je:** Hodnotná entita, ktorú chceme chrániť (hardvér, softvér, dáta, infraštruktúra).

#### Útok
**Čo to je:** Úmyselný pokus obísť bezpečnostnú politiku.
**Ako to funguje:**
- **Aktívny** – mení stav systému (napr. modifikácia, vloženie malware).
- **Pasívny** – odpočúvanie bez zásahu (sniffer); ťažko detekovateľný.
- **Vnútorný** – z dôveryhodnej zóny (zamestnanec).
- **Vonkajší** – z internetu, od cudzej osoby.

#### Zraniteľnosť (Vulnerability)
**Čo to je:** Slabina v návrhu, implementácii alebo konfigurácii systému, ktorá môže byť zneužitá.
**Ako to funguje:** Útočník identifikuje zraniteľnosť (napr. neošetrený vstup → SQL injection) a vytvorí exploit, ktorý ju zneužije.

#### Hrozba (Threat)
**Čo to je:** Potenciál porušenia bezpečnosti, "okolnosť, ktorá by mohla nastať".

#### Protiopatrenie (Countermeasure)
**Čo to je:** Mechanizmus, ktorý hrozbu eliminuje, znižuje jej dopad alebo ju detekuje.
**Ako to funguje:** Pôsobí preventívne (firewall), detekčne (IDS), reaktívne (incident response) alebo rekonštrukčne (zálohy).

#### Riziko
**Čo to je:** Očakávaná strata vyjadrená ako pravdepodobnosť, že hrozba zneužije zraniteľnosť, vynásobená dopadom.
**Ako to funguje:** Riziko = Pravdepodobnosť × Dopad. Manažment rizík ho identifikuje, hodnotí a rozhoduje, či ho prijať, znížiť, preniesť alebo sa mu vyhnúť.

### Kategórie hrozieb podľa X.800

#### Neoprávnené zverejnenie (Disclosure)
**Hrozba pre dôvernosť.** Útoky:
- **Zverejnenie dát** – citlivé dáta sa dostanú k neoprávnenej entite (omylom alebo cielene).
- **Odchytenie dát** – sniffing počas prenosu.
- **Inferencia** – nepriame odvodenie citlivých dát z verejných údajov.
- **Vniknutie** – obídenie bezpečnostných opatrení.

#### Podvod (Deception)
**Hrozba pre integritu.** Útoky:
- **Maskovanie (Impersonation)** – útočník sa vydáva za niekoho iného (ukradnuté prihlasovacie údaje).
- **Falšovanie** – nahradenie alebo úprava platných údajov.
- **Popierateľnosť (Repudiation)** – odosielateľ neskôr poprie, že odoslal správu.

#### Narušenie (Disruption)
**Hrozba pre dostupnosť a integritu.** Útoky:
- **Znefunkčnenie** – fyzické zničenie HW alebo SW útok (DoS).
- **Korupcia** – nesprávne fungovanie systému (backdoor).
- **Obštrukcia** – zasahovanie do komunikácie, preťaženie.

#### Uzurpácia (Usurpation)
**Hrozba pre integritu systému.** Útoky:
- **Zneužitie** – neoprávnené použitie zdrojov.
- **Krádež služieb** – DDoS botnet zneužíva CPU/sieť.

### Bezpečnostná architektúra X.800
**Čo to je:** Norma definujúca systematický spôsob špecifikácie bezpečnostných požiadaviek.
**Tri hlavné oblasti:**
- **Bezpečnostné útoky** – hrozby pre CIA.
- **Bezpečnostné mechanizmy** – techniky (šifrovanie, podpis, ACL, audit).
- **Bezpečnostné služby** – funkcie (autentifikácia, kontrola prístupu, nepopierateľnosť).

### Bezpečnostná stratégia
**Čo to je:** Plán implementácie bezpečnosti v organizácii.
**Tri aspekty:**
- **Politika** – čo má systém robiť (formálne pravidlá).
- **Implementácia** – ako to dosiahne (mechanizmy, akcie: prevencia, detekcia, odozva, zotavenie).
- **Uistenie a evaluácia** – overenie, či to funguje (testovanie, audit, formálna analýza).

### Princípy bezpečného návrhu (Saltzer & Schroeder)
**Čo to je:** Klasické princípy, ktoré by mal každý bezpečný systém spĺňať.
- **Least Privilege (minimálne práva)** – každý subjekt má len také práva, aké nevyhnutne potrebuje.
- **Fail-safe defaults** – prístup je štandardne zamietnutý; povolenie je explicitné.
- **Defense in Depth (ochrana do hĺbky)** – viacero vrstiev obrany (firewall + IDS + šifrovanie + audit), aby zlyhanie jednej vrstvy nezničilo celú ochranu.
- **Separation of Duties** – kritickú akciu vykonáva viacero osôb (kto pripravuje transakciu, neschvaľuje ju).
- **Complete Mediation** – každý prístup je overený, žiadny obchádzač.
- **Open Design (Kerckhoffsov princíp)** – bezpečnosť nesmie závisieť na utajení algoritmu, len na utajení kľúča. *"Algoritmus môže byť verejne známy, dôležitý je len kľúč."*
- **Economy of Mechanism** – jednoduchosť (KISS); zložitý kód má viac chýb.
- **Psychological Acceptability** – bezpečnosť musí byť pre používateľa použiteľná, inak ju bude obchádzať.

### Modelovanie hrozieb
**Čo to je:** Systematický proces identifikácie potenciálnych hrozieb pri návrhu systému.
**Ako to funguje:** Bezpečnosť patrí medzi nefunkčné požiadavky – modelujeme čo najskôr, ale "neskôr je lepšie ako vôbec". Cieľ: vyvážiť bezpečnosť a použiteľnosť.

**Fázy:**
1. **Identifikácia aktív** – čo máme chrániť.
2. **Definícia cieľov CIA** – akú úroveň dôvernosti/integrity/dostupnosti potrebujeme.
3. **Návrh architektúry** – komponenty a ich vzťahy.
4. **Bezpečnostný profil** – dátové toky, vstupy/výstupy.
5. **Identifikácia hrozieb (STRIDE)** – kategorizácia.
6. **Dokumentácia hrozieb a rizík**.
7. **Ohodnotenie** – priorizácia podľa rizika.

### STRIDE
**Čo to je:** Framework od Microsoftu na kategorizáciu hrozieb.
**Ako to funguje:** Každé písmeno reprezentuje typ hrozby, ku ktorej priradíme protiopatrenie:
- **S – Spoofing** – maskovanie identity → riešenie: silná autentifikácia.
- **T – Tampering** – modifikácia dát → riešenie: hashe, podpisy.
- **R – Repudiation** – popretie akcií → riešenie: nezmazateľné audit logy.
- **I – Information Disclosure** – únik dát → riešenie: šifrovanie, ACL.
- **D – Denial of Service** – nedostupnosť → riešenie: redundancia, rate limiting, IDS.
- **E – Elevation of Privilege** – získanie vyšších práv → riešenie: princíp minimálnych práv, sandbox.

### Príklady porušenia CIA

#### Ransomware
**Čo to je:** Malware, ktorý zašifruje súbory obete a žiada výkupné.
**Ktoré vlastnosti porušuje:**
- **Dôvernosť** – útočník mal prístup k dátam (často ich aj zverejní – doxing).
- **Integrita** – dáta sú zašifrované, čiže modifikované.
- **Dostupnosť** – obeť sa k dátam nedostane.
- **Bezpečnostná politika** – infiltrácia ju narušila.

#### Zmazanie súboru
**Aké vlastnosti narušil:**
- Hlavne **dostupnosť** (súbor je preč).
- Možno **integrita** (zmena stavu).
- Možno **dôvernosť** (ak používateľ nemal právo).

---

## 4.2. Kryptografia

### Hash funkcia
**Čo to je:** Matematická funkcia, ktorá z vstupu ľubovoľnej dĺžky vytvorí výstup pevnej dĺžky (hash, digest).
**Ako to funguje:** `h = H(M)`, kde M je správa a h je hash. Funkcia musí byť deterministická (rovnaký vstup = rovnaký hash) a vyhovieť bezpečnostným požiadavkám.

**Vlastnosti:**
- **Jednosmernosť (preimage resistance)** – z hashu sa nedá vrátiť pôvodný vstup.
- **Odolnosť voči kolíziám (collision resistance)** – ťažko nájsť dva rôzne vstupy s rovnakým hashom.
- **Diffusion (lavínový efekt)** – malá zmena vstupu spôsobí veľkú zmenu hashu.
- **Rovnaká dĺžka výstupu** – nezávisle od vstupu.

**Využitie:**
- Kontrola integrity (porovnanie hashov pred a po prenose).
- Ukladanie hesiel.
- Digitálne podpisy (podpisujeme hash, nie celú správu).
- Indexovanie (hash tabuľky), blockchain.

**Algoritmy:**
- **MD5** – zastaraný, kolízie sú prakticky vypočítateľné.
- **SHA-1** – slabý, neodporúča sa.
- **SHA-2** (SHA-256, SHA-512) – súčasný štandard.
- **SHA-3** – novšia alternatíva s odlišnou konštrukciou.
- **bcrypt, scrypt, Argon2** – pomalé funkcie na hashovanie hesiel.

### Salt
**Čo to je:** Náhodný reťazec pridaný k heslu pred hashovaním.
**Ako to funguje:** Pre každé heslo sa vygeneruje unikátny salt, ten sa uloží spolu s hashom. Pri overení sa salt znova použije.
**Účel:** Zabraňuje rainbow table útokom (predpočítané tabuľky hashov) a tomu, aby dvaja používatelia s rovnakým heslom mali rovnaký hash.

### Symetrické šifrovanie
**Čo to je:** Šifrovanie, kde sa rovnaký tajný kľúč používa na šifrovanie aj dešifrovanie.
**Ako to funguje:** Odosielateľ a príjemca si vopred bezpečne vymenia tajný kľúč. Odosielateľ ním zašifruje správu, príjemca ju dešifruje.
**Výhoda:** ~100 000× rýchlejšie ako asymetrické – vhodné pre veľké dáta.
**Nevýhoda:** Problém distribúcie kľúča (ako ho bezpečne odovzdať).

**Útoky:**
- **Kryptoanalýza** – využíva vlastnosti algoritmu na odvodenie kľúča.
- **Brute force** – vyskúšanie všetkých možných kľúčov.

#### Prúdové šifry
**Čo to sú:** Šifry, ktoré spracúvajú vstup po bitoch/bajtoch nepretržite.
**Ako fungujú:** Kľúč sa použije ako vstup do generátora pseudonáhodných bitov (keystream), ktorý sa XOR-uje s plaintextom.
**Výhoda:** Rýchlosť, menej kódu.
**Príklady:** RC4, ChaCha20, Vigenère (historicky), Enigma.

#### Blokové šifry
**Čo to sú:** Šifry, ktoré spracúvajú vstup po blokoch pevnej veľkosti.
**Ako fungujú:** Plaintext sa rozdelí na bloky, posledný sa doplní paddingom. Každý blok sa transformuje cez viacero rúnd substitúcií a permutácií.
**Princípy:**
- **Confusion (zmätenie)** – nemožnosť odvodiť kľúč z ciphertextu.
- **Diffusion (rozptyl)** – malá zmena plaintextu zmení celý ciphertext.

**Algoritmy:**
- **DES** – 64-bit blok, 56-bit kľúč; náchylný na brute force (krátky kľúč).
- **3DES** – DES aplikovaný 3×, kľúč 112/168 bitov; pomalý.
- **AES** – 128-bit blok, kľúče 128/192/256 bitov; súčasný štandard.

### Módy blokových šifier (Modes of Operation)
**Čo to je:** Spôsob, akým sa bloková šifra aplikuje na dlhšie správy (viac blokov).
**Prečo dôležité:** Bloková šifra šifruje len jeden blok. Pre dlhšie správy treba režim, ktorý zaručí, že rovnaké bloky plaintextu nedajú rovnaký ciphertext.

- **ECB (Electronic Codebook)** – každý blok šifrovaný samostatne. **Nebezpečný** – rovnaké bloky → rovnaký ciphertext, viditeľný vzor (slávne "ECB tučniak").
- **CBC (Cipher Block Chaining)** – každý blok je XOR-ovaný s predošlým ciphertextom pred šifrovaním. Potrebuje **IV (Initialization Vector)**. Bezpečnejší, ale sekvenčný.
- **CTR (Counter)** – šifruje sa počítadlo, výsledok sa XOR-uje s plaintextom. Paralelizovateľný, rýchly.
- **GCM (Galois/Counter Mode)** – CTR + autentifikácia (HMAC); poskytuje aj dôvernosť aj integritu (AEAD – Authenticated Encryption with Associated Data). **Štandard v TLS 1.3.**

### IV (Initialization Vector) a Nonce
**Čo to je:** Náhodné/jedinečné číslo používané s kľúčom pri šifrovaní.
**Ako funguje:** IV zaručuje, že rovnaká správa zašifrovaná dvakrát s tým istým kľúčom dá rôzny ciphertext. Posiela sa v plaintexte spolu so správou.
**Nonce (Number used Once)** – podobné, ale použité iba raz; pri CTR a GCM kritické (opakovanie nonce úplne ničí bezpečnosť).

### Asymetrické šifrovanie
**Čo to je:** Šifrovanie pomocou dvojice kľúčov: verejný (public) a súkromný (private).
**Ako to funguje:**
- Čo sa zašifruje verejným kľúčom, dešifruje sa len súkromným (zabezpečuje dôvernosť).
- Čo sa zašifruje súkromným kľúčom, overí sa verejným (zabezpečuje autenticitu = digitálny podpis).
- Súkromný kľúč pozná len vlastník, verejný je publikovaný.

**Princíp:** Založené na matematicky náročných problémoch (faktorizácia veľkých prvočísel pri RSA, diskrétny logaritmus, eliptické krivky).

**Algoritmy:**
- **RSA** – faktorizácia veľkých prvočísel.
- **Diffie-Hellman** – výmena kľúčov.
- **ECC (Elliptic Curve Cryptography)** – kratšie kľúče pri rovnakej bezpečnosti (256-bit ECC ≈ 3072-bit RSA).
- **DSA** – digitálne podpisy.

**Nevýhoda:** ~100 000× pomalšie ako symetrické – nevhodné pre veľké objemy dát.

### Diffie-Hellman výmena kľúčov
**Čo to je:** Protokol, ktorý umožní dvom stranám **dohodnúť sa na spoločnom tajnom kľúči cez nezabezpečený kanál**, bez toho, aby ho kedy poslali.
**Ako to funguje (zjednodušene):**
1. Alica a Bob sa verejne dohodnú na veľkom prvočísle `p` a generátore `g`.
2. Alica si zvolí tajné `a`, vypočíta `A = g^a mod p`, pošle `A` Bobovi.
3. Bob si zvolí tajné `b`, vypočíta `B = g^b mod p`, pošle `B` Alici.
4. Alica vypočíta `K = B^a mod p`, Bob vypočíta `K = A^b mod p`. Oba dostanú **rovnaký K**.
5. Útočník vidí `g, p, A, B`, ale odvodiť `a` alebo `b` je výpočtovo nemožné (problém diskrétneho logaritmu).

**Použitie:** TLS handshake (kľúčová výmena pre session key).
**Variant:** **ECDHE** (Elliptic Curve Diffie-Hellman Ephemeral) – moderný a rýchly.

### Perfect Forward Secrecy (PFS)
**Čo to je:** Vlastnosť, kde **kompromitácia dlhodobého kľúča neumožní dešifrovať staré relácie**.
**Ako to funguje:** Pre každú reláciu sa vygeneruje **dočasný (ephemeral) Diffie-Hellman kľúč**, ktorý sa po skončení relácie zahodí. Aj keď útočník neskôr získa serverov súkromný kľúč, staré nahrávané relácie nevie rozšifrovať.
**Použitie:** TLS s cipher suite obsahujúcou `DHE` alebo `ECDHE`.

### Počet kľúčov pre symetrické šifrovanie
**Pre `n` používateľov je potrebných `n(n-1)/2` kľúčov** (každý pár potrebuje samostatný).
Pre 4 ľudí: `4·3/2 = 6` kľúčov.

### Kombinácia symetrického a asymetrického šifrovania
**Prečo:** Asymetrické je bezpečné na výmenu kľúča, ale pomalé. Symetrické je rýchle, ale potrebuje bezpečne vymenený kľúč.
**Ako to funguje:**
1. Asymetricky sa bezpečne odovzdá symetrický session kľúč.
2. Samotná komunikácia prebieha symetricky.
**Príklad:** TLS handshake → kompromis medzi bezpečnosťou a výkonom.

### MAC (Message Authentication Code)
**Čo to je:** Krátky kód pripojený k správe, ktorý overuje jej integritu a autenticitu (so zdieľaným kľúčom).
**Ako to funguje:** Odosielateľ vypočíta MAC = funkcia(správa, tajný kľúč) a pošle ho so správou. Príjemca vypočíta MAC znova a porovná.
**HMAC** – hash-based MAC, najpoužívanejšia varianta.

### Digitálny podpis
**Čo to je:** Kryptografický mechanizmus, ktorý zaručuje autenticitu, integritu a nepopierateľnosť digitálnej správy. Analógia ručného podpisu.
**Ako to funguje:**
1. Odosielateľ vytvorí hash správy.
2. Hash zašifruje **svojím súkromným kľúčom** → vznikne podpis.
3. Pošle správu + podpis + (často) certifikát.
4. Príjemca dešifruje podpis **verejným kľúčom odosielateľa** → získa hash.
5. Sám vypočíta hash zo správy a porovná.
6. Ak sa zhodujú, správa je autentická a nemenená.

**Dôležité:** Podpis sám o sebe neutajuje obsah (správa ide ako plaintext) – treba doplniť šifrovaním.

### Certifikát verejného kľúča
**Čo to je:** Digitálny dokument, ktorý spája verejný kľúč s identitou jeho vlastníka.
**Ako to funguje:** Certifikát obsahuje:
- Verejný kľúč subjektu (vlastníka).
- Identifikačné údaje (meno, doména, organizácia).
- Dátum platnosti.
- Podpis certifikačnej autority (CA) jej súkromným kľúčom.

Keď klient dostane certifikát, overí podpis pomocou verejného kľúča CA. Ak je platný a CA je dôveryhodná, klient verí, že verejný kľúč patrí danému subjektu.

**Účel:** Ochrana pred MITM útokmi a falšovaním verejných kľúčov.

**Typy:**
- **Self-signed** – podpísaný samotným tvorcom (rizikové, používa sa pre interné účely).
- **CA-signed** – podpísaný dôveryhodnou autoritou (Let's Encrypt, DigiCert, ...).

### Digitálna obálka
**Čo to je:** Spôsob bezpečného doručenia symetrického kľúča pomocou asymetrického šifrovania.
**Ako to funguje:**
1. Odosielateľ vygeneruje jednorazový symetrický kľúč.
2. Správu zašifruje tým symetrickým kľúčom.
3. Symetrický kľúč zašifruje verejným kľúčom príjemcu.
4. Pošle oboje spolu.
5. Príjemca dešifruje kľúč súkromným kľúčom a ním potom správu.

### Elektronický podpis XML dokumentu (postup)
1. **Získať certifikát** – kvalifikovaný (eID, USB token).
2. **Vyplniť dokument** v podporovanom formáte (PDF, XML).
3. **Vypočítať hash** obsahu (SHA-256).
4. **Zašifrovať hash súkromným kľúčom** → vznikne podpis.
5. **Vložiť podpis do XML** (často ako element `<Signature>`).
6. **Pripojiť certifikát** (s verejným kľúčom).
7. Príjemca **overí podpis** verejným kľúčom z certifikátu a porovná hashe.

---

## 4.3. Identifikácia a autentifikácia

### Identifikácia
**Čo to je:** Predloženie identifikátora systému (meno, ID, e-mail).
**Ako to funguje:** Používateľ povie "som Janko" – ale ešte to nedokázal.

### Autentifikácia
**Čo to je:** Overenie pravdivosti identity.
**Ako to funguje:** Systém porovná predložené dôkazy (heslo, biometria, token) s tým, čo má uložené, a rozhodne, či identita súhlasí.

### Autorizácia
**Čo to je:** Určenie, čo môže overený používateľ robiť.
**Ako to funguje:** Po autentifikácii systém pozrie ACL/RBAC pravidlá a povolí/zamietne konkrétne akcie.

**Príklad (budova):**
- Autentifikácia = priložím kartu k čítačke, systém overí, že je moja.
- Autorizácia = systém pozrie, či mám prístup na 2. poschodie alebo aj do serverovne.

### 4 spôsoby overenia identity

#### 1. Niečo, čo viem
Heslo, PIN, odpoveď na bezpečnostnú otázku. **Najlacnejšie, ale najslabšie** – heslo sa dá zabudnúť, ukradnúť, uhádnuť.

#### 2. Niečo, čo mám
Token, smart karta, USB kľúč, eID, mobil s autentifikátorom. **Stredne silné** – treba zariadenie fyzicky stratiť/ukradnúť, ale token sa dá sfalšovať.

#### 3. Niečo, čo som (statická biometria)
Odtlačok, geometria ruky, dúhovka, sietnica, tvár. **Silné, ale s problémami** – falošné pozitíva/negatíva, súkromie, nedá sa zmeniť pri kompromitácii.

#### 4. Niečo, čo robím (dynamická biometria)
Hlasový vzor, rytmus písania, podpis. **Doplnková metóda**, menej spoľahlivá.

### Multi-Factor Authentication (MFA)
**Čo to je:** Kombinácia minimálne dvoch faktorov z rôznych kategórií.
**Ako to funguje:** Aj ak útočník získa heslo, nemá druhý faktor (SMS kód, TOTP z aplikácie, hardvér kľúč).
**Príklady:** Google Authenticator (TOTP), YubiKey, SMS kód, biometria + heslo.

### Autentifikácia heslom
**Čo to je:** Najrozšírenejšia forma autentifikácie.
**Ako to funguje:**
1. Pri registrácii sa heslo zahashuje so saltom a hash sa uloží.
2. Pri prihlásení sa zadané heslo zahashuje rovnako a porovná s uloženým.
3. Ak sa zhodujú, prístup je povolený.

### Zraniteľnosti hesiel a obrana

#### Offline slovníkový útok
Útočník ukradol súbor hesiel a porovnáva hashe s hashmi bežných hesiel.
**Obrana:** ochrana súboru hesiel, salt, pomalé hashovacie funkcie (bcrypt).

#### Útok na konkrétny účet (brute force)
Opakované hádanie hesla cieleného účtu.
**Obrana:** account lockout po N pokusoch, rate limiting, MFA.

#### Útok populárneho hesla
Útočník skúša jedno bežné heslo (`123456`) na veľa účtov.
**Obrana:** vynucovanie zložitých hesiel, blacklist bežných hesiel.

#### Hádanie cieleného hesla
Sociálne inžinierstvo – útočník skúma obeť (meno psa, dátum narodenia).
**Obrana:** školenia, politiky hesiel.

#### Prevzatie pracovnej stanice
Útočník čaká, kým je opustená.
**Obrana:** automatický lockout pri neaktivite, kontrola správania (IDS).

#### Používateľské chyby
Zapisovanie hesla na papier, nezmenené default heslá.
**Obrana:** školenia, vynútená zmena pri prvom prihlásení.

#### Recyklácia hesla
Rovnaké heslo na viacerých službách – po úniku z jednej padajú aj iné.
**Obrana:** unikátne heslá (password manager), MFA.

### Bezpečné ukladanie hesiel
**Princípy:**
- **Nikdy plaintext** – vždy hashovať.
- **Pomalé hashovacie funkcie** – bcrypt, scrypt, Argon2, PBKDF2 (spomalia brute force).
- **Salt** – unikátny pre každé heslo.
- **Pepper (voliteľne)** – globálny tajný kľúč pridaný k hashu (uložený mimo databázy).
- **Obmedzenie prístupu** k súboru hesiel (`/etc/shadow` v Linuxe – len root).
- **Rate limiting** a **account lockout**.

### Autentifikácia tokenom

#### Karty s magnetickým pásom
Hotelové kľúče, bankové karty. Jednoduché, dajú sa sklonovať.

#### Smart tokeny
Fyzické zariadenia s mikročipom.
**Typy:**
- **Statický token** – po zadaní PIN poskytne uložené heslo.
- **Dynamický generátor (TOTP)** – generuje jednorazové heslo v čase (Google Authenticator). Server a token sú synchronizované časom.
- **Challenge-response** – server pošle náhodnú výzvu, token ju spracuje s tajným kľúčom a vráti odpoveď. Každá autentifikácia je unikátna.

### Biometrická autentifikácia
**Ako to funguje:** Pri registrácii sa odoberie vzorka (odtlačok, dúhovka) a uloží sa jej šablóna (template). Pri prihlásení sa odoberá nová vzorka a porovnáva sa so šablónou.

**Problémy:**
- **False positive** – cudzí človek je prijatý.
- **False negative** – legitímny používateľ je odmietnutý.
- **Prijatie používateľmi**, **náklady**, **súkromie**.

### Sila hesla – entropia
**Čo to je:** Miera nepredvídateľnosti hesla.
**Ako funguje:** Entropia v bitoch = `log2(počet možností^dĺžka)`. Príklad: 8-znakové heslo z 95 znakov ≈ 52 bitov entropie.
**Odporúčania:** dĺžka > zložitosť, ideálne 12+ znakov alebo dlhá passphrase. NIST už neodporúča vynútené pravidelné meniť hesiel, ak nedôjde ku kompromitácii.

### Single Sign-On (SSO)
**Čo to je:** Systém, kde sa používateľ prihlási raz a získa prístup k viacerým aplikáciám bez ďalšieho prihlasovania.
**Ako funguje:** Centrálny identity provider (IdP) vydá token, ktorý aplikácie akceptujú.
**Výhody:** lepšie UX, jednoduchšia správa, menej hesiel.
**Riziko:** kompromitácia jedného účtu = prístup do všetkých služieb.

### SAML (Security Assertion Markup Language)
**Čo to je:** XML-založený štandard pre výmenu autentifikačných údajov medzi IdP a poskytovateľom služby (SP).
**Použitie:** podnikové SSO, federovaná identita (napr. Microsoft Entra, Okta).

### OAuth 2.0
**Čo to je:** Autorizačný framework, ktorý umožňuje aplikáciám pristupovať k zdrojom v mene používateľa **bez znalosti hesla**.
**Ako funguje:**
1. Klient požiada o autorizáciu.
2. Autorizačný server vráti **access token**.
3. Klient ho použije pri volaní API.
**Príklad:** "Prihlásiť sa cez Google" – nedávaš Google heslo aplikácii, len access token.
**Pozor:** OAuth je **autorizácia, nie autentifikácia**. Pre autentifikáciu existuje **OpenID Connect (OIDC)**, ktorý je nadstavbou OAuth.

### Kerberos
**Čo to je:** Sieťový autentifikačný protokol používajúci tickety a symetrické šifrovanie.
**Ako funguje:** Klient získa od **KDC (Key Distribution Center)** ticket-granting ticket (TGT), ten potom použije na získanie service ticketov k jednotlivým službám. Hlavná aplikácia: **Microsoft Active Directory**.

### FIDO2 / WebAuthn
**Čo to je:** Moderný štandard pre passwordless autentifikáciu pomocou hardvérových kľúčov (YubiKey) alebo biometrie.
**Ako funguje:** Pri registrácii sa vygeneruje pár kľúčov (verejný uložený na serveri, súkromný v zariadení). Pri prihlásení server pošle výzvu, ktorú zariadenie podpíše súkromným kľúčom. **Heslo nie je potrebné, odolný voči phishingu.**

---

## 4.4. Kontrola prístupu a bezpečnostné modely

### Kontrola prístupu – princíp
**Čo to je:** Mechanizmus, ktorý zabraňuje neoprávnenému použitiu zdroja.
**Ako to funguje:** Po autentifikácii systém pri každom prístupe overí, či má používateľ právo na danú operáciu. Rozhoduje na základe autorizačnej databázy (ACL, role, labely).

### Politiky riadenia prístupu

#### DAC (Discretionary Access Control)
**Čo to je:** Vlastník objektu sám rozhoduje, kto má prístup.
**Ako to funguje:** Pri vytvorení súboru je jeho vlastník majiteľ; ten môže meniť práva a priraďovať ich iným.
**Príklad:** UNIX `chmod`, Windows ACL.
**Riziko:** Používateľ môže omylom alebo úmyselne sprístupniť citlivé dáta.

#### MAC (Mandatory Access Control)
**Čo to je:** Prístup riadi systém na základe bezpečnostných labelov; používateľ nemôže delegovať práva.
**Ako to funguje:** Každý subjekt aj objekt má bezpečnostný label (clearance/classification). Systém porovnáva labely podľa pravidiel (napr. BLP).
**Príklad:** vojenské systémy, SELinux, AppArmor.

#### RBAC (Role-Based Access Control)
**Čo to je:** Prístupové práva sa priraďujú **rolám**, nie priamo používateľom.
**Ako to funguje:**
1. Definujeme roly (admin, editor, viewer).
2. Každej role priradíme práva.
3. Používateľom priradíme roly podľa ich úloh.
**Výhody:** Jednoduchá správa pri veľkom množstve používateľov, princíp minimálnych práv.

### Základná terminológia
- **Subjekt** – entita, ktorá pristupuje (používateľ, proces, služba).
- **Objekt** – zdroj, ku ktorému sa pristupuje (súbor, tabuľka, port).
- **Skupina** – kolekcia subjektov, ktorá zjednoduší správu.
- **Prístupové práva** – read, write, execute, delete, create, search, append, modify.

### Access Matrix (matica prístupov)
**Čo to je:** Tabuľka definujúca, ktorý subjekt má aké práva ku ktorému objektu.
**Ako to funguje:**
- Riadky = subjekty.
- Stĺpce = objekty.
- Bunky = práva (`r`, `w`, `x`, ...). Prázdna bunka = žiadne práva.
**Výhoda:** Jednoduchý prehľad.
**Nevýhoda:** Pri veľkom množstve subjektov/objektov je veľmi riedka a neefektívna.

### ACL (Access Control List)
**Čo to je:** Pre **každý objekt** zoznam povolení/zákazov.
**Ako to funguje:** Pri prístupe systém prejde ACL a aplikuje prvé zhodné pravidlo.
**ACE (Access Control Entry):** záznam v ACL: `subjekt; právo; allow/deny`.
**Príkazy v Linuxe:** `getfacl`, `setfacl`.
**Výhoda:** Pre objekt vieme rýchlo, kto má prístup.
**Nevýhoda:** Ťažko zistiť, ku ktorým objektom má prístup konkrétny subjekt.

### Capability list (zoznam možností)
**Čo to je:** Pre **každý subjekt** zoznam objektov, ku ktorým má prístup.
**Výhoda:** Opačný pohľad ako ACL – rýchla odpoveď na "čo môže používateľ?".
**Nevýhoda:** Ťažšie zistiť, kto má prístup k objektu.

### Kontrola prístupu v UNIX
**Čo to je:** Implementácia DAC pomocou súborových práv.
**Ako to funguje:** Každý súbor má v inode 12 ochranných bitov:
- **9 bitov:** `rwx` pre vlastníka, skupinu, ostatných.
- **3 špeciálne bity:** setuid, setgid, sticky.

Vlastník súboru je definovaný UID, skupina GID. Pri prístupe systém aplikuje najvyššie relevantné práva (vlastník → skupina → ostatní).
**Príkaz:** `chmod 755 file` (rwxr-xr-x).

### Kontrola prístupu vo Windows
- Každý subjekt má **SID** (Security Identifier).
- Objekty majú **DACL** s ACE záznamami (allow/deny).
- **LDAP / Active Directory** pre centrálnu správu.

### Referenčný monitor
**Čo to je:** Centrálny bezpečnostný komponent OS, ktorý overuje **každý prístup** k objektom.
**Ako to funguje:** Pri každom pokuse o prístup sa subjektov request prejde cez referenčný monitor, ktorý ho porovná s autorizačnou databázou (security kernel DB) a buď povolí, alebo zamietne.

**Vlastnosti (3 axiómy):**
- **Úplnosť (Complete mediation)** – nedá sa obísť, kontroluje všetky prístupy.
- **Izolovanosť (Tamperproof)** – nemôže byť modifikovaný.
- **Overiteľnosť (Verifiable)** – dostatočne jednoduchý, aby sa dal formálne overiť.

**Vedie aj audit log** pre nepopierateľnosť.

### Bezpečnostné modely

#### Bell-LaPadula (BLP) – dôvernosť
**Čo to je:** Formálny model pre kontrolu prístupu zameraný na **dôvernosť**, vyvinutý pre vojenské/vládne použitie.
**Ako to funguje:** Hierarchické bezpečnostné úrovne: `Top Secret > Secret > Confidential > Restricted > Unclassified`. Každý subjekt má **clearance**, každý objekt **classification**.

**Pravidlá:**
- **Simple Security Property – No Read Up:** subjekt môže čítať len objekty na rovnakej alebo nižšej úrovni (nemôže "nahliadnuť hore").
- **Star Property – No Write Down:** subjekt môže zapisovať len na rovnakú alebo vyššiu úroveň (nemôže "leaknúť dole").
- **Strong Star Property:** zákaz aj čítania aj zápisu mimo svojej úrovne.

**Režimy prístupu:** read-only, append (len zápis), write-read, execute.

**Limitácia:** Ak vysoko-klasifikovaný subjekt spustí nedôveryhodný kód z nízkej úrovne, kód má jeho práva a môže urobiť škodu.

#### BIBA – integrita
**Čo to je:** Model zameraný na **integritu** dát (opak BLP). Vhodný pre zdravotníctvo, financie, výrobu.
**Ako to funguje:** Subjekty a objekty majú **úrovne integrity** (Trust). Vyššia úroveň = vyššia dôveryhodnosť.

**Pravidlá:**
- **Simple Integrity – No Read Down:** dôveryhodný subjekt nemôže čítať z menej dôveryhodných zdrojov (aby sa neznečistil).
- **Star Integrity – No Write Up:** menej dôveryhodný subjekt nemôže zapisovať do dôveryhodnejších objektov.
- **Invocation Property:** subjekt s nižšou integritou nemôže volať vyšší.

**Režimy:** observe (čítanie), modify (zápis), execute, invoke.

#### Clark-Wilson – komerčný integritný model
**Čo to je:** Model pre obchodné aplikácie, kde sú dáta manipulované cez formálne transakcie.
**Princípy:**
- **Well-formed transactions** – zmeny len cez vopred definované postupy.
- **Separation of duties** – nikto nemá kontrolu nad celým procesom (kto schvaľuje, nevykonáva).

#### Chinese Wall – konflikt záujmov
**Čo to je:** Model navrhnutý pre finančné/právne profesie. Predchádza konfliktu záujmov.
**Ako to funguje:** Ak analytik prečíta dáta o firme A, "múr" mu zakáže prístup k dátam konkurenta firmy A. Kombinuje DAC + MAC princípy.

### ABAC (Attribute-Based Access Control)
**Čo to je:** Riadenie prístupu na základe atribútov subjektu, objektu a kontextu.
**Ako funguje:** Pravidlá vyhodnocujú atribúty: kto si (oddelenie, rola), čo chceš robiť (akcia), s čím (klasifikácia, vlastník), kedy (čas), odkiaľ (IP). Príklad: *"Lekár môže čítať záznam pacienta, ak je v rovnakej nemocnici a počas pracovných hodín."*
**Výhoda:** Granulárnejší ako RBAC, dynamický.

### TOCTOU (Time of Check to Time of Use)
**Čo to je:** Race condition zraniteľnosť – stav sa zmení medzi overením a použitím.
**Príklad:** Program skontroluje, že súbor patrí používateľovi, a otvorí ho. Medzi check a open útočník súbor vymení za symlink na `/etc/shadow` → otvorí sa privilegovaný súbor.
**Obrana:** atomické operácie, využitie file descriptora namiesto cesty.

---

## 4.5. Škodlivý kód a programová bezpečnosť

### Malware
**Čo to je:** Program tajne vložený do systému s cieľom ohroziť CIA alebo narušiť činnosť.
**Ako to funguje:** Dostane sa cez sieť, e-mail, USB, zraniteľnosť, sociálne inžinierstvo a vykonáva škodlivý kód (payload).

### Klasifikácia podľa mechanizmu šírenia

#### Vírus
**Čo to je:** Parazitický kód, ktorý sa pripája k existujúcim spustiteľným súborom.
**Ako to funguje:** Pri spustení infikovaného súboru sa kód vírusu skopíruje do ďalších programov. **Vyžaduje akciu používateľa** (spustenie).
**Komponenty:** infekčný mechanizmus, spúšťač (trigger), payload.
**Fázy:** spánok → šírenie → aktivácia → vykonanie.

#### Červ (Worm)
**Čo to je:** Samostatný program, ktorý sa šíri **bez zásahu používateľa** cez sieť.
**Ako to funguje:** Aktívne skenuje sieť, hľadá zraniteľné systémy a sám sa do nich kopíruje. Každý nakazený stroj sa stane ďalšou platformou útoku.
**Príklad:** Conficker, WannaCry.

#### Trójsky kôň
**Čo to je:** Zdanlivo užitočný program so skrytým škodlivým kódom.
**Ako to funguje:** Používateľ ho dobrovoľne nainštaluje (myslí si, že je legitímny). Po spustení vykoná škodlivú akciu (krádež dát, backdoor).

#### Spam / sociálne inžinierstvo
**Čo to je:** Manipulácia ľudí, aby sami pomohli útoku.
**Ako to funguje:** Phishingový e-mail s URL, prílohou alebo skriptom. Po otvorení sa exploituje zraniteľnosť alebo sa inštaluje trójsky kôň.

#### Drive-by-download
Návšteva škodlivej stránky automaticky exploituje zraniteľnosť prehliadača.

#### Logická bomba
**Čo to je:** Škodlivý kód, ktorý sa aktivuje pri špecifickej podmienke (dátum, počet spustení, prítomnosť/neprítomnosť osoby v zozname zamestnancov).
**Príklad:** Programátor zanechá v kóde rutinu: "ak prestanem byť v payroll DB, zmaž všetky súbory".

#### Adware
**Čo to je:** Softvér, ktorý zobrazuje nechcenú reklamu; často súčasť freeware.
**Riziko:** sledovanie aktivity, presmerovanie na škodlivé stránky.

### Pokročilé pojmy

#### APT (Advanced Persistent Threat)
**Čo to je:** Sofistikovaný, dlhodobý a cielený útok (často štátom sponzorovaný).
**Ako funguje:** Útočník sa dostane do siete (cez phishing, zero-day), maskuje sa, pohybuje sa lateralne, zbiera dáta mesiace až roky.
**Príklady:** Stuxnet (Irán, jadrové centrifúgy), SolarWinds hack.

#### Zero-day (0-day)
**Čo to je:** Zraniteľnosť, ktorá ešte nie je verejne známa a nemá záplatu. Vývojár má "nula dní" na opravu.
**Ako funguje:** Útočník objaví zraniteľnosť skôr ako vývojár → exploituje pred vydaním záplaty. Veľmi cenné na čiernom trhu.

#### Polymorphic a metamorphic malware
**Čo to je:** Malware, ktorý mení svoj kód pri každej replikácii, aby obišiel signatúrový antivírus.
- **Polymorphic** – mení šifrovanie/obfuskáciu, ale jadro je rovnaké.
- **Metamorphic** – prepisuje sám seba, mení inštrukcie.
**Obrana:** heuristika, behaviorálna analýza, sandbox.

#### Race condition
**Čo to je:** Chyba, ktorá vzniká, keď výsledok závisí od poradia paralelných operácií.
**Príklad:** Dvaja používatelia naraz vyberú peniaze z účtu – ak nie je synchronizácia, môžu vybrať viac, než je zostatok.
**Obrana:** mutex, semafor, atomické operácie, transakcie.

### Klasifikácia podľa payloadu

- **Poškodenie dát** – mazanie, prepisovanie.
- **Ransomware** – šifrovanie + výkupné.
- **Botnet / zombie** – nakazený stroj sa stane súčasťou útočnej siete (DDoS).
- **Keylogger** – zaznamenáva stláčané klávesy.
- **Spyware** – sleduje aktivitu, presmerováva na škodlivé weby.
- **Cryptojacking** – ťažba kryptomien na úkor obete.

### Mechanizmy skrytia

#### Backdoor
**Čo to je:** Tajný vstup do programu/systému obchádzajúci normálne autentifikačné mechanizmy.
**Ako funguje:** Útočník vloží do kódu skryté konto/heslo alebo trigger, ktorý mu kedykoľvek umožní prístup.

#### Rootkit
**Čo to je:** Malware s root/admin právami, ktorý mení správanie OS.
**Ako funguje:** Hooky do kernela, modifikácia systémových volaní (skrýva procesy, súbory pred administrátorom). Útočník má plnú kontrolu.

### Návrh signatúrového antivírusového skenera
**Princíp:** Známe škodlivé vzory (signatúry) sa porovnávajú s obsahom súboru.
```python
malicious_signatures = ["malicious_code1", "virus_signature2"]
def scan_file(file):
    content = read_file(file)
    for sig in malicious_signatures:
        if sig in content:
            return f"{file} INFECTED with {sig}"
    return f"{file} CLEAN"
```
**Obmedzenie:** Nedetekuje neznáme hrozby (zero-day). Doplnok: heuristika a behaviorálna analýza.

### Protiopatrenia proti malvéru
- **Prevencia:** aktuálny systém, záplaty, prístupové kontroly, školenia.
- **Detekcia:** signatúrová, heuristická, behaviorálna.
- **Identifikácia + odstránenie.**
- **Sandbox** – izolované spustenie podozrivého kódu.
- **Behavioral blocker** – jadrový modul, ktorý monitoruje akcie programov v reálnom čase.
- **Karanténa**, **čisté zálohy**, v krajnom prípade **plné vymazanie disku**.

### Sandbox
**Čo to je:** Izolované prostredie pre spustenie kódu s obmedzenými právami.
**Ako to funguje:** Kód vidí len obmedzenú množinu zdrojov (virtuálny disk, pamäť), nemôže ovplyvniť okolitý systém. Pri ukončení sa stav zmaže.
**Použitie:** webové prehliadače (každá karta), mobilné aplikácie (iOS/Android), analýza neznámeho malvéru.
**Antivírus** v sandboxe spustí podozrivý súbor a sleduje, čo robí (zmena registrov, sieťová aktivita).

### Softvérová bezpečnosť

#### Buffer Overflow
**Čo to je:** Stav, keď program zapíše do bufferu viac dát, než má alokovaných.
**Ako to funguje:**
1. Programátor alokuje buffer (napr. 256 B) a nekontroluje veľkosť vstupu.
2. Útočník pošle vstup > 256 B.
3. Prebytočné dáta prepíšu susednú pamäť (lokálne premenné, návratovú adresu).
4. Útočník navrhne vstup tak, aby návratová adresa ukazovala na ním podsunutý kód (**shellcode**).
5. Po návrate funkcie sa shellcode vykoná s právami procesu.

**Príklad (C):**
```c
void vuln(char *input) {
    char buffer[8];
    strcpy(buffer, input); // bez kontroly dĺžky → overflow
}
```

**Typy:** stack overflow (najčastejší), heap overflow, data section overflow.

**Obrana:**
- **Bezpečné funkcie** – `strncpy` namiesto `strcpy`, `snprintf` namiesto `sprintf`.
- **Jazyky s manažovanou pamäťou** – Java, Python, Rust.
- **ASLR (Address Space Layout Randomization)** – náhodné umiestnenie stacku/heapu/knižníc v pamäti.
- **Stack canaries** – kontrolné hodnoty pred návratovou adresou; ak ich útok prepíše, OS proces ukončí.
- **NX/DEP (Non-Executable / Data Execution Prevention)** – pamäť pre dáta nie je vykonateľná.
- **Guard pages** – neprístupné stránky medzi stack/heap.
- **Fuzzing** – automatické testovanie vstupov.
- **Princíp minimálnych práv** – proces nespúšťať ako root.

#### Shellcode
**Čo to je:** Strojový kód podsunutý útočníkom, ktorý vykonáva jeho akcie (spustenie shellu, otvorenie backdooru).
**Ako to funguje:** Útočník zostaví krátky binárny kód pre konkrétnu architektúru a OS, vloží ho do bufferu a presmeruje naň návratovú adresu.

#### SQL Injection
**Čo to je:** Útok, ktorý vkladá škodlivý SQL kód cez neošetrený vstup.
**Ako to funguje:**
```
SELECT * FROM users WHERE name = '$input';
```
Útočník zadá: `' OR '1'='1`. Dotaz sa zmení na:
```
SELECT * FROM users WHERE name = '' OR '1'='1';
```
→ vráti všetky riadky. Dá sa získať obsah DB, vymazať tabuľky, eskalovať práva.

**Obrana:**
- **Prepared statements** – SQL kód a parametre oddelené.
- **ORM** – generuje bezpečné dotazy.
- **Validácia vstupu** (whitelist, typ, regex).
- **Princíp minimálnych práv** – DB účet aplikácie nemá DROP.

#### XSS (Cross-Site Scripting)
**Čo to je:** Útok, ktorý vkladá škodlivý JavaScript do webovej stránky.
**Ako to funguje:** Útočník nájde miesto, kde aplikácia vykresľuje používateľský vstup bez escapingu (komentár, vyhľadávanie, URL parameter). Vloží `<script>...</script>` a kód sa vykoná v prehliadači obete.

**Typy:**
- **Stored XSS** – kód je uložený na serveri (v komentári v databáze), vykoná sa pri každom načítaní.
- **Reflected XSS** – kód je v URL parametri; obeť klikne na podvodný link.
- **DOM-based XSS** – škodlivý kód manipuluje s DOM na strane klienta bez kontaktu so serverom.

**Dôsledky:** krádež cookies, hijacking session, phishing, spustenie ťažiarov kryptomien.

**Obrana:**
- **Escape výstupu** – HTML, JS, URL kontexty (`<` → `&lt;`).
- **Sanitizácia vstupov.**
- **Content Security Policy (CSP)** – HTTP hlavička obmedzujúca, odkiaľ sa môžu načítavať skripty.
- **HttpOnly cookies** – nedostupné z JS.
- **Moderné frameworky** (React, Angular) – automaticky escapujú.

#### Fuzzing
**Čo to je:** Automatizované testovanie softvéru náhodnými/zlomyseľnými vstupmi.
**Ako to funguje:** Generátor vyrobí množstvo neobvyklých vstupov, posiela ich programu a sleduje pády, hangs, anomálie. Pomáha objaviť zero-day zraniteľnosti.

#### Validácia vstupu – whitelist prístup
**Čo to je:** Definovanie, čo je povolené, a odmietnutie všetkého ostatného.
**Ako to funguje:** Napr. pre e-mail použijeme regex; ak vstup nezodpovedá, odmietneme. Lepšie ako blacklist (filtrovanie známych zlých znakov).

---

## 4.6. Bezpečnosť operačných systémov

### Úlohy OS z hľadiska bezpečnosti
- Ochrana pamäte medzi procesmi.
- Riadenie prístupu k súborom a zariadeniam.
- Autentifikácia používateľov.
- Audit, logy, manažment procesov a používateľov.

### Hardening OS
**Čo to je:** Proces "stvrdnutia" systému – minimalizácia útočnej plochy.
**Ako to funguje:**
1. Odstrániť/vypnúť zbytočné služby.
2. Nakonfigurovať používateľov, skupiny, oprávnenia (princíp minimálnych práv).
3. Limity zdrojov (CPU, RAM, kvóty).
4. Nasadiť antivirus, host firewall, IDS.
5. Pravidelne aktualizovať a testovať.

### BIOS/UEFI
**Čo to je:** Firmvér, ktorý sa spúšťa pred OS a inicializuje hardvér.
**Bezpečnostné funkcie:**
- **Boot sekvencia** – z ktorého zariadenia sa spúšťa OS (USB, HDD). Útočník môže boot-núť živé Linux a obísť disk → treba obmedziť.
- **BIOS heslo** – zabraňuje zmene nastavení.
- **Secure Boot** – povolí spustenie len podpísaného bootloadera/jadra. Chráni pred bootkit a rootkit útokmi.

### TPM (Trusted Platform Module)
**Čo to je:** Hardvérový čip na základnej doske, ktorý poskytuje kryptografické funkcie a bezpečné úložisko kľúčov.
**Ako funguje:**
- Generuje a uchováva kľúče **mimo dosahu OS** – nemôžu byť vyčítané ani malvérom s root právami.
- **Measured Boot** – pri štarte počíta hashe komponentov (BIOS, bootloader, kernel) a ukladá ich do PCR registrov. Ak sa systém zmení, hashe nesedia.
- Používa sa pre **BitLocker, LUKS** (kľúč pre šifrovanie disku je uložený v TPM a vydaný iba ak je systém v správnom stave).

### Trusted Computing Base (TCB)
**Čo to je:** Súhrn všetkých HW, FW a SW komponentov, ktoré sú kritické pre bezpečnosť systému.
**Princíp:** TCB by mal byť čo najmenší a najjednoduchší – ľahšie sa overuje. Všetko mimo TCB sa môže pokaziť, ale systém zostane bezpečný.

### Privilege Escalation
**Čo to je:** Útok, pri ktorom útočník získa vyššie práva, než mu boli pridelené.
**Typy:**
- **Vertikálna eskalácia** – obyčajný používateľ → root/admin.
- **Horizontálna eskalácia** – prístup k účtu iného používateľa s rovnakými právami.
**Mechanizmy:**
- **setuid/setgid** v UNIXe – program beží s právami vlastníka, nie volajúceho. Nesprávne použitie je veľká diera.
- **sudo** – kontrolované zvýšenie práv pre konkrétne príkazy. Konfigurácia v `/etc/sudoers`.
- **UAC (User Account Control)** vo Windows.

### Šifrovanie celého disku (Full Disk Encryption – FDE)
**Čo to je:** Šifrovanie celého obsahu disku, vrátane systémových súborov.
**Ako funguje:** Pred načítaním OS používateľ zadá heslo / TPM uvoľní kľúč. Disk sa dešifruje transparentne počas behu.
**Implementácie:**
- **BitLocker** (Windows) – často s TPM.
- **LUKS / dm-crypt** (Linux).
- **FileVault** (macOS).
**Chráni pred:** krádež notebooku, fyzický prístup k disku.
**Nechráni pred:** útokmi počas behu systému (malware má prístup ako OS).

### Patch Management
**Čo to je:** Pravidelná inštalácia bezpečnostných aktualizácií.
**Ako to funguje:** Distribúcie majú nástroje (`apt`, `dnf`, `yum`, `yast`; Windows Update, WSUS), ktoré sťahujú a inštalujú záplaty. Minimalizuje okno, v ktorom je systém zraniteľný.

### Logovanie
**Čo to je:** Záznam udalostí systému, sietí, aplikácií.
**Ako to funguje:** Logy sa generujú do súborov (`/var/log` v Linuxe, Event Viewer vo Windows). Pri incidente pomôžu zistiť, čo sa stalo.
**Best practice:** rotácia logov, archivácia, centralizácia (SIEM – Splunk, ELK, Graylog), ochrana logov pred manipuláciou.

### Zálohovanie a archivácia
- **Záloha** – pravidelné kópie pre rýchle obnovenie po incidente.
- **Archivácia** – dlhodobé uchovávanie (legislatíva, audit).
- **Immutable backups** – nemenné, ochrana pred ransomware.
- **Pravidlo 3-2-1** – 3 kópie, 2 média, 1 mimo lokality.

### UNIX/Linux špecifiká
- **DAC** so súborovými právami (`chmod`, `chown`).
- **Účty:** `/etc/passwd`, `/etc/group`; heslá: `/etc/shadow` (root-only).
- **TCP Wrappers (`/etc/hosts.allow/deny`)** – filtrovanie na úrovni služieb.
- **iptables/nftables** – host firewall.
- **SELinux/AppArmor** – MAC modul pre kernel.

### Windows špecifiká
- **SID** – unikátny identifikátor.
- **ACL** s allow/deny ACE.
- **Active Directory** – centrálna správa cez LDAP.
- **Group Policy** – politiky pre celé organizácie.
- **Windows Defender, BitLocker, AppLocker.**

### Virtualizácia
**Čo to je:** Technológia, ktorá poskytuje viacero virtuálnych strojov na jednom fyzickom hardvéri.
**Ako to funguje:** **Hypervízor** (VMware ESXi, Hyper-V, KVM) abstraktuje hardvér a prideľuje ho virtuálnym strojom (VM).
**Riziká:**
- **VM Escape** – malware z VM napadne hypervízor.
- **Side-channel útoky** – cez zdieľaný cache/CPU sa získavajú dáta z inej VM.
- **Snapshoty** – ak útočník získa snapshot, má všetko (vrátane RAM).
**Obrana:** hardening hypervízora, izolovaný admin prístup, šifrovanie snapshotov, segmentácia.

### Virtuálna pamäť
**Čo to je:** Technika, ktorá poskytuje každému procesu ilúziu vlastného súvislého adresného priestoru, väčšieho než je fyzická RAM.
**Ako to funguje:**
- Pamäť je rozdelená na **stránky (pages, typicky 4 kB)**.
- Tabuľka stránok mapuje virtuálne adresy na fyzické.
- Ak stránka nie je v RAM, je odložená v **swape** na disku.
- OS rozhoduje (napr. LRU algoritmom), ktoré stránky držať v RAM.

### Page Fault
**Čo to je:** Výnimka, ktorá nastane, keď proces žiada stránku, ktorá nie je v RAM.
**Ako to funguje:**
1. Proces pristupuje k virtuálnej adrese.
2. MMU zistí, že stránka nie je v RAM → vyvolá **Page Fault Exception**.
3. OS vyberie obeť (stránku, ktorá sa vyhodí z RAM).
4. OS načíta požadovanú stránku z disku do RAM.
5. Aktualizuje tabuľku stránok a vráti sa k pôvodnej inštrukcii.

**Page faults sú extrémne pomalé** – prístup na disk je rádovo pomalší než RAM.
**Thrashing:** ak je v RAM príliš málo miesta a procesy si neustále vymieňajú stránky, výkon padá.

### Memory Protection Fence
**Čo to je:** HW/SW mechanizmus, ktorý chráni pamäťové oblasti pred neoprávneným prístupom.
**Ako to funguje:** OS pri spustení procesu nastaví adresné hranice (fence). Ak proces prekročí hranicu, vyvolá sa výnimka (segfault) alebo reštart. Používa sa najmä v jednoduchých systémoch bez virtuálnej pamäte.

### Detekcia modifikácie aplikácie
**Otázka:** Ako môžeme zistiť, či `calc.exe` bol modifikovaný?
**Metódy:**
- **Hash:** pri prvom spustení uložíme SHA-256 binárky a porovnávame.
- **Digitálny podpis** (Authenticode na Windows, signed packages na Linuxe) – overuje sa podpis vývojára.
- **Runtime integrity checks** – aplikácia priebežne kontroluje vlastný kód v pamäti.
- **TPM / Measured Boot** – HW modul ukladá hashe komponentov pri bootovaní.

---

## 4.7. Bezpečnosť databázových systémov

### Databáza
**Čo to je:** Štruktúrovaná kolekcia údajov pre použitie aplikáciami.
**Ako to funguje:** Spravuje ju **DBMS (Database Management System)**, ktorý poskytuje query jazyk (SQL), transakcie, riadenie prístupu, zálohovanie, audit.

### Základná terminológia
- **Relácia** – tabuľka (riadky a stĺpce).
- **Primárny kľúč** – jedinečný identifikátor riadku.
- **Cudzí kľúč** – odkaz z jednej tabuľky na primárny kľúč druhej; vytvára vzťahy.

### ACL v DB
**Čo to je:** Riadenie prístupu k častiam databázy pre autentifikovaných používateľov.
**Typy:**
- **DAC** – vlastník tabuľky priraďuje práva.
- **RBAC** – práva sa priraďujú rolám (najpoužívanejšie).

### Administratívne politiky
- **Centralizovaná správa** – DBA prideľuje všetky práva.
- **Vlastnícka správa** – owner tabuľky rozhoduje.
- **Decentralizovaná správa** – delegácia cez `GRANT OPTION`.

### Úrovne autorizácie
- **Používateľská** – globálne práva.
- **Tabuľková** – na tabuľku.
- **Stĺpcová** – Column-Level Security (vidíš `name`, nevidíš `salary`).
- **Riadková** – Row-Level Security (vidíš len záznamy svojho oddelenia).
- **Elementárna** – jednotlivé polia.

### SQL príkazy
```sql
GRANT SELECT, INSERT ON employees TO alice;
REVOKE UPDATE ON employees FROM bob;
GRANT SELECT ON tab TO carol WITH GRANT OPTION;
```

### Kaskádne udeľovanie práv (GRANT OPTION)
**Čo to je:** Možnosť, aby používateľ, ktorý dostal právo, ho ďalej delegoval.
**Ako funguje pri REVOKE:** Ak A odoberie právo B, automaticky sa zrušia práva, ktoré B udelil ďalej. Ale ak používateľ dostal rovnaké právo aj inou cestou (od C), zostáva mu zachované. Systém sleduje časové pečiatky udelení.

### Inferencia
**Čo to je:** Odvodenie citlivých informácií z dovolených dotazov.
**Príklad:** Používateľ má prístup k menu a oddeleniu, nie k platu. Vie však, že oddelenie "Vedenie" má priemerné platy 5000 € → môže odvodiť plat konkrétneho šéfa.
**Obrana:**
- **Rozdelenie tabuliek** – citlivé stĺpce do samostatnej tabuľky s prísnejšími právami.
- **Pohľady (views)** – virtuálne tabuľky, ktoré skryjú stĺpce/riadky.
- **Detekcia inferencie** počas dotazu – analýza sérií dotazov.
- **K-anonymita, diferenciálna privacy** – pridávanie šumu do agregátov.

### Šifrovanie databázy
**Čo to je:** Ochrana citlivých dát pred neoprávneným čítaním (aj zo strany DBA alebo cloud providera).
**Úrovne:**
- **Celá DB** – TDE (Transparent Data Encryption).
- **Záznam, atribút (stĺpec), pole**.
- **At rest** – na disku.
- **In transit** – TLS pri prenose.
- **In use** – homomorfné šifrovanie (výskum), Confidential Computing (Intel SGX).

**Nevýhody:**
- **Správa kľúčov** – ako bezpečne distribuovať, kto má prístup (KMS).
- **Slabší výkon vyhľadávania** v zašifrovaných dátach.

**Praktická schéma:** Klient šifruje primárny kľúč, server pracuje so zašifrovanou hodnotou, klient dešifruje výsledok.

### Bezpečnostné opatrenia pre DB
1. **Silná autentifikácia + MFA.**
2. **RBAC, princíp minimálnych práv.**
3. **Šifrovanie at rest aj in transit.**
4. **Pravidelné zálohy + testovanie obnovy.**
5. **Audit log a monitoring** podozrivých dotazov.
6. **Ochrana pred SQL injection** – prepared statements, ORM, validácia.
7. **Segmentácia siete** – DB v internej sieti, prístup cez VPN.
8. **Penetračné testy.**

### ACID vlastnosti
**Čo to je:** Štyri vlastnosti transakcií v relačných DB, ktoré garantujú integritu dát.
- **A – Atomicity (Atomickosť)** – transakcia sa vykoná celá alebo vôbec.
- **C – Consistency (Konzistencia)** – DB pred aj po transakcii spĺňa všetky integritné obmedzenia.
- **I – Isolation (Izolácia)** – paralelné transakcie sa navzájom neovplyvňujú.
- **D – Durability (Trvácnosť)** – po commit-e zmeny pretrvajú aj pri výpadku.

### NoSQL Injection
**Čo to je:** Obdoba SQL injection v NoSQL databázach (MongoDB, CouchDB).
**Príklad (MongoDB):**
```javascript
// Zraniteľný kód:
db.users.find({username: req.body.user, password: req.body.pass});
// Útočník pošle: pass = {"$ne": null}
// → vyhľadá akéhokoľvek používateľa s neprázdnym heslom
```
**Obrana:** validácia, typové kontroly, parametrizované dotazy.

### Data masking a tokenizácia
**Data masking:** zámena citlivých dát ich obfuskovanou verziou (`1234-5678-9012-3456` → `XXXX-XXXX-XXXX-3456`). Vhodné pre testovacie prostredia.
**Tokenizácia:** nahradenie citlivej hodnoty náhodným tokenom, mapovanie v bezpečnom úložisku. Používa sa pri platobných kartách (PCI-DSS).

### Cloudová bezpečnosť

**Modely:**
- **Single-tenant** – každý zákazník má samostatnú inštanciu (plná kontrola, drahšie).
- **Multi-tenant** – zákazníci zdieľajú inštanciu; oddelenie cez metadata (lacnejšie, ale rizikovejšie).

**Riziká:**
- **Zneužitie cloud computingu** – útočníci si zaregistrujú zadarmo a útočia (spam, DDoS).
- **Nezabezpečené API** – zlá autentifikácia/autorizácia.
- **Zdieľaná technológia** – side-channel cez CPU cache.
- **Strata/únik dát** – ak provider zlyháva.
- **Account hijacking** – ukradnuté credentials.

**Ochrana:**
- Šifrovanie s vlastnými kľúčmi (BYOK), KMS.
- IAM – Identity and Access Management.
- Monitoring, audit logy.
- Dáta chrániť pri prenose, používaní aj v pokoji.

---

## 4.8. Bezpečnosť v počítačových sieťach

### Paket
**Čo to je:** Základná jednotka dát v sieti.
**Štruktúra:** hlavička (riadiace info – IP, port) + payload (obsah) + päta (kontrolný súčet).

### Prepínanie paketov
**Čo to je:** Spôsob, akým sieť prenáša dáta – rozdelí ich na pakety, ktoré putujú nezávisle.
**Výhody:** efektívnosť (zdieľanie ciest), flexibilita (preposlanie pri výpadku), spoľahlivosť (TCP zabezpečí doručenie).

### Sieťové vrstvy (OSI)
**Čo to je:** Hierarchický model komunikácie. 7 vrstiev:
1. **Fyzická** – káble, signály.
2. **Linková** – MAC, switche (Ethernet).
3. **Sieťová** – IP, routery.
4. **Transportná** – TCP, UDP.
5. **Relačná** – sessions.
6. **Prezentačná** – kódovanie, šifrovanie.
7. **Aplikačná** – HTTP, DNS, SMTP.

### Enkapsulácia
**Čo to je:** Pridávanie hlavičiek jednotlivými vrstvami pri odosielaní.
**Ako funguje:** Každá vrstva pridá "obal", na druhej strane sa postupne odstraňujú (de-enkapsulácia).

### TCP vs. UDP

#### TCP
**Čo to je:** Spojovo orientovaný, spoľahlivý protokol.
**Ako funguje:** Pred prenosom **3-way handshake** (SYN → SYN-ACK → ACK), pakety sa potvrdzujú a opätovne odosielajú pri strate. Garantuje poradie.
**Použitie:** HTTPS, SSH, FTP, e-mail.

#### UDP
**Čo to je:** Protokol bez spojenia.
**Ako funguje:** Pakety sa posielajú bez handshake a potvrdení. Rýchle, ale nezaručuje doručenie/poradie.
**Použitie:** DNS dotazy, video streaming, online hry, VoIP.

### MAC adresa
**Čo to je:** 48-bit fyzická adresa sieťovej karty, jedinečná.
**Ako funguje:** Switche používajú MAC adresy na smerovanie rámcov v rámci LAN.

### Switch vs. Router
- **Switch:** linková vrstva (L2), rozhoduje podľa MAC, prepája v rámci LAN.
- **Router:** sieťová vrstva (L3), rozhoduje podľa IP, prepája rôzne siete.

### MAC Spoofing & MAC Filtering
**MAC Spoofing:**
**Čo to je:** Zmena MAC adresy zariadenia, aby sa vydávalo za iné.
**Ako funguje:** Operačný systém umožňuje softvérovo nastaviť MAC. Útočník nastaví MAC povoleného zariadenia → obíde MAC filtering.

**MAC Filtering:**
**Čo to je:** Bezpečnostná funkcia routera, ktorá povolí len zoznam MAC adries.
**Slabosť:** ľahko obísť spoofingom; nie je to ozajstná bezpečnosť.

### ARP protokol
**Čo to je:** Protokol, ktorý prekladá IP adresu na MAC adresu v LAN.
**Ako funguje:**
1. Zariadenie pošle ARP broadcast: "kto má IP 192.168.1.1?"
2. Cieľ odpovie: "ja, moja MAC je AA:BB:CC:...".
3. Odpoveď sa uloží do ARP cache.

### ARP Spoofing (Poisoning)
**Čo to je:** Útok, pri ktorom útočník posiela falošné ARP odpovede a presmerováva komunikáciu cez seba.
**Ako funguje:**
1. Útočník pošle ARP odpovede, ktoré tvrdia, že **on má IP default gateway**.
2. Obeť uverí a posiela všetku komunikáciu cez útočníka.
3. Útočník robí MITM, sniffing, modifikáciu.

**Použitie:** MITM, session hijacking, DoS.

**Obrana:**
- **Statické ARP záznamy** pre kritické zariadenia.
- **Dynamic ARP Inspection (DAI)** na switchoch.
- **ARPwatch, IDS, Wireshark** – detekcia.
- **Šifrovanie (HTTPS, VPN)** – aj keď útok prebehne, dáta sú nečitateľné.
- **IEEE 802.1X** – autentifikácia zariadení pri pripojení.

### DHCP Spoofing
**Čo to je:** Útok, pri ktorom útočník spustí falošný DHCP server.
**Ako funguje:**
1. Klient žiada o IP cez DHCP broadcast.
2. Falošný DHCP server odpovie skôr a priradí škodlivé nastavenia (gateway = útočník, DNS = škodlivý server).
3. Klient nevedome komunikuje cez útočníka.

**Narúša:** dôvernosť (odpočúvanie), integritu (modifikácia), dostupnosť (presmerovanie do prázdna).

**Obrana:**
- **DHCP snooping** na switchoch (povolí len známe DHCP servery).
- Statické IP pre kritické zariadenia.
- Monitoring podozrivých DHCP správ.

### IP, ICMP
**IP** – jedinečný identifikátor zariadenia (IPv4: 32-bit, IPv6: 128-bit).
**TTL (Time To Live)** – počet skokov, po ktorých sa paket zahodí (zabraňuje nekonečným slučkám).
**ICMP** – riadiaci protokol IP (ping, traceroute, hlásenia chýb).

### ICMP útoky

#### Ping of Death
**Čo to je:** Pošlú sa fragmentované ICMP pakety, ktoré po zložení prekročia max veľkosť (65 535 B).
**Dôsledok:** Buffer overflow → pád. Moderné systémy odolné.

#### Smurf útok
**Čo to je:** DDoS útok pomocou ICMP echo s podvrhnutou IP obete.
**Ako funguje:**
1. Útočník pošle ICMP echo na broadcast siete.
2. Falošná zdrojová IP = IP obete.
3. Všetky zariadenia odpovedia obeti → záplava.
**Obrana:** zákaz odpovedania na broadcast pingy, filtrovanie na firewalle.

### SYN Flood
**Čo to je:** DoS útok zneužívajúci TCP 3-way handshake.
**Ako funguje:**
1. Útočník pošle veľa SYN paketov na server.
2. Server odpovedá SYN-ACK a alokuje pamäť pre polootvorené spojenie.
3. Útočník nepošle ACK → spojenia zostávajú visieť.
4. Server vyčerpá zdroje a nevie obsluhovať legitímnych klientov.

**Obrana:**
- **SYN cookies** – server neukladá stav, ACK obsahuje cookie, ktorý overí.
- **Skrátenie timeoutu** polootvorených spojení.
- **Firewall, IDS, rate limiting.**

### IP Spoofing
**Čo to je:** Útočník falšuje zdrojovú IP adresu v paketoch.
**Ako funguje:** Pakety vyzerajú, akoby prišli z dôveryhodnej IP.
**Typy:**
- **Blind** – útočník nevie odpoveď.
- **Non-blind** – útočník je v rovnakej sieti a vidí odpovede.
**Obrana:** ingress/egress filtering, Reverse Path Forwarding (RPF).

### Packet Sniffer
**Čo to je:** Nástroj, ktorý zachytáva sieťovú premávku (Wireshark, tcpdump).
**Ako funguje:**
- **Promiscuous mode** – zachytí všetko v segmente.
- **Non-promiscuous** – len pakety pre vlastnú MAC.
**Detekcia:** ťažká – sniffer je pasívny.
**Obrana:** **šifrovanie** (TLS, VPN) – sniffer zachytí ciphertext, ale nemôže ho prečítať.

### Firewall
**Čo to je:** Bezpečnostný mechanizmus, ktorý filtruje sieťovú premávku medzi sieťami.
**Ako funguje:** Aplikuje pravidlá založené na IP, porte, protokole, prípadne obsahu paketov. Pakety môže:
- **Accept** – povoliť.
- **Drop (silent)** – tiché zahodenie.
- **Reject** – zahodenie s informáciou odosielateľovi.

**Typy:**

#### Stateless (Packet Filter)
Filtruje paket po pakete, bez ohľadu na kontext. Pracuje na sieťovej vrstve.

#### Stateful
Sleduje stav spojení (tabuľka session). Vie odlíšiť, či paket patrí k legitímnemu spojeniu. Pracuje na L3 a L4.

#### Application-level (proxy, WAF)
Pracuje na L7. Rozumie protokolu (HTTP, SMTP). Môže filtrovať obsah, blokovať konkrétne URL, kontrolovať payload.

**Politiky:**
- **Whitelist (default deny)** – povolíme len známe; bezpečnejšie.
- **Blacklist** – zakazujeme známe zlé; menej bezpečné.

### Tunelovanie
**Čo to je:** Zabalenie sieťovej komunikácie do iného (šifrovaného) protokolu.
**Ako funguje:** Pôvodný paket je payloadom v ďalšom pakete, ktorý je šifrovaný. Pôvodný obsah je skrytý pred sniffermi.

### VPN (Virtual Private Network)
**Čo to je:** Bezpečné rozšírenie privátnej siete cez verejnú (internet).
**Ako funguje:** Klient sa autentifikuje voči VPN serveru, vznikne šifrovaný tunel. Všetka premávka klienta ide cez tento tunel.

**Typy:**
- **Remote Access VPN** – jednotlivec sa pripojí do firemnej siete (home office).
- **Site-to-site VPN** – prepojenie dvoch pobočiek (router-to-router).

**Protokoly:** IPSec, L2TP, PPTP (zastaraný), SSL/TLS VPN (OpenVPN), WireGuard, SSH tunneling.

### IPSec
**Čo to je:** Set protokolov pre šifrovanie, autentifikáciu a integritu na IP vrstve.
**Režimy:**
- **Transport mode** – šifruje len payload (host-to-host).
- **Tunnel mode** – šifruje celý paket vrátane IP hlavičky (gateway-to-gateway, VPN).

### NAT (Network Address Translation)
**Čo to je:** Mechanizmus, ktorý prekladá privátne IP adresy LAN na verejnú IP routera.
**Ako funguje:** Router prepisuje zdrojovú IP a port v odchádzajúcich paketoch, aby všetky zariadenia v LAN zdieľali jednu verejnú IP. Tabuľka NAT prekladá späť pri prichádzajúcich odpovediach.
**Bezpečnostný benefit (vedľajší efekt):** zariadenia za NAT nie sú priamo dostupné z internetu (akýsi mini-firewall). Nie je to však plnohodnotná bezpečnosť.

### Network segmentation a DMZ
**Network segmentation:** rozdelenie siete na menšie zóny (LAN, server VLAN, IoT VLAN), ktoré sú navzájom oddelené firewallmi. Aj keď útočník prelomí jeden segment, zvyšok je chránený.
**DMZ (Demilitarized Zone):** medzizóna medzi internetom a internou sieťou, kde sú umiestnené verejne dostupné servery (web, mail).
**Schéma:** Internet ↔ vonkajší firewall ↔ DMZ ↔ vnútorný firewall ↔ interná sieť.

### Honeypot
**Čo to je:** Návnada – fiktívny systém alebo služba, ktorá láka útočníkov.
**Ako funguje:** Vyzerá ako zraniteľný server, ale je izolovaný a monitorovaný. Pomáha študovať techniky útočníkov a detekovať vniknutia.
**Typy:**
- **Low-interaction** – simuluje len niektoré služby.
- **High-interaction** – plný OS, viac informácií, ale rizikovejší.

### Bezdrôtová bezpečnosť (WPA/WPA2/WPA3)

#### WEP (Wired Equivalent Privacy)
**Status:** zastaraný, dnes prakticky **rozbitý**. RC4 šifra s krátkym IV → dá sa rozlúsknuť za minúty.

#### WPA (Wi-Fi Protected Access)
Vylepšenie WEP, ale stále so slabosťami (TKIP).

#### WPA2
**Štandard od 2004.** Používa **AES-CCMP**.
- **Personal mode** – pre-shared key (PSK), heslo.
- **Enterprise mode** – autentifikácia cez RADIUS / 802.1X.
**Slabosti:** KRACK attack (2017), slabé heslá brute-force.

#### WPA3
**Najmodernejší (2018).** Vylepšenia:
- **SAE (Simultaneous Authentication of Equals)** namiesto PSK – odolný voči offline brute-force.
- **Forward Secrecy.**
- Lepšia ochrana otvorených sietí.

### IEEE 802.1X
**Čo to je:** Štandard pre port-based autentifikáciu v sieti.
**Ako funguje:** Pred povolením prístupu do siete musí zariadenie autentifikovať voči **RADIUS serveru** (pomocou EAP – Extensible Authentication Protocol). Až po úspešnej autentifikácii sa port "otvorí".
**Použitie:** podnikové siete, kampusy, WPA2/WPA3 Enterprise.

### WAF (Web Application Firewall)
**Čo to je:** Špecializovaný firewall na ochranu webových aplikácií (L7).
**Ako funguje:** Analyzuje HTTP/HTTPS premávku, detekuje a blokuje typické útoky (XSS, SQLi, path traversal). Známe: ModSecurity, Cloudflare WAF, AWS WAF.

### IDS (Intrusion Detection System)
**Čo to je:** Bezpečnostný systém, ktorý monitoruje sieť/host a detekuje neoprávnené aktivity.
**Ako funguje:**
1. **Senzor** zbiera dáta (pakety, logy, syscally).
2. **Analyzátor** ich porovnáva s pravidlami/profilmi.
3. **Manažér + UI** generuje alerty.

**Typy podľa umiestnenia:**
- **HIDS (Host-based)** – beží na konkrétnom stroji (OSSEC). Sleduje logy, integritu súborov, syscally.
- **NIDS (Network-based)** – sleduje sieťovú premávku (Snort, Suricata).

**Typy podľa reakcie:**
- **Pasívny** – len alert.
- **Aktívny (IPS – Intrusion Prevention System)** – aj blokuje útok.

**Typy podľa metódy:**
- **Signature-based (Rule-based)** – známe vzory útokov; rýchle, nezachytí zero-day.
- **Anomaly-based (Statistical)** – učí sa baseline normálneho správania a detekuje odchýlky; zachytí nové útoky, ale veľa falošných poplachov.

**Nevýhody:** výkonová záťaž, falošné poplachy, potrebuje "učenie".

### DNS (Domain Name System)
**Čo to je:** Hierarchický systém prekladu doménových mien na IP adresy.
**Hierarchia:**
- **Root (`.`)** – najvyššia úroveň.
- **TLD** – `.com`, `.sk`, `.org`.
- **Second-level domain** – `google.com`.
- **Subdomény** – `mail.google.com`.

**Záznamy:**
- **A** – IPv4.
- **AAAA** – IPv6.
- **CNAME** – alias.
- **MX** – mail server.
- **NS** – name server.
- **TXT** – ľubovoľný text (SPF, DKIM).
- **CAA** – autorizácia CA.
- **TTL** – životnosť záznamu v cache.

**Spôsoby dotazu:**
- **Iteratívny** – server vráti odkaz na ďalší NS, klient sa pýta postupne.
- **Rekurzívny** – server sám prejde celú hierarchiu a vráti finálnu odpoveď.

### DNS Spoofing / Cache Poisoning
**Čo to je:** Útok, pri ktorom útočník podstrčí falošnú DNS odpoveď.
**Ako funguje:**
1. Klient pošle dotaz na rekurzívny DNS.
2. Útočník odpovie skôr ako legitímny server s falošnou IP.
3. Server uloží do cache → ďalší používatelia dostanú falošnú IP.
4. Obeť navštívi phishingovú stránku.

### DNSSEC
**Čo to je:** Bezpečnostné rozšírenie DNS, ktoré pridáva digitálne podpisy.
**Ako funguje:**
1. Každá doména má pár kľúčov (verejný + súkromný).
2. DNS záznamy sú podpísané súkromným kľúčom.
3. Verejný kľúč je publikovaný cez DNS a podpísaný **rodičovskou doménou**.
4. Tak sa vytvorí **reťaz dôvery** od root nadol.
5. Klient overí podpis verejným kľúčom → istota, že záznam nebol modifikovaný.

### HTTPS
**Čo to je:** Bezpečná verzia HTTP, používa TLS/SSL na šifrovanie.
**Ako funguje (TLS handshake):**
1. Klient pošle ClientHello (podporované cifry).
2. Server pošle ServerHello + certifikát.
3. Klient overí certifikát u CA.
4. Klient vygeneruje session key, zašifruje ho verejným kľúčom servera a pošle (alebo použijú Diffie-Hellman).
5. Ďalšia komunikácia prebieha symetricky šifrovaná.

**Použitie portu:** 443 (TCP).

**Typy:**
- **One-way (server auth)** – overuje sa len server, bežné weby.
- **Mutual TLS (mTLS)** – aj klient má certifikát (B2B, server-server).

**Prínos:**
- Dôvernosť (šifrované).
- Integrita (HMAC).
- Autentifikácia servera.

### SSH (Secure Shell)
**Čo to je:** Kryptografický sieťový protokol pre bezpečnú vzdialenú správu.
**Ako funguje:**
1. **Asymetrická autentifikácia** – overenie servera a (často) klienta.
2. **Symetrické šifrovanie** session – po dohode na session keyi.
3. **HMAC** pre integritu každej správy (MAC = hash(session key, dĺžka, obsah)).

**Použitie:** vzdialená správa serverov, Git, scp/sftp, SSH tunneling.

---

## 4.9. Webová bezpečnosť

### HTML ako vstupný bod útokov
**Prečo:** HTML formuláre prijímajú vstup od používateľa, ktorý sa potom zobrazuje alebo spracúva. Ak nie je ošetrený, otvára cestu pre XSS, SQLi, injection.

### OWASP Top 10 (2021)
**Čo to je:** Zoznam 10 najkritickejších rizík pre webové aplikácie, vydávaný organizáciou OWASP.
1. **Broken Access Control** – nesprávne riadenie prístupu (IDOR, path traversal).
2. **Cryptographic Failures** – zlé šifrovanie, slabé algoritmy, plaintext.
3. **Injection** – SQLi, NoSQLi, command injection, LDAP injection.
4. **Insecure Design** – chyby v dizajne (bez threat modelingu).
5. **Security Misconfiguration** – default heslá, otvorené porty, debug mód.
6. **Vulnerable and Outdated Components** – staré knižnice so známymi CVE.
7. **Identification and Authentication Failures** – slabé heslá, session fixation.
8. **Software and Data Integrity Failures** – neoverené update, deserializácia.
9. **Security Logging and Monitoring Failures** – chýbajúce logy, neskorá detekcia.
10. **Server-Side Request Forgery (SSRF)** – server vyrobí request k internej službe za útočníka.

### Phishing
**Čo to je:** Útok, pri ktorom sa útočník vydáva za dôveryhodnú entitu, aby získal citlivé údaje.
**Ako to funguje:**
1. Útočník vytvorí stránku napodobňujúcu legitímny web (banka).
2. Pošle e-mail s odkazom (a urgentnou výzvou: "vaše konto bolo zablokované!").
3. Obeť klikne, zadá heslo, ktoré ide útočníkovi.

**Techniky:**
- **Skrátené URL** (goo.gl, bit.ly) skrývajú cieľ.
- **Spear phishing** – cielený útok na konkrétnu osobu.
- **Whaling** – CEO/VIP cieľ.
- **Smishing** – cez SMS.
- **Vishing** – cez telefón.

**Obrana:** SPF/DKIM/DMARC, e-mailové filtre, školenia, MFA, kontrola URL.

### URL Obfuskácia
**Čo to je:** Skrytie skutočnej adresy odkazu.
**Techniky:**
- **Escape znaky** – `/` → `%2F`, `.` → `%2E`.
- **Hex/Unicode kódovanie**.
- **Skrátené URL**.
- **IDN homograf útok** – `gооgle.com` (cyrilika).

**Obrana:** dekódovanie pred spracovaním, validácia/sanitizácia, monitoring podozrivých vzorov.

### Unicode Attack
**Čo to je:** Zneužitie podobnosti Unicode znakov z rôznych skriptov.
**Ako funguje:** `а` (cyrilika U+0430) vyzerá ako `a` (latinka U+0061), ale je to iný znak. Útočník zaregistruje `аpple.com` (cyrilický `а`) a vytvorí presnú kópiu Apple stránky.
**Obrana:** prehliadače zobrazujú podozrivé IDN ako punycode (`xn--`).

### IE Image Crash
**Čo to je:** Špecifický útok na staršie verzie Internet Explorera cez zlomyseľne upravený obrázok (BMP, JPEG, PNG s narušenou hlavičkou).
**Dôsledok:** pád prehliadača, prípadne RCE.

### Mobilný kód
**Čo to je:** Kód, ktorý sa prenáša sieťou a vykonáva na klientovi bez inštalácie.
**Príklady:** JavaScript, ActiveX, Java applety (zastarané), Flash (zastaraný).
**Riziká:** krádež cookies/hesiel, zmena nastavení, inštalácia malvéru.

### Clickjacking
**Čo to je:** Útočník navedie obeť, aby klikla na niečo iné, než si myslí.
**Ako funguje:**
1. Útočník vloží legitímnu stránku (banka) do priehľadného `<iframe>`.
2. Cez iframe položí svoj UI ("Vyhrali ste! Klikni sem!").
3. Obeť klikne na čo si myslí, že je hra, ale klik prejde cez priehľadný iframe na "Odoslať peniaze".

**Obrana:**
- **HTTP hlavička `X-Frame-Options: DENY/SAMEORIGIN`**.
- **CSP: `frame-ancestors`**.
- **Frame-busting JavaScript** (staršia metóda).

### Cookies
**Čo to je:** Malé textové súbory, ktoré server ukladá v prehliadači.
**Ako fungujú:**
1. Server pošle HTTP odpoveď s hlavičkou `Set-Cookie`.
2. Prehliadač uloží cookie.
3. Pri ďalšej požiadavke na ten istý server pošle cookie v `Cookie` hlavičke.

**Použitie:** sessions, prihlásenie, preferencie, tracking.

**Bezpečnostné príznaky:**
- **HttpOnly** – cookie nie je dostupné z JS (ochrana pred krádežou cez XSS).
- **Secure** – posiela sa len cez HTTPS.
- **SameSite** – ochrana pred CSRF (Strict/Lax/None).
- **Expires/Max-Age** – životnosť.

**Riziká:** krádež cez XSS, session hijacking, CSRF.
**EÚ legislatíva:** GDPR a ePrivacy vyžadujú súhlas používateľa s ne-nevyhnutnými cookies.

### XSS (Cross-Site Scripting)
**Detailne v sekcii 4.5.** Tri typy: Stored, Reflected, DOM-based.
**Obrana:** sanitizácia, escape, CSP, HttpOnly cookies, moderné frameworky.

### CSRF (Cross-Site Request Forgery)
**Čo to je:** Útok, pri ktorom útočník zneužije prihlásenú session obete na vykonanie nechcenej akcie.
**Ako funguje:**
1. Obeť je prihlásená na bank.com (má session cookie).
2. Navštívi útočníkovu stránku, ktorá obsahuje skrytý formulár alebo `<img>` posielajúci request na `bank.com/transfer?to=attacker&amount=1000`.
3. Prehliadač automaticky pripojí session cookie → server vykoná prevod.

**Obrana:**
- **CSRF tokeny** – server vygeneruje unikátny token, ktorý musí byť v každej forme.
- **SameSite cookies** – prehliadač nepošle cookie pri cross-site request.
- **Kontrola Origin/Referer hlavičiek.**

### SQL Injection
**Detailne v sekcii 4.5.** Obrana: prepared statements, ORM, validácia.

### SSRF (Server-Side Request Forgery)
**Čo to je:** Útok, pri ktorom útočník donúti server, aby poslal HTTP request na adresu, ktorú určí útočník.
**Ako funguje:** Web aplikácia akceptuje URL od používateľa (napr. "stiahni obrázok z URL") bez validácie. Útočník zadá interné adresy (`http://localhost/admin`, `http://169.254.169.254/` – AWS metadata).
**Obrana:** whitelist povolených domén, blokovanie privátnych rozsahov, validácia URL schémy.

### XXE (XML External Entity)
**Čo to je:** Útok zneužívajúci XML parser, ktorý spracúva externé entity.
**Ako funguje:** Útočník pošle XML s definíciou entity, ktorá načíta lokálny súbor:
```xml
<!DOCTYPE foo [<!ENTITY xxe SYSTEM "file:///etc/passwd">]>
<foo>&xxe;</foo>
```
Server vráti obsah súboru. Dá sa použiť aj na SSRF a DoS.
**Obrana:** vypnutie externých entít v XML parseri (`disable-external-entities`).

### IDOR (Insecure Direct Object Reference)
**Čo to je:** Útok, kde aplikácia neoverí, či používateľ má právo na konkrétny objekt.
**Príklad:** URL `/account?id=123` ukáže môj účet. Zmením na `?id=124` a vidím účet niekoho iného – aplikácia neoverila, že 124 patrí mne.
**Obrana:** kontrola autorizácie pri každom prístupe k objektu, ideálne nepoužívať predpovedateľné ID (UUID namiesto sekvenčných čísel).

### Path Traversal (Directory Traversal)
**Čo to je:** Útočník použije `../` v URL/parametri, aby pristúpil k súborom mimo povoleného adresára.
**Príklad:** `?file=../../../../etc/passwd` → server vráti `/etc/passwd`.
**Obrana:** validácia vstupu, kanonizácia ciest, chroot/jail, knižnice na bezpečné spájanie ciest.

### Bezpečnostné HTTP hlavičky

#### HSTS (HTTP Strict Transport Security)
**Čo to je:** Hlavička, ktorá hovorí prehliadaču: "od teraz vždy používaj HTTPS na tomto webe".
**Ako funguje:** Server pošle `Strict-Transport-Security: max-age=31536000`. Prehliadač si to zapamätá a aj keď používateľ napíše `http://`, automaticky urobí `https://`. Chráni pred SSL stripping útokom.

#### Content Security Policy (CSP)
Definuje, odkiaľ sa môžu načítavať skripty, štýly, obrázky. Zabraňuje XSS.

#### X-Frame-Options / frame-ancestors
Zabraňuje vloženiu stránky do iframe (clickjacking).

#### X-Content-Type-Options: nosniff
Zabraňuje prehliadaču "hádať" MIME typ.

### Same-Origin Policy (SOP)
**Čo to je:** Základný bezpečnostný mechanizmus prehliadača.
**Ako funguje:** JavaScript načítaný z `https://a.com` **nesmie** pristupovať k zdrojom z `https://b.com`. "Origin" = protokol + doména + port. Bez SOP by JS na zlej stránke vedel čítať tvoju Gmail schránku.

### CORS (Cross-Origin Resource Sharing)
**Čo to je:** Mechanizmus, ktorý kontrolovane povoľuje výnimky zo SOP.
**Ako funguje:** Server pošle `Access-Control-Allow-Origin: https://allowed.com`. Prehliadač potom dovolí JS z allowed.com prístup. Bez tejto hlavičky SOP zablokuje request. **Pozor:** zlé nastavenie CORS (napr. `*` s credentials) je častá zraniteľnosť.

### Elektronická pošta – ako funguje
**Pojmy:**
- **MUA (Mail User Agent)** – e-mailový klient (Outlook, Gmail web).
- **MTA (Mail Transfer Agent / SMTP Server)** – server odosielajúci e-maily.
- **SMTP** – protokol pre odosielanie (port 25/587).
- **IMAP** – prístup k schránke na serveri (port 143/993).
- **POP3** – stiahnutie schránky lokálne (port 110/995).
- **MX záznam** – DNS záznam s adresou mail servera.

**Postup odoslania e-mailu:**
1. Používateľ A napíše e-mail v MUA.
2. MUA → SMTP → MTA odosielateľa (Gmail SMTP).
3. MTA vyhľadá MX záznam pre doménu príjemcu (`gmail.com → smtp.google.com`).
4. SMTP → MTA príjemcu.
5. Príjemca vyzdvihne e-mail cez IMAP/POP3.

**Zabezpečenie e-mailu:**
- **TLS** pre prenos (STARTTLS, SMTPS).
- **S/MIME / PGP** pre šifrovanie a podpis obsahu.
- **SPF** – DNS záznam, ktorý definuje, ktoré servery môžu odosielať za doménu.
- **DKIM** – server podpisuje e-mail privátnym kľúčom; príjemca overuje verejným cez DNS.
- **DMARC** – politika pre SPF a DKIM, hlásenia.

### DRM (Digital Rights Management)
**Čo to je:** Systémy a procesy, ktoré chránia digitálny obsah pred neoprávneným kopírovaním a používaním.
**Ako funguje:**
1. **Šifrovanie obsahu** – obsah (film, hudba) je zašifrovaný.
2. **Autentifikácia používateľa** – overenie licencie (cloud, hardvér ID).
3. **Riadenie prístupu** – počet prehratí, viazanosť na zariadenia.
4. **Ochrana proti kopírovaniu** – blokovanie screenshotov, vodoznaky.
5. **Monitoring** – sledovanie použitia.

**Príklady:** Netflix, Spotify, Apple TV, Steam, Kindle, Adobe Cloud.

**Kritériá DRM systému:**
- Trvalá ochrana obsahu.
- Podpora rôznych typov médií (hudba, film, knihy, hry).
- Podpora rôznych zariadení.
- Podpora rôznych distribučných médií.

### Duševné vlastníctvo

#### Patent
**Čo to je:** Právna ochrana technického vynálezu (proces, stroj, zloženie).
**Platnosť:** 20 rokov.
**Porušenie:** neoprávnená výroba, použitie, predaj.
**Typy:** úžitkový (proces, stroj), dizajnový (vzhľad), rastlinný (nové odrody).

#### Copyright (Autorské právo)
**Čo to je:** Ochrana originálnych diel – kniha, hudba, softvér, film.
**Chráni:** vyjadrenie myšlienky, nie myšlienku samotnú.
**Platnosť:** život autora + ~70 rokov.
**Práva vlastníka:** reprodukcia, modifikácia, distribúcia, verejná prezentácia.

#### Trademark (Ochranná známka)
**Čo to je:** Slovo, meno, symbol, logo, ktoré identifikuje zdroj tovaru.
**Platnosť:** kým sa používa a obnovuje.
**Porušenie:** neoprávnené použitie alebo imitácia.
**Servicemark** – pre služby.

**Príklad rozdielu:** Vymyslíme nový typ vysávača.
- **Patent** – chráni samotný vynález (mechanizmus).
- **Trademark** – chráni obchodný názov vysávača (značka).
- **Copyright** – chráni reklamu, manuál, dizajn obalu.

---

## 4.10. Forenzná analýza IKT

### Forenzná analýza – definícia
**Čo to je:** Aplikácia vedy na identifikáciu, získanie, skúmanie a analýzu digitálnych dát, pri zachovaní **integrity** a **chronologickej dokumentácie (chain of custody)**.
**Cieľ:** zrekonštruovať udalosť na základe digitálnych dôkazov tak, aby boli použiteľné v právnom konaní.

### Využitie
- Vyšetrovanie kybernetických zločinov.
- Troubleshooting incidentov (DFIR – Digital Forensics & Incident Response).
- Obnova zmazaných dát.
- Monitoring a audit.
- Súdne dôkazy.

### Účastníci procesu
- **Orgány činné v trestnom konaní** – polícia, kybernetická bezpečnosť.
- **IT profesionáli** – správcovia systémov, ktorí poznajú prostredie.
- **Incident handlers (CSIRT/CERT)** – tímy špecializované na manažment incidentov.
- **Forenzní analytici** – špecializovaní expertí (často certifikovaní – GCFA, EnCE).

### Fázy forenzného procesu

#### 1. Collection (Zber)
**Čo to je:** Identifikácia, označenie, zaznamenanie a zber dát relevantných pre vyšetrovanie.
**Ako funguje:**
- **Zachovanie integrity:** hashe (SHA-256) pred a po kopírovaní; **write blockery** zabránia zápisu na originál.
- **Master + working copy** – analytik pracuje vždy s kópiou.
- **Logická záloha** (súbory) vs. **bitová kópia disku (forensic image)** vrátane slack space a voľného miesta.
- **Časové pečiatky súborov (MAC times):** modification, access, creation.

#### 2. Examination (Skúmanie)
**Čo to je:** Posúdenie a extrakcia relevantných informácií zo zozbieraných dát.
**Ako funguje:** Z veľkého množstva dát vyextrahovať podstatné. Použitie nástrojov:
- **EnCase, FTK, Autopsy** – analýza diskov.
- **Volatility** – analýza RAM.
- **Wireshark, NetworkMiner** – analýza sieťovej premávky.
- Identifikácia známych súborov (NSRL hash databáza), hľadanie reťazcov, metadata.

#### 3. Analysis (Analýza)
**Čo to je:** Štúdium dát na vyvodenie záverov.
**Ako funguje:** Z filtrovaných dát zostavíme **časovú os udalostí**. Korelujeme:
- Logy OS, sieťovú premávku, aplikačné dáta.
- Identifikujeme útočníka (IP, účty, modus operandi).

#### 4. Reporting
**Čo to je:** Tvorba reportu zrozumiteľného pre technické aj netechnické publikum.
**Obsahuje:** vysvetlenie metód, výsledky, dôkazy, alternatívne vysvetlenia, odporúčania.
**Použitie:** dôkaz na súde, podklad pre incident response.

### Typy získavaných dát

#### Neprchavé dáta
**Čo to sú:** Dáta, ktoré pretrvávajú aj po vypnutí.
**Príklady:** konfiguračné súbory, logy, dokumenty, swap, hibernačné súbory (`hiberfil.sys`), dump súbory.

#### Prchavé dáta
**Čo to sú:** Dáta, ktoré sa po vypnutí stratia. Treba ich zachytiť ako prvé!
**Príklady:** RAM, bežiace procesy, otvorené súbory, sieťové pripojenia, login sessions.
**Order of volatility** – princíp, podľa ktorého zachytávame najprv najprchavejšie dáta.

#### Slack space
**Čo to je:** Nevyužitý priestor medzi koncom súboru a koncom alokačného bloku.
**Význam:** môže obsahovať zvyšky starších súborov – potenciálny zdroj dôkazov.

#### Voľné miesto (unallocated space)
**Čo to je:** Časti disku označené ako neobsadené, ale stále môžu obsahovať zmazané dáta (kým ich nezapíše nový súbor).

### Zdroje dát
- **IDS** – záznamy o detekcii.
- **SIEM** – centralizovaný zber bezpečnostných udalostí.
- **NFAT** – Network Forensic Analysis Tools.
- **Firewally, routery, proxy, VPN servery** – záznamy o pripojeniach.
- **DHCP servery** – mapovanie IP ↔ MAC v čase.
- **Packet sniffery, network monitoring.**

### Forenzná analýza aplikácií

#### E-mail
- **Message-ID** – jedinečný identifikátor.
- **Hlavičky** – Received, From, Reply-To, Return-Path.
- **Smerovacie informácie** – cesta cez MTA s časovými pečiatkami.
- **Typ klienta** – User-Agent.

#### Web
- Cache, cookies, history, downloads.
- Záznamy o navštívených stránkach.

#### Interaktívna komunikácia
- Chat archívy (Skype, Slack, Teams).
- Audio/video logy.

#### File sharing
- Torrent klienti, P2P logy, cloud klienti (Dropbox, OneDrive).

### Princípy forenznej analýzy
- **Chain of custody (reťaz dôkazov)** – nepretržitá dokumentácia, kto, kedy a s čím manipuloval.
- **Nepoškodenie originálu** – pracujeme s kópiami.
- **Reprodukovateľnosť** – iný analytik musí dospieť k rovnakému záveru.
- **Zákonný rámec** – súdne povolenia, ochrana osobných údajov (GDPR).

### Locardov princíp výmeny
**Čo to je:** Klasický forenzný princíp ("každý kontakt zanecháva stopu"), aplikovateľný aj digitálne.
**Význam:** Útočník vždy zanechá nejakú stopu – logy, časové pečiatky, sieťovú aktivitu, artefakty v RAM. Úlohou analytika je tieto stopy nájsť.

### Live vs. Dead forensics

#### Live forensics
**Čo to je:** Analýza bežiaceho systému.
**Výhoda:** zachytíme **prchavé dáta** – RAM, bežiace procesy, sieťové pripojenia, šifrovacie kľúče v pamäti.
**Riziko:** každá akcia mení stav systému – kompromituje pôvodný dôkaz.

#### Dead forensics (post-mortem)
**Čo to je:** Analýza po vypnutí systému – bitová kópia disku.
**Výhoda:** dôkaz je nemenný, reprodukovateľný.
**Nevýhoda:** stratíme prchavé dáta a šifrovacie kľúče (ak je disk šifrovaný a kľúč nezachytíme, dáta sú nedostupné).

### Anti-forensics
**Čo to je:** Techniky, ktoré útočník používa na sťaženie alebo znemožnenie forenznej analýzy.
**Príklady:**
- **Wiping** – bezpečné mazanie súborov (prepisovanie náhodnými dátami).
- **Šifrovanie** dát a komunikácie.
- **Obfuskácia kódu, balenie** (packing) malware.
- **Manipulácia časových pečiatok** (timestomping).
- **Steganografia** – skrytie informácií v iných súboroch (obrázky).
- **Vymazávanie logov, history**, manipulácia s `wtmp`/`utmp`.

### Memory forensics
**Čo to je:** Analýza RAM dumpu.
**Čo sa dá nájsť:** bežiace procesy, otvorené sieťové pripojenia, načítané DLL, šifrovacie kľúče, dešifrované verzie malvéru, history shell príkazov.
**Nástroje:** Volatility, Rekall.

### Cloud forensics – výzvy
- **Lokácia dát** je neznáma alebo medzinárodná → jurisdikčné problémy.
- **Multi-tenancy** – dáta zdieľané s inými zákazníkmi.
- **Závislosť na poskytovateľovi** – chýba priamy prístup k hardvéru.
- **Krátka životnosť** logov u poskytovateľa.

### Mobile forensics
**Špecifiká:** šifrované úložisko (iOS Secure Enclave), uzamknuté bootloadery, cloudová synchronizácia (iCloud, Google), aplikačné dáta v sandboxe.
**Nástroje:** Cellebrite, GrayKey, MOBILedit.

### Ako podporiť forenznú analýzu v životnom cykle IS?
- **Pravidelné zálohy** systémov.
- **Centralizované logovanie + audit** na pracovných staniciach, serveroch, sieťových zariadeniach.
- **Konfigurácia aplikácií na logovanie** všetkých autentifikačných pokusov.
- **Presmerovanie auditov na bezpečné servery** (SIEM).
- **Zabezpečenie integrity logov** (write-once storage, hashe).

---

## Príklady riešení (typické otázky)

### Identifikácia požiadaviek na slovensko.sk
**Problém:** overiť, že žiadosť patrí konkrétnemu občanovi a je autentická.
**Riešenie:**
1. **Autentifikácia** cez eID (čipová karta) alebo mobilný kľúč.
2. **Digitálny podpis žiadosti** – overuje pravosť a integritu.
3. **Spätná väzba** – úrad pošle potvrdenie s vlastným podpisom.
4. **HTTPS** pre prenos, **audit** všetkých prístupov.

### Zabezpečenie záloh banky (Kajmany)
**Problém:** zálohy na verejne dostupnom serveri.
**Riešenie:**
1. **Šifrovanie záloh** (AES-256), kľúče v **KMS**.
2. **Princíp minimálnych práv** pre prístup k zálohám.
3. **Izolovaná sieť** pre zálohovaciu infraštruktúru, prístup len cez **VPN**.
4. **Immutable backups** – nemenné po určitý čas (ochrana pred ransomware).
5. **Audit a monitoring** prístupov, alerty.

### Použitie BLP na elimináciu škodlivého kódu
**Scenár:** antivírusový skener beží na úrovni **Top Secret** a kontroluje súbory na nižších úrovniach (Public, Confidential).
- Skener má **clearance Top Secret**, vďaka čomu môže čítať nižšie (No Read Up neplatí pre čítanie nadol).
- Ak nájde malware, nemôže ho modifikovať na nižšej úrovni (No Write Down) → presunie ho do karantény na svojej úrovni a upozorní.

### Modelovanie STRIDE pre login a citlivé údaje
**Scenár:** Používateľ zadá login a heslo, systém zobrazí citlivé údaje.
**Hrozby a obrany:**
- **Spoofing** – ukradnuté heslo → **MFA**, **hashovanie hesiel**.
- **Tampering** – modifikácia dát počas prenosu → **TLS**.
- **Repudiation** – popretie akcie → **audit logy**.
- **Information Disclosure** – únik citlivých údajov → **šifrovanie na disku, ACL**.
- **DoS** – zneprístupnenie systému → **rate limiting, redundancia**.
- **Elevation of Privilege** – získanie admin práv cez chybu → **princíp minimálnych práv**.

**Ochrany:**
1. Overenie prihlasovacích údajov s hashovaním + salt.
2. Obmedzenie počtu pokusov (account lockout).
3. Šifrovanie citlivých údajov na disku (AES-256).
4. Protokolovanie prístupu k citlivým údajom.

---

## Kľúčové pojmy na opakovanie
- CIA triáda, STRIDE, X.800, hrozba/zraniteľnosť/riziko
- Princípy bezpečného návrhu: least privilege, defense in depth, fail-safe defaults, Kerckhoffs
- Hash, salt, MAC, HMAC, digitálny podpis, certifikát, CA, PKI
- Symetrické (AES, DES) vs. asymetrické (RSA, ECC) šifrovanie, Diffie-Hellman, PFS
- Módy blokových šifier: ECB, CBC, CTR, GCM; IV, nonce
- Autentifikácia (heslo, token, biometria, MFA), autorizácia, SSO, OAuth, SAML, Kerberos, FIDO2
- DAC, MAC, RBAC, ABAC, ACL, matica prístupov, capability list, referenčný monitor
- BLP, BIBA, Clark-Wilson, Chinese Wall, TOCTOU
- Vírus, červ, trójsky kôň, ransomware, rootkit, backdoor, spyware, botnet, APT, zero-day, logická bomba
- Buffer overflow, shellcode, ASLR, DEP, stack canaries, fuzzing, sandbox, race condition
- XSS (Stored/Reflected/DOM), SQL/NoSQL injection, CSRF, clickjacking, SSRF, XXE, IDOR, path traversal
- BIOS/UEFI, Secure Boot, TPM, TCB, privilege escalation, FDE (BitLocker, LUKS)
- Virtualizácia, virtuálna pamäť, page fault, memory protection
- Inferencia, ACID, prepared statements, šifrovanie DB, data masking, tokenizácia, cloud security
- TCP/IP, OSI, MAC adresa, ARP/DHCP/IP spoofing, MAC filtering, NAT
- SYN flood, SYN cookies, Ping of Death, Smurf attack, DoS/DDoS
- Firewall (stateless, stateful, application, WAF), IDS (HIDS, NIDS, signature, anomaly), IPS, honeypot
- VPN (remote access, site-to-site), IPSec (transport, tunnel), OpenVPN, WireGuard
- DMZ, network segmentation, IEEE 802.1X, WPA/WPA2/WPA3, RADIUS
- DNS hierarchia, DNS cache poisoning, DNSSEC, HTTPS, TLS handshake, SSH
- OWASP Top 10, HSTS, CSP, X-Frame-Options, Same-Origin Policy, CORS
- Phishing, URL obfuskácia, Unicode útoky, mobilný kód, cookies (HttpOnly, Secure, SameSite)
- E-mail security: SPF, DKIM, DMARC, S/MIME, PGP
- DRM, patent, copyright, trademark, servicemark
- Forenzné fázy: Collection → Examination → Analysis → Reporting
- Chain of custody, Locardov princíp, prchavé vs. neprchavé dáta, slack space, anti-forensics, live vs. dead forensics
