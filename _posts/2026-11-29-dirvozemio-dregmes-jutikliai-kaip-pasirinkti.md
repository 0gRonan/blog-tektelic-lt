---
layout: post
title: "Kaip pasirinkti dirvožemio drėgmės jutiklį"
description: "Kuo skiriasi tūrinis vandens kiekis ir dirvožemio vandens įtempis, kokiame gylyje montuoti jutiklį ir kaip LoRaWAN perduoda duomenis iš lauko."
date: 2026-11-29 09:00:00 +0200
slug: dirvozemio-dregmes-jutikliai-kaip-pasirinkti
lang: lt
image: /assets/img/posts/soil-moisture-sensors.webp
image_alt: "Dirvožemio drėgmės jutiklis šaknų zonoje, skirtas laistymo sprendimams"
image_source: https://tektelic.com/expertise/soil-moisture-sensors/
translations:
  lt: https://blog.tektelic.lt/dirvozemio-dregmes-jutikliai-kaip-pasirinkti/
  lv: https://blog.tektelic.lv/augsnes-mitruma-sensori-ka-izveleties/
  et: https://tektelic.ee/blogi/mullaniiskuse-andurid-kuidas-valida/
  fi: https://tektelic.fi/blogi/maankosteusanturit-kuinka-valita/
---
Laistymas pagal kalendorių ar pagal paviršiaus išvaizdą dažnai palieka svarbius klausimus be atsakymo: ar vanduo pasiekė gilesnes šaknis, ar jis jau nutekėjo pro šaknų zoną, ir ar augalai dar gali paimti tą vandenį, kuris dirvožemyje liko. Dirvožemio drėgmės jutiklis šiuos spėjimus pakeičia skaičiumi iš pačios šaknų zonos, jei tik parenkamas tinkamas matavimas, gylis ir duomenų perdavimo būdas.

## Du skirtingi dydžiai: kiek vandens ir kaip stipriai jis laikomas

Kiekvienas tokios paskirties jutiklis matuoja vieną iš dviejų dalykų. Tūrinis vandens kiekis (angl. volumetric water content, VWC) parodo, kokią dirvožemio tūrio dalį užima vanduo, ir paprastai pateikiamas procentais. Tai pasako, kiek vandens yra, bet nepasako, ar augalas jį gali paimti: tas pats VWC smėlyje ir molyje augalui reiškia visai kitą padėtį, nes molis vandenį laiko gerokai tvirčiau.

Dirvožemio vandens įtempis (angl. soil water tension arba soil matric potential) matuoja jėgą, kurią šaknys turi įdėti, kad vandenį ištrauktų. Vienetai yra kilopaskaliai (kPa) arba centibarai — jie skaitine verte sutampa. Sotame dirvožemyje įtempis artimas 0 kPa ir kyla dirvožemiui džiūstant. Kadangi šis dydis aprašo tai, ką jaučia pats augalas, tas pats įtempio intervalas daugelyje dirvožemių tipų reiškia panašią situaciją ir todėl laistymo laikui parinkti tinka tiesiogiau nei procentai.

## Kokios technologijos naudojamos lauke

Komercinėje praktikoje dažniausiai lieka du keliai. Talpiniai (FDR) ir laiko srities reflektometrijos (TDR) jutikliai teikia VWC: pirmi yra greiti nuolatiniam registravimui, bet jautrūs kontaktui, druskingumui ir kalibravimui; TDR paprastai tikslesnė, tačiau brangesnė. Tenzometrai skaito įtempį tiesiogiai ir nereikalauja kalibravimo, bet veikia tik drėgnesniame intervale ir reikalauja priežiūros. Granulinių matricų jutikliai (pavyzdžiui, Watermark tipo) taip pat teikia įtempį: jie patvarūs, aprėpia platesnį intervalą ir reikalauja mažiau priežiūros, tačiau reaguoja lėčiau. Paprasti atvirų elektrodų varžiniai jutikliai tinka nebent trumpam mėgėjiškam naudojimui, nes elektrodai koroduoja ir rodmenys dreifuoja. Rankinis matuoklis praverčia vienam taškui patikrinti, bet neparodo tendencijų ar to, kas įvyko giliau po vakarykščio laistymo.

## Kaip pasirinkti: klausimas, dirvožemis ir gylis

