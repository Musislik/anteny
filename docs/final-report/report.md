# Projektová úloha: Návrh antény

**Student:** Pavel Musil  
**Číslo zadání:** 22  
**Předmět:** Antény a rádiové spoje (VUT v Brně, FEKT)  
**Datum:** 1. 12. 2026  

---

## 1. Zadání

**Číslo zadání:** 22

 Pro službu SDARS frekvenční pásmo S (2.32 – 2.345 GHz) navrhněte a realizujete na substrátu FR4 ($\varepsilon_r$=4,3; $\tan(\delta)$=0,02; výška substrátu je 1,52 mm; tloušťka měděného pokovení je 36 µm) čtvercovou mikropáskovou flíčkovou anténu, která vyzařuje levotočivou kruhově polarizovanou vlnu (LHCP). Anténa je napájena ve dvou bodech mikropáskovým děličem výkonu (dle P3 [1], strana 32 vpravo nahoře). Charakteristické impedanci mikropásku v místě připojení napáječe je 50 $\Omega$. Anténa by měla mít v uvedeném frekvenční pásmu činitel odrazu menší než -10 dB, zisk alespoň 5,5 dBi a co nejmenší osový poměr (ideálně menší než 3 dB).

---

## 2. Použité simulační nástroje a nastavení diskretizační sítě

Návrh byl realizován pomocí open-source projektů **AWS Palace** (EM řešič), **Gmsh** (síťování) a **OpenCASCADE** (tvorba modelu).

Dostatečná přesnost a hustota diskretizační sítě byla zajištěna následujícími opatřeními:

- **Lokální zjemnění sítě (Gmsh):** minimální velikost prvku na hranách vodičů a uvnitř $0{,}50\ \text{mm}$ drážek byla nastavena na $0{,}28\ \text{mm}$ (s plynulým přechodem do $6{,}0\ \text{mm}$).
- **Okrajové podmínky vyzařovací oblasti:** vzduchový box s odstupem $\ge \lambda_0 / 4$ od hran substrátu a absorpční okrajovou podmínkou 2. řádu (přesnější simulace pohlcení vlny).
- **Adaptivní zjemňování sítě (AMR):** v řešiči Palace byly aktivovány iterace AMR (max. 2 iterace), které automaticky zahušťují síť v místech s nejvyšší hustotou energie elektrického pole.

---

## 3. Výpočet základních geometrických parametrů semi-empirického modelu antény

Počáteční analytický návrh pro zadaný substrát FR-4 vychází z přenosového modelu flíčkové antény a syntézy mikropáskových vedení.

### Čtvercový vyzařovací zářič

Vzhledem k rozložení elektrického pole částečně v dielektriku a částečně ve vzduchu uvažujeme místo samotné relativní permitivity substrátu efektivní permitivitu $\varepsilon_{\text{eff}}$, z níž pro zadanou pracovní frekvenci určíme efektivní délku zářiče $L_{\text{eff}}$. Po odečtení zdánlivého prodloužení pak získáme jeho fyzickou délku $L$.

1. **Efektivní permitivita $\varepsilon_{\text{eff}}$:** Pro výpočet efektivní permitivity uvažujeme prvotní (půlvlnný) odhad délky flíčku
   $$L_0 = \frac{c_0}{2\,f_c\sqrt{\varepsilon_r}} = \frac{2{,}9979\cdot 10^8\ \text{m/s}}{2\cdot 2{,}3325\cdot 10^9\ \text{Hz}\cdot\sqrt{4{,}3}} = 30{,}991\ \text{mm}, \tag{3.1}$$
   pro nějž vypočítáme efektivní permitivitu pomocí vztahu 
   $$\varepsilon_{\text{eff}} = \frac{\varepsilon_r + 1}{2} + \frac{\varepsilon_r - 1}{2}\left(1 + 12\frac{h}{L_0}\right)^{-1/2} =\tag{3.2}$$
