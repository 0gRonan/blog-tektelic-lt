---
layout: post
title: "WBGT daviklis: kodėl vien oro temperatūros nepakanka karščio rizikai įvertinti"
description: "Kas yra WBGT, kaip jis matuojamas ir kodėl vieno temperatūros daviklio nepakanka karščio stresui vertinti. TEKTELIC LoRaWAN WBGT daviklis."
date: 2026-11-30 08:00:00 +0200
slug: wbgt-karscio-streso-daviklis
lang: lt
image: /assets/img/posts/wbgt-heat-stress-sensor.webp
image_alt: "TEKTELIC WBGT daviklis su juodu rutuliu karščio stresui matuoti"
image_source: https://tektelic.com/expertise/wbgt-explained-heat-stress/
translations:
  lt: https://blog.tektelic.lt/wbgt-karscio-streso-daviklis/
  lv: https://blog.tektelic.lv/wbgt-sensors-karstuma-stress/
  et: https://tektelic.ee/blogi/wbgt-andur-kuumastress/
  fi: https://tektelic.fi/blogi/wbgt-anturi-lampostressi/
---

Ta pati oro temperatūra sausame, vėjuotame parke gali būti visai pakenčiama, o drėgname, saulės nušviestame sporto aikštyne — pavojinga. Įprastas termometras ar temperatūros daviklis šio skirtumo neparodo. Jį gali parodyti WBGT (angl. Wet Bulb Globe Temperature — drėgnojo termometro ir juodojo rutulio temperatūra). Šiame straipsnyje paaiškiname, ką WBGT matuoja, kaip jis apskaičiuojamas ir kaip nuolatinis vietinis matavimas padeda organizacijoms veikti anksčiau.

## Kas yra WBGT

WBGT yra aplinkos karščio streso indeksas, išreiškiamas Celsijaus laipsniais. Jis į vieną reikšmę sujungia oro temperatūrą, drėgmę, spinduliuojamą šilumą ir oro judėjimą. Tarptautinis standartas ISO 7243 WBGT apibūdina kaip karščio streso atrankinio vertinimo metodą.

Todėl WBGT skiriasi nuo įprastai minimų temperatūrų. Oro (sausojo termometro) temperatūra rodo, kiek įkaitęs oras. Drėgnojo termometro temperatūra atspindi oro temperatūrą ir drėgmę per garavimo vėsinimą. Kūno temperatūra yra paties žmogaus vidinė temperatūra. WBGT 31 °C reikšmė nereiškia, kad oras yra 31 °C — ji parodo bendrą aplinkos veiksnių poveikį.

## Kodėl drėgmė, saulė ir oro srautas keičia pavojų

Karštyje kūnas vėsta daugiausia prakaituodamas, tačiau prakaitas vėsina tik tada, kai išgaruoja. Didelė drėgmė lėtina garavimą. Saulė ir įkaitę paviršiai prideda spinduliuojamos šilumos. Silpnas oro judėjimas mažina vėsinimą. Fizinis darbas ar sportas kūne gamina papildomos šilumos, todėl tos pačios sąlygos dirbant kelia didesnę riziką. Be to, rizika ne visiems vienoda: vyresniems žmonėms, vaikams ir prie klimato neprisitaikiusiems žmonėms gali reikėti daugiau apsaugos. Dėl to viena reikšmė, apimanti visas šias sąlygas, yra geresnis sprendimų pagrindas nei vien oro temperatūra.

## Kaip matuojamas WBGT

Klasikinis metodas naudoja tris termometrus. Natūralusis drėgnasis termometras, apgaubtas drėgnu dagčiu, fiksuoja garavimo vėsinimą, kurį lemia drėgmė ir oro judėjimas. Juodojo rutulio termometras fiksuoja saulės ir įkaitusių paviršių spinduliuojamą šilumą. Sausasis termometras matuoja oro temperatūrą.

Rodmenys sujungiami svertinėmis formulėmis. Lauke, esant saulei: WBGT = 0,7 × drėgnasis + 0,2 × rutulio + 0,1 × oro temperatūra. Patalpose arba be saulės: WBGT = 0,7 × drėgnasis + 0,3 × rutulio temperatūra. Abiem atvejais drėgnasis termometras sudaro 70 % svorio — tai rodo, kiek stipriai karščio stresą lemia drėgmė.

