---
layout: post
title: "AMR ar AMI: kaip pasirinkti išmaniųjų skaitiklių nuskaitymą"
description: "Kuo skiriasi važiuojant nuskaitoma sistema (AMR) nuo nuolatinio AMI tinklo, ką tai reiškia nuotėkiams ir kaip LoRaWAN sujungia skaitiklius."
date: 2026-11-29 09:00:00 +0200
slug: amr-ar-ami-ismanieji-skaitikliai
lang: lt
image: /assets/img/posts/amr-ami-smart-metering.webp
image_alt: "Vandens skaitiklių nuskaitymas ir išmaniosios apskaitos tinklas"
image_source: https://tektelic.com/expertise/amr-or-ami-which-to-choose-for-smart-metering/
translations:
  lt: https://blog.tektelic.lt/amr-ar-ami-ismanieji-skaitikliai/
  lv: https://blog.tektelic.lv/amr-vai-ami-vieda-skaititaju-nolasissana/
  et: https://tektelic.ee/blogi/amr-voi-ami-nutikas-arvestus/
  fi: https://tektelic.fi/blogi/amr-vai-ami-alykas-mittarointi/
---

Kiekvienai vandens, dujų, elektros ar šilumos tiekimo įmonei reikia patikimų suvartojimo duomenų sąskaitoms, paklausai, nukrypimams ir tinklo planavimui. Kai skaitikliai išsibarstę po pastatus, požemines šulinius ir atokius taškus, kyla klausimas, kaip tuos duomenis surinkti. Dvi paplitusios architektūros yra automatizuotas skaitiklių nuskaitymas (AMR) ir pažangioji apskaitos infrastruktūra (AMI). Abi sumažina poreikį kiekviename taške skaityti rodmenį akimi. Pagrindinis skirtumas yra kelias, kuriuo duomenys pasiekia įmonę.

## AMR: automatizuojamas nuskaitymas, bet ne maršrutas

AMR paprastai yra vienkryptė ryšio sistema. Prie kiekvieno skaitiklio prijungiamas radijo modulis. Darbuotojas važiuoja arba eina aptarnaujama zona su mobiliuoju imtuvu, ir kai šis patenka į aprėptį, surenkamas skaitiklio identifikatorius, sukauptas suvartojimas, būsena ir ribota avarinė informacija. Duomenys pirmiausia lieka rankiniame įrenginyje arba transporto priemonėje ir vėliau perkeliami į atsiskaitymų platformą. Kai kurios sistemos duomenis persiunčia jau kelyje, kitos — tik pasibaigus maršrutui.

Palyginti su visiškai rankiniu nuskaitymu, AMR gerina efektyvumą ir saugą: nebereikia įeiti į kiekvieną valdą ir žiūrėti į kiekvieną ciferblatą. Tačiau transporto priemonei ar pėsčiajam vis tiek reikia įveikti kelią. Tai yra AMR riba: nuskaitymas automatizuotas, o maršrutas lieka.

AMR gali tikti, jei įmonė nedidelė, skaitiklių tankis mažas, rodmenų reikia tik kartą per mėnesį, esamus skaitiklius galima papildyti moduliu arba kapitalas fiksuotam tinklui šiuo metu ribotas. Jį galima naudoti ir kaip tarpinį žingsnį link AMI. Tačiau darbo ir transporto sąnaudos kartojasi. Praleista transliacija gali reikalauti naujos išvykos, o oras ar prieigos apribojimai gali nutraukti rinkimą. Reti duomenys riboja ir tai, ką galima pamatyti: nuotėkis, prasidėjęs tuoj po mėnesio rodmens, gali tęstis savaites, kol pasirodys kitoje sąskaitoje. Su pertrūkiais vykstantis nuotėkis, neįprastas naktinis suvartojimas, atvirkštinė tėkmė ar staigūs pokyčiai lieka sunkiai pastebimi.

## AMI: nuolat prijungtas apskaitos tinklas

AMI naudoja fiksuotą ryšio tinklą. Išmanieji skaitikliai duomenis siunčia patys į šliuzus ar kolektorius, o šie juos perduoda mobiliuoju, Ethernet, šviesolaidiniu ar kitu atvilkties ryšiu į tinklo serverį ir programas. Tipinėje sistemoje yra patys skaitikliai ar sąsajos, radijo moduliai, fiksuoti šliuzai, atvilktis, tinklo valdymo programinė įranga, skaitiklių duomenų sistema ir atsiskaitymo ar analizės programos.