$$=\frac{4{,}3 + 1}{2} + \frac{4{,}3 - 1}{2}\left(1 + 12\cdot\frac{1{,}52\ \text{mm}}{30{,}991\ \text{mm}}\right)^{-1/2} = 3{,}9591. $$

2. **Prodloužení flíčku $\Delta L$:**
   $$\Delta L = 0{,}412\,h\,\frac{(\varepsilon_{\text{eff}} + 0{,}3)\left(\frac{L_0}{h} + 0{,}264\right)}{(\varepsilon_{\text{eff}} - 0{,}258)\left(\frac{L_0}{h} + 0{,}8\right)} = \tag{3.3}$$$$=0{,}412\cdot 1{,}52\ \text{mm}\cdot\frac{(3{,}9591 + 0{,}3)\left(\frac{30{,}991\ \text{mm}}{1{,}52\ \text{mm}} + 0{,}264\right)}{(3{,}9591 - 0{,}258)\left(\frac{30{,}991\ \text{mm}}{1{,}52\ \text{mm}} + 0{,}8\right)} = 0{,}7024\ \text{mm}$$

3. **Efektivní délka $L_{\text{eff}}$:** Prodloužená délka zářiče odpovídá polovině vlnové délky v prostředí s permitivitou $\varepsilon_{\text{eff}}$:
   $$L_{\text{eff}} = \frac{c_0}{2\,f_c\sqrt{\varepsilon_{\text{eff}}}} = \frac{2{,}9979\cdot 10^8\ \text{m/s}}{2\cdot 2{,}3325\cdot 10^9\ \text{Hz}\cdot\sqrt{3{,}9591}} = 32{,}298\ \text{mm} \tag{3.4}$$

4. **Fyzická délka čtvercového zářiče $L$:**
   $$L_1 = L_{\text{eff}} - 2\Delta L = 32{,}298\ \text{mm} - 2\cdot 0{,}7024\ \text{mm} = 30{,}893\ \text{mm} \tag{3.5}$$
   Zopakováním postupu (výpočtu efektivní permitivity pro $L_0 = 30{,}893\ \text{mm}$) je díky dostatečně nízké odchylce určena délka flíčku $L = 30{,}896\ \text{mm}$.

### Mikropásková vedení a kvadraturní dělič výkonu

Vstupní vedení o zadané impedanci $Z_{0,1} = 50\ \Omega$ se v T-článku dělí do dvou paralelních větví o impedanci $Z_{0,2} = 100\ \Omega$. Šířku pásků $w$ pro zadanou impedanci $Z_0$ určíme syntézou mikropásku:

1. **Vstupní vedení $50\ \Omega$:** Nejprve zkontrolujeme pomocnou konstantu $A$ pro volbu větve výpočtu:
   $$A_{50} = \frac{Z_{0,1}}{60\ \Omega}\sqrt{\frac{\varepsilon_r + 1}{2}} + \frac{\varepsilon_r - 1}{\varepsilon_r + 1}\left(0{,}23 + \frac{0{,}11}{\varepsilon_r}\right) = \tag{3.6}$$
$$=\frac{50\ \Omega}{60\ \Omega}\sqrt{\frac{4{,}3 + 1}{2}} + \frac{4{,}3 - 1}{4{,}3 + 1}\left(0{,}23 + \frac{0{,}11}{4{,}3}\right) = 1{,}516 \le 1{,}52 $$
Pro širší pásek ($A \le 1{,}52$) spočteme $B_{50}$, poměr $w_{50}/h$ a šířku $w_{50}$:
   $$B_{50} = \frac{377\ \Omega\cdot\pi}{2\,Z_{0,1}\sqrt{\varepsilon_r}} = \frac{377\ \Omega\cdot\pi}{2\cdot 50\ \Omega\cdot\sqrt{4{,}3}} = 5{,}712 \tag{3.7}$$
   $$\frac{w_{50}}{h} = \frac{2}{\pi}\left[B_{50} - 1 - \ln(2B_{50} - 1) + \frac{\varepsilon_r - 1}{2\varepsilon_r}\left(\ln(B_{50} - 1) + 0{,}39 - \frac{0{,}61}{\varepsilon_r}\right)\right] =\tag{3.8}$$
   $$= \frac{2}{\pi}\left[5{,}712 - 1 - \ln(2\cdot 5{,}712 - 1) + \frac{4{,}3 - 1}{2\cdot 4{,}3}\left(\ln(5{,}712 - 1) + 0{,}39 - \frac{0{,}61}{4{,}3}\right)\right] = 1{,}9465$$
   $$w_{50} = \left(\frac{w_{50}}{h}\right) h = 1{,}9465\cdot 1{,}52\ \text{mm} = 2{,}959\ \text{mm} \tag{3.9}$$

