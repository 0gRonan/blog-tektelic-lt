---
layout: post
title: "LoRaWAN šliuzo žaibosauga: integruota ar pridėta"
description: "Kodėl du lauko šliuzai gali būti abu „apsaugoti nuo žaibo“, bet audroje elgtis skirtingai, ir ko klausti prieš perkant."
date: 2026-11-29 09:00:00 +0200
slug: lorawan-sliuzu-zaibosauga
lang: lt
image: /assets/img/posts/lorawan-gateway-lightning-protection.webp
image_alt: "Lauko LoRaWAN šliuzas ant stogo, kur žaibosauga yra svarbi"
image_source: https://tektelic.com/expertise/lorawan-gateway-lightning-and-esd-protection-built-in-vs-external/
translations:
  lt: https://blog.tektelic.lt/lorawan-sliuzu-zaibosauga/
  lv: https://blog.tektelic.lv/lorawan-vartejas-zibensaizsardziba/
  et: https://tektelic.ee/blogi/valispaigalduse-lorawan-luusi-piksekaitse/
  fi: https://tektelic.fi/blogi/lorawan-yhdyskaytavan-ukkossuojaus/
---

Dviejų lauko LoRaWAN šliuzų duomenų lapuose gali būti ta pati žyma — „apsaugotas nuo žaibo“ —, tačiau per stiprią audrą jie elgiasi labai skirtingai. Vienas toliau veikia, kitas gali sustoti ir reikalauti remonto. Skirtumas yra ne tiek šūkyje, kiek tame, kaip apsauga suprojektuota ir kiek atskirų įžeminimų montuotojas turi padaryti objekte.

## Kodėl žaibas, ESD ir viršįtampis ant stogo yra įprasta darbo aplinka

Įrangai, sumontuotai ant stogo ar stiebo, žaibas, elektrostatinė iškrova ir triukšmas iš maitinimo bei duomenų linijų nėra išimtis, o įprasta apkrova. Atvirose ir aukštose vietose antenos ypač pažeidžiamos. Šliuzo antena aukščiausiame objekto taške tampa vienu patraukliausių kelių į žemę.

Įrangos nebūtina pataikyti tiesioginiu smūgiu. Netoliese trenkęs žaibas gali kabeliuose ir laidininkuose sukelti didelius įtampius ir sroves. Apsaugos užduotis — duoti šiai energijai mažos varžos kelią į žemę, šalin nuo jautrios elektronikos. Tai veikia tik tada, jei tas kelias srovei iš tikrųjų lengvas — ir jei kiekviena išorinė sąsaja (antena, maitinimas, duomenų ryšys) siūlo tą patį kelią. Jei kuri nors sąsaja lieka neapsaugota, rizika pereina į silpniausią tašką.

Ta pati logika galioja pastato žaibosaugoje: jei žaibolaidis sujungtas su atskiru įžeminimu, o ne su pastato pagrindiniu įžeminimu, du įžeminimai smūgio akimirką gali būti skirtingo potencialo. Elektra bando tą skirtumą išlyginti ir šoka tarp jų — tai vadinama šoniniu blyksniu (side flash). Todėl taisyklės reikalauja vieno bendro atskaitos taško. Kai ta pati mintis sumažinama iki šliuzo masto — atskiri viršįtampio ribotuvai antenai, maitinimui ir duomenims, kiekvienas su savo įžeminimu — galioja tie patys fizikos dėsniai.

## Du būdai, kuriuos objektuose iš tikrųjų sutinkame

Pridėta apsauga reiškia, kad daugelyje šliuzų pačiame įrenginyje nėra žaibo ir ESD apsaugos. Duomenų lapas siūlo atskirai įsigyti viršįtampio ribotuvus antenai, maitinimui ir kartais duomenų linijai ir įžeminti juos vietoje. Tai dažnai pasirenkama dėl mažesnės bazinės kainos ar lankstumo. Mažos rizikos, priedangos ar patalpų montavimui to gali pakakti.

