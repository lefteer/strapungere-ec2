# Teste golden — Verificarea la străpungere (SR EN 1992-1-1:2004, §6.4)

Cazuri calculate de mână cu Python (min. 6 cifre semnificative la intermediari). Convenția de
unități: `V_Ed` [kN], `M_Ed` [kNm], lungimi [mm], `f_ck`/eforturi [MPa]. În motor `V_Ed`
se convertește ×1000 la N, iar `v_Ed = β·V_Ed/(u·d)` dă direct MPa.

Formulele aplicate (toate verificate pe canonical):
- `d = (d_y+d_z)/2` (ec. 6.32, §6.4.2(1))
- rect: `u₀ = 2(c₁+c₂)`, `u₁ = 2(c₁+c₂) + 4πd`; circ: `u₀ = πD`, `u₁ = π(D+4d)` (§6.4.2(1), §6.4.5(3))
- `β = 1 + k_tab·(M_Ed/V_Ed)·(u₁/W₁)` (ec. 6.39, rect), `W₁ = c₁²/2 + c₁c₂ + 4c₂d + 16d² + 2πdc₁` (ec. 6.41);
  circ: `β = 1 + 0,6π·e/(D+4d)` (ec. 6.42), `e = M_Ed/V_Ed`
- `v_Ed = β·V_Ed/(u₁·d)` (ec. 6.38); `v_Ed,0 = β·V_Ed/(u₀·d)` (ec. 6.53)
- `k = min(1+√(200/d), 2,0)`; `ρ_l = min(√(ρ_ly·ρ_lz), 0,02)`; `C_Rd,c = 0,18/γ_C`; `k₁ = 0,1`
- `v_Rd,c = max( C_Rd,c·k·(100·ρ_l·f_ck)^(1/3) + k₁·σ_cp , v_min + k₁·σ_cp )`, `v_min = 0,035·k^(3/2)·√f_ck` (ec. 6.47, 6.3N)
- `f_cd = f_ck/γ_C`; `ν = 0,6·(1−f_ck/250)`; `v_Rd,max = 0,5·ν·f_cd` (§6.4.5(3), ec. 6.6N)
- verdict: dacă `v_Ed,0 > v_Rd,max` → NU TRECE; altfel `v_Ed ≤ v_Rd,c` → TRECE fără armături;
  altfel → necesită armături de străpungere.

Formule EXTINDERE v2 (verificate pe canonical):
- **Armare** (ec. 6.52): `A_sw,nec = (v_Ed − 0,75·v_Rd,c)·u₁·d / (1,5·(d/s_r)·f_ywd,ef·sinα)`;
  `f_ywd,ef = min(250+0,25·d, f_yk/1,15)`; etrieri α=90° (`sinα=1`), bare înclinate α=45°
  (`d/s_r=0,67` la un singur rând, ec. 6.52); `A_sw,min = 0,08·√f_ck/f_yk·s_r·s_t/(1,5·sinα+cosα)`
  (ec. 9.11); `u_out,ef = β·V_Ed/(v_Rd,c·d)` (ec. 6.54).
- **Radier/fundație** (ec. 6.48–6.50 + NP 112 II.27): per perimetru la `a` de fața stâlpului,
  `u(a)=2(c₁+c₂)+2πa`, `A(a)=c₁c₂+2(c₁+c₂)a+πa²`, `ΔV_Ed=p_net·A(a)`, `V_Ed,red=V_Ed−ΔV_Ed`,
  `v_Ed=β·V_Ed,red/(u·d)`, `v_Rd=max(base,v_min)·(2d/a)`; se iterează `a∈(0;2d]` (grilă N=2000)
  și se ia `a` cu raportul `v_Ed/v_Rd` maxim (perimetru critic).
- **Capăt de perete**: arie alungită `c₁×c₂` (c₂≫c₁), `u₀=2(c₁+c₂)`, `u₁=2(c₁+c₂)+4πd`,
  β recomandat 1,4 (margine) / 1,15 (interior); avertizare la `c₂/c₁ > 4`.

---

## Caz 1 — VALIDARE pe exemplul din wiki (interpretiv §6.4.4)

**Cea mai tare validare:** nota interpretativă `standards/…/6.4.4.md` dă exact acest reper.
Date: C30/37 (`f_ck=30`), `d=200 mm`, `ρ_l=0,01` (1%), `σ_cp=0`, stâlp 300×300, `V_Ed=1000 kN`,
`M_Ed=0` (`β=1,0`), `γ_C=1,5`.