2. **Větve děliče $100\ \Omega$:** Opět určíme konstantu $A$:
   $$A_{100} = \frac{Z_{0,2}}{60\ \Omega}\sqrt{\frac{\varepsilon_r + 1}{2}} + \frac{\varepsilon_r - 1}{\varepsilon_r + 1}\left(0{,}23 + \frac{0{,}11}{\varepsilon_r}\right) = \tag{3.10}$$$$=\frac{100\ \Omega}{60\ \Omega}\sqrt{\frac{4{,}3 + 1}{2}} + \frac{4{,}3 - 1}{4{,}3 + 1}\left(0{,}23 + \frac{0{,}11}{4{,}3}\right) = 2{,}872 > 1{,}52 $$
   Pro užší pásek ($A > 1{,}52$) platí:
   $$\frac{w_{100}}{h} = \frac{8\,e^{A_{100}}}{e^{2 A_{100}} - 2} = \frac{8\,e^{2{,}872}}{e^{2\cdot 2{,}872} - 2} = 0{,}4556 \tag{3.11}$$
   $$w_{100} = \left(\frac{w_{100}}{h}\right) h = 0{,}4556\cdot 1{,}52\ \text{mm} = 0{,}693\ \text{mm} \tag{3.12}$$

3. **Fázový posuv $-90^\circ$ pro LHCP:** Pro navrženou šířku $100\ \Omega$ větve ($w_{100} = 0{,}694\ \text{mm}$ po numerickém zpřesnění) určíme efektivní permitivitu a z ní čtvrtvlnný délkový rozdíl $\Delta l = \lambda_g / 4$ mezi spodní větví ($E_y$) a levou větví ($E_x$):
   $$\varepsilon_{\text{eff},100} = \frac{\varepsilon_r + 1}{2} + \frac{\varepsilon_r - 1}{2}\left(1 + 12\frac{h}{w_{100}}\right)^{-1/2} = \tag{3.13}$$$$=\frac{4{,}3 + 1}{2} + \frac{4{,}3 - 1}{2}\left(1 + 12\cdot\frac{1{,}52\ \text{mm}}{0{,}694\ \text{mm}}\right)^{-1/2} = 2{,}9658 $$
   $$\Delta l = \frac{c_0}{4\,f_c\sqrt{\varepsilon_{\text{eff},100}}} = \frac{2{,}9979\cdot 10^8\ \text{m/s}}{4\cdot 2{,}3325\cdot 10^9\ \text{Hz}\cdot\sqrt{2{,}9658}} = 18{,}658\ \text{mm} \tag{3.14}$$

### Impedanční přizpůsobení zářiče

Impedanční přizpůsobení napáječů flíčkové antény lze realizovat dvěma způsoby:

- **$\lambda/4$ transformátor:**
  - je úzkopásmovým přizpůsobením.
- **Zanoření napáječe do flíčku:**
  - je širokopásmovým přizpůsobením*,
  - umožňuje zkrátit napájecí cesty (významné zejména u substrátu s velkým ztrátovým činitelem),
  - zhoršuje osový poměr vlivem narušení proudů ortogonální cesty.

*Pozn.: Zanoření ze své podstaty nezmenšuje šířku pásma přizpůsobení.  

---