Daugelis elektroninių prietaisų kai kurias dedamąsias apskaičiuoja, o ne matuoja drėgnu dagčiu, todėl svarbu žinoti skaičiavimo metodą ir jo patvirtinimą. Vien iš oro temperatūros ir drėgmės gautas skaičiavimas negali savarankiškai atspindėti kintančios saulės spinduliuotės ir oro srauto. Prietaisą reikia statyti ten, kur žmonės iš tikrųjų būna, ir palaukti nurodyto stabilizavimosi laiko.

## Kokia WBGT reikšmė pavojinga

Universalios ribos, nuo kurios visi turi nutraukti bet kokią veiklą, nėra. Atsakas priklauso nuo darbo krūvio, aprangos, prisitaikymo, buvimo trukmės ir sveikatos. Nacionalinės gairės vis dėlto pateikia atskaitos taškų: pavyzdžiui, Japonijos gairės sportui paprastai rekomenduoja nutraukti fizinį krūvį, kai WBGT siekia 31 °C ar daugiau, o Singapūras 33 °C ir daugiau laiko dideliu karščio stresu. Tai konkrečių šalių priemonės, o ne universalios saugios ribos; lauko darbams visada taikykite savo šalies darbuotojų saugos taisykles.

## Kaip padeda TEKTELIC WBGT LoRaWAN daviklis

TEKTELIC WBGT LoRaWAN daviklis karščio stresą paverčia iš regioninio įverčio į vietinį, nuolat atnaujinamą rodmenį. Jis siunčia apskaičiuotą WBGT iš tų vietų, kur žmonės veikiami karščio — pavėsingoje poilsio zonoje ir saulėtame aikštyne rizikos lygis gali skirtis. Baterija veikia iki 10 metų, priklausomai nuo konfigūracijos ir naudojimo sąlygų.

Daviklis rodmenis siunčia LoRaWAN ryšiu į šliuzą, o šliuzas per tinklo serverį perduoda juos programai, kuri gali valdyti suvestines, viešus ekranus ir pranešimus. Kiekviename taške nereikia nei „Wi-Fi“, nei SIM kortelės. TEKTELIC gamina ir LoRaWAN šliuzus, pavyzdžiui, lauko [KONA Macro](https://tektelic.lt/produktai/kona-macro) ar [KONA Enterprise](https://tektelic.lt/produktai/kona-enterprise), todėl daviklį ir tinklą galima gauti iš vieno tiekėjo; plačiau — [privataus LoRaWAN tinklo](https://tektelic.lt/sprendimai/privatus-lorawan-tinklas) puslapyje.

Miestai ir parkų valdytojai gali rodyti karščio sąlygas žaidimų ir sporto aikštelėse, mokyklos — koreguoti lauko pamokas ir pertraukas, darbdaviai — įtraukti objekto duomenis į karščio valdymo programą. Daviklis teikia aplinkos informaciją: jis nematuoja žmogaus kūno temperatūros ir nediagnozuoja šilumos smūgio.

## Diegimo kontrolinis sąrašas

- Daviklius statykite ten, kur žmonės veikiami karščio, laikydamiesi TEKTELIC montavimo instrukcijų.
- Prieš naudodami rodmenis formaliems atitikties sprendimams, patikrinkite WBGT skaičiavimo metodą, tikslumą ir tinkamumą aplinkai.
- Nustatykite siuntimo intervalus, ribas ir atsakomybes, kad visi žinotų, kas ir kada veikia.
- Parenkite aiškius pranešimus: vieta, atnaujinimo laikas, rizikos lygis ir konkretus veiksmas.
- Išlaikykite pagrindus: pavėsį, vėsinimą, geriamąjį vandenį ir skubios pagalbos tvarką.

Temperatūros stebėsenos pagrindus aptarėme ir straipsnyje apie [temperatūros ir šaltosios grandinės stebėseną](/temperaturos-ir-saltosios-grandines-stebesena/).

TEKTELIC produktus Lietuvoje tiekia 0g Baltics UAB.

Šaltinis ir nuotrauka: [TEKTELIC](https://tektelic.com/expertise/wbgt-explained-heat-stress/)