- `d = 200` mm
- `k = 1 + √(200/200) = 2,000000` (plafon 2,0) — nota zice k=2,0 ✓
- `(100·0,01·30)^(1/3) = 3,107233` — nota zice 3,107 ✓
- `C_Rd,c = 0,18/1,5 = 0,120000`
- `v_Rd,c(princ) = 0,12·2,0·3,107233 = 0,745736` MPa — nota zice 0,746 ✓
- `v_min = 0,035·2,0^1,5·√30 = 0,542218` MPa < 0,745736 ✓ — nota zice 0,542 ✓
- `v_Rd,c = 0,745736` MPa
- `u₁ = 2·(300+300) + 4π·200 = 3713,274123` mm
- `v_Ed = 1,0·1000000/(3713,274123·200) = 1,346521` MPa
- `f_cd = 20`, `ν = 0,6·(1−30/250) = 0,528`, `v_Rd,max = 0,5·0,528·20 = 5,280000` MPa
- `u₀ = 1200`, `v_Ed,0 = 1,0·1000000/(1200·200) = 4,166667` MPa < 5,28 (nu se zdrobește)
- **Verdict:** v_Ed=1,347 > v_Rd,c=0,746 → **necesită armături de străpungere**

## Caz 2 — nominal, stâlp interior dreptunghiular, β recomandat

Date: C25/30, stâlp 400×400, placă h=250, `d_y=215`, `d_z=205`, `ρ_ly=ρ_lz=0,008`, `σ_cp=0`,
`V_Ed=900 kN`, `M_Ed=0`, `β=1,15` (recomandat interior), `γ_C=1,5`.

- `d = (215+205)/2 = 210` mm
- `k = 1 + √(200/210) = 1,975900`
- `ρ_l = √(0,008·0,008) = 0,008000`
- `u₀ = 2·(400+400) = 1600`; `u₁ = 1600 + 4π·210 = 4238,937829` mm
- `v_Rd,c = 0,12·1,975900·(100·0,008·25)^(1/3) = 0,643610` MPa (> v_min=0,486055)
- `v_Ed = 1,15·900000/(4238,937829·210) = 1,162690` MPa
- `v_Ed,0 = 1,15·900000/(1600·210) = 3,080357` MPa
- `ν=0,540`, `f_cd=16,666667`, `v_Rd,max = 4,500000` MPa
- **Verdict:** v_Ed=1,163 > v_Rd,c=0,644, dar v_Ed,0=3,080 < v_Rd,max=4,5 → **necesită armături**

## Caz 3 — stâlp interior CIRCULAR, β calculat din moment (ec. 6.42)

Date: C30/37, `D=450`, placă `d_y=d_z=230`, `ρ_ly=0,012`, `ρ_lz=0,010`, `σ_cp=0`,
`V_Ed=1200 kN`, `M_Ed=80 kNm`, `γ_C=1,5`.

- `d = 230` mm; `e = M_Ed/V_Ed = 80/1200 = 0,066667 m = 66,6667 mm`
- `β = 1 + 0,6π·66,6667/(450 + 4·230) = 1 + 0,6π·66,6667/1370 = 1,091725`
- `k = 1 + √(200/230) = 1,932505`
- `ρ_l = √(0,012·0,010) = 0,010954`
- `u₀ = π·450 = 1413,716694`; `u₁ = π·(450+4·230) = π·1370 = 4303,981935` mm
- `v_Rd,c = 0,12·1,932505·(100·0,010954·30)^(1/3) = 0,742801` MPa (> v_min=0,515003)
- `v_Ed = 1,091725·1200000/(4303,981935·230) = 1,323416` MPa
- `v_Ed,0 = 1,091725·1200000/(1413,716694·230) = 4,029066` MPa
- `v_Rd,max = 5,280000` MPa
- **Verdict:** v_Ed=1,323 > v_Rd,c=0,743 → **necesită armături** (v_Ed,0=4,03 < 5,28, nu se zdrobește)

## Caz 4 — stâlp dreptunghiular alungit, β calculat (ec. 6.39 + 6.41 + tab. 6.1)

Date: C25/30, stâlp 300×500 (`c₁=300 ‖ excentr.`, `c₂=500`), placă `d_y=d_z=210`,
`ρ_ly=ρ_lz=0,006`, `σ_cp=0`, `V_Ed=1100 kN`, `M_Ed=150 kNm`, `γ_C=1,5`.

