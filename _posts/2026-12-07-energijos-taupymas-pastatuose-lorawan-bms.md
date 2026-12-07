---
layout: post
title: "Energijos taupymas pastatuose: LoRaWAN jutikliai, kurie papildo esamą BMS"
description: "Kaip CO2, užimtumo ir temperatūros jutikliai su LoRaWAN padeda mažinti šildymo, vėdinimo ir apšvietimo sąnaudas nekeičiant esamos BMS."
date: 2026-12-07 08:00:00 +0200
slug: energijos-taupymas-pastatuose-lorawan-bms
lang: lt
image: /assets/img/posts/building-energy-efficiency-lorawan-bms.webp
image_alt: "Ranka laiko lemputę su CO2, vandens ir energijos piktogramomis — energijos taupymas pastatuose"
image_source: https://tektelic.com/expertise/energy-efficiency-with-iot-solutions/
translations:
  lt: https://blog.tektelic.lt/energijos-taupymas-pastatuose-lorawan-bms/
  lv: https://blog.tektelic.lv/energijas-taupisana-ekas-lorawan-bms/
  et: https://tektelic.ee/blogi/hoonete-energiasaast-lorawan-bms/
  fi: https://tektelic.fi/blogi/rakennusten-energiansaasto-lorawan-bms/
---

Šildymo kaina ir elektros sąskaitos pastatų valdytojams jau seniai nėra tik eilinė išlaidų eilutė. Energija tapo svertu, nuo kurio priklauso pelningumas, tvarumo tikslai ir darbo aplinkos kokybė. Dauguma organizacijų jau turi pastato valdymo sistemą (BMS), tačiau ji dažnai nemato ten, kur energija iš tikrųjų švaistoma — atskirose patalpose. Šiame straipsnyje, remdamiesi TEKTELIC patirtimi, paaiškiname, kaip belaidžiai LoRaWAN jutikliai papildo esamą BMS ir kur atsiranda energijos taupymas.

## Kodėl BMS lieka „akla“ patalpų lygmeniu

Pasak TEKTELIC, remiantis IEA duomenimis, pastatai sunaudoja apie 30 % pasaulio galutinės energijos ir daugiau nei pusę pasaulio elektros. Pastatuose didžiausia vartojimo dalis paprastai tenka šildymui, vėdinimui ir oro kondicionavimui (ŠVOK) — dažniausiai apie 35 %. Todėl net nedidelis efektyvumo padidėjimas turi realų poveikį eksploatacijos išlaidoms.

Tradicinė BMS buvo kurta centralizuotam valdymui pagal aukštus ir zonas, o ne nuolatiniam matavimui kiekvienoje patalpoje. Dažniausios spragos:

- nėra užimtumu grįsto valdymo patalpos ar zonos lygmeniu;
- trūksta CO2 ir oro kokybės duomenų poreikiu valdomam vėdinimui;
- mažai naudojamos patalpos perkaitinamos arba peraušinamos;
- priežiūra reaguoja į gedimus, o ne juos numato.

Naujų laidinių taškų įrengimas jau įrengtose patalpose yra brangus, trikdo darbą, o senesniuose pastatuose kartais neįmanomas. Todėl daug projektų sustoja po bandomojo etapo.

## Kodėl LoRaWAN tinka pastatams

LoRaWAN sukurta dideliam nuotoliui ir mažam energijos suvartojimui. Ji veikia žemiau 1 GHz dažniais, todėl signalas prasiskverbia per sienas ir perdangas. Keli šliuzai dažnai aprėpia kelių aukštų pastatą, o žvaigždės topologija nereikalauja sudėtingo tinklelio (mesh) priežiūros. Tipiniai LoRaWAN jutikliai veikia 5–10 ir daugiau metų nuo baterijos, ryšys šifruojamas AES-128, o standartas nepririša prie vieno tiekėjo.

## Duomenys tiesiai į jūsų BMS