Tinkamiausias jutiklis yra tas, kuris atsako į jūsų laistymo klausimą jūsų dirvožemyje ir tuose gyliuose, kuriais naudojasi pasėlis, be to, kad kas savaitę reikėtų eiti per lauką rodmenų. Jei reikia žinoti, kada laistyti ir ar vanduo pasiekė šaknų zonos dugną, matuokite įtempį daugiau nei viename gylyje. Jei pakanka kasdien patikrinti, ar paviršinis sluoksnis (pavyzdžiui, veja) lieka intervale, užtenka vandens kiekio prie paviršiaus.

Skirtingos tekstūros plotams reikia atskirų matavimo vietų. Giliasaknėms kultūroms — vynuogynams, vaismedžiams — zondai turi siekti giliau nei sekliašaknėms daržovėms. Du ar daugiau gylių parodo, kaip vanduo juda per šaknų zoną. Papildomi parametrai — dirvožemio ir oro temperatūra, santykinė drėgmė, apšvieta — padeda suprasti, kodėl vienas plotas džiūsta greičiau. Lauke ieškokite IP67 korpuso ir kelerių metų baterijos veikimo; vertinkite visą sistemą, ne tik zondo kainą.

TEKTELIC šiems kriterijams pritaikė du LoRaWAN jutiklius. [KIWI](https://tektelic.lt/produktai/kiwi) matuoja dirvožemio vandens įtempį ir dirvožemio temperatūrą dviejuose gyliuose, taip pat oro temperatūrą, santykinę drėgmę ir apšvietą; jis skirtas vynuogynams, sodams, daržovėms ir šiltnamiams. CLOVER montuojamas prie paviršiaus: integruotos šakutės įbedamos į gruntą ir matuoja drėgmės kiekį bei temperatūrą vejai ir golfo aikštynams.

## Kaip skaityti rodmenis ir spręsti, kada laistyti

Vienos „tinkamos“ procentinės drėgmės nėra. VWC turi būti tarp konkretaus dirvožemio lauko talpos ir papildymo taško, o šios ribos smėlyje ir molyje skiriasi. Įtempio intervalai perkeliami lengviau. Pagal šaltinyje pateiktas orientacines ribas, lauko talpa būna apie 10 kPa lengvuose dirvožemiuose ir apie 33 kPa sunkiuose; daugelio pasėlių daugelyje dirvožemių laistymas pradedamas apie 20–40 kPa. Nuolatinis vytimo taškas — apie 1 500 kPa — jau yra už lauko jutiklių intervalo. Tai pradiniai orientyrai: juos reikia patvirtinti žiūrint į pasėlį sezono metu.

Dviejų gylių palyginimas parodo, kur nuėjo vanduo. Laistymą pradėkite, kai pagrindinės šaknų zonos įtempis pasiekia jūsų pasėliui ir dirvožemiui nustatytą slenkstį. Laistymo trukmę diktuoja gilesnis zondas: kai jis sureaguoja, vanduo pasiekė šaknų zonos dugną; jei per vėlesnius laistymus jis vis šlampa, trukmę trumpinkite.

Duomenys naudingi tik tada, kai pasiekia tą, kas priima sprendimą. Kai jutikliai išsibarstę po daugelį sklypų, komerciniuose diegimuose dažnai naudojami belaidžiai LoRaWAN jutikliai ir [KONA serijos šliuzai](https://tektelic.lt/produktai/kona-macro). Tas pats tinklas po derliaus nuėmimo gali pratęsti stebėseną į šaltąją grandinę: [TUNDRA](https://tektelic.lt/produktai/tundra) seka temperatūrą ir santykinę drėgmę šaldymo patalpose bei transporte ir saugo apie 3 000 rodmenų ryšio pertraukoms. Plačiau apie [dirvožemio stebėseną](https://tektelic.lt/sprendimai/dirvozemio-stebesena) rasite sprendimų puslapyje.

TEKTELIC produktus Lietuvoje tiekia 0g Baltics UAB. Jei planuojate jutiklių tinklą laukuose, padėsime parinkti matavimą, gylius ir šliuzus.

Šaltinis ir nuotrauka: [TEKTELIC](https://tektelic.com/expertise/soil-moisture-sensors/)