- `d = 210` mm; `c₁/c₂ = 0,6` → `k_tab61 = 0,45 + (0,6−0,5)/(1,0−0,5)·(0,60−0,45) = 0,480000`
- `W₁ = 300²/2 + 300·500 + 4·500·210 + 16·210² + 2π·210·300`
     `= 45000 + 150000 + 420000 + 705600 + 395840,674 = 1716440,674` mm²
- `u₁ = 2·(300+500) + 4π·210 = 1600 + 2638,937829 = 4238,937829` mm
- `β = 1 + 0,480·(150/1100)·(4238,937829/1716440,674) = 1 + 0,480·0,136364·0,0024697 = 1,161647`
- `k = 1,975900`; `ρ_l = 0,006000`
- `u₀ = 1600`
- `v_Rd,c = 0,12·1,975900·(100·0,006·25)^(1/3) = 0,584759` MPa (> v_min=0,486055)
- `v_Ed = 1,161647·1100000/(4238,937829·210) = 1,435458` MPa
- `v_Ed,0 = 1,161647·1100000/(1600·210) = 3,803012` MPa
- `v_Rd,max = 4,500000` MPa
- **Verdict:** v_Ed=1,435 > v_Rd,c=0,585 → **necesită armături**

## Caz 5 — TRECE fără armături (ramura „v_Ed ≤ v_Rd,c")

Date: C30/37, stâlp 500×500, placă groasă h=350, `d_y=d_z=310`, `ρ_ly=ρ_lz=0,015`, `σ_cp=0`,
`V_Ed=550 kN`, `M_Ed=0`, `β=1,15`, `γ_C=1,5`.

- `d = 310` mm
- `k = 1 + √(200/310) = 1,803219`
- `ρ_l = 0,015000`
- `u₀ = 2000`; `u₁ = 2000 + 4π·310 = 5895,574890` mm
- `v_Rd,c = 0,12·1,803219·(100·0,015·30)^(1/3) = 0,769663` MPa (> v_min=0,464196)
- `v_Ed = 1,15·550000/(5895,574890·310) = 0,346077` MPa
- `v_Ed,0 = 1,15·550000/(2000·310) = 1,020161` MPa < v_Rd,max
- `v_Rd,max = 5,280000` MPa
- **Verdict:** v_Ed=0,346 ≤ v_Rd,c=0,770 → **TRECE fără armături de străpungere** ✓

---

# EXTINDERE v2 — cazuri noi (câte unul pe fiecare ramură nouă)

## Caz 6 — ARMARE cu ETRIERI VERTICALI (ec. 6.52, α=90°, `sinα=1`)

Bază: C25/30, stâlp 400×400, placă `d_y=215`, `d_z=205` → `d=210`, `ρ_ly=ρ_lz=0,008`, `σ_cp=0`,
`V_Ed=1400 kN`, `M_Ed=0`, `β=1,15`, `γ_C=1,5`. Armare: `f_yk=500`, `s_r=150`, `s_t=300`, `α=90°`.

- `d=210`; `k=1+√(200/210)=1,975900`; `ρ_l=0,008000`; `C_Rd,c=0,120000`
- `v_Rd,c=0,12·1,975900·(100·0,008·25)^(1/3)=0,643610` MPa
- `u₁=1600+4π·210=4238,937829`; `u₀=1600`
- `v_Ed=1,15·1400000/(4238,937829·210)=1,808629` MPa (> v_Rd,c → **necesită armături**)
- `v_Ed,0=1,15·1400000/(1600·210)=4,791667` MPa; `v_Rd,max=0,5·0,54·16,6667=4,500000` MPa
  → **ATENȚIE: v_Ed,0=4,792 > v_Rd,max=4,5 → biela se zdrobește la fața stâlpului!**
  (caz didactic: armătura NU rezolvă zdrobirea; motorul semnalează „NU TRECE la u₀". Se calculează
  totuși A_sw informativ pentru a arăta formula.)
- `f_ywd=500/1,15=434,782609`; `f_ywd,ef=min(250+0,25·210, 434,783)=min(302,5; 434,783)=302,500000` MPa
- `d/s_r=210/150=1,4`; `sinα=1`
- `A_sw,nec=(1,808629−0,75·0,643610)·4238,937829·210/(1,5·1,4·302,5·1)=1858,0162` mm²/rând
- `A_sw,min=0,08·√25/500·150·300/(1,5·1+0)=24,0000` mm² (per ramură)
- `u_out,ef=1,15·1400000/(0,643610·210)=11911,972792` mm

