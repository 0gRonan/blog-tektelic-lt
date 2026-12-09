---
layout: post
title: "Temperatūros stebėjimas be debesijos: sistema jūsų serveryje"
description: "Kodėl įmonės LoRaWAN temperatūros ir drėgmės stebėjimą laiko savo serveryje: architektūra, aliarmai ir diegimas be prenumeratos."
date: 2026-12-09 10:00:00 +0200
slug: temperaturos-stebejimas-be-debesijos
lang: lt
image: /assets/img/posts/temperature-monitoring-on-premise.webp
image_alt: "TEKTELIC KONA Micro šliuzas, TUNDRA ir COMFORT jutikliai"
translations:
  lt: https://blog.tektelic.lt/temperaturos-stebejimas-be-debesijos/
  lv: https://blog.tektelic.lv/temperaturas-monitorings-bez-makona/
  et: https://tektelic.ee/blogi/temperatuuri-seire-ilma-pilveta/
  fi: https://tektelic.fi/blogi/lampotilan-valvonta-ilman-pilvea/
---
Maisto, farmacijos ir logistikos įmonėms temperatūros stebėjimas nėra pasirinkimo klausimas. Kiekviena šaldymo kamera, šaldytuvas ir šaldiklis turi išlikti nustatytose ribose, o įrašai turi būti paruošti kitam auditui. Dauguma belaidžio stebėjimo pasiūlymų šiandien yra debesijos paslaugos su mėnesiniu mokesčiu. Jei IT skyrius nori, kad gamybos duomenys liktų vietiniame tinkle, yra kitas kelias: privatus LoRaWAN tinklas ir priežiūros platforma, įdiegta pačios įmonės serveryje.

## Kodėl stebėjimą laikyti savo serveryje

- **Duomenys lieka pas jus.** Matavimai, aliarmai ir istorija saugomi jūsų serveryje ir atidaromi naršyklėje vietiniame tinkle.
- **Be prenumeratos.** Platformai suteikiama vienkartinė licencija; nėra mėnesinio debesijos mokesčio už jutiklį ar naudotoją.
- **Atitinka griežtą IT politiką.** Jokių išorinių paskyrų, duomenys neišeina už įmonės ribų, o jūsų IT komanda valdo serverį ir jo atsargines kopijas.
- **Jokios priklausomybės nuo išorinės paslaugos.** Tinklo serveris ir platforma veikia vietoje, todėl duomenų įrašymas nepriklauso nuo trečiosios šalies debesijos.

## Kaip atrodo architektūra

**Jutikliai.** [TEKTELIC COMFORT](https://tektelic.lt/produktai/comfort) jutikliai matuoja vėsias ir vidutinės temperatūros patalpas. Pramoniniai [TEKTELIC TUNDRA](https://tektelic.lt/produktai/tundra) jutikliai (IP67) skirti šaldymo kameroms, šaldytuvams, šaldikliams ir konteineriams. Pagal nutylėjimą matuojama kas 30 minučių (nuotoliniu būdu galima nustatyti iki 5 minučių), o ribos viršijimas siunčiamas nedelsiant. TUNDRA saugo matavimus vietinėje atmintyje ir, nutrūkus ryšiui, juos persiunčia vėliau, todėl istorijoje nelieka spragų.

**Šliuzai.** [KONA Micro](https://tektelic.lt/produktai/kona-micro) vidaus šliuzai su Ethernet ir LTE rezervu priima radijo signalus. Paprastai keli vidaus šliuzai padengia visą objektą; jei kuris nors taškas lieka už aprėpties ribų, galima pridėti papildomą arba lauko šliuzą.

**Serveris.** LoRaWAN tinklo serveris, MQTT brokeris ir priežiūros platforma veikia kaip Docker programos vienoje virtualioje mašinoje (2 vCPU, 4 GB RAM, 50 GB diskas, Ubuntu 22.04 LTS arba naujesnė).

## Ką turi mokėti platforma

- skydeliai pagal zonas ir matavimo taškus;
- ribos ir aliarmo uždelsimas kiekvienam taškui, kad durų atidarymas nesukeltų klaidingo aliarmo;
- eskalavimas el. paštu ir SMS keliais lygiais, pavyzdžiui, pamainos meistras, gamybos vadovas, tada direktorius;
- kasdienė Excel ataskaita el. paštu kokybės komandai;
- naudotojų paskyros su vaidmenimis pagrįstomis teisėmis;
- audito žurnalas apie aliarmus, patvirtinimus ir konfigūracijos pakeitimus;
- neribota duomenų istorija.

## Kaip vyksta projektas

1. **Taškų sąrašas.** Kartu nustatome matavimo taškus ir jų ribas.
2. **Įranga.** Jutikliai ir šliuzai pristatomi paruošti montavimui, su montavimo instrukcija. Jūsų komanda juos sumontuoja; pageidaujant montavimą vietoje gali atlikti vietinis montuotojas.
3. **Nuotolinis paleidimas.** Sukonfigūruojame šliuzus, tinklo serverį ir MQTT duomenų srautą, įdiegiame ir apsaugome platformą jūsų serveryje, nustatome atsargines kopijas ir patikriname kiekvieną tašką.
4. **Perdavimas.** Nuotoliniai mokymai, naudotojo vadovas ir paleidimo ataskaita.

Prieš paleidimą paruoškite virtualią mašiną su administratoriaus prieiga, SMTP relę el. paštui, SMS API paskyrą įmonės vardu ir LTE SIM korteles šliuzams.

## Itin žemos temperatūros ir patikra

Šaldikliams, kurie veikia gerokai žemesnėje nei įprastų šaldiklių temperatūroje, reikia siųstuvo su išorine zonde, pritaikyta tam diapazonui; modelis kiekvienam projektui suderinamas su gamintoju. Jutikliai tiekiami su gamintojo kalibravimo duomenimis ir ES atitikties deklaracijomis. Oficialią metrologinę patikrą atlieka akredituota laboratorija, o mes galime padėti su kontaktu.

## Vienas tiekėjas nuo A iki Z

Nuo taškų sąrašo iki veikiančios sistemos — jutikliai, šliuzai, tinklas, platforma ir mokymai iš vienos komandos. Peržiūrėkite visą [sprendimo puslapį](https://tektelic.lt/sprendimai/temperaturos-dregmes-stebejimas-be-debesijos) arba paprašykite pasiūlymo savo objektui.

TEKTELIC produktus Lietuvoje tiekia 0g Baltics UAB.
