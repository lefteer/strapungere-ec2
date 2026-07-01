# Verificarea la străpungere — SR EN 1992-1-1:2004 §6.4

**Aplicația:** https://lefteer.github.io/strapungere-ec2/

Calculator pentru verificarea la străpungere a plăcilor și radierelor din beton armat, cu
breviar de calcul pas cu pas și export PDF A4.

## Ce calculează

- **Verificarea de bază** — perimetre de control u₀/u₁, v_Ed (ec. 6.38, β din ec. 6.39/6.41/6.42
  sau valorile recomandate fig. 6.21N), v_Rd,c (ec. 6.47 + v_min ec. 6.3N), v_Rd,max (ec. 6.53)
- **Armare de străpungere** — dimensionare A_sw prin ec. 6.52 (§6.4.5): etrieri verticali,
  armătură înclinată sau gujoane; A_sw,min (ec. 9.11), perimetrul exterior u_out,ef (ec. 6.54),
  reguli de detaliere §9.4.3
- **Radiere și fundații** — V_Ed,red cu deducerea presiunii terenului (ec. 6.48), sporul 2d/a
  (ec. 6.50), iterarea perimetrului critic pe a ∈ (0; 2d] (§6.4.4(2)); corelat cu
  NP 112/2014 §II.6.1.1(c) și §II.8.2(4)
- **Capete de pereți** — arie încărcată alungită, cu avertizare la c₂/c₁ > 4
- Stâlpi interiori / de margine / de colț, secțiuni dreptunghiulare și circulare

## Verificare

Motorul de calcul e validat pe **9 cazuri de test calculate de mână** (documentate în
[research/golden-tests.md](research/golden-tests.md)), rulate automat la fiecare încărcare a
paginii — vezi badge-ul „Verificare automată" din aplicație. Cercetarea completă, cu fiecare
formulă citată la clauza din normativ: [research/breviar-tehnic.md](research/breviar-tehnic.md).

## Rulare locală

Descarcă folderul și deschide `index.html` — nu necesită instalare sau server.

## Limite

- Capacitatea gujoanelor comerciale ține de agrementul ETA al producătorului (§6.4.5(5));
  aplicația le tratează acoperitor ca armătură verticală per ec. 6.52
- Valorile NDP folosesc recomandările CEN — de confirmat cu Anexa Națională SR EN 1992-1-1:2004/NA
- Nu tratează capiteluri, goluri în placă lângă stâlp, u₁* redus

> ⚠️ **Non-normativ.** Rezultatele sunt orientative. Verificarea ipotezelor și responsabilitatea
> proiectării revin inginerului proiectant. Autoritatea rămâne la textul oficial al normativului.
