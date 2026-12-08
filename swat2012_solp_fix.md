# Closing the soil P balance in SWAT2012 rev 693: changes to `solp.f`

**Model version.** SWAT2012 rev 693, the latest release ([github.com/swat-model/swat2012](https://github.com/swat-model/swat2012), commit `ee2edde`, 2026-04-05). `src/solp.f` has not changed since rev 683 (January 2022).

> **Status (checked 13 Oct 2026).** `src/` in this repository is rev 693 plus two sets of changes:
> - the gfortran portability fixes (commit `9eca9b0`, 10 files, `apply-gfortran-fixes.ps1`);
> - the layered `output.snu`, with the six soil P pools per layer and day (commit `afe7684`: `soil_write.f`, `readfile.f`; see `SOIL_P_OUTPUT_CHANGES.md`).
>
> The changes in this guide are **not yet in `src/`**. `solp.f`, `modparm.f`, `allocate_parms.f` and `readbsn.f` are still rev 693. `soil_write.f` and `readfile.f` are the versions from commit `afe7684`; this guide adds three columns to them. The diffs in section 2 were generated against the current `src/`, built with the project's CMake/MSYS2 toolchain and run on `baseline_calibrated` in a copy of the project (section 5). With the layered `output.snu`, the soil P balance now closes exactly per HRU, both daily and per year (section 3).

**Changes from the previous version of this guide**

| Change | Why |
|---|---|
| `GIS` in `output.solp` is now written from `subnum`/`hruno`, as in `output.hru` and `output.snu` | `hrugis` is 0 in this model (`fig.fig` has no GIS codes), so every row read `000000000` |
| New `DAY` column; `ISOLP_OUT = 2` writes daily rows | Matches the daily `output.snu`, so the balance can be checked day by day |
| New columns `SEDMINP` and `SEDORGP` | Sediment P as it leaves the soil. The `output.hru` columns are lagged (SURLAG) and changed by ponds |
| New column `PLANTP` | Standing plant P is needed to close the balance for forest and perennial grass (section 3.2) |
| `output.snu` gets three per-layer columns, `PERCP`, `CRK_LOST` and `LYR_LOST`, with the same names as the profile totals in `output.solp` | Shows which layer the deleted P comes from (section 3.4) |
| `output.solp` rows are written only after `NYSKIP`, like `output.snu` and `output.hru` | Same years in all three files |
| Hunk line numbers corrected (e.g. `modparm.f` at line 813) | The diffs apply to the current `src/` as they are |
| Build section rewritten | The full build now works (gfortran fixes applied); the nine-file failure is gone |
| "Expected effects" and the verification section now report results | Tested on `baseline_calibrated` |

## 1. The leak is still in the latest SWAT2012

`solp.f` removes the soluble P leached from each soil layer but keeps track of only part of it. Three terms leave the soil profile without appearing in `output.hru`:

| Term (name in `output.solp`) | Lines in rev 693 | What the code does | Where it is reported | `baseline_calibrated`, level 0 (kg P/ha/yr) |
|---|---|---|---|---|
| Crack P on days without tile flow (`CRK_LOST`) | 90-96 | Takes `min(1, SOL_CRK/3)` of the layer-1 leachate out of layer 1 and out of the percolate, then sets it to 0 when `qtile < 1e-6` | Nowhere (deleted) | 0.36, all from layer 1 |
| Leaching from layers 2 to nly-1 (`LYR_LOST`) | 102-111 | Subtracts the leachate of each layer, but adds it to the next layer only `if (ii == sol_nly(j))` | Nowhere (deleted) | 5.00, of which 4.72 from layer 2 |
| Leaching from the bottom layer (`PERCP`) | 109-110, 120 | Adds it to layer nly+1, outside the profile (the arrays have `mlyr` = max layers + 4, so the slot exists) | `percp(j)`, only as the watershed total `P LEACHED` in `output.std` (`wshd_plch`), not per HRU | 0.017, all from the bottom layer |

The values in the last column are means over the 51 HRUs and 10 years of `baseline_calibrated` (section 5). Together the unreported terms (5.4 kg P/ha/yr) are 3.3 times the P that leaves at the edge of the field (1.6 kg P/ha/yr: SURQSOLP + SEDMINP + SEDORGP + TILEP). By land use, CRK_LOST + LYR_LOST is 10.6 kg P/ha/yr for Bermuda grass, 4.7 for corn-soybean and 1.0 for forest.

- **Size of the crack term.** With `SOL_CRK = 0.5` in the `.sol` files of this model, one sixth of the P leached from layer 1 goes to the crack term every day. The code uses the potential crack volume, not the current one.
- **History.** The `ii == sol_nly(j)` test is already in rev 654 (March 2016, the first commit of the repository), so `LYR_LOST` and `PERCP` date back at least to 2016. The line that deletes crack P on days without tile flow was added in rev 666 (July 2017).
- **Not affected.** Surface runoff P, tile P on days with tile flow, sediment P and the transformations between pools. The test run confirms it: once the three terms are counted, the daily soil P balance closes to output rounding (≤ 0.0012 kg P/ha) on every HRU-day without a harvest, kill or dormancy event (section 5).
- **SWAT+.** `nut_solp.f90` passes the leachate of each layer to the next one and reports the bottom-layer leaching per HRU (`lchlabp`). It has no crack P. Fix 2 below reproduces that behavior.

## 2. Changes to the source code

Six files change: `solp.f`, `modparm.f`, `allocate_parms.f` and `readbsn.f` for the fixes and `output.solp`, and `soil_write.f` and `readfile.f` for three per-layer columns in `output.snu`. The fixes sit behind a new `basins.bsn` switch, `ISOLP_FIX`, so one executable runs every level of the study factor, and level 0 is rev 693 as distributed.

| `ISOLP_FIX` | Crack P on days without tile flow | Leaching from layers 2 to nly-1 | Leaching from the bottom layer |
|---|---|---|---|
| 0 | Deleted (rev 693) | Deleted (rev 693) | To layer nly+1 (rev 693) |
| 1 (fix 1) | Stays in the percolate to layer 2 | Deleted | To layer nly+1 |
| 2 (fix 2) | Deleted | To the next layer | Leaves the profile as `PERCP` |
| 3 (both) | Stays in the percolate to layer 2 | To the next layer | Leaves the profile as `PERCP` |

**Where the crack P goes (fix 1).** `percmacro.f` sends crack flow into the profile: it fills the layers from the bottom up to field capacity and sends any excess out of the bottom of the profile. It never sends it straight to the tile. Fix 1 returns the P to the percolate that enters layer 2. This is the simplest choice that conserves mass. Sending it to the layers that receive the crack water would follow the water more closely, but it needs changes to `percmacro.f`.

**Output (`ISOLP_OUT`).** A second switch writes `output.solp` with every soil-side P loss term per HRU:

| `ISOLP_OUT` | Rows | Size for `baseline_calibrated` (10 yr, 51 HRUs) |
|---|---|---|
| 0 | No file (default) | – |
| 1 | One per HRU and year, on the last day of the year | 64 KB |
| 2 | One per HRU and day | 23 MB |

| Column | Unit | Meaning |
|---|---|---|
| `YEAR`, `DAY` | | Year and Julian day of the row (annual rows: 365 or 366) |
| `HRU`, `GIS` | | HRU number and 9-digit GIS code (subbasin + HRU, as in `output.hru` and `output.snu`) |
| `SURQSOLP` | kg P/ha | Soluble P in surface runoff, as it leaves layer 1 |
| `SEDMINP` | kg P/ha | Mineral P (active + stable) on sediment, as it leaves layer 1 |
| `SEDORGP` | kg P/ha | Organic P (humic + fresh) on sediment, as it leaves layer 1 |
| `TILEP` | kg P/ha | Soluble P in tile flow (crack P on days with tile flow) |
| `PERCP` | kg P/ha | Soluble P leached from the bottom layer. Sum over layers of `PERCP` in `output.snu` |
| `CRK_LOST` | kg P/ha | Crack P deleted on days without tile flow (0 at levels 1 and 3). Sum over layers of `CRK_LOST` in `output.snu` |
| `LYR_LOST` | kg P/ha | P leached from layers 2 to nly-1 and deleted (0 at levels 2 and 3). Sum over layers of `LYR_LOST` in `output.snu` |
| `PLANTP` | kg P/ha | P in standing plant biomass at the end of the day (a state, not a sum) |

The first seven are sums over the day or the year. `SEDMINP` and `SEDORGP` are recorded in `solp.f`. `psed` runs before `solp` (`subbasin.f:388`, `:399`), and the values are reset every day (`sim_initday.f:121-124`). The runoff lag (`surfstor.f`), ponds (`hrupond.f`) and filters change them only later in the day. The `output.hru` columns `SOLP`, `SEDP` and `ORGP` come after those steps, so they are not what left the soil on that day (section 3.3). Because the terms go to a separate file, the layout of `output.hru` does not change, and [03_read_swat_outputs.R](../analyses/03_read_swat_outputs.R) keeps working as it is.

**Per-layer output (`output.snu`).** Three columns are added to every `output.snu` row, after `SORGP`. They have the same names as in `output.solp`, but hold the value of that soil layer:

| Column | Characters | Non-zero only in | Meaning (kg P/ha/d) |
|---|---|---|---|
| `PERCP` | 109-120 | Bottom layer | P leached out of the bottom layer; leaves the profile |
| `CRK_LOST` | 121-132 | Layer 1 | Crack share of the layer-1 leachate, deleted (levels 0 and 2) |
| `LYR_LOST` | 133-144 | Layers 2 to nly-1 | Leachate of the layer, deleted (levels 0 and 1) |

- **Same names, two scales.** Summed over the layers of one HRU and day, each column equals the `output.solp` column of the same name (daily file). Summed over the days of a year, it equals the annual file.
- **Daily fluxes, not states.** They are the P leached from the layer on that day (`f12.6`), while the six pools are end-of-day states.
- **What they show.** They are the P that leaves the profile from each layer, not the transfer between layers. At level 3 only `PERCP` is non-zero.
- **When they are written.** Whenever `ISOL = 1`, whatever `ISOLP_OUT` is.
- **Layout.** Every row is now 144 characters, and `output.snu` grows from 94 to 124 MB for `baseline_calibrated`. The first 108 characters are unchanged; `SOIL_P_OUTPUT_CHANGES.md` section 5 describes them.
- **Reading the file.** `pandas.read_csv(..., sep=r"\s+", skiprows=2, header=None)` now returns 14 columns. Scripts that pass a list of 11 column names must add the three new ones.

### 2.1 `solp.f`

```diff
--- a/src/solp.f
+++ b/src/solp.f
@@ -58,12 +58,16 @@
 
       use parm
 
-      integer :: j
+      integer :: j, k
       real*8 :: xx, vap
+      real*8 :: p_crk, p_lyr
 
       j = 0
       j = ihru
       vap_tile = 0
+      p_crk = 0.
+      p_lyr = 0.
+      solp_lyr(:,:,j) = 0.
 
 !! compute soluble P lost in surface runoff
       xx = 0.
@@ -93,12 +97,22 @@
         vap = vap - vap_tile
       end if
 
-      if (qtile < 1.e-6) vap_tile = 0.
-      
+      if (qtile < 1.e-6) then
+        if (isolp_fix == 1 .or. isolp_fix == 3) then
+          !! fix 1: no tile flow, the crack P stays in the percolate
+          vap = vap + vap_tile
+        else
+          !! rev 693: crack P is removed from layer 1 and deleted
+          p_crk = vap_tile
+          solp_lyr(2,1,j) = p_crk
+        end if
+        vap_tile = 0.
+      end if
+
       if (sol_nly(j) >= 2) then
         sol_solp(2,j) = sol_solp(2,j) + vap
       end if
-   
+
       do ii = 2, sol_nly(j)
         vap = 0.
 	 if (ii /= i_sep(j)) then
@@ -106,8 +120,22 @@
      &	   / 1000.) * pperco_sub(ii,j))
 	   vap = Min(vap, .2 * sol_solp(ii,j))
 	   sol_solp(ii,j) = sol_solp(ii,j) - vap
-	   if (ii == sol_nly(j)) then
-           sol_solp(ii+1,j) = sol_solp(ii+1,j) + vap
+         if (isolp_fix >= 2) then
+           !! fix 2: P leached from a layer goes to the next layer;
+           !! from the bottom layer it leaves the profile (percp)
+           if (ii < sol_nly(j)) then
+             sol_solp(ii+1,j) = sol_solp(ii+1,j) + vap
+           end if
+         else
+           !! rev 693: only the bottom layer passes its P on, to layer
+           !! nly+1 (outside the profile); P leached from layers 2 to
+           !! nly-1 is deleted
+           if (ii == sol_nly(j)) then
+             sol_solp(ii+1,j) = sol_solp(ii+1,j) + vap
+           else
+             p_lyr = p_lyr + vap
+             solp_lyr(3,ii,j) = vap
+           end if
          end if
 !         if (ii == ldrain(j)) then
 !           vap = sol_solp(ii,j) * qtile / (conv_wt(ii,j) / 1000.
@@ -119,7 +147,29 @@
 	end do
 	percp(j) = vap
 	tilep(j) = vap_tile
-      
+      solp_lyr(1,sol_nly(j),j) = percp(j)
+
+      !! soil P loss terms per HRU (output.solp). Sediment P is taken
+      !! here, after psed and before the runoff lag (surfstor), ponds
+      !! and filters change it: it is what left the soil today.
+      if (isolp_out > 0) then
+        solp_diag(1,j) = solp_diag(1,j) + surqsolp(j)
+        solp_diag(2,j) = solp_diag(2,j) + sedminpa(j) + sedminps(j)
+        solp_diag(3,j) = solp_diag(3,j) + sedorgp(j)
+        solp_diag(4,j) = solp_diag(4,j) + tilep(j)
+        solp_diag(5,j) = solp_diag(5,j) + percp(j)
+        solp_diag(6,j) = solp_diag(6,j) + p_crk
+        solp_diag(7,j) = solp_diag(7,j) + p_lyr
+        !! isolp_out = 2: every day; 1: last day of the year
+        if (isolp_out == 2 .or. iida == 366 - leapyr) then
+          if (curyr > nyskip) then
+            write (7777,7777) iyr, iida, j, subnum(j), hruno(j),
+     &                        (solp_diag(k,j), k = 1,7), plantp(j)
+          end if
+          solp_diag(:,j) = 0.
+        end if
+      end if
+
       !! summary calculation
       if (curyr > nyskip) then
         wshd_plch = wshd_plch + vap * hru_dafr(j)
@@ -127,4 +177,5 @@
       end if
 
       return
+ 7777 format (i6,i5,i6,1x,a5,a4,8f12.6)
       end
\ No newline at end of file
```

At level 0 the code does exactly what rev 693 does; it only records the deleted amounts. The test confirms it: every output file is byte-identical to the current executable, except `output.snu`, which has the three new columns after its unchanged first 108 characters (section 5). The year-end test `iida == 366 - leapyr` is the last day of the year, the same test `simulate.f` uses (`idlst`). A run that ends before Dec 31 does not write its last, incomplete year when `ISOLP_OUT = 1`.

### 2.2 `modparm.f`, `allocate_parms.f` and `readbsn.f`

```diff
--- a/src/modparm.f
+++ b/src/modparm.f
@@ -813,6 +813,11 @@
 	real*8, dimension (:,:),allocatable :: psp_store, ssp_store, so_res
 	real*8, dimension (:,:),allocatable :: sol_cal, sol_ph
       integer:: sol_p_model
+      integer :: isolp_fix, isolp_out
+      real*8, dimension (:,:), allocatable :: solp_diag
+!!    solp_lyr(k,l,j): P leached on the day from layer l of HRU j that
+!!    leaves the profile (kg P/ha); k = 1 PERCP, 2 CRK_LOST, 3 LYR_LOST
+      real*8, dimension (:,:,:), allocatable :: solp_lyr
       integer, dimension (:,:),allocatable :: a_days, b_days
       real*8, dimension (:), allocatable :: harv_min, fstap, min_res       
       real*8, dimension (:,:),allocatable :: ro_bmp_flo, ro_bmp_sed
--- a/src/allocate_parms.f
+++ b/src/allocate_parms.f
@@ -198,6 +198,10 @@
       allocate (tile_minpao(mhru))
 !! septic changes added 1/28/09 gsm
       allocate (percp(mhru))
+      allocate (solp_diag(7,mhru))
+      solp_diag = 0.
+      allocate (solp_lyr(3,mlyr,mhru))
+      solp_lyr = 0.
       allocate (i_sep(mhru))
       allocate (sep_tsincefail(mhru))
       allocate (isep_tfail(mhru))
--- a/src/readbsn.f
+++ b/src/readbsn.f
@@ -382,6 +382,8 @@
       escobsn = 0.
       epcobsn = 0.
       isub_sav = 0
+      isolp_fix = 0
+      isolp_out = 0
       r2adj_bsn = 0.  !D. Moriasi 4/8/2014
       wwqfile = ""
       numlu=1
@@ -612,10 +614,22 @@
       if (eof < 0) exit
       read (103,*,iostat=eof) isub_sav
       if (eof < 0) exit
+      read (103,*,iostat=eof) isolp_fix
+      if (eof < 0) exit
+      read (103,*,iostat=eof) isolp_out
+      if (eof < 0) exit
       exit
 !!    Drainmod input variables - 01/2006
       end do
 
+!!    soluble P leaching: bookkeeping fixes and output (solp.f)
+      if (isolp_out > 0) then
+        open (7777,file="output.solp",recl=200)
+        write (7777,'(a)') '  YEAR  DAY   HRU       GIS    SURQSOLP' //
+     &    '     SEDMINP     SEDORGP       TILEP       PERCP' //
+     &    '    CRK_LOST    LYR_LOST      PLANTP'
+      end if
+
 !!    copy global values to local HRUs
       esco = escobsn
       epco = epcobsn
```

Notes:

- **Encoding of `modparm.f`.** The file is not UTF-8 (it has extended-ASCII characters). Edit it with an editor that keeps its encoding.
- **Output unit.** Unit 7777 is free in rev 693 (`readfile.f` and `bmpinit.f` use 77777-77779, `aveval.f` uses 7778).
- **Defaults.** Both switches default to 0. An input file without the new lines therefore runs as rev 693. This was tested: the outputs are byte-identical with and without the lines at level 0.
- **Fixed form.** All new code lines are within 72 columns and use spaces, not tabs.

### 2.3 `soil_write.f` and `readfile.f` (per-layer columns in `output.snu`)

The diffs are against the current files, i.e. the layered `output.snu` of commit `afe7684`. `solp.f` fills `solp_lyr` for each HRU on every day, and `soil_write.f` prints it later the same day, after all HRUs are done. The header gets the three names and the unit `(kg/ha/d)`.

```diff
--- a/src/soil_write.f
+++ b/src/soil_write.f
@@ -6,6 +6,10 @@
 !!    One line per HRU per soil layer per day with the six SWAT soil
 !!    P pools (Neitsch et al., 2011, section 3:2, Fig. 3:2-2) of that
 !!    layer in kg P/ha. Layers are NOT summed.
+!!    Three more columns per layer: the P leached from that layer on the
+!!    day that leaves the profile (PERCP, CRK_LOST, LYR_LOST; set in
+!!    solp.f). Summed over the layers they give the same columns of
+!!    output.solp.
 
 !!    ~ ~ ~ LOCAL DEFINITIONS ~ ~ ~
 !!    name        |units         |definition
@@ -24,7 +28,7 @@
 
       use parm
 
-      integer :: j, l
+      integer :: j, l, k
       real*8 :: lyr_p(6), xx
 
       do j = 1,nhru
@@ -43,10 +47,10 @@
           lyr_p(6) = sol_orgp(l,j) - lyr_p(5)
 
           write (121,1000) i, subnum(j), hruno(j), l, sol_z(l,j),
-     &      lyr_p
+     &      lyr_p, (solp_lyr(k,l,j), k = 1,3)
         end do
       end do
       
       return
- 1000 format ('SNU   ',i4,1x,a5,a4,i6,f10.1,6f12.4)
+ 1000 format ('SNU   ',i4,1x,a5,a4,i6,f10.1,6f12.4,3f12.6)
       end
\ No newline at end of file
--- a/src/readfile.f
+++ b/src/readfile.f
@@ -494,8 +494,10 @@
          write (121,12222) 
 12222 format (t7,'DAY',t15,'GISnum',t22,'LAYER',t32,'SOL_Z',
      &  t45,'SOLP',t57,'ACTP',t69,'STAP',t80,'FRSHP',t92,'AORGP',
-     &  t104,'SORGP',/,t33,'(mm)',t42,'(kg/ha)',t54,'(kg/ha)',
-     &  t66,'(kg/ha)',t78,'(kg/ha)',t90,'(kg/ha)',t102,'(kg/ha)')
+     &  t104,'SORGP',t116,'PERCP',t125,'CRK_LOST',t137,'LYR_LOST',/,
+     &  t33,'(mm)',t42,'(kg/ha)',t54,'(kg/ha)',t66,'(kg/ha)',
+     &  t78,'(kg/ha)',t90,'(kg/ha)',t102,'(kg/ha)',t112,'(kg/ha/d)',
+     &  t124,'(kg/ha/d)',t136,'(kg/ha/d)')
       end if  
 !! headwater code (0=do not route; 1=route)
       i_subhw = 0
```

### 2.4 `basins.bsn`

`readbsn.f` reads `basins.bsn` one line after another. The new switches must therefore come after `SALT_NUM` and `ISUB_SAV`, and the `basins.bsn` files of this model end at `SFSEDSTDEV`. Add four lines at the end:

```
               0    | SALT_NUM: 0 = default
               0    | ISUB_SAV: 0 = default
               3    | ISOLP_FIX: soluble P leaching (0 = rev 693, 1 = crack P fix, 2 = layer fix, 3 = both)
               2    | ISOLP_OUT: 0 = no output.solp, 1 = annual, 2 = daily
```

- **The two padding lines change nothing.** 0 is the value both parameters take when their lines are missing (`zero0.f`, `readbsn.f`).
- **The current executable still runs.** `build/executable/swat693.mingw64.rel.exe` (the build with the layered `output.snu`, also copied to `baseline_calibrated`) stops reading after `ISUB_SAV`. It therefore ignores the two new lines, and the same `basins.bsn` works with it. Tested: with the four lines it reproduces the committed `baseline_calibrated` outputs byte for byte.

### 2.5 Build

The project toolchain (MSYS2 gfortran 15.2.0 and CMake, see `COMPILE_GUIDE.md`) builds all of `src/`, because the gfortran fixes are already applied. Edit the six files, then build into a separate folder under a separate name, so the current executable stays as it is and the scenario scripts cannot mix the two up:

```powershell
$env:Path = "C:\msys64\mingw64\bin;" + $env:Path
cmake -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release -DSWAT_VERSION=693solpfix -S . -B build_solpfix
cmake --build build_solpfix
```

- **Result:** `build_solpfix\executable\swat693solpfix.mingw64.rel.exe`. `SWAT_VERSION` only changes the name (`<name><version>.<toolchain>.rel.exe`, `CMakeLists.txt:424-429`).
- **Warnings:** the edited lines add no warnings. The only warning in `solp.f` is the existing tab warning on a rev 693 line.
- **`modparm.f`.** It is compiled through `include 'modparm.f'` in `main.f`. Do not compile it on its own.

## 3. Closing the balance

### 3.1 The balance and where each term comes from

Per HRU and year (Dec 31 to Dec 31):

$$\varepsilon = \Delta\text{Soil P} - \Big[P_{\text{in}} - \big(P_{\text{crop}} + \Delta\text{PLANTP} + P_{\text{replant}}\big) - \big(\text{SURQSOLP} + \text{SEDMINP} + \text{SEDORGP} + \text{TILEP} + \text{PERCP} + \text{CRK\_LOST} + \text{LYR\_LOST}\big)\Big]$$

| Term | Source | Notes |
|---|---|---|
| $\Delta$Soil P | `output.snu`: Σ layers (`SOLP + ACTP + STAP + FRSHP + AORGP + SORGP`); the six pool columns only, not the three flux columns | Possible since commit `afe7684` (layered `output.snu`). The file prints layers 1 to nly only, so P that rev 693 moves to layer nly+1 counts as a loss, which is `PERCP` |
| $P_{\text{in}}$ | `output.hru`: `P_APP + PAUTO + PGRZ + PCFRT` | Sum of the daily values |
| Soil losses | `output.solp`: `SURQSOLP + SEDMINP + SEDORGP + TILEP + PERCP` | Soil-side values (2.1) |
| Deleted P | `output.solp`: `CRK_LOST + LYR_LOST` | 0 at level 3 |
| Plant terms | `output.hru` `YLD`, `output.solp` `PLANTP`, `output.mgt` | Section 3.2 |

- **Level 0.** $\varepsilon \approx 0$ only with `CRK_LOST`, `LYR_LOST` and `PERCP` counted. Without them, $\varepsilon \approx -(\text{CRK\_LOST} + \text{LYR\_LOST} + \text{PERCP})$; this confirms the source of the residual before anything is changed.
- **Level 3.** `CRK_LOST = LYR_LOST = 0`, and $\varepsilon \approx 0$ with `PERCP` among the losses.
- **Test result** (section 5): $|\varepsilon| \le 0.003$ kg P/ha/yr in all 510 HRU-years, at levels 0 and 3.
- **Cross-checks.** `TILEP` = `TVAP` of `output.hru` (to rounding). `SURQSOLP` ≠ `SOLP` of `output.hru` (3.3).

### 3.2 Plant terms

The soil gives P to the plant (`PUP`) and gets part of it back as residue at harvest, kill and dormancy. That residue P is not printed anywhere, so the balance uses the plant P budget instead: $\text{PUP} - \text{residue P} = P_{\text{crop}} + \Delta\text{PLANTP} + P_{\text{replant}}$.

| Term | How to compute it (daily `output.solp`, `ISOLP_OUT = 2`) | Code |
|---|---|---|
| $P_{\text{crop}}$ | On each harvest day: min(`YLD` × `CPYLD`, 0.80 × `PLANTP` of the day before). `YLD` in the daily `output.hru` is in kg/ha, although the header says t/ha. `CPYLD` from `plant.dat` (CORN 0.0016, SOYB 0.0091, BERM 0.0033, FRSE 0.0003) | `harvkillop.f:248-250`, `harvestop.f:221-223, 238-240, 257-259` |
| $\Delta$PLANTP | `PLANTP` on Dec 31 minus `PLANTP` on the previous Dec 31 | |
| $P_{\text{replant}}$ | `PLANTP` of the day before each `PLANT` operation in `output.mgt` | `plantop.f:66-67` |

- **Why "the day before".** Operations run before plant growth in `subbasin.f`, so at a harvest or planting the plant holds the P it had at the end of the previous day.
- **The 0.80 cap.** SWAT never removes more than 80% of the plant P with the yield. In this model the cap binds at the Bermuda harvest-and-kill operations (9.3 kg P/ha/yr on average).
- **$P_{\text{replant}}$.** A `PLANT` operation sets `plantp = 0` without returning that P to the soil. When the `.mgt` file plants a crop that is still growing, the P of the standing crop leaves the model (section 6). In this model, Bermuda grass is planted again every year on May 5 without a kill. Then $P_{\text{replant}}$ = 28.1 kg P/ha/yr on average for the 17 Bermuda HRUs.
- **The shortcut of the qmd.** With $P_{\text{crop}}$ = `YLD` × `CPYLD` and no $\Delta$PLANTP or $P_{\text{replant}}$, the balance is exact only for crops that are harvested and killed every year without hitting the cap. That is the corn-soybean HRUs here. For forest (trees store P) and Bermuda (cap, replanting) the shortcut leaves -15 and -21 kg P/ha/yr at level 3 (section 5).
- **Other plant P removals.** Grazing (`graze.f`), burning (`burnop.f`) and residue harvest (`HI_RSD` in `harvestop.f`) would need their own terms. None of them occurs in `baseline_calibrated`.
- **With `ISOLP_OUT = 1`** only $\Delta$PLANTP is available. Use the daily file to compute $P_{\text{crop}}$ and $P_{\text{replant}}$.

### 3.3 Practical points

- **Timing.** `output.snu`, `output.hru` and `output.solp` hold end-of-day values and print only the years after `NYSKIP`. With `NYSKIP = 0`, the first state is the end of day 1. Use it as the start of the first year and leave out the fluxes of day 1, or start the balance in year 2.
- **Daily balance.** With `PUP` in place of the plant terms, $\Delta$Soil P = $P_{\text{in}}$ − `PUP` − soil losses − deleted P closes to rounding on every day without a harvest, kill or dormancy event. On those event days, the residual is the residue P returned to the soil.
- **Why not the loss columns of `output.hru`.** `SOLP`, `SEDP` and `ORGP` there come after the surface runoff lag (`surfstor.f`, SURLAG), after ponds (`hrupond.f`) and after filters. Day by day they are shifted in time. Per year they differ from the soil-side values: `SOLP` and `SURQSOLP` differ by up to 0.11 kg P/ha/yr here. With those columns, the annual residual reaches 0.57 kg P/ha/yr (HRU 41, 4.3 kg P/ha over 10 years). They remain the right terms for the edge-of-field loads.
- **Pools reset to 0.** `pminrl`/`pminrl2` and `psed` set a pool to 0 when it would go negative. This creates P, but it did not show in this model: the daily residual stays at rounding level.

Reading the file:

```r
solp_terms <- read.table("output.solp", header = TRUE, colClasses = c(GIS = "character"))
```

`GIS` is written with 9 digits (e.g. `000010003`), the same as `HRU_GIS` in `data/hru_map_shp` and `GISnum` in `output.snu`.

### 3.4 Per layer

The three flux columns of `output.snu` show which layer the deleted P comes from. Level 0 in `baseline_calibrated`, as means over all 51 HRUs and 10 years (kg P/ha/yr; an HRU without the layer counts as 0):

| Layer | HRUs with the layer | `CRK_LOST` | `LYR_LOST` | `PERCP` |
|---|---|---|---|---|
| 1 (10 mm) | 51 | 0.362 | 0 | 0 |
| 2 | 51 | 0 | 4.723 (94%) | 0 |
| 3 | 51 | 0 | 0.179 | 0 |
| 4 | 51 | 0 | 0.061 | 0.011 |
| 5 | 16 | 0 | 0.040 | 0.002 |
| 6 | 13 | 0 | 0 | 0.004 |
| Profile (`output.solp`) | | 0.362 | 5.002 | 0.017 |

- **Layer 2 carries the leak.** Layer 2 (bottom at 250 mm in most HRUs) receives the layer-1 leachate every day and, in rev 693, passes nothing on.
- **Deeper layers drain only their own stock.** At level 0, layers 3 to nly get nothing from above, so their leaching and `PERCP` stay small. The bottom layer is layer 4 in 35 HRUs, layer 5 in 3 and layer 6 in 13.
- **Level 1 is almost the same.** The crack P stays in layer 2, and layer 2's `LYR_LOST` rises slightly, to 4.730.
- **No balance per layer.** These columns locate the deleted P, but a balance per layer does not close with them. A layer's total P also changes through processes that are not printed per layer:
  - plant uptake from the layer;
  - root residue (`rtfr` in `harvkillop.f`);
  - tillage and biological mixing between layers;
  - the split of fertilizer between layers 1 and 2.

  Transformations among the six pools stay inside the layer and do not matter. The exact balance is the profile balance of 3.1.
- **Transfers at level 3.** To see the P that moves from layer to layer at level 3, the leachate passed to the next layer would be needed as one more column. It is not included.

## 4. The change as a study factor

**Factor: soil P bookkeeping.**

- **Main levels.** 0 (rev 693) and 3 (balance closed), crossed with the seven fertilization scenarios: 14 runs.
- **Attribution levels.** Levels 1 and 2 split the effect between the two fixes. They are only needed for one or two scenarios, e.g. the baseline and the scenario with the most fertilizer P. The effects add up: level 3 ≈ level 1 + level 2 (table below).
- **What stays fixed.** The inputs, the parameters and the calibration are identical in every level, so the difference between levels is the code change only.

**Effects in `baseline_calibrated`** (10 years, means over 51 HRUs; section 5):

| | Level 0 | Level 1 | Level 2 | Level 3 |
|---|---|---|---|---|
| SURQSOLP + SEDMINP + SEDORGP (kg P/ha/yr) | 1.132 | 1.132 | 1.132 | 1.132 |
| TILEP (kg P/ha/yr) | 0.4760 | 0.4762 | 0.4760 | 0.4762 |
| PERCP (kg P/ha/yr) | 0.017 | 0.017 | 0.017 | 0.017 |
| CRK_LOST + LYR_LOST (kg P/ha/yr) | 5.36 | 5.01 | 0.36 | 0 |
| ΔSoil P (kg P/ha/yr) | -25.0 | | | -19.6 |
| Total P in layers 1-2 on Dec 31 2023, change vs level 0 (kg P/ha) | | +3.5 | 0.0 | +3.5 |
| Solution P in layers 1-2, change vs level 0 | | +0.2% (max +0.6%) | 0 | +0.2% (max +0.6%) |
| Total P below layer 2 on Dec 31 2023, change vs level 0 (kg P/ha) | | 0.0 | +50.0 | +50.1 |

- **Edge-of-field losses do not change.** Surface and sediment P are identical to 4 decimals in all levels; tile P changes by 0.0002 kg P/ha/yr. These losses come from layer 1, which neither fix changes directly.
- **Fix 1 barely raises the soil test P.** The crack P stays in layer 2, which is part of the first horizon used for the Mehlich-3 equivalent (2 × solution P of layers 1-2). The change is +0.2% on average (at most +0.6%) after 10 years, because most of the extra P sorbs (3.5 kg P/ha total, 0.33 kg P/ha in solution).
- **Fix 2 changes the subsoil, not layers 1-2.** The P leached from layer 2 now reaches layer 3 and below: +50 kg P/ha after 10 years, mostly sorbed (2.2 kg P/ha in solution). At level 0, the subsoil changes by the same amount in every scenario (Section 2C of the qmd); at level 3 it follows the scenario.
- **`PERCP` stays small in 10 years.** The leached P sorbs in the layers below layer 2 and does not reach the bottom layer within the run, so `PERCP` is the same in all levels. It may grow in longer runs or in scenarios with more P.
- **Overall**, the fix turns the unreported loss (5.4 kg P/ha/yr) into soil storage, mostly below layer 2. ΔSoil P increases by the same amount (-25.0 → -19.6 kg P/ha/yr; corn-soybean -1.0 → +3.6, Bermuda -61.6 → -51.0, forest -11.6 → -10.6), the accumulation becomes larger and deeper, and the build factor decreases.
- **Stream loads do not change because of `PERCP`.**
  - SWAT2012 does not route leached P to groundwater: groundwater P comes from the fixed `GWSOLP` concentration. P that leaves the bottom of the profile therefore also leaves the model.
  - In a tile-drained Coastal Plain soil with a shallow water table, that P would reach tiles and ditches. This is a limitation of both levels and a point for the discussion.

**Calibration.**

- The soil test calibration was done with level 0.
- For the factor, keep the parameters the same in both levels.
- The solution P of layers 1-2 changes by at most 0.6% in `baseline_calibrated`, so level 3 will most likely still fit the soil test data. Check it for the scenarios. If it does not fit, report a recalibrated level 3 as a sensitivity run, rather than mixing calibrations within the factor.

## 5. Verification

**Test run (13 Oct 2026).** Done in a copy of the project. `src/` and `baseline_calibrated/` were not changed.

- **Source and build.** Current `src/` (rev 693 + gfortran fixes + layered `output.snu`) with the diffs of section 2, built with the project `CMakeLists.txt` (MSYS2 gfortran 15.2.0, `-O2`). No errors; no new warnings.
- **Runs.** `baseline_calibrated`, 10 years (2014-2023, 51 HRUs, `NYSKIP = 0`, `IPRINT = 1`, `ISOL = 1`, `CSWAT = 0`, `SOL_P_MODEL = 0`), at all four levels. About 20 s per run. All runs: "Execution successfully completed".

| Check | Result |
|---|---|
| Regression: level 0, with and without the four new `basins.bsn` lines, against the current executable | `output.hru`, `output.rch`, `output.sub`, `output.sed`, `output.std`, `watout.dat`, `output.mgt` and `hyd.out` byte-identical. `output.snu`: characters 1-108 of every row byte-identical, the three new columns after them. With and without the new lines, all files including `output.snu` are identical |
| Per-layer columns of `output.snu`, all four levels | Summed over layers they equal `output.solp`: daily file to 2e-6, annual file to 1.5e-4 (rounding of the daily values). Non-zero values only in layer 1 (`CRK_LOST`), layers 2 to nly-1 (`LYR_LOST`) and the bottom layer (`PERCP`) |
| Current executable with the four new `basins.bsn` lines | Reproduces the committed `baseline_calibrated` outputs byte for byte |
| Mass in `solp.f`, all four levels (debug build: solution P before − after = SURQSOLP + TILEP + PERCP + CRK_LOST + LYR_LOST, relative tolerance 1e-9) | No failure in 186,252 HRU-days per level |
| `output.solp` | Daily: 186,252 rows (51 HRUs × 3,652 days). Annual: 510 rows. `GIS` matches `output.hru` |
| Daily balance (3.3), levels 0 and 3, 185,291 HRU-days without harvest, kill or dormancy | Residual ≤ 0.0012 kg P/ha (output rounding). Level 0 without the `output.solp` terms: mean residual -0.0145 kg P/ha/day (= -5.3 kg P/ha/yr) |
| Annual balance (3.1), levels 0 and 3, 510 HRU-years | Table below |

Annual residual ε by land use (kg P/ha/yr, mean over HRU-years; last column: largest absolute value):

| Land use (HRUs) | qmd shortcut, level 0 | qmd shortcut, level 3 | qmd shortcut + CRK_LOST, LYR_LOST, PERCP, level 0 | Section 3.1, levels 0 and 3 |
|---|---|---|---|---|
| Corn-soybean (16) | -4.70 | -0.009 | -0.009 | ≤ 0.0007 |
| Bermuda grass (17) | -32.0 | -21.4 | -21.4 | ≤ 0.0026 |
| Forest (18) | -15.8 | -14.8 | -14.8 | ≤ 0.0010 |

"qmd shortcut": the losses from `output.hru` (`SOLP + TVAP + SEDP + ORGP`) and $P_{\text{crop}}$ = `YLD` × `CPYLD`, with no other plant terms. For corn-soybean, adding the three `output.solp` terms closes the shortcut at level 0, as expected. For Bermuda and forest, the plant terms of 3.2 are needed as well.

**To repeat after the changes are applied to `src/`:**

1. **Regression.** Build (2.5), then run `baseline_calibrated` with `ISOLP_FIX = 0`. The outputs must match the current run; for `output.snu`, compare the first 108 characters of every row. They are byte-identical with this compiler and these flags, and should be equal to rounding with another compiler. `output.hru` is not in git (`.gitignore`), so compare it with the local file.
2. **Level 0.** The residual of the qmd shortcut for the corn-soybean HRUs equals −(CRK_LOST + LYR_LOST + PERCP) per HRU and year.
3. **Level 3.** `CRK_LOST` and `LYR_LOST` are 0, and ε of 3.1 is within ±0.003 kg P/ha/yr for every HRU and year.
4. **Per layer.** For every HRU and day, the sums over layers of `PERCP`, `CRK_LOST` and `LYR_LOST` in `output.snu` equal the same columns of the daily `output.solp`.
5. **Layers.** At level 3, the layers below layer 2 change differently between scenarios (layered `output.snu`).

## 6. Not included (process changes not needed to close the balance)

- **Re-planting a growing crop (`plantop.f:66-67`).** This is a second P loss, found while closing the balance. It is a plant-side loss that the balance accounts for ($P_{\text{replant}}$), but the model still loses the P. `PLANT` sets `plantp = 0`, but keeps the biomass unless `LAI_INIT > 0`. On the same day, the "new" plant takes up the P of the existing biomass from the soil again. In `baseline_calibrated`, Bermuda grass is planted again every May 5. This takes 33 kg P/ha from the soil on that day (up to 114; half of the annual Bermuda uptake) and deletes 28 kg P/ha/yr of plant P. That is a large part of the soil P decline of the Bermuda HRUs (ΔSoil P -51 kg P/ha/yr at level 3). Possible fixes: plant the perennial only once (input change), add a kill before the planting, or let `plantop.f` move the P of a growing crop to the residue. Each of these changes the model, so it would be a separate factor or a correction of the baseline.
- **Clippings of tuber crops (`harvestop.f`).** The clippings are added to `sol_fop` as `cliptbr` (biomass) instead of `clipptbr` (P), which creates P. It affects only crops with `HVSTI > 1.001` (none in this model).
- **Tile P from the matrix flow of the drain layer.** Lines 112-117 of `solp.f`, commented out in rev 693, would take P from layer `ldrain` with the tile flow. This adds a pathway that connects the accumulated subsoil P to the tile losses, and it would be a separate factor.
- **Routing `PERCP` to the shallow aquifer.** P_GW would then depend on the leached P instead of the fixed `GWSOLP` concentration.
- **Crack fraction.** It uses the potential crack volume (`SOL_CRK`), not the current one.
- **Same-day movement.** Under fix 2, P can move through several layers in one day, because each layer's leaching uses its stock after the input from the layer above. `nlch.f` moves nitrate the same way.