## 4. Průběh návrhu a numerické modelování
Pro prvotní realizaci bylo zvoleno zanoření napáječů do místa, kde se vstupní impedance flíčku rovná impedanci napáječe. Změnou délky zanoření mělo být dosaženo kompromisu mezi dostatečným přizpůsobením a přílišným narušením osového poměru. 

### Transformace zanořením

#### Simulace semi-empirického modelu

Prvním krokem bylo přímé připojení obou $100\ \Omega$ napájecích ramen k zářiči a přizpůsobení jejich impedance změnou hloubky zanoření. Současně musela být korigována délka flíčku pro ladění rezonanční frekvence. V modelu s T-článkem byla vstupní impedance výsledkem odezvy obou napájecích větví i zářiče, proto nebylo možné jednoznačně určit, která část soustavy způsobuje odchylku od přizpůsobení. 

Změnou parametrů se sice podařilo dosáhnout dostatečného přizpůsobení celé soustavy, ale v takovém případě anténa téměř nezářila. Z této situace vyplývá důležitý poznatek o této topologii: **nestačí sledovat pouze činitel odrazu celé soustavy**. 

#### Zjednodušení modelu

K oddělenému ladění jednotlivých ramen sloužil zjednodušený dvouportový model s přímými napájecími rameny. Každé rameno bylo možné budit samostatně, zatímco druhý port byl zakončen zátěží $100\ \Omega$. Tím se oddělilo ladění jednotlivých napájecích cest.

#### Výrazná kapacitní složka

Vstupní impedance portů vykazovaly v první simulaci výraznou kapacitní složku. Příčinou se zpočátku zdála být parazitní kapacitní vazba mezi napájecím vedením a okrajem zářiče v místě zářezu. Pro její potlačení byla zvětšena šířka drážky zářezu, avšak tato úprava kapacitní složku nesnížila. Ukázalo se tedy, že zdrojem kapacitní složky není samotná vazba mezi napáječem a flíčkem.

#### Vyhodnocení

Změna délky flíčku sice vykompenzovala kapacitní složku, ale současně zhoršila impedanční přizpůsobení delšího ramena: při zanoření přibližně $7\ \text{mm}$ klesla reálná složka impedance asi na $78\ \Omega$. Delší zanořování nemělo pozitivní efekt. Přímé hluboké zanoření proto **nebylo zvoleno** jako vhodné řešení.

*Pozn.: $\lambda/4$ fázovací článek způsobuje inverzi impedance, proto bylo nutné zanoření zvětšovat, a nikoliv snižovat.

### Hybridní přizpůsobení

Samotný čtvrtvlnný transformátor by byl v případě přímého připojení na okraj zářiče příliš úzký. Pro impedanci okraje flíčku přibližně $200\ \Omega$ (odhadované minimum) a napájecí vedení $100\ \Omega$ vychází jeho charakteristická impedance
$$Z_T = \sqrt{Z_0 R_{\text{edge}}} = \sqrt{100\ \Omega \cdot 200\ \Omega} = 141{,}4\ \Omega.$$
Na zadaném substrátu FR-4 byla modelová šířka transformátoru stanovena pomocí vztahů (3.10)–(3.12) na $0{,}224\ \text{mm}$.
Takto úzké vedení není z technologických důvodů možné na Ústavu radioelektroniky (UREL) vyrobit. Z tohoto důvodu byla zvolena kombinace mělkého zářezu (pro snížení vstupní impedance zářiče) a čtvrtvlnného transformátoru pro impedanční přizpůsobení zářiče k vedení ($100\ \Omega$).

Pro počáteční geometrii byla odhadem zvolena hloubka zářezu $2{,}50\ \text{mm}$ a mezera $0{,}50\ \text{mm}$.
#### Ladění délky flíčku a fázovacího úseku

Ladění probíhalo pomocí dvouportového modelu, systematicky dle následujícího postupu: 

1) Port 2 – referenční přímé rameno:
   - buzení pouze portu 2, port 1 zakončen $100\,\Omega$ zátěží,
   - naladění základního rozměru flíčku sledováním rezonančního kmitočtu,
   - přizpůsobení reálné složky impedance antény na $100\,\Omega$ pomocí transformátoru.