## Caz 7 — ARMĂTURĂ ÎNCLINATĂ / bare ridicate (un singur rând, `d/s_r=0,67`, α=45°)

Aceeași bază ca Caz 6 (d=210, v_Ed=1,808629, v_Rd,c=0,643610, u₁=4238,937829), dar bare ridicate:
`α=45°`, un singur rând periferic → `d/s_r=0,67` (ec. 6.52).

- `sinα=sin(45°)=0,707107`; `f_ywd,ef=302,500000` MPa
- `A_sw,nec=(1,808629−0,75·0,643610)·4238,937829·210/(1,5·0,67·302,5·0,707107)=5490,5738` mm²
  (un singur rând; aria mai mare pentru că unghiul reduce componenta verticală, iar `d/s_r=0,67`
  penalizează un singur rând față de etrieri multipli)

## Caz 8 — RADIER cu DEDUCEREA PRESIUNII TERENULUI (ec. 6.48/6.50, iterare `a<2d`)

EC2 §6.4.4(2) + NP 112 §II.8.2(4)(b). Zonă de radier în jurul unui stâlp interior. C25/30,
stâlp 600×600, radier `d=450` (h≈520), `ρ_l=0,008`, `N_Fd=2200 kN`, `β=1,15`, presiunea netă de
calcul pe teren `p_net=180 kPa=0,18 N/mm²`, `γ_C=1,5`.

- `d=450`; `k=1+√(200/450)=1,666667`; `C_Rd,c=0,120000`; `ρ_l=0,008`
- `base=0,12·1,666667·(100·0,008·25)^(1/3)=0,542884`; `v_min=0,035·1,666667^1,5·√25=0,376540`
  → `v_Rd,c(base)=0,542884` MPa
- Iterare `a∈(0;900]` (2d=900): raportul `v_Ed/v_Rd` maxim la **`a=594,45 mm`**:
  - `A(a)=600·600 + 2·1200·594,45 + π·594,45² = 2896827,1` mm²
  - `ΔV_Ed=0,18·2896827,1=521428,9 N=521,4289 kN`
  - `V_Ed,red=2200−521,4289=1678,5711 kN`
  - `u(a)=2400+2π·594,45=6135,04 mm`
  - `v_Ed=1,15·1678571,1/(6135,04·450)=0,699210` MPa
  - `v_Rd=0,542884·(2·450/594,45)=0,821928` MPa
  - **raport=0,850690 ≤ 1 → TRECE fără armături** (perimetrul critic e interior, nu la 2d)

## Caz 9 — CAPĂT DE PERETE (arie încărcată alungită)

C30/37, capăt de perete `c₁=250` (grosime perete) × `c₂=1200` (lungime capăt rezemat), placă
radier `d_y=d_z=240` → `d=240`, `ρ_l=0,010`, `V_Ed=1500 kN`, `M_Ed=0`, `β=1,4` (margine
recomandat), `γ_C=1,5`. `c₂/c₁=4,8 > 4` → aplicația **avertizează** (arie alungită).

- `d=240`; `k=1+√(200/240)=1,912871`; `ρ_l=0,010`
- `v_Rd,c=0,12·1,912871·(100·0,010·30)^(1/3)=0,713248` MPa
- `u₀=2·(250+1200)=2900`; `u₁=2900+4π·240=5915,929` mm
- `v_Ed=1,4·1500000/(5915,929·240)=1,479058` MPa (> v_Rd,c → necesită armături)
- `v_Ed,0=1,4·1500000/(2900·240)=3,017241` MPa; `v_Rd,max=0,5·0,528·20=5,280000` MPa (v_Ed,0 < v_Rd,max OK)
- **Verdict:** v_Ed=1,479 > v_Rd,c=0,713 → **necesită armături** + avertisment arie alungită

---

## Format JSON pentru `GOLDEN_TESTS` (motor)

Intrarea funcției `ENGINE.strapungere(input)` folosește cheile:
`shape` ("rect"|"circ"), `c1`,`c2`,`D` [mm], `dy`,`dz` [mm], `fck` [MPa], `gammaC`,
`rho_ly`,`rho_lz`, `sigma_cp` [MPa], `VEd` [kN], `MEd` [kNm], `betaMode` ("fixed"|"calc"),
`betaFixed`. Ieșirea conține `value` (v_Rd,c), `verdict`, și `intermediari.{d,u0,u1,beta,k,rho_l,
v_Ed,v_Ed0,vRdc,vmin,vRdmax,fcd,nu}`.

