# Miesto VVG – projektas 11-295-K-0007

**„Užimtumo galimybės ir pagalba socialiai pažeidžiamiems asmenims Vilkaviškio mieste“**
Vilkaviškio miesto VVG 2023–2029 m. vietos plėtros strategija. Vykdytojas – Vilkaviškio rajono kaimo bendruomenių sąjunga (VRKBS).

## 🖥️ Ataskaitų rengimo puslapis

**https://linalinutis.github.io/miesto_vvg/** (`index.html`)

Puslapyje užpildote laikotarpio duomenis ir gaunate:
1. **Įgyvendinimo suvestinę** – kiek pasiekta iš sutarties siektinų reikšmių, palyginti su praėjusiu laiku, kas atsilieka, kiek renginių reikia per mėnesį.
2. **Veiklos ataskaitą (CPVA VA formos struktūra)** – bendra informacija, poveiklės ir veiksmai, stebėsenos rodikliai, mokėjimo prašymas (sumos skaičiuojamos pagal IFĮ įkainius), horizontalieji principai, matomumas. Spausdinama į PDF arba atsisiunčiama kaip Word.

### Tęstinis naudojimas kiekvienam laikotarpiui
1. Atidarykite puslapį → *4. Duomenų išsaugojimas* → **Įkelti paskutinę būseną iš saugyklos**.
2. Užpildykite *1. Duomenų pildymas* (tik šio laikotarpio skaičius).
3. Sugeneruokite ataskaitą, patikrinkite suvestinę.
4. Atsisiųskite JSON ir įkelkite į `duomenys/ataskaitos/` (pervadinkite į `busena.json`, seną palikite kaip `VA-00X_busena.json`).
5. Kitam laikotarpiui spauskite **Naujas ataskaitinis laikotarpis** – sukaupti skaičiai persikelia automatiškai.

Fiksuoti sutarties duomenys (įkainiai, siektinos reikšmės, biudžetas) – `index.html` pradžioje, objekte `PROJEKTAS`. Keisti tik po sutarties pakeitimo.

> ⚠️ `anksčiau deklaruota` suma (39 851,24 € = IFS-001 18 956,43 € + VA-006 20 894,81 €) – prielaida, patikslinkite pagal DMS.

## Struktūra

| Kelias | Turinys |
|---|---|
| `index.html` | Ataskaitų rengimo puslapis |
| `duomenys/ataskaitos/busena.json` | Dabartinė būsena (po VA-006, pradinis taškas VA-007) |
| `duomenys/ataskaitos/VA-006_busena.json` | VA-006 duomenys (pavyzdys, suma 20 894,81 €) |
| `dokumentai/dalyviu-suvestine-2026-01-05.md` | Dalyvių suvestinė pagal veiklas (skenai 2026-10-05) – **naujausia, autoritetinga** |
| `dokumentai/pazymu-sarasu-sutikrinimas-2026-01-05.md` | IFĮ pažymų ir dalyvių sąrašų sutikrinimas (atnaujinta 2026-10-08) |
| `dokumentai/faktinio-dalyvavimo-suvestine.md` | Ankstesnė suvestinė (2026-09-30) + IFĮ kodų lentelė iš sutarties 13.4.3 p. |
| `duomenys/dalyviai_pagal_veiklas_2026-01_05.csv` | Renginiai ir dalyvavimai pagal veiklas |
| `duomenys/ifi_pazymos_2026-01_05.csv` | IFĮ sumos: pažymose vs. maksimumas pagal sąrašus |

## Pagrindiniai rodikliai (2026-01-07 – 05-28)

- **41 renginys, 545 dalyvavimai** (vizitai, ne unikalūs asmenys)
- Sveikatinimo renginiai sudaro **44 %** dalyvavimų (238), socialiniai – 25 % (134)
- Deklaruota pažymose: **19 527,86 €**; maksimaliai pagrįsta sąrašais: **20 617,59 €** (skirtumas **1 089,73 €**)

## Analizės išvados

### ✅ Patikrinta, sutampa
- Visos sumos perskaičiuotos – aritmetika teisinga (įkainis × dalyviai × val.).
- IFĮ-001/002: 5 mėn. × 577,82 €; IFĮ-008, IFĮ-009 – po 2 val. dalyviui; IFĮ-004 – 1,5 val.

### ⚠️ Neatitikimai, kuriuos verta išsiaiškinti prieš teikiant
1. **Pažymose deklaruota mažiau nei leidžia sąrašai** – iš sumų atkuriamas dalyvių skaičius pažymose:
   IFĮ-003 – 10 (sąrašuose 16), IFĮ-004 – 90 (93), IFĮ-005 – 230 (238), IFĮ-008 – 50 (64), IFĮ-009 – 120 (134).
   Tai saugu (nedeklaruojama daugiau nei pagrįsta), bet reikia žinoti priežastį: biudžeto/planinių kiekių riba ar pasenę skaičiai?
2. **IFĮ-003 prieštaravimas tarp dokumentų**: 09-30 suvestinėje pažyma užpildyta 625,28 €, o 10-08 lentelėje „pažymose“ – 390,80 €. Reikia patikrinti, kuri versija pateikta.
3. **IFĮ-004 – trys skirtingi skaičiai**: 86 dal. (09-30, 2 293,62 €), 90 (implikuota iš 2 400,30 €), 93 (10-05 skenai). Pažyma turi būti suderinta su prie jos pridedamais sąrašais.
4. **IFĮ-005 ir IFĮ-011 įkainiai** IFĮ kodų lentelėje neįrašyti („žr. sutartį“) – implikuota 27,50 €/dalyviui ir 12,28 €/val. Rekomenduojama įrašyti iš sutarties 13.4.3 p.
5. **Didžiausia suma neribota pagal sutarties planinius kiekius / biudžeto likutį** – tai vis dar nepatikrinta.

## Rekomenduojami tolesni žingsniai
- [ ] Sutikrinti pažymų sumas su sutarties planiniais kiekiais ir likučiu
- [ ] Suvienodinti IFĮ-003 ir IFĮ-004 pažymas su naujausiais (10-05) skenais
- [ ] Papildyti IFĮ kodų lentelę IFĮ-005, IFĮ-006, IFĮ-011 įkainiais
- [ ] Prie pažymų pridėti naujausių skenų sąrašus

> Pastaba: saugykla **vieša** – čia nekeliami dalyvių vardai, parašai ar skenai.
