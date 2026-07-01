# Breviar tehnic — Verificarea la străpungere (poansonare) a plăcilor de beton armat

> Calculator pentru verificarea la străpungere a dalelor rezemate pe stâlpi, la starea limită
> ultimă (SLU), conform **SR EN 1992-1-1:2004 (Eurocod 2), §6.4**.
>
> **Non-normativ.** Acest breviar sintetizează prevederile din wiki-ul de normative; autoritatea
> rămâne la textul oficial SR EN 1992-1-1:2004 (ASRO/CEN) și la Anexa Națională. Rezultatul e
> orientativ, responsabilitatea proiectării revine inginerului proiectant.

---

## 1. Scop și domeniu de aplicare

Aplicația verifică **rezistența la străpungere (poansonare)** a unei plăci de beton armat (dală
plină) rezemate pe stâlpi, la starea limită ultimă. Acoperă cazul uzual din proiectare: **dală
plină fără armături de străpungere**, pe stâlp interior de secțiune dreptunghiulară sau circulară.

Ce calculează:
1. **Înălțimea utilă medie** `d` a plăcii și **perimetrul de calcul de referință** `u₁` la distanța
   `2d` de fața stâlpului (§6.4.2).
2. **Efortul unitar de străpungere** `v_Ed` pe perimetrul `u₁`, cu factorul de excentricitate `β`
   (§6.4.3).
3. **Rezistența la străpungere fără armături** `v_Rd,c` (formula 6.47, §6.4.4).
4. **Efortul la fața stâlpului** `v_Ed,0` pe perimetrul `u₀` și **rezistența maximă** `v_Rd,max`
   (verificarea de zdrobire a bielelor, §6.4.5(3) + §6.4.3(2a)).
5. Verdictul: dacă `v_Ed ≤ v_Rd,c` → nu sunt necesare armături de străpungere; dacă
   `v_Rd,c < v_Ed ≤ v_Rd,max` → sunt necesare armături de străpungere (dimensionarea lor,
   §6.4.5(1), rămâne în seama proiectantului); dacă `v_Ed,0 > v_Rd,max` → secțiunea nu trece
   (biela de beton se zdrobește), trebuie mărită placa/stâlpul.

**EXTINDERE (v2).** Pe lângă verificarea de bază, aplicația acoperă acum și:
6. **Dimensionarea armăturilor de străpungere** — etrieri verticali, armătură înclinată (bare
   ridicate) și gujoane (dornuri cu cap), cu `A_sw` din ec. 6.52 (`f_ywd,ef`, `α`), perimetrul
   exterior `u_out,ef` (ec. 6.54) și regulile de detaliere §9.4.3 (`s_r`, `s_t`, prima distanță,
   `A_sw,min` ec. 9.11). Vezi secțiunile 4.10–4.13.
7. **Radiere și fundații izolate** — reducerea forței cu presiunea terenului (`V_Ed,red`, ec. 6.48),
   perimetre de control la `a < 2d` cu sporul `2d/a` pentru `v_Rd` (ec. 6.50) și iterarea
   perimetrului critic (§6.4.4(2), §6.4.2(2)), legat cu NP 112/2014 §II.6.1.1(c) și §II.8.2(4).
   Vezi secțiunea 4.14.
8. **Capete de pereți** — arie încărcată alungită: perimetrul `u₀`/`u₁` pentru dreptunghi lung
   și factorul `β` recomandat pentru margine, cu marcarea limitării de perimetru pentru arii
   alungite (§6.4.3, §6.4.2). Vezi secțiunea 4.15.

Ce NU acoperă (limite explicite):
- **Dale cu capiteluri** (§6.4.2(8)–(11), formulele 6.33–6.37) — necesită verificarea a două
  secțiuni de calcul.
- **Stâlpi marginali și de colț** cu tratarea completă a perimetrului redus `u₁*` (§6.4.3(4),(5))
  — aplicația tratează stâlpul/aria interioară; pentru capăt de perete oferă doar factorul `β`
  aproximativ recomandat (fig. 6.21N) și avertizează.
- **Precomprimare** — `σ_cp` este inclus ca intrare opțională (implicit 0), dar componenta
  `V_pd` din armături înclinate (§6.4.3(9)) nu e tratată.
- **Goluri** în placă în vecinătatea stâlpului (§6.4.2(3)) — reduc `u₁`; nu sunt tratate.
- **Capacitatea comercială a gujoanelor** (`v_Rd,cs` din încercări, §6.4.5(5)) — sistemele cu
  Marcă Înregistrată se dimensionează prin Agrement Tehnic European (ETA); aplicația le tratează
  ca **armătură verticală per ec. 6.52** (limită inferioară acoperitoare) și marchează explicit
  ce ține de agrementul producătorului. Vezi secțiunea 4.12 și §9.
- **Verificarea structurală completă a paharului** (NP 112 §II.6.2.3, ec. II.14–II.23) — aplicația
  preia doar principiul deducerii forței și verificarea tălpii la străpungere; dimensionarea
  pereților paharului rămâne în seama proiectantului.

---

## 2. Normative relevante

| Normativ | An | Capitole/clauze folosite |
|---|---|---|
| **SR EN 1992-1-1 (Eurocod 2), primar** | 2004 | §6.4.1 (model), §6.4.2 (perimetru), §6.4.3 (v_Ed, β, tab. 6.1), §6.4.4 (v_Rd,c ec. 6.47; **tălpi ec. 6.48–6.51**), §6.4.5 (**armături ec. 6.52, f_ywd,ef; v_Rd,max; u₀; u_out,ef ec. 6.54**), **§9.4.3 (detaliere armături: s_r, s_t, A_sw,min ec. 9.11)**, §6.2.2 (v_min ec. 6.3N, ν ec. 6.6N), §2.4.2.4 (γ_C, tab. 2.1N) |
| **NP 112/2014, companion (fundații de suprafață)** | 2014 | §II.6.1.1(c) (străpungerea fundației izolate, ec. II.5/II.6, `2d/a`, `N_Fd,red`), §II.6.2.1/II.6.2.3 (talpă pahar), **§II.8.2(4)(b) (străpungerea radierelor, ec. II.27, deducerea presiunii terenului)** |