2) Port 1 – fázovací rameno $\lambda_g/4$:
   - buzení pouze portu 1, port 2 zakončen $100\,\Omega$ zátěží,
   - doladění délky fázovacího článku.
3) Simultánní buzení a ověření kruhové polarizace:
   - plné simultánní buzení,
   - kontrola osového poměru a zisku.

*Pozn.: Rezonanční kmitočet antény byl velmi citlivý na rozměr délky flíčku. Při rozmítání byl krok běžně $100\ \mu\text{m}$, nejméně pak $50\ \mu\text{m}$.

Pro rozlišení vlivu napájecího vedení od samotného zářiče se komplexní impedance analyticky přepočítala mezi třemi referenčními rovinami. V rovině portu **RP1** se určila vstupní impedance jako $Z_{\text{RP1}} = Z_0 \frac{1 + S_{ii}}{1 - S_{ii}}$. Přechod do roviny **RP2** (vstup transformátoru) a následně do roviny **RP3** (připojení k zářiči v zářezu) probíhal ve dvou krocích stejným postupem: nejprve se odstranil vliv vnějšího vedení a poté vliv čtvrtvlnného transformátoru. Pro každý úsek se ze šířky pásku a parametrů substrátu určila jeho vlnová impedance $Z_{0,k}$, fázová konstanta $\beta_k$ a konstanta útlumu $\alpha_k = \alpha_{d,k} + \alpha_{c,k}$ (dielektrické ztráty substrátu $\tan\delta$ a vodivostní ztráty mědi $\sigma_{\text{Cu}}$), tedy komplexní konstanta šíření $\gamma_k = \alpha_k + j\beta_k$. Vstupní impedance předchozí roviny $Z_{\text{in}}$ se nejprve převedla na činitel odrazu vztažený k vlnové impedanci daného úseku $\Gamma_{\text{in}} = \frac{Z_{\text{in}} - Z_{0,k}}{Z_{\text{in}} + Z_{0,k}}$. Posunem referenční roviny směrem k zářiči se odstranil fázový posuv i útlum vedení vztahem $\Gamma_{\text{L}} = \Gamma_{\text{in}} e^{2\gamma_k l_k}$ a zpětným výpočtem $Z_{\text{L}} = Z_{0,k} \frac{1 + \Gamma_{\text{L}}}{1 - \Gamma_{\text{L}}}$ se získala impedance na konci úseku ($Z_{\text{RP2}}$, resp. $Z_{\text{patch}}$). Tím bylo ladění jednotlivých parametrů vedení snazší.

#### Ověření geometrie napájení

Obě napájecí ramena byla po doladění parametrů spojena T-článkem. Před jeho začleněním však bylo upravené vedení (větší délka ramen, obloukové záhyby) znovu ověřeno pomocí simulace, která neshledala žádné zásadní rozdíly. Příklad geometrie modelu lze vidět na obrázku níže:

![Geometrie dvouportového modelu před začleněním T-článku (Model 6, 2D pohled shora)](images/geometrie_shora.png)

## 5. Nákres navržené antény

Parametry geometrie navržené antény pro zadaný substrát FR-4 jsou uvedeny v tabulce níže:

