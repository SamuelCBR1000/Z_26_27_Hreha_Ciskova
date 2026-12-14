# Z_26_27_Hreha_Ciskova
Modelovanie a simulacie mechatornických sústav - Ing. Dárius Rusiňák

# Klasifikácia chorôb listov rajčiaka pomocou MobileNetV2

Semestrálne zadanie z predmetu **Modelovanie a simulácie mechatronických sústav**.

**Autori:** Samuel Hreha, Dominika Cisková  
**Pracovisko:** Technická univerzita v Košiciach, Strojnícka fakulta, Katedra priemyselnej automatizácie a mechatroniky

## Cieľ projektu

Cieľom je klasifikovať fotografie listov rajčiaka do šiestich kategórií pomocou konvolučnej neurónovej siete MobileNetV2 a metódy transfer learning v prostredí MATLAB. Projekt zahŕňa prípravu dát, trénovanie siete, testovanie a vizualizáciu výsledkov.

## Obsah repozitára

```text
.
├── README.md
├── zdrojovy_kod_n.m
├── PlantDiseaseModel_v2.mat
└── dataset/
    ├── Tomato___Bacterial_spot/
    ├── Tomato___Early_blight/
    ├── Tomato___healthy/
    ├── Tomato___Late_blight/
    ├── Tomato___Leaf_Mold/
    └── Tomato___Septoria_leaf_spot/
```

- `zdrojovy_kod_n.m` – MATLAB skript na prípravu dát, učenie a vyhodnotenie modelu.
- `PlantDiseaseModel_v2.mat` – uložený natrénovaný model.
- `dataset/` – obrazové údaje zo súboru PlantVillage.

## Požiadavky

- MATLAB vo verzii podporujúcej funkcie `imagePretrainedNetwork`, `trainnet`, `minibatchpredict` a `scores2label`.
- Deep Learning Toolbox.
- Deep Learning Toolbox Model for MobileNet-v2 Network (pre nové trénovanie).
- Image Processing Toolbox.

## Dataset

Použitých bolo 9 350 farebných fotografií z datasetu PlantVillage.

| Kategória | Počet |
| --- | ---: |
| Bacterial spot | 2127 |
| Early blight | 1000 |
| Late blight | 1909 |
| Leaf Mold | 952 |
| Septoria leaf spot | 1771 |
| Healthy | 1591 |
| **Spolu** | **9350** |

Dáta sú stratifikovane rozdelené približne v pomere 70 % / 15 % / 15 % na tréningovú, validačnú a testovaciu množinu s nastavením `rng(42)`. Vstupné snímky sú upravené na 224 × 224 × 3 pixelov. Augmentácia sa používa iba pri tréningových dátach.

## Nastavenie trénovania

| Parameter | Hodnota |
| --- | --- |
| Architektúra | MobileNetV2 |
| Optimalizátor | Adam |
| Počet epoch | 10 |
| Mini-batch | 16 |
| Learning rate | 0,0001 |
| Stratová funkcia | Cross-entropy |

## Spustenie projektu

1. Stiahnite alebo naklonujte repozitár a zabezpečte dostupnosť priečinka `dataset/` a súboru modelu.
2. Otvorte MATLAB a nastavte aktuálny pracovný priečinok na koreň projektu.
3. Otvorte `zdrojovy_kod_n.m` a spustite sekcie načítania datasetu, rozdelenia dát a predspracovania obrazov.
4. Ak chcete použiť existujúci model bez opätovného trénovania, načítajte ho:

   ```matlab
   S2 = load("PlantDiseaseModel_v2.mat");
   whos('-file', 'PlantDiseaseModel_v2.mat')
   ```

5. Overte, že model obsahuje premennú `trainedNetNew` a že poradie tried zodpovedá výstupu siete. Pokračujte sekciou testovania modelu a výpočtu metrík. Pred vizualizáciou 12 predikcií nastavte:

   ```matlab
   idx = randperm(numel(imdsTest.Files), 12);
   nazvy = string(classNames);
   ```

### Opätovné trénovanie

Pri novom trénovaní vytvorte priečinok `checkpoints` pred konfiguráciou `optionsNew` a v príkaze `trainnet` použite premennú `net` namiesto `netNew`. Po úspešnom trénovaní môžete model uložiť a načítať:

```matlab
save("PlantDiseaseModel_v2.mat", "trainedNetNew", "trainInfoNew", ...
    "classNames", "inputSize", "-v7.3");
S2 = load("PlantDiseaseModel_v2.mat");
```

Opätovné trénovanie na CPU môže trvať niekoľko hodín.

## Výsledky

Podľa výsledkov uvedených v písomnej dokumentácii:

| Metrika | Hodnota |
| --- | ---: |
| Testovacia presnosť (Accuracy) | 99,00 % |
| Macro F1-score | 98,81 % |
| Počet testovacích snímok | 1403 |
| Správne predikcie | 1389 |
| Nesprávne predikcie | 14 |

Výsledky sú vizualizované pomocou matice zámen, ukážok testovacích predikcií a nesprávne klasifikovaných snímok. Uvedené hodnoty pochádzajú z realizovaného experimentu opísaného v dokumentácii; pri novom trénovaní sa môžu líšiť.

## Známe obmedzenia

- Pôvodný skript je určený na postupné spúšťanie sekcií a vyžaduje vyššie uvedené úpravy premenných a inicializácie. Samostatné spustenie celého skriptu bez úprav nie je zabezpečené.
- Pri načítaní modelu je potrebné použiť kompatibilnú verziu MATLABu.
- Samostatná aplikácia MATLAB App Designer (`.mlapp`) nie je súčasťou dodaného projektu; vizualizácie sú realizované prostredníctvom MATLAB skriptu.
- Výsledky na datasete PlantVillage nemusia zodpovedať presnosti pri fotografiách z reálnych pestovateľských podmienok.

## Zdroje

- PlantVillage: https://github.com/spMohanty/PlantVillage-Dataset
- MathWorks – dokumentácia Deep Learning Toolbox: https://www.mathworks.com/help/deeplearning/

Projekt bol vypracovaný na vzdelávacie účely.