Companion / trimiteri interne:
- **§9.4.3** — dispunerea armăturilor de străpungere (citată de §6.4.5(2)); **acum tratată în aplicație** (secț. 4.13).
- **§9.3.1.4** — armături speciale de margine la stâlpi de margine/colț (citată de §6.4.2(5)).

**Punte inter-normativă EC2 ↔ NP 112/2014 (verificată pe canonical).** NP 112 §II.8.2(4)(b) (radiere)
și §II.6.1.1(1)(c) (fundații izolate) trimit **explicit** la SR EN 1992-1-1 pentru străpungere: aceleași
formule (`v_Fd = β·N_Fd/(u_i·d) ≤ v_Rd,c`, ec. II.27 ≡ ec. 6.38+6.47), aceeași reducere a forței cu
reacțiunea terenului („din valoarea forței axiale de străpungere se poate scădea rezultanta presiunilor
pe teren de pe aria mărginită de conturul u_i" — §II.8.2(4)(b); `N_Fd,red = N_Fd − ΔN_Fd` — §II.6.1.1(c)),
și dispunerea armăturilor **conform §9.4.3 din SR EN 1992-1-1** („armături înclinate, minim trei bare
Φ14 pe fiecare direcție, sau armături verticale … se dispun conform pct. 9.4.3 din SR EN 1992-1-1" —
§II.8.2(4)(b)). Deci ramura de radier/fundație folosește motorul EC2, cu factorul `2d/a` (ec. 6.50) și
deducerea de presiune (ec. 6.48), iar NP 112 confirmă și fixează convenția românească (β=1,15 central /
1,5 restul — §II.6.1.1(c)).

**Notă importantă privind Anexa Națională (NDP).** Valorile `C_Rd,c`, `v_min`, `k₁`, `β`,
`v_Rd,max` sunt **parametri de determinat la nivel național** (NDP): fiecare clauză din EC2 spune
că „valorile ce se utilizează într-o țară precizată pot fi furnizate în anexa națională".
Vault-ul conține doar Anexa Națională NA de *echivalență a standardelor* (canonical
`clauses/NA.md`), **nu** anexa cu valorile NDP numerice (SR EN 1992-1-1:2004/NA). În consecință
aplicația folosește **valorile recomandate CEN** (din NOTELE clauzelor), care sunt și cele
preluate uzual în practica din România:
- `C_Rd,c = 0,18/γ_C = 0,18/1,5 = 0,12` — §6.4.4(1) NOTĂ + §2.4.2.4 tab. 2.1N.
- `v_min = 0,035·k^(3/2)·f_ck^(1/2)` — ec. (6.3N), §6.2.2(1) NOTĂ.
- `k₁ = 0,1` — §6.4.4(1) NOTĂ (atenție: la forfecare §6.2.2 e 0,15; la străpungere e 0,1).
- `β` aproximativ recomandat: 1,15 interior / 1,4 margine / 1,5 colț — §6.4.3(6) NOTĂ (fig. 6.21N).
- `v_Rd,max = 0,5·ν·f_cd`, cu `ν = 0,6·[1 − f_ck/250]` — §6.4.5(3) NOTĂ + ec. (6.6N).

> **De verificat de proiectant:** dacă proiectul cade sub o ediție/anexă națională cu valori NDP
> diferite, valorile de mai sus trebuie confirmate cu SR EN 1992-1-1:2004/NA în vigoare.

---

## 3. Mărimi și simboluri

| Simbol | Denumire | Unitate SI | Rol | Valori uzuale | Sursa |
|---|---|---|---|---|---|
| `V_Ed` | forța tăietoare de străpungere (reacțiunea din stâlp) | kN | intrare | 200–2000 kN | §6.4.3(3) |
| `M_Ed` | momentul neechilibrat transmis dală–stâlp | kNm | intrare | 0–200 kNm | §6.4.3(3) |
| `c₁` | dimensiunea stâlpului ‖ excentricității | mm | intrare | 200–800 mm | §6.4.3(3), tab. 6.1 |
| `c₂` | dimensiunea stâlpului ⊥ excentricității | mm | intrare | 200–800 mm | §6.4.3(3), tab. 6.1 |
| `D` | diametrul stâlpului circular | mm | intrare | 200–800 mm | §6.4.3(3) |
| `h` | grosimea plăcii | mm | intrare | 150–500 mm | — |
| `d_y`, `d_z` | înălțimile utile pe direcțiile y, z | mm | intrare | 120–450 mm | ec. (6.32) |
| `d` | înălțimea utilă medie = (d_y+d_z)/2 | mm | calculat | 120–450 mm | ec. (6.32), §6.4.4(1) |
| `f_ck` | rezistența caracteristică a betonului la compresiune | MPa (N/mm²) | intrare | 20–50 MPa | §6.4.4(1) |
| `f_cd` | rezistența de calcul = f_ck/γ_C | MPa | calculat | 13–33 MPa | §6.4.5(3) |
| `γ_C` | coeficient parțial pentru beton | — | intrare | 1,5 (permanent) | tab. 2.1N §2.4.2.4 |
| `ρ_ly`, `ρ_lz` | coeficienții de armare (procent) pe y, z | — | intrare | 0,003–0,02 | §6.4.4(1) |
| `ρ_l` | coeficient de armare = √(ρ_ly·ρ_lz) ≤ 0,02 | — | calculat | 0,003–0,02 | §6.4.4(1) |
| `σ_cp` | efort mediu de compresiune în beton (precomprimare) | MPa | intrare | 0 (uzual) | §6.4.4(1) |
| `k` | coeficient de scară = 1+√(200/d) ≤ 2,0 | — | calculat | 1,6–2,0 | §6.4.4(1) |
| `k₁` | coeficient efort axial (străpungere) | — | fix | 0,1 | §6.4.4(1) NOTĂ |
| `C_Rd,c` | coeficient rezistență la străpungere = 0,18/γ_C | — | calculat | 0,12 | §6.4.4(1) NOTĂ |
| `v_min` | rezistență minimă la străpungere | MPa | calculat | 0,3–0,6 | ec. (6.3N) |
| `β` | factor de mărire pentru excentricitate | — | calculat/fix | 1,0–1,5 | §6.4.3(3),(6), tab. 6.1 |
| `k` (tab. 6.1) | coeficient funcție de c₁/c₂ | — | interpolat | 0,45–0,80 | tab. 6.1 §6.4.3(3) |
| `W₁` | modul de rezistență al perimetrului u₁ | mm² | calculat | — | ec. (6.41), §6.4.3(3) |
| `u₀` | perimetrul la fața stâlpului | mm | calculat | — | §6.4.5(3) |
| `u₁` | perimetrul de calcul de referință (la 2d) | mm | calculat | — | §6.4.2(1) |
| `v_Ed` | efortul unitar de străpungere pe u₁ | MPa | calculat | — | ec. (6.38) |
| `v_Ed,0` | efortul unitar de străpungere pe u₀ (față stâlp) | MPa | calculat | — | ec. (6.53) |
| `v_Rd,c` | rezistența la străpungere fără armături | MPa | calculat | 0,5–0,9 | ec. (6.47) |
| `v_Rd,max` | rezistența maximă (zdrobire biele) | MPa | calculat | 3–5 | §6.4.5(3) |
| `ν` | factor de reducere rezistență beton fisurat | — | calculat | 0,45–0,55 | ec. (6.6N) |
| `u_out,ef` | perimetrul dincolo de care nu mai trebuie armături | mm | calculat | — | ec. (6.54) |
| `v_Rd,cs` | rezistența la străpungere CU armături | MPa | calculat | — | ec. (6.52) |
| `A_sw` | aria armăturii de străpungere pe un rând | mm² | calculat | 300–3000 | ec. (6.52) |
| `A_sw,min` | aria minimă a unei ramuri de etrier | mm² | calculat | 20–80 | ec. (9.11) |
| `s_r` | distanța radială între rânduri | mm | intrare | ≤ 0,75·d | §9.4.3(1) |
| `s_t` | distanța tangențială între etrieri | mm | intrare | ≤ 1,5·d | §9.4.3(1) |
| `f_ywd` | rezistența de calcul a armăturii = f_yk/γ_S | MPa | calculat | 435 (f_yk=500) | §2.4.2.4 |
| `f_ywd,ef` | rezistența efectivă = min(250+0,25·d, f_ywd) | MPa | calculat | 285–435 | ec. (6.52) |
| `f_yk` | rezistența caracteristică a armăturii | MPa | intrare | 500 (B500) | ec. (9.11) |
| `α` | unghiul armăturii de străpungere cu planul dalei | ° | intrare | 45–90 | ec. (6.52) |
| `N_Fd` / `V_Ed` (fundație) | forța axială de străpungere din stâlp | kN | intrare | 500–3000 | ec. (6.48), II.6 |
| `ΔV_Ed` | reacțiunea netă a terenului în interiorul conturului | kN | calculat | — | ec. (6.48) |
| `V_Ed,red` | forța redusă = V_Ed − ΔV_Ed | kN | calculat | — | ec. (6.48) |
| `p_net` | presiunea netă de calcul pe teren | kPa (kN/m²) | intrare | 100–400 | §6.4.4(2), II.8.2 |
| `a` | distanța de la fața stâlpului la perimetrul de calcul | mm | iterat | 0…2d | ec. (6.50) |
| `2d/a` | factor de spor al rezistenței la fundații | — | calculat | 1…∞ | ec. (6.50) |
| `B`, `L` | dimensiunile în plan ale fundației/zonei de radier | mm | intrare | — | §II.6.1.1 |

---

## 4. Metoda de calcul, pas cu pas

### Pas 1 — Înălțimea utilă medie `d` (ec. 6.32, §6.4.2(1))

> VERBATIM (§6.4.2(1)): „Înălțimea utilă a dalei este considerată constantă și poate fi luată
> egală cu: `d_eff = (d_y + d_z)/2`, în care d_y și d_z sunt înălțimile utile pentru armaturi
> în două direcții ortogonale." — ecuația (6.32).

    d = (d_y + d_z) / 2          [mm]

### Pas 2 — Perimetrul de calcul de referință `u₁` (§6.4.2(1))

> VERBATIM (§6.4.2(1)): „Se admite, în mod normal, că poziția perimetrului de calcul, de referință
> u₁ este situat la o distanță 2,0 d de aria încărcată; se trasează astfel încât să se minimizeze
> lungimea sa (a se vedea figura 6.13)."

Pentru un **stâlp dreptunghiular** `c₁ × c₂`, perimetrul u₁ la 2d are laturi drepte egale cu ale
stâlpului plus semicercuri de rază `2d` la colțuri (fig. 6.13):

    u₁ = 2·(c₁ + c₂) + 2·π·(2d) = 2·(c₁ + c₂) + 4·π·d     [mm]

Pentru un **stâlp circular** de diametru `D`:

    u₁ = π·(D + 4d)     [mm]

> **Convenție de implementare (marcată explicit).** EC2 §6.4.2 nu scrie *formula închisă* a lui
> u₁ — o definește geometric prin figura 6.13 (contur la 2d care minimizează lungimea). Formulele
> de mai sus sunt consecința geometrică directă a acelei figuri (laturi drepte + colțuri rotunjite
> cu rază 2d) și sunt cele standard din practică și din exemplele de calcul EC2. Aria încărcată se
> presupune = secțiunea stâlpului. Nu se aplică reduceri pentru margini, colțuri sau goluri
> (acelea sunt în afara domeniului — vezi §6).

### Pas 3 — Perimetrul la fața stâlpului `u₀` (§6.4.5(3))

> VERBATIM (§6.4.5(3)): „pentru un stâlp interior: u₀ = perimetrul stâlpului."

    Stâlp dreptunghiular:   u₀ = 2·(c₁ + c₂)     [mm]
    Stâlp circular:         u₀ = π·D             [mm]

(Pentru marginal `u₀ = c₂ + 3d ≤ c₂ + 2c₁`; pentru colț `u₀ = 3d ≤ c₁ + c₂` — în afara domeniului
principal al aplicației.)

### Pas 4 — Factorul de excentricitate `β` (§6.4.3(3), ec. 6.39–6.41; sau 6.42)

Aplicația oferă două moduri:

**(A) β simplificat, recomandat** (§6.4.3(6) NOTĂ, fig. 6.21N) — când `M_Ed` nu se cunoaște
precis sau structura respectă condiția de la (6): stabilitatea laterală nu depinde de cadrul
dală–stâlpi și deschiderile traveelor adiacente nu diferă cu > 25%:

    β = 1,15  (stâlp interior)   ·   1,4 (margine)   ·   1,5 (colț)

**(B) β calculat din moment**, stâlp interior dreptunghiular (ec. 6.39 + 6.41 + tab. 6.1):

> VERBATIM (§6.4.3(3), ec. 6.39): `β = 1 + k·(M_Ed/V_Ed)·(u₁/W₁)`.

cu `W₁` pentru stâlp rectangular (ec. 6.41):

    W₁ = c₁²/2 + c₁·c₂ + 4·c₂·d + 16·d² + 2·π·d·c₁     [mm²]

și `k` din tabelul 6.1 (funcție de c₁/c₂), interpolat liniar.

Pentru **stâlp circular interior** (ec. 6.42):

    β = 1 + 0,6·π·e/(D + 4d),   cu e = M_Ed/V_Ed

Dacă `M_Ed = 0` → `β = 1,0` (încărcare centrică).

### Pas 5 — Efortul unitar de străpungere `v_Ed` pe u₁ (ec. 6.38, §6.4.3(3))

> VERBATIM (ec. 6.38): `v_Ed = β·V_Ed/(u_i·d)`.

    v_Ed = β·V_Ed / (u₁·d)     [MPa]

(cu V_Ed în N, u₁ și d în mm → MPa; în aplicație V_Ed se introduce în kN și se convertește ×1000.)

### Pas 6 — Rezistența fără armături `v_Rd,c` (ec. 6.47, §6.4.4(1))

> VERBATIM (ec. 6.47): `V_Rd,c = C_Rd,c·k·(100·ρ_l·f_ck)^(1/3) + k₁·σ_cp ≥ (v_min + k₁·σ_cp)`
> cu: `f_ck` în MPa; `k = 1 + √(200/d) ≤ 2,0` cu d în mm; `ρ_l = √(ρ_ly·ρ_lz) ≤ 0,02`.
> NOTĂ: `C_Rd,c = 0,18/γ_C`; `v_min` din ec. (6.3N); `k₁ = 0,1`.

Sub-pași:
1. `k = 1 + √(200/d)`, plafonat la 2,0.
2. `ρ_l = √(ρ_ly·ρ_lz)`, plafonat la 0,02.
3. `C_Rd,c = 0,18/γ_C`.
4. `v_Rd,c = C_Rd,c·k·(100·ρ_l·f_ck)^(1/3) + k₁·σ_cp`.
5. `v_min = 0,035·k^(3/2)·√f_ck` (ec. 6.3N).
6. `v_Rd,c = max( v_Rd,c , v_min + k₁·σ_cp )`.

### Pas 7 — Rezistența maximă `v_Rd,max` (§6.4.5(3) NOTĂ)

> VERBATIM (§6.4.5(3) NOTĂ): „Valoarea recomandată este `V_Rd,max = 0,5·ν·f_cd`, în care ν este
> indicat de expresia (6.6N)." Și (ec. 6.6N): `ν = 0,6·[1 − f_ck/250]` (f_ck în MPa).

    f_cd = f_ck / γ_C          [MPa]
    ν    = 0,6·(1 − f_ck/250)  [—]
    v_Rd,max = 0,5·ν·f_cd      [MPa]

### Pas 8 — Efortul la fața stâlpului `v_Ed,0` (ec. 6.53, §6.4.5(3))

> VERBATIM (ec. 6.53): `v_Ed = β·V_Ed/(u₀·d) ≤ v_Rd,max`.

    v_Ed,0 = β·V_Ed / (u₀·d)     [MPa]

### Pas 9 — Verificări și verdict (§6.4.3(2), §6.4.5(3))

> VERBATIM (§6.4.3(2)): „(a) …efortul unitar de străpungere nu trebuie să depășească valoarea
> maximă a rezistenței la străpungere: v_Ed < v_Rd,max. (b) Nu sunt necesare armături de
> străpungere dacă: v_Ed < v_Rd,c. (c) Dacă v_Ed este mai mare ca v_Rd,c … se prevăd armături de
> străpungere conform cu 6.4.5."

Logica verdictului:
1. **Verificarea la zdrobire (față stâlp):** dacă `v_Ed,0 > v_Rd,max` → **NU TRECE** (biela se
   zdrobește; mărește placa sau stâlpul). Aceasta e condiția-plafon.
2. Altfel, dacă `v_Ed ≤ v_Rd,c` → **TRECE fără armături de străpungere**.
3. Altfel (`v_Rd,c < v_Ed ≤ v_Rd,max`) → **Necesită armături de străpungere** — dimensionare
   conform §6.4.5(1), ec. 6.52 (secț. 4.10–4.13). Aplicația calculează și
   `u_out,ef = β·V_Ed/(v_Rd,c·d)` (ec. 6.54).

---

## 4bis. Metoda de calcul — EXTINDERE v2

### Pas 4.10 — Rezistența cu armături de străpungere `v_Rd,cs` (ec. 6.52, §6.4.5(1))

> VERBATIM (ec. 6.52, §6.4.5(1)): „Atunci când sunt necesare armături de străpungere, se
> calculează conform expresiei (6.52):
> `v_Rd,cs = 0,75·v_Rd,c + 1,5·(d/s_r)·A_sw·f_ywd,ef·(1/(u₁·d))·sinα`
> în care: `A_sw` — aria armăturii de străpungere de pe un rând, din jurul stâlpului [mm²];
> `s_r` — distanța radială dintre rândurile armăturilor de străpungere [mm];
> `f_ywd,ef` — rezistența efectivă de calcul a armăturilor de străpungere, cu
> `f_ywd,ef = 250 + 0,25·d ≤ f_ywd` [MPa]; `d` — media înălțimilor utile pe direcțiile
> ortogonale [mm]; `α` — unghiul dintre armăturile de străpungere și planul dalei. Dacă se
> prevede un singur rând de bare înclinate, atunci în expresia (6.52) raportul `d/s_r` se ia 0,67."

    v_Rd,cs = 0,75·v_Rd,c + 1,5·(d/s_r)·A_sw·f_ywd,ef·sinα / (u₁·d)     [MPa]

**Dimensionare (rezolvarea pentru `A_sw`).** Aplicația inversează ec. 6.52 impunând
`v_Rd,cs ≥ v_Ed`; aria necesară pe un rând:

    A_sw,nec = (v_Ed − 0,75·v_Rd,c)·u₁·d / (1,5·(d/s_r)·f_ywd,ef·sinα)     [mm²/rând]

- `f_ywd = f_yk/γ_S` cu `γ_S = 1,15` (§2.4.2.4, tab. 2.1N); pentru `f_yk = 500` → `f_ywd = 434,78 MPa`.
- `f_ywd,ef = min(250 + 0,25·d, f_ywd)` — ec. 6.52. Pentru `d = 210` → `250 + 52,5 = 302,5 MPa`
  (< 434,78, deci guvernează 302,5). Plafonarea la `f_ywd,ef` reflectă că barele scurte de
  străpungere nu ajung la curgere completă.
- `sinα`: pentru **etrieri verticali** α = 90° → `sinα = 1` (secț. 4.11); pentru **armătură
  înclinată/bare ridicate** α uzual 45° (poate coborî la 30° la un singur rând, §9.4.3(4)),
  `sinα = sin(45°) = 0,7071` (secț. 4.12).

### Pas 4.11 — Etrieri verticali (α = 90°)

Cazul standard: rânduri periferice de etrieri închiși în jurul stâlpului. `sinα = 1`,
`d/s_r` din geometria reală a rândurilor (`s_r ≤ 0,75·d`, §9.4.3(1)). Aria pe rând `A_sw` =
(număr de ramuri pe perimetru) × aria unei bare. Aplicația dă `A_sw,nec` pe rând; proiectantul
alege diametrul și numărul de ramuri.

### Pas 4.12 — Armătură înclinată / bare ridicate (α ≠ 90°) și gujoane

**Bare ridicate (înclinate).** Barele longitudinale ridicate care traversează suprafața
încărcată sau se află la ≤ 0,25·d de aceasta (§9.4.3(3)) lucrează ca armătură de străpungere.
La **un singur rând periferic** de bare înclinate, ec. 6.52 impune `d/s_r = 0,67` (nu geometria
reală) — §6.4.5(1). Unghiul α uzual 45°; la un singur rând poate fi redus la 30° (§9.4.3(4)).

**Gujoane (dornuri cu cap — „studs / stud rails").**

> **Marcare non-normativă explicită (regula 2 din skill).** SR EN 1992-1-1:2004 **nu** conține
> formule proprii pentru sistemele comerciale de gujoane. §6.4.5(5) spune verbatim: „Atunci când
> se utilizează ca armături pentru străpungere Produse cu Marcă Înregistrată, valoarea `v_Rd,cs`
> se determină prin încercări conform Agrementului Tehnic European corespunzător." Prin urmare
> capacitatea reală a gujoanelor comerciale (cu ancorajul îmbunătățit al capului) e **guvernată de
> ETA-ul producătorului**, nu de cod.
>
> **Ce face aplicația:** tratează gujoanele ca **armătură verticală per ec. 6.52** (α = 90°,
> `sinα = 1`), ceea ce dă o **limită inferioară acoperitoare** (gujoanele reale, cu ancoraj mai
> bun, au capacitate ≥ cea calculată cu ec. 6.52). Rezultatul e marcat în UI și în breviarul PDF:
> „per ec. 6.52 (armătură verticală); capacitatea de agrement ETA poate fi superioară — a se
> confirma cu fișa tehnică a producătorului." NU se inventează un factor de spor de agrement.

### Pas 4.13 — Detalierea armăturilor de străpungere (§9.4.3)

> VERBATIM (§9.4.3(1)): „Sunt prevăzute cel puțin două rânduri de etrieri periferici …
> distanțate cu cel mult `0,75·d`. Distanța între etrieri de-a lungul unui contur se recomandă
> să nu fie mai mare de `1,5·d`, când acesta este în interiorul perimetrului de control de
> referință (situat la mai puțin de `2d`…). La exteriorul primului contur … distanța … se
> recomandă să nu fie mai mare decât `2d`."
>
> VERBATIM (§9.4.3(4)): „Distanța dintre fața reazemului … și armăturile de străpungere cele mai
> apropiate … sunt limitate la `d/2`. … Când este prevăzut un singur rând de bare ridicate,
> unghiul lor de îndoire poate fi redus la 30°."

Regulile de detaliere pe care le verifică/afișează aplicația:

| Mărime | Regulă | Sursa |
|---|---|---|
| `s_r` (radial) | `≤ 0,75·d` | §9.4.3(1) |
| `s_t` (tangențial, în interiorul u₁, `< 2d`) | `≤ 1,5·d` | §9.4.3(1) |
| `s_t` (în afara primului contur exterior) | `≤ 2·d` | §9.4.3(1) |
| prima distanță de la fața stâlpului | între `0,3·d` și `0,5·d` (`d/2`) | §9.4.3(1) fig. 9.10, (4) |
| rânduri periferice minime | ≥ 2 (etrieri); 1 la bare ridicate | §9.4.3(1) |
| ultimul contur | la ≤ `k·d` în interiorul `u_out` cu `k = 1,5` | §6.4.5(4) |

> VERBATIM (ec. 9.11, §9.4.3(2)): „aria ramurii unui etrier … `A_sw,min`, este indicată de
> expresia (9.11): `A_sw,min·(1,5·sinα + cosα)/(s_r·s_t) ≥ 0,08·√f_ck/f_yk`, în care: α — unghiul
> dintre armăturile de străpungere și armăturile principale (pentru etrieri verticali α = 90° și
> sinα = 1); `s_r` — distanța radială; `s_t` — distanța tangențială; `f_ck` — în MPa."

    A_sw,min = 0,08·√f_ck/f_yk · s_r·s_t / (1,5·sinα + cosα)     [mm²]  (aria unei ramuri)

**Perimetrul exterior `u_out,ef` (ec. 6.54, §6.4.5(4)).**

> VERBATIM (ec. 6.54): „`u_out,ef = β·V_Ed/(v_Rd,c·d)`. Cel mai îndepărtat perimetru al armăturii
> de străpungere se amplasează la o distanță mai mică sau egală cu `kd` în interiorul lui `u_out`
> … Valoarea recomandată este `k = 1,5`."

    u_out,ef = β·V_Ed/(v_Rd,c·d)     [mm]
    raza conturului exterior (rect):  r_out = (u_out,ef − 2·(c₁+c₂))/(2π)     [mm]
    ultimul rând de armături la:      ≤ r_out − 1,5·d     (măsurat de la fața stâlpului)

### Pas 4.14 — Radiere și fundații izolate: deducerea presiunii + perimetre la `a < 2d`

> VERBATIM (§6.4.2(2)): „Se consideră perimetre de calcul la o distanță mai mică de `2d` dacă
> forța concentrată este echilibrată de o presiune ridicată (de exemplu presiunea pământului pe
> o fundație)…"
>
> VERBATIM (§6.4.4(2), ec. 6.48–6.50): „Rezistența la străpungere a bazelor de stâlp se verifică
> în lungul unor perimetre de calcul situate la cel mult `2d` de la fața stâlpului. … forța ce
> acționează este: `V_Ed,red = V_Ed − ΔV_Ed`, în care `ΔV_Ed` — valoarea netă a forței de
> reacțiune verticală din interiorul perimetrului …, adică reacțiunea solului mai puțin greutatea
> proprie a fundației. `v_Rd = V_Ed,red/(u·d)` (6.49). `V_Rd = C_Rd,c·k·(100·ρ·f_ck)^(1/3)·2d/a
> ≥ v_min·2d/a` (6.50), în care `a` — distanța de la fața stâlpului la perimetrul de calcul."
>
> VERBATIM (NP 112/2014 §II.8.2(4)(b), ec. II.27): „`v_Fd = β·N_Fd/(u_i·d) ≤ v_Rd,c` … Din
> valoarea forței axiale de străpungere se poate scădea rezultanta presiunilor pe teren de pe aria
> mărginită de conturul u_i. Dacă sunt necesare armături … armături înclinate, minim trei bare
> Φ14 pe fiecare direcție, sau armături verticale … conform pct. 9.4.3 din SR EN 1992-1-1."

Metoda (per perimetru la distanța `a` de fața stâlpului, `0 < a ≤ 2d`):

1. Perimetrul: `u(a) = 2·(c₁+c₂) + 2π·a` (rect) sau `u(a) = π·(D + 2a)` (circular).
2. Aria interioară a conturului: `A(a) = c₁·c₂ + 2·(c₁+c₂)·a + π·a²` (rect) —
   colțuri rotunjite cu rază `a`, consecvent cu geometria perimetrului u₁ (fig. 6.13).
3. Reacțiunea netă a terenului în interior: `ΔV_Ed = p_net·A(a)`, cu `p_net` presiunea netă de
   calcul pe teren (reacțiunea solului minus greutatea proprie a fundației) [N/mm²].
4. Forța redusă: `V_Ed,red = V_Ed − ΔV_Ed` (ec. 6.48).
5. Efortul: `v_Ed(a) = β·V_Ed,red/(u(a)·d)` (ec. 6.49 + β din 6.4.3).
6. Rezistența sporită: `v_Rd(a) = max(C_Rd,c·k·(100·ρ_l·f_ck)^(1/3), v_min)·(2d/a)` (ec. 6.50).
7. **Perimetrul critic:** se iterează `a ∈ (0; 2d]` și se ia `a` care **maximizează raportul**
   `v_Ed(a)/v_Rd(a)`. Verdict: dacă raportul max > 1 → necesită armături (sau talpă mai groasă);
   altfel trece. Aplicația scanează `a` pe o grilă fină (N = 2000 pași) — determinist.

> **Capcană (marcată).** Aproape de stâlp `2d/a` crește nelimitat, dar și `ΔV_Ed` scade (aria mică),
> deci raportul are un maxim interior — de aici iterarea. La `a → 2d` reacțiunea terenului poate
> echilibra aproape complet forța (`V_Ed,red → 0`), de aceea perimetrul critic e adesea **interior**,
> nu la `2d`. Nu presupune că `2d` e cazul cel mai defavorabil.

**Excentricitate (ec. 6.51).** La încărcare excentrică pe fundație:
`v_Ed = V_Ed,red/(u·d)·[1 + k·M_Ed·u/(V_Ed,red·W)]` (ec. 6.51), cu `k` din tab. 6.1 și `W` similar
lui `W₁` dar pentru perimetrul `u`. Aplicația folosește forma cu `β` (ec. 6.49 × β), echivalentă
pentru β constant; pentru β variabil pe perimetru se marchează ca simplificare.

### Pas 4.15 — Capete de pereți (arie încărcată alungită)

Un capăt de perete rezemat pe radier = **arie încărcată alungită** `c₁ × c₂` cu `c₂ ≫ c₁`
(`c₁` = grosimea peretelui, `c₂` = lungimea capătului rezemat). Aplicația tratează perimetrul ca
la o arie dreptunghiulară interioară:

    u₀ = 2·(c₁ + c₂)                 [mm]   (fața ariei încărcate)
    u₁ = 2·(c₁ + c₂) + 4π·d          [mm]   (contur la 2d, colțuri rotunjite — fig. 6.13)

`β` recomandat: pentru capăt de perete la **marginea** radierului se folosește `β = 1,4`
(fig. 6.21N, ca la stâlp marginal); pentru capăt **interior** `β = 1,15`. `v_Ed = β·V_Ed/(u₁·d)`.

> **Limitare/interpretare (marcată explicit — regula 3 din skill).** EC2 §6.4.3(4)/(5) tratează
> perimetrul redus `u₁*` pentru **stâlpi** marginali/de colț și tab. 6.1 e definit pentru arii
> **dreptunghiulare** (raport `c₁/c₂` până la ≥ 3,0). Pentru arii **foarte alungite** (perete lung),
> literatura EC2 recomandă limitarea lungimii laturii lungi a perimetrului la `≤ 3·d` de fiecare
> capăt al ariei (perimetrul se saturează), pentru că străpungerea se concentrează la capete.
> **Vault-ul nu conține o clauză canonică cu acest plafon numeric explicit** pentru arii alungite,
> deci aplicația:
> - calculează `u₀`/`u₁` cu formula dreptunghiulară completă (acoperitoare pentru `v_Ed`, care
>   scade când `u` e mai mare — **nu** e neapărat de partea siguranței dacă perimetrul real e mai
>   scurt);
> - **avertizează** când `c₂/c₁ > 4` (arie alungită): „verifică local la capetele peretelui;
>   perimetrul poate fi mai scurt decât cel dreptunghiular — vezi §6.4.3(4) și literatura EC2";
> - nu inventează un plafon numeric neconținut în normativ. Verificarea locală detaliată la capăt
>   rămâne responsabilitatea proiectantului.

---

## 5. Coeficienți și tabele

### Tabelul 6.1 — Valorile lui `k` pentru arii încărcate rectangulare (§6.4.3(3))

> Transcris INTEGRAL din canonical.

| `c₁/c₂` | ≤ 0,5 | 1,0 | 2,0 | ≥ 3,0 |
|---|---|---|---|---|
| `k` | 0,45 | 0,60 | 0,70 | 0,80 |

**Interpolare:** EC2 nu prescrie explicit regula de interpolare între valorile tabelului 6.1.
**Convenție de implementare:** interpolare liniară între punctele tabelate; sub 0,5 → 0,45;
peste 3,0 → 0,80 (plafonare la capete, cum sugerează notațiile „≤ 0,5" și „≥ 3,0").

### Coeficienți ficși / recomandați

| Coeficient | Valoare | Sursa |
|---|---|---|
| `C_Rd,c` | 0,18/γ_C = 0,12 (la γ_C=1,5) | §6.4.4(1) NOTĂ |
| `k₁` (străpungere) | 0,1 | §6.4.4(1) NOTĂ |
| `γ_C` (permanent/tranzitoriu) | 1,5 | tab. 2.1N §2.4.2.4 |
| `γ_C` (accidental) | 1,20 | tab. 2.1N §2.4.2.4 |
| `β` recomandat interior | 1,15 | fig. 6.21N §6.4.3(6) |
| `β` recomandat margine | 1,4 | fig. 6.21N §6.4.3(6) |
| `β` recomandat colț | 1,5 | fig. 6.21N §6.4.3(6) |
| `θ` (unghi con străpungere) | arctan(1/2) = 26,6° | fig. 6.12 §6.4.1 |
| `γ_S` (coef. parțial armătură) | 1,15 | tab. 2.1N §2.4.2.4 |
| `d/s_r` la un singur rând de bare înclinate | 0,67 | ec. 6.52 §6.4.5(1) |
| `k` (perimetru exterior u_out) | 1,5 | §6.4.5(4) NOTĂ |
| `s_r` max (radial) | 0,75·d | §9.4.3(1) |
| `s_t` max (tangențial, în u₁) | 1,5·d | §9.4.3(1) |
| `s_t` max (în afara primului contur) | 2·d | §9.4.3(1) |
| prima distanță de la stâlp | 0,3·d … 0,5·d | §9.4.3(1),(4) |
| α min la un singur rând de bare ridicate | 30° | §9.4.3(4) |
| coef. ec. 9.11 (A_sw,min) | 0,08 | ec. 9.11 §9.4.3(2) |
| `β` fundație izolată (NP 112) central / restul | 1,15 / 1,5 | NP 112 §II.6.1.1(c) |
| min bare înclinate la radier (NP 112) | 3×Φ14 / direcție | NP 112 §II.8.2(4)(b) |

---

## 6. Domenii de valabilitate și limite

| Mărime | Min | Max | Sursa / motiv |
|---|---|---|---|
| `f_ck` | 12 MPa | 90 MPa | EC2 tab. 3.1 (clase C12/15…C90/105); peste 50 MPa aplicația avertizează (beton de înaltă rezistență, verificări suplimentare) |
| `d` | 50 mm | 1000 mm | plauzibilitate placă; sub ~120 mm avertizare |
| `ρ_l` | — | **0,02** | plafon explicit §6.4.4(1): `ρ_l ≤ 0,02` |
| `k` | — | **2,0** | plafon explicit §6.4.4(1): `k ≤ 2,0` |
| `σ_cp` | 0 | ~0,2·f_cd | precomprimare; uzual 0 |
| `γ_C` | 1,0 | 1,5 | tab. 2.1N |
| `c₁/c₂` | orice | orice | tab. 6.1 plafonat la [0,5 ; 3,0] pentru k |

Condiții de aplicabilitate ale metodei:
- Placă plină, stâlp **interior**, aria încărcată = secțiunea stâlpului.
- Perimetrul u₁ la 2d se aplică integral (fără reduceri de margine/colț/gol).
- Pentru β simplificat (1,15): valabil doar dacă stabilitatea laterală nu depinde de cadrul
  dală–stâlpi și deschiderile adiacente nu diferă cu > 25% (§6.4.3(6)).

La marginea domeniului: `k` și `ρ_l` se plafonează (nu se extrapolează); `f_ck > 50` produce
avertisment; geometrie negativă/zero → eroare.

---

## 7. Figuri

| Figură | Fișier | Ce arată | Unde apare în aplicație |
|---|---|---|---|
| Fig. 6.12 | `figuri/fig-6-12.png` | Modelul de străpungere: con la θ=26,6°, perimetrul u₁ la 2d, aria încărcată A_load | Hero — schema fenomenului |
| Fig. 6.13 | `figuri/fig-6-13.png` | Tipuri de perimetre de calcul u₁ în jurul ariilor încărcate (colțuri rotunjite la 2d) | Panou „perimetru de calcul" |
| Fig. 6.19 | `figuri/fig-6-19.png` | Repartiția eforturilor de forfecare din moment neechilibrat (definiția W₁) | Secțiune „Ce era asta? — β și W₁" |
| Fig. 6.22 | `figuri/fig-6-22.png` | Perimetre de calcul u_out / u_out,ef pentru stâlpi interiori (când sunt armături) | Panou armare — perimetrul exterior |
| Fig. 9.10 | `figuri/fig-9-10.png` | Dispunerea armăturilor de străpungere: a) etrieri (s_r ≤ 0,75d, prima dist. 0,3–0,5d); b) bare ridicate | Panou armare — detaliere §9.4.3 |
| Fig. 6.20 | `figuri/fig-6-20.png` | Perimetrul redus u₁* la stâlpi marginali / de colț (referință capăt de perete) | Panou capăt de perete |

