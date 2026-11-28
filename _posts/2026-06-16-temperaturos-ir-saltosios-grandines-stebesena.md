---
layout: post
title: "Temperatūros ir šaldymo grandinės stebėjimas"
description: "Kaip su LoRaWAN temperatūros jutikliais ir išorinėmis zondomis nuolat stebėti šaldytuvus, šaldiklius ir šaldymo grandinę."
date: 2026-06-16 09:00:00 +0000
slug: temperaturos-ir-saltosios-grandines-stebesena
lang: lt
image: /assets/img/posts/temperaturos-ir-saltosios-grandines-stebesena.jpg
image_alt: "Šaldymo sandėlio koridorius su metalinėmis sienomis"
---

Maisto ir vaistų saugumas tiesiogiai priklauso nuo nuolatinės temperatūros kontrolės. Rankinis matavimas yra darbo reikalaujantis ir nevisiškas, o temperatūros svyravimai gali likti nepastebėti. Bevielis stebėjimas užtikrina kontrolę 24/7.

## Kodėl reikalingas stebėjimas
Šaldymo grandinėje net trumpalaikis temperatūros nukrypimas gali paveikti produkto kokybę ir saugumą. Automatinis stebėjimas kaupia matavimų istoriją, kuri gali būti naudojama atitikties (pvz., HACCP) reikalavimams, ir laiku įspėja apie nukrypimus.

## TUNDRA šaldymo grandinei
TEKTELIC TUNDRA skirta žemos temperatūros aplinkoms — ji veikia nuo -40°C iki 70°C su IP67 apsauga. Šaldytuvuose ir šaldikliuose naudojama išorinė termistoriaus zonda, kurios matavimo diapazonas yra iki -40°C…105°C su tikslumu apie ±2°C. Tai leidžia tiksliai matuoti ten, kur pati įranga negali būti.

## Kaip tai įgyvendinti
Jutikliai reguliariai matuoja temperatūrą ir per LoRaWAN tinklą siunčia duomenis per KONA vartus į platformą. Ten konfigūruojami slenksčiai, įspėjimai ir ataskaitos. Išorinė zonda parenkama atsižvelgiant į stebimą aplinką (šaldytuvas, šaldiklis, sandėlis).

## Į ką atkreipti dėmesį
Tiksliam žemos temperatūros matavimui reikalinga tinkama išorinė zonda, taip pat LoRaWAN vartai ir tinklo serveris. Kartu tai sudaro šaldymo grandinės stebėjimo sprendimą, kuris sumažina rankinio darbo ir žmogiškųjų klaidų riziką.

## Šaltiniai
[TUNDRA specifikacija](https://tektelic.com/wp-content/uploads/TEKTELIC-TUNDRA-Spec-Sheet_May-26.pdf)
[TUNDRA šaldymo grandinės išorinė zonda](https://tektelic.com/wp-content/uploads/TUNDRA-Cold-Chain-Monitoring-External-Probe.pdf)