Funcții EXTINDERE v2:
- `ENGINE.armare(input)` — pe lângă cheile de mai sus adaugă `mode` ("etrieri"|"inclinate"|"gujoane"),
  `fyk` [MPa], `sr`,`st` [mm], `alpha` [°]. Ieșire: `value`=`A_sw,nec`, `intermediari.{d,vRdc,vEd,
  vEd0,vRdmax,u1,fywd,fywd_ef,dsr,sina,Asw_nec,Asw_min,u_out}`, `verdict`.
- `ENGINE.radier(input)` — chei: `shape`,`c1`,`c2`,`D`,`dy`,`dz`,`fck`,`gammaC`,`rho_ly`,`rho_lz`,
  `VEd` [kN], `p_net` [kPa], `betaMode`,`betaFixed`. Ieșire: `value`=raport max, `intermediari.{d,k,
  vRdc_base,a_crit,u_crit,dV,VEd_red,vEd,vRd}`, `verdict`.
- `ENGINE.perete(input)` — arie alungită; aceleași chei ca `strapungere` (shape="rect", c2≫c1).
  Ieșire ca `strapungere` + `intermediari.alungit` (bool, avertisment `c₂/c₁>4`).

Testele golden verifică rezultatul final + intermediari-cheie (β, k, d, u₁, v_Ed, v_Rd,c, v_Rd,max,
A_sw, a_crit, V_Ed,red):