Toate din SR EN 1992-1-1:2004, §6.4/§9.4, `attachments/SR-EN-1992-1-1_2004/`.

---

## 8. Cazuri particulare și capcane

- **k₁ = 0,1 la străpungere, NU 0,15.** La forța tăietoare §6.2.2 coeficientul efortului axial e
  0,15; la străpungere §6.4.4(1) e 0,1. Confuzie tipică.
- **ρ_l = medie geometrică** √(ρ_ly·ρ_lz), NU media aritmetică. Și e plafonat la 0,02.
- **k plafonat la 2,0.** Pentru d ≤ 200 mm, √(200/d) ≥ 1 → k ar depăși 2,0; se ia 2,0. Pentru
  plăci uzuale (d ≈ 180–250 mm) k e adesea chiar 2,0 sau aproape.
- **Unități:** f_ck, v_Rd,c, v_Ed toate în **MPa = N/mm²**. V_Ed în aplicație e în kN → ×1000 la N.
  v_Ed = β·V_Ed/(u₁·d) dă direct MPa dacă V_Ed e în N și u₁, d în mm.
- **C_Rd,c depinde de γ_C.** 0,18/1,5 = 0,12 la SLU permanent; la accidental γ_C=1,20 →
  C_Rd,c = 0,15. Aplicația recalculează C_Rd,c din γ_C introdus.