TEKTELIC šliuzuose yra integruotas LoRaWAN tinklo serveris (LNS). Jutiklių duomenys — temperatūra, CO2, užimtumas, nuotėkiai, vibracija, energijos sąnaudos — į BMS patenka per BACnet/IP, Modbus TCP (per Node-RED), MQTT/HTTP arba REST API. Jie atrodo kaip įprasti BACnet ar Modbus objektai, todėl rodomi tose pačiose schemose, tendencijose ir aliarmuose, pavyzdžiui, Niagara, Honeywell, Schneider ar Siemens platformose. Plačiau — mūsų [BMS integracijos](https://tektelic.lt/sprendimai/bms-integracija) puslapyje.

## Iš kur atsiranda sutaupymai

- **Poreikiu valdomas vėdinimas (DCV) pagal CO2.** TEKTELIC cituojamų lauko ir modeliavimo tyrimų duomenimis, vėdinimo energijos sutaupoma maždaug 9–33 %, priklausomai nuo klimato ir pradinės būklės.
- **Valdymas pagal užimtumą.** Apšvietimo valdymo metaanalizės rodo vidutiniškai apie 24–30 % sutaupymų; ŠVOK užimtumo strategijos daugelyje tyrimų duoda papildomą efektą.
- **Matavimas kiekvienoje patalpoje** padeda nebešildyti ir nebevėsinti mažai naudojamų zonų, o oro kaitą suderinti su realiu poreikiu.
- **Mažesnė rizika:** nuotėkio aptikimas ir variklių bei siurblių vibracijos ar temperatūros stebėsena padeda planuoti priežiūrą.

TEKTELIC rekomenduoja pradėti nuo [CO2 stebėsenos](https://tektelic.lt/sprendimai/co2-stebejimas): CO2, užimtumo ir temperatūros bei drėgmės jutikliai iš karto leidžia įdiegti DCV, nuostatų mažinimą ne darbo metu ir komforto rodiklius.

## Praktinis pavyzdys ir įrenginiai

Prancūzijos BACS dekretas reikalauja, kad dideliuose komerciniuose pastatuose būtų automatinės valdymo sistemos, kurios seka energijos sąnaudas ir automatiškai reguliuoja šildymą, vėsinimą ir apšvietimą. TEKTELIC tokiems projektams siūlo [KONA Micro](https://tektelic.lt/produktai/kona-micro) šliuzą su atsargine baterija ir jutiklius: [BREEZE-V](https://tektelic.lt/produktai/breeze-v) (CO2, temperatūra, drėgmė, apšvietimas, slėgis, užimtumas), [COMFORT](https://tektelic.lt/produktai/comfort) (temperatūra, drėgmė, apšvietimas, nuotėkis), VIVID (buvimas, temperatūra ir drėgmė) ir [TUNDRA](https://tektelic.lt/produktai/tundra) (nuo –40 °C iki +70 °C).

## Diegimas per 90 dienų

1. **1–30 diena:** bandomasis projektas didžiausio potencialo aukštuose — šliuzai ir CO2, užimtumo bei temperatūros jutikliai, taškų susiejimas su BMS.
2. **31–60 diena:** DCV ir užimtumu grįsti grafikai, nuotėkio jutikliai rizikos vietose, bazinių rodiklių (kWh/m², oro kaita pagal CO2, skundai) nustatymas.
3. **61–90 diena:** tų pačių profilių kopijavimas kituose aukštuose ir pastatuose, mėnesinės energijos ir oro kokybės ataskaitos.

Išvada paprasta: energijos taupymui nereikia keisti BMS — reikia geresnių duomenų toje sistemoje, kurią jau naudojate.

TEKTELIC produktus Lietuvoje tiekia 0g Baltics UAB.

Šaltinis ir nuotrauka: [TEKTELIC](https://tektelic.com/expertise/energy-efficiency-with-iot-solutions/)