```json
[
  { "name": "Caz 1 — validare exemplu wiki C30/37 d=200 ρ=1%",
    "ref": "golden-tests.md §1 · SR EN 1992-1-1 §6.4.4 + interpretiv 6.4.4",
    "fn": "strapungere",
    "in": {"shape":"rect","c1":300,"c2":300,"D":null,"dy":200,"dz":200,"fck":30,"gammaC":1.5,
           "rho_ly":0.01,"rho_lz":0.01,"sigma_cp":0,"VEd":1000,"MEd":0,"betaMode":"fixed","betaFixed":1.0},
    "out": {"value":0.745736,"intermediari.d":200,"intermediari.k":2.0,"intermediari.u1":3713.274123,
            "intermediari.v_Ed":1.346521,"intermediari.vmin":0.542218,"intermediari.vRdmax":5.28,
            "verdict":"armaturi"},
    "tol": 1e-4 },
  { "name": "Caz 2 — nominal C25/30 400x400 β=1,15",
    "ref": "golden-tests.md §2 · §6.4.4 + §6.4.3(6)",
    "fn": "strapungere",
    "in": {"shape":"rect","c1":400,"c2":400,"D":null,"dy":215,"dz":205,"fck":25,"gammaC":1.5,
           "rho_ly":0.008,"rho_lz":0.008,"sigma_cp":0,"VEd":900,"MEd":0,"betaMode":"fixed","betaFixed":1.15},
    "out": {"value":0.643610,"intermediari.d":210,"intermediari.k":1.975900,"intermediari.u1":4238.937829,
            "intermediari.v_Ed":1.162690,"intermediari.vRdmax":4.5,"verdict":"armaturi"},
    "tol": 1e-4 },
  { "name": "Caz 3 — circular D450 β calculat (ec. 6.42)",
    "ref": "golden-tests.md §3 · §6.4.3(3) ec. 6.42 + §6.4.4",
    "fn": "strapungere",
    "in": {"shape":"circ","c1":null,"c2":null,"D":450,"dy":230,"dz":230,"fck":30,"gammaC":1.5,
           "rho_ly":0.012,"rho_lz":0.010,"sigma_cp":0,"VEd":1200,"MEd":80,"betaMode":"calc"},
    "out": {"value":0.742801,"intermediari.d":230,"intermediari.beta":1.091725,"intermediari.u1":4303.981935,
            "intermediari.v_Ed":1.323416,"verdict":"armaturi"},
    "tol": 1e-4 },
  { "name": "Caz 4 — rect 300x500 β calculat (ec. 6.39+6.41+tab.6.1)",
    "ref": "golden-tests.md §4 · §6.4.3(3) ec. 6.39/6.41 + tab. 6.1",
    "fn": "strapungere",
    "in": {"shape":"rect","c1":300,"c2":500,"D":null,"dy":210,"dz":210,"fck":25,"gammaC":1.5,
           "rho_ly":0.006,"rho_lz":0.006,"sigma_cp":0,"VEd":1100,"MEd":150,"betaMode":"calc"},
    "out": {"value":0.584759,"intermediari.beta":1.161647,"intermediari.v_Ed":1.435458,
            "intermediari.vRdmax":4.5,"verdict":"armaturi"},
    "tol": 1e-4 },
  { "name": "Caz 5 — TRECE fără armături (ramura v_Ed ≤ v_Rd,c)",
    "ref": "golden-tests.md §5 · §6.4.3(2b)",
    "fn": "strapungere",
    "in": {"shape":"rect","c1":500,"c2":500,"D":null,"dy":310,"dz":310,"fck":30,"gammaC":1.5,
           "rho_ly":0.015,"rho_lz":0.015,"sigma_cp":0,"VEd":550,"MEd":0,"betaMode":"fixed","betaFixed":1.15},
    "out": {"value":0.769663,"intermediari.d":310,"intermediari.k":1.803219,"intermediari.v_Ed":0.346077,
            "verdict":"trece"},
    "tol": 1e-4 },
  { "name": "Caz 6 — ARMARE etrieri verticali (ec. 6.52 α=90°)",
    "ref": "golden-tests.md §6 · SR EN 1992-1-1 §6.4.5 ec. 6.52 + §9.4.3 ec. 9.11",
    "fn": "armare",
    "in": {"shape":"rect","c1":400,"c2":400,"D":null,"dy":215,"dz":205,"fck":25,"gammaC":1.5,
           "rho_ly":0.008,"rho_lz":0.008,"sigma_cp":0,"VEd":1400,"MEd":0,"betaMode":"fixed","betaFixed":1.15,
           "mode":"etrieri","fyk":500,"sr":150,"st":300,"alpha":90},
    "out": {"value":1858.0162,"intermediari.d":210,"intermediari.vRdc":0.643610,"intermediari.v_Ed":1.808629,
            "intermediari.fywd_ef":302.5,"intermediari.Asw_min":24.0,"intermediari.u_out":11911.972792},
    "tol": 1e-4 },
  { "name": "Caz 7 — ARMĂTURĂ ÎNCLINATĂ single row (d/sr=0,67 α=45°)",
    "ref": "golden-tests.md §7 · SR EN 1992-1-1 §6.4.5 ec. 6.52",
    "fn": "armare",
    "in": {"shape":"rect","c1":400,"c2":400,"D":null,"dy":215,"dz":205,"fck":25,"gammaC":1.5,
           "rho_ly":0.008,"rho_lz":0.008,"sigma_cp":0,"VEd":1400,"MEd":0,"betaMode":"fixed","betaFixed":1.15,
           "mode":"inclinate","fyk":500,"sr":150,"st":300,"alpha":45},
    "out": {"value":5490.5738,"intermediari.dsr":0.67,"intermediari.sina":0.707107,"intermediari.fywd_ef":302.5},
    "tol": 1e-4 },
  { "name": "Caz 8 — RADIER deducere presiune teren, iterare a<2d (ec. 6.48/6.50)",
    "ref": "golden-tests.md §8 · §6.4.4(2) ec. 6.48–6.50 + NP 112 §II.8.2(4)",
    "fn": "radier",
    "in": {"shape":"rect","c1":600,"c2":600,"D":null,"dy":450,"dz":450,"fck":25,"gammaC":1.5,
           "rho_ly":0.008,"rho_lz":0.008,"VEd":2200,"p_net":180,"betaMode":"fixed","betaFixed":1.15},
    "out": {"value":0.850690,"intermediari.d":450,"intermediari.k":1.666667,"intermediari.vRdc_base":0.542884,
            "intermediari.a_crit":594.45,"intermediari.dV":521.4289,"intermediari.VEd_red":1678.5711,
            "intermediari.vEd":0.699210,"intermediari.vRd":0.821928,"verdict":"trece"},
    "tol": 2e-3 },
  { "name": "Caz 9 — CAPĂT DE PERETE (arie alungită c2/c1=4,8)",
    "ref": "golden-tests.md §9 · §6.4.3 + §6.4.2 (arie alungită)",
    "fn": "perete",
    "in": {"shape":"rect","c1":250,"c2":1200,"D":null,"dy":240,"dz":240,"fck":30,"gammaC":1.5,
           "rho_ly":0.010,"rho_lz":0.010,"sigma_cp":0,"VEd":1500,"MEd":0,"betaMode":"fixed","betaFixed":1.4},
    "out": {"value":0.713248,"intermediari.d":240,"intermediari.u1":5915.929,"intermediari.v_Ed":1.479058,
            "intermediari.alungit":true,"verdict":"armaturi"},
    "tol": 1e-4 }
]
```