- **v_Rd,c are prag inferior v_min.** Nu uita `max(…, v_min + k₁·σ_cp)` — la armare mică formula
  principală poate coborî sub v_min.
- **v_Rd,max e verificarea de zdrobire**, se face pe u₀ (fața stâlpului), nu pe u₁. Dacă cade
  aici, armăturile de străpungere nu ajută — trebuie mărită secțiunea.
- **β = 1,0 doar la încărcare perfect centrică** (M_Ed=0). În realitate aproape mereu există
  moment; folosește β recomandat (1,15) sau calculat.
- **f_ywd,ef ≠ f_ywd.** La armătura de străpungere se folosește rezistența *efectivă*
  `f_ywd,ef = 250 + 0,25·d`, plafonată la `f_ywd = f_yk/1,15`. Pentru plăci uzuale
  (d ≈ 180–260 mm) guvernează `250 + 0,25·d` (≈ 295–315 MPa), nu `f_ywd`. Confuzie tipică:
  a folosi direct 435 MPa duce la sub-armare.
- **d/s_r = 0,67 doar la un singur rând de bare înclinate** (ec. 6.52). La etrieri (rânduri
  multiple) `d/s_r` e geometria reală, cu `s_r ≤ 0,75·d`.
- **Gujoane: capacitatea reală ≥ ec. 6.52.** Sistemele comerciale (dornuri cu cap) au ancoraj
  mai bun și capacitate de agrement (ETA) superioară; aplicația le tratează acoperitor ca
  armătură verticală per ec. 6.52 (§6.4.5(5)). Nu presupune că valoarea din aplicație e cea de
  proiectat cu produsul comercial — confruntă cu fișa ETA.