Baterijomis maitinamiems vandens ir dujų skaitikliams radijas neturi būti įjungtas nuolat. Skaitiklis gali dažnai matuoti, saugoti rodmenis ir nustatytais intervalais siųsti kompaktiškus pranešimus. Pavyzdžiui, vandens skaitiklis gali pranešti keturis kartus per dieną, o ne kartą per mėnesį. Taip suvartojimo duomenys iš periodinio sąskaitos įvesties tampa operatyvia informacija.

## Kaip čia veikia LoRaWAN

Išmaniąją apskaitą galima kurti su LoRaWAN: skaitikliai ir jutikliai renka suvartojimą ir, jei reikia, drėgmę ar įrangos būseną. Įrenginiai siunčia nedidelius radijo pranešimus dideliu atstumu ir mažomis energijos sąnaudomis. TEKTELIC šliuzai, pavyzdžiui, [KONA Macro](https://tektelic.lt/produktai/kona-macro) lauko tinklams ir [KONA Micro](https://tektelic.lt/produktai/kona-micro) patalpų aprėpčiai, šiuos pranešimus priima ir saugiai perduoda tinklo serveriui. Tą pačią transliaciją gali priimti keli šliuzai, ir tai gerina aprėptį bei patikimumą. Tinklo serveris duomenis perduoda atsiskaitymo, analizės ar klientų programoms. Lauko objektuose tinka ir [KONA Enterprise](https://tektelic.lt/produktai/kona-enterprise). Plačiau apie [privatų LoRaWAN tinklą](https://tektelic.lt/sprendimai/privatus-lorawan-tinklas).

Suvartojimo duomenys gali rodyti galimą nuotėkį, tačiau tai yra išvada, o ne įrodymas. [COMFORT v2](https://tektelic.lt/produktai/comfort) padeda pridėti tiesioginį požymį: impulso įėjimas gali nuskaityti suderinamą vandens skaitiklį, o nuotėkio virvės ar zondai gali būti dedami prie vamzdžių, talpyklų ar siurblių. Nustačius netinkamą drėgmę, sistema gali sukurti įspėjimą; jei įrengtas automatinis uždarymas, reakcija gali eiti toliau nei pranešimas. Tai dera su [vandens nuotėkio aptikimu](https://tektelic.lt/sprendimai/vandens-nuotekio-aptikimas) pastatuose.

## Ką AMI duoda be sąskaitos — ir kada pakanka AMR

Gerai sutvarkytas AMI tinklas leidžia gauti kelis atnaujinimus per dieną, pastebėti nenutrūkstamą tėkmę, nuotėkius ir drėgmės aliarmus, atvirkštinę tėkmę ar kišimąsi, nuskaitinėti įsikraustančius ir išsikraustančius be išvykos ir palaikyti klientų portalus. Svarbu, kad tas pats šliuzų tinklas vėliau gali nešti ir dujų skaitiklius, slėgio bei tėkmės jutiklius, vandens kokybės matavimus ar pastatų aplinkos stebėseną. Infrastruktūra tampa bendra platforma, o ne vienos paskirties nuskaitymo sistema.

Trumpai: AMR renka duomenis maršrutu, paprastai kartą per mėnesį, ir transportas lieka reikalingas; AMI naudoja nuolatinius šliuzus ir gali teikti duomenis kelis kartus per dieną, paprastai be kasdienių išvykų. AMR pradinis tinklo įnašas yra mažesnis, bet darbo sąnaudos lieka aukštesnės; AMI reikalauja didesnio pradinio įnašo, bet leidžia lengviau pridėti naujus įrenginius jau esamam tinklui. Nuotėkiai AMI atveju potencialiai tampa matomi per valandas, o ne per savaites. Tai šaltinyje aprašyti veikimo principai, o ne projekto sąnaudų skaičiavimas.

TEKTELIC produktus Lietuvoje tiekia 0g Baltics UAB. Jei vertinate perėjimą nuo važiavimo nuskaitant prie fiksuoto tinklo, padėsime parinkti šliuzus ir jutiklius jūsų teritorijai.

Šaltinis ir nuotrauka: [TEKTELIC](https://tektelic.com/expertise/amr-or-ami-which-to-choose-for-smart-metering/)