Integruota apsauga reiškia, kad kiekviena išorinė sąsaja apsaugota jau gamykloje ir visa apsauga sujungta su viena bendra metaline įžeminimo plokštuma įrenginio viduje. Operatoriaus klasės konstrukcijose ši plokštuma dažnai yra ta pati važiuoklė, kuri veikia ir kaip šilumos nuvediklis. Abu būdai leidžia duomenų lape rašyti „apsaugotas“, tačiau ilgalaikis elgesys lauke labai skiriasi.

Pridėtos apsaugos visos sąnaudos išryškėja objekte. Kiekvienai sąsajai reikia pritvirtinti, sujungti ir įžeminti atskirą įrenginį; kiekvienas papildomas ribotuvas paprastai reiškia ir naują kabelio įvadą korpuse, pro kurį metais gali skverbtis drėgmė. Rezultatas priklauso nuo montuotojo įgūdžių. Jei įžeminimai yra skirtingos įtampos, netoliese trenkęs žaibas gali sukurti įžeminimo kilpą: srovė apeina ribotuvus ir pasiekia elektroniką. Apsaugos blogėjimą (koroziją, atsipalaidavusią jungtį) vėliau sunku pastebėti — dažnai tik per kitą audrą.

Jei apsauga yra pradinės konstrukcijos dalis, dengiamos visos sąsajos, ne tik antenos jungtis; įžeminimas vienas, o ne keli; sistema gamykloje išbandyta kaip visuma; montavimas paprastesnis ir korpuse mažiau angų. Šaltinis nurodo, kad gamyklinis bandymas dažnai užtikrina apsaugą, gerokai viršijančią minimalų standartą, ir kad ryšių praktikoje gera įžeminimo varža laikoma žemesne nei 5 omai — tai lengviau patvirtinti gamykloje ant vienos važiuoklės nei su keliais atskirais objekto įžeminimais.

## Kada kuris būdas tinka — ir ko klausti

Pridėta apsauga gali būti protinga nedideliam, mažai atviram montavimui: patalpose ar po priedanga, mažo žaibų aktyvumo krašte, trumpo projekto trukmei arba kai patyrusi savo komanda kontroliuoja kiekvieną montavimą. Integruota apsauga yra tvirtesnis pasirinkimas, kai šliuzas tikrai atviras: ant stiebo ar stogo, žaibų pavojingoje zonoje, išsklaidytame tinkle, kurį montuoja trečiosios šalys, arba ten, kur objekto lankymas brangus.

Prieš pirkimą verta klausti konkrečiai, o ne bendros žymos „apsaugotas“: kurioms sąsajoms (radijas, maitinimas, duomenys) yra viršįtampio apsauga ir kokiu lygiu; kiek įžeminimų turi padaryti montuotojas; ar visos grandinės sujungtos į vieną bendrą, mažos varžos tašką; pagal kokį standartą lygis patvirtintas; ar bandytas visas surinktas šliuzas; ar korpuse atsiranda papildomų angų; kaip sužinoti, kada apsauga laikui bėgant pablogėjo. Paprašykite sujungimo schemos ir gamyklinių bandymų rezultatų visam įrenginiui, ne atskiroms dalims.

Jei šliuze yra integruota apsauga, daugelyje montavimų nereikia papildomai dėti atskirų ribotuvų; pastato ar stiebo lygio žaibosauga yra atskiras klausimas ir turi atitikti vietines taisykles.

Šiuos klausimus verta užduoti lyginant lauko šliuzus, pavyzdžiui, [KONA Macro](https://tektelic.lt/produktai/kona-macro), [KONA Enterprise](https://tektelic.lt/produktai/kona-enterprise) ar tankesniems tinklams [KONA Mega](https://tektelic.lt/produktai/kona-mega). Produkto lapo bendra apsaugos formuluotė nepakeičia atsakymų apie įžeminimų skaičių, bandymo standartą ir gamyklinį bandymą. Apžvalgą rasite ir [privataus LoRaWAN tinklo](https://tektelic.lt/sprendimai/privatus-lorawan-tinklas) puslapyje.

TEKTELIC produktus Lietuvoje tiekia 0g Baltics UAB.

Šaltinis ir nuotrauka: [TEKTELIC](https://tektelic.com/expertise/lorawan-gateway-lightning-and-esd-protection-built-in-vs-external/)