| Parametr geometrie                                   |             Označení             |     Hodnota [mm]     |
| :--------------------------------------------------- | :------------------------------: | :------------------: |
| Rozměr zářiče                                        |               $L$                |      $29{,}95$       |
| Hloubka zářezu                                       |            $y_{0,b}$             |       $2{,}50$       |
| Šířka drážky zářezu                                  |              $g_b$               |       $0{,}50$       |
| Šířka transformátoru ($Z_T \approx 131{,}4\ \Omega$) |              $w_T$               |       $0{,}30$       |
| Délka spodního transformátoru                        |            $l_{T,b}$             |      $19{,}50$       |
| Délka levého transformátoru                          |            $l_{T,l}$             |      $18{,}70$       |
| Šířka $100\ \Omega$ vedení                           |            $w_{100}$             |      $0{,}694$       |
| Délka spodní $100\ \Omega$ větve                     |           $L_{100,b}$            |      $54{,}26$       |
| Délka levé $100\ \Omega$ větve                       |           $L_{100,l}$            |      $35{,}42$       |
| Délka fázovacího úseku                               |            $\Delta l$            |      $18{,}84$       |
| Poloměr oblouků / T-zaoblení                         |    $R$ / $R_{\text{fillet}}$     | $3{,}00$ / $0{,}80$  |
| Šířka a délka vstupního úseku                        |        $w_{50}$, $l_{50}$        |  $2{,}98$, $9{,}00$  |
| Rozměr substrátu                                     | $W_{\text{sub}}, L_{\text{sub}}$ | $96{,}24$, $95{,}84$ |

Finální geometrie navržené antény a detail napájecí soustavy jsou zobrazeny na obrázcích níže:

![Nákres finální geometrie antény Model 4](images/model4_geometry_top_view.png)

![Detail transformátoru, zářezu a otočeného T-článku Modelu 4](images/model4_detail.png)

---

## 6. Výsledky simulace navržené antény

### Činitel odrazu na vstupu antény ($S_{11}$)

| Frekvence $f$ [GHz] | $\|S_{11}\|$ [dB] | Fáze $\arg(S_{11})$ [$^\circ$] |
| :---: | :---: | :---: |
| $2{,}3200$ | $-27{,}51$ | $+163{,}34$ |
| $2{,}3250$ | $-24{,}34$ | $+155{,}13$ |
| $2{,}3300$ | $-23{,}00$ | $+148{,}93$ |
| **$2{,}3325$ ($f_c$)** | **$-22{,}87$** | **$+147{,}24$** |
| $2{,}3350$ | $-22{,}75$ | $+145{,}54$ |
| $2{,}3400$ | $-23{,}23$ | $+147{,}03$ |
| $2{,}3450$ | $-23{,}87$ | $+156{,}43$ |

V celém pásmu $2{,}320\text{–}2{,}345\ \text{GHz}$ zůstává činitel odrazu pod hranicí $-10\ \text{dB}$ (konkrétně mezi $-27{,}5\ \text{dB}$ a $-22{,}7\ \text{dB}$), viz obrázek níže:

![Frekvenční závislost činitele odrazu S11 a vstupní impedance Zin finálního modelu (Model 4)](images/graf_S_parametry.png)

### Osový poměr

| Frekvence $f$ [GHz] | Poměr složek $\|E_y\| / \|E_x\|$ [-] | Fázový posuv $\Delta\phi$ [$^\circ$] | Osový poměr $\text{AR}$ [dB] |
| :---: | :---: | :---: | :---: |
| $2{,}3200$ | $1{,}180$ | $-111{,}22$ | $3{,}61$ |
| $2{,}3250$ | $1{,}112$ | $-104{,}38$ | $2{,}39$ |
| $2{,}3300$ | $1{,}067$ | $-96{,}84$ | $1{,}18$ |
| **$2{,}3325$ ($f_c$)** | **$1{,}055$** | **$-92{,}84$** | **$0{,}81$** |
| $2{,}3350$ | $1{,}046$ | $-88{,}84$ | **$0{,}43$** |
| $2{,}3400$ | $1{,}051$ | $-80{,}76$ | $1{,}47$ |
| $2{,}3450$ | $1{,}079$ | $-72{,}93$ | $2{,}71$ |

Na střední frekvenci $f_c = 2{,}3325\ \text{GHz}$ dosahuje osový poměr hodnoty **$\text{AR} = 0{,}81\ \text{dB}$** (minimum $0{,}43\ \text{dB}$ při $2{,}335\ \text{GHz}$). Na okrajích pásma však osový poměr nezanedbatelně roste (úhlová závislost je uvedena na obrázku níže):