- **Fundații: nu presupune că perimetrul la 2d e cel critic.** Din cauza factorului `2d/a` și a
  deducerii `ΔV_Ed` care crește cu aria, raportul `v_Ed/v_Rd` are maxim **interior** — iterează `a`.
- **Presiunea terenului: netă, nu brută.** `ΔV_Ed` = reacțiunea solului **minus** greutatea
  proprie a fundației (§6.4.4(2)). Introdu `p_net` deja net. Unități: `p_net` în kPa = kN/m²;
  în motor se convertește la N/mm² (÷1000).
- **Capăt de perete: perimetrul dreptunghiular complet NU e mereu de partea siguranței.** La arie
  alungită străpungerea se concentrează la capete; perimetrul real poate fi mai scurt decât
  `2·(c₁+c₂)+4πd`, deci `v_Ed` real poate fi mai mare. Aplicația avertizează la `c₂/c₁ > 4`.

---

## 9. Surse complementare (nenormative)

- **Gujoane / dornuri cu cap (studs, „stud rails").** Capacitatea de proiectare a sistemelor
  comerciale se ia din **Agrementul Tehnic European (ETA)** al producătorului (ex. Halfen HDB,
  Peikko PSB, Schöck) — nu din SR EN 1992-1-1, conform §6.4.5(5). *Sursă complementară,
  nenormativă:* această mențiune orientează proiectantul spre documentul de agrement; aplicația
  **nu** implementează valori din ETA-uri (nu sunt în vault) și tratează gujoanele acoperitor per
  ec. 6.52. URL-uri neincluse (variază pe producător/versiune de agrement).
- **Limitarea perimetrului pentru arii încărcate alungite** (capete de pereți). *Sursă
  complementară, nenormativă:* practica EC2 / literatura de specialitate (ex. manuale de
  proiectare EC2, „Designers' Guide to EN 1992-1-1") recomandă limitarea lungimii laturilor lungi
  ale perimetrului la `≤ 3·d` de la fiecare capăt al ariei. **Nu e o clauză canonică din vault**,
  deci nu intră în motor ca formulă fixă; e folosită doar ca prag de **avertizare** (`c₂/c₁ > 4`).
  Normativul (EC2/NP 112) câștigă în caz de conflict.

---

## 10. Bibliografie

Toate din vault, `canonical/SR-EN-1992-1-1_2004/clauses/`:

- **§6.4.1** — model de străpungere, fig. 6.12 — `clauses/6.4.1.md`.
- **§6.4.2** — perimetru u₁ la 2d, ec. 6.32, fig. 6.13 — `clauses/6.4.2.md`.
- **§6.4.3** — v_Ed (ec. 6.38), β (ec. 6.39–6.46), W₁ (ec. 6.41), tab. 6.1, verificări (2) — `clauses/6.4.3.md`.
- **§6.4.4** — v_Rd,c (ec. 6.47), C_Rd,c, k₁=0,1, tălpi (ec. 6.48–6.51) — `clauses/6.4.4.md`.
- **§6.4.5** — v_Rd,max (§(3) NOTĂ), u₀, u_out,ef (ec. 6.54), armături (ec. 6.52) — `clauses/6.4.5.md`.
- **§6.2.2** — v_min (ec. 6.3N), ν (ec. 6.6N) — `clauses/6.2.2.md`.
- **§2.4.2.4** — γ_C, tab. 2.1N — `clauses/2.4.2.4.md`.
- Interpretativ §6.4.4 (reper numeric verificat) — `standards/SR-EN-1992-1-1_2004/clauses/6.4.4.md`.