![Úhlová závislost osového poměru AR(θ) v rovinách X-Z a Y-Z při f = 2,335 GHz (frekvenční průběh AR(f) je uveden na obrázku níže v sekci Zisk antény)](images/graf_osovy_pomer_AR.png)

### Zisk antény ($G_{\text{LHCP}}$)

Ve směru hlavního vyzařování ($+Z$, $\theta = 0^\circ$) při $f_c = 2{,}3325\ \text{GHz}$ dosahuje navržená anténa:
- **Směrovost (LHCP):** $D_{\text{LHCP}} = 7{,}74\ \text{dBi}$,
- **Zisk (LHCP):** $G_{\text{LHCP}} = 2{,}27\ \text{dBi}$,
- **Celková účinnost antény:** $\eta_{\text{tot}} = 28{,}4\ \%$ ($-5{,}47\ \text{dB}$).

Požadavek zisku antény ($5{,}5\ \text{dBi}$) nebyl splněn. Důvodem může být především velký ztrátový činitel substrátu antény ($\tan(\delta) = 0{,}02$). Frekvenční závislost zisku, osového poměru a potlačení křížové polarizace je znázorněna na obrázku níže:

![Frekvenční závislost realizovaného zisku, osového poměru AR(f) a potlačení křížové polarizace XPD(f) v ose vyzařování (+Z)](images/graf_zisk_frekvence.png)

### Směrový diagram

Směrové vyzařovací charakteristiky v 2D a 3D zobrazení jsou uvedeny na obrázcích níže:

![2D směrový diagram (řezy X-Z a Y-Z) a úhlová závislost osového poměru při f = 2,335 GHz](images/vyzarovaci_diagram_2d.png)

![3D vyzařovací diagram LHCP při f = 2,335 GHz (maximum směrovosti 7,76 dBi)](images/vyzarovaci_diagram_3d.png)

Hlavní vyzařovací lalok směřuje kolmo vzhůru od roviny zářiče, šířka svazku pro pokles o $3\ \text{dB}$ v rovinách $X\text{-}Z$ a $Y\text{-}Z$ je symetrická.

---

## 7. Realizace antény a výsledky měření

Anténa byla realizována na UREL. Podklady pro výrobu byly exportovány pomocí KiCad 10 do formátu STEP, ze kterého byly pomocí webové aplikace převedeny do formátu .sat.

### Změřený činitel odrazu

Obrázky níže postupně zobrazují změřený činitel odrazu v širokém pásmu, detail minima činitele odrazu v okolí rezonance a činitel odrazu pro zadané frekvenční pásmo SDARS:

![Změřený činitel odrazu |S11| v pásmu 0,8–8,0 GHz (minimum −34,0 dB při 2,222 GHz)](images/s11_musil.png)

![Detail změřeného činitele odrazu S11 v okolí rezonance (2,15–2,30 GHz) včetně fáze a Smithova diagramu](images/s11_musil_detail_fr.png)

![Detail změřeného činitele odrazu S11 v zadaném pásmu SDARS včetně fáze a Smithova diagramu](images/s11_musil_detail_sdars.png)

Při interpretaci rozdílů mezi numerickým modelem a měřeným vzorkem je třeba uvažovat zejména tyto vlivy:
1. **Tolerance dielektrických parametrů FR-4 ($\varepsilon_r$, $h$, $\tan\delta$):** výrobní tolerance permitivity substrátu není známa. Je tedy jednou z možných příčin nesouladu parametrů.
2. **Výrobní tolerance rozměrů:** případné podleptání či rozšíření úzkých transformátorů mění transformační poměr. Zde je potřeba zmínit hraničnost vyrobitelnosti zmíněného transformátoru z důvodu jeho šířky $0{,}30\ \text{mm}$. Výrobní tolerance však mohly mít značný vliv i na samotnou rezonanci antény (značná změna rezonanční frekvence i při rozdílu $50\ \mu\text{m}$, viz poznámka v kap. 4 – Hybridní přizpůsobení).

Z důvodu velké odlišnosti frekvence minima činitele odrazu od návrhové střední frekvence $f_c$ (posun o $111\ \text{MHz}$) nelze hodnotit ostatní parametry antény (zisk, osový poměr a směrovost) a odhadovat dosažené výsledky bez dalšího měření (viz vyhodnocení v kap. 4 – Transformace zanořením). 

---

## 8. Závěrečné zhodnocení

Cílem projektu bylo navrhnout a realizovat čtvercovou mikropáskovou anténu na substrátu FR-4 pro službu SDARS ($2{,}32\text{–}2{,}345\ \text{GHz}$) s levotočivou kruhovou polarizací (LHCP) a nesymetrickým $50\ \Omega$ napájecím děličem výkonu. Zdrojové soubory jsou k dispozici na adrese https://github.com/Musislik/anteny.

- **Průběh návrhu a volba topologie:** Z výchozího analytického návrhu ($L = 30{,}896\ \text{mm}$, $w_{50} = 2{,}959\ \text{mm}$, $w_{100} = 0{,}693\ \text{mm}$, $\Delta l = 18{,}658\ \text{mm}$) se při numerickém modelování neosvědčilo přímé hluboké zanoření napáječů (při zanoření cca $7\ \text{mm}$ klesla reálná složka impedance na $78\ \Omega$ a zhoršilo se vyzařování) ani samostatný čtvrtvlnný transformátor na okraj zářiče ($w_T = 0{,}224\ \text{mm}$ pod technologickou mezí výroby na UREL). Zvoleno proto bylo dvoustupňové přizpůsobení kombinující mělký zářez ($2{,}50\ \text{mm}$) a čtvrtvlnný transformátor ($w_T = 0{,}30\ \text{mm}$), které bylo doladěno na dvouportovém modelu pomocí analytického posunu referenčních rovin RP1–RP3 (výsledný rozměr zářiče $L = 29{,}95\ \text{mm}$, fázovací úsek $\Delta l = 18{,}84\ \text{mm}$).
- **Simulované parametry finálního modelu (Model 4):** V celém pásmu SDARS bylo dosaženo uspokojivého impedančního přizpůsobení ($|S_{11}| \le -22{,}75\ \text{dB}$; při $f_c = 2{,}3325\ \text{GHz}$ je $|S_{11}| = -22{,}87\ \text{dB}$) a vysoké čistoty kruhové polarizace ($\text{AR} = 0{,}81\ \text{dB}$ při $f_c$, minimum $0{,}43\ \text{dB}$ při $2{,}335\ \text{GHz}$, na dolním okraji pásma $2{,}320\ \text{GHz}$ nárůst na $3{,}61\ \text{dB}$). Ačkoliv směrovost činí $D_{\text{LHCP}} = 7{,}74\ \text{dBi}$, vysoké dielektrické ztráty substrátu FR-4 ($\tan(\delta) = 0{,}02$) snižují celkovou účinnost na $\eta_{\text{tot}} = 28{,}4\ \%$ ($-5{,}47\ \text{dB}$), a výsledný realizovaný zisk dosahuje $G_{\text{LHCP}} = 2{,}27\ \text{dBi}$ při $f_c$ (maximum v pásmu $2{,}29\ \text{dBi}$ při $2{,}335\ \text{GHz}$). Požadavek zisku $5{,}5\ \text{dBi}$ tak nebyl splněn.
- **Realizace a měření:** U vyrobeného vzorku bylo naměřeno minimum činitele odrazu $|S_{11}| = -34{,}0\ \text{dB}$ na frekvenci $2{,}222\ \text{GHz}$, tedy o $111\ \text{MHz}$ níže oproti návrhové střední frekvenci $f_c$. V cílovém pásmu SDARS není reálná anténa přizpůsobena pod $-10\ \text{dB}$, pravděpodobně vlivem neznámých tolerancí parametrů FR-4 a výrobních tolerancí rozměrů zářiče i úzkých transformátorů. Vzhledem k tomuto frekvenčnímu posunu nelze zisk a osový poměr vyrobené antény bez dalšího měření spolehlivě vyhodnotit.
