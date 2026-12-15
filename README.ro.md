# Multi-Watch pentru SDR#

Plugin pentru SDR# care urmărește mai multe frecvențe deodată pe spectrul și waterfall-ul pe care SDR# le afișează deja și mută VFO-ul pe cea care are transmisie. Funcționează cu orice sursă SDR# a cărei bandă afișată conține frecvențele urmărite (Airspy, RTL-SDR, SDRplay, SpyServer).

Doar versiune binară: codul sursă nu este publicat.

Este un plugin terț independent pentru SDR#. Nu este creat, certificat sau recomandat de Airspy.

Versiunea în engleză: [README.md](README.md).

## Capturi de ecran

Ferestrele pluginului, desenate de plugin însuși cu date de exemplu (fără semnal real). În SDR# urmează tema SDR#. Numărul versiunii din dreapta jos a ferestrei pluginului e un link către pagina proiectului.

![Fereastra pluginului, grupul PMR446](docs/images/panel-pmr.png)

![Fereastra Multi-Watch Listening: frecvențele detectate sunt verzi](docs/images/listening.png)

![Fereastra pluginului, grupul Airband](docs/images/panel-airband.png)

![Fereastra de informații Airband](docs/images/info-airband.png)

## Cum funcționează

- La fiecare 100 ms pluginul citește spectrul afișat de SDR# (`GetSpectrumSnapshot`, aceleași date ca waterfall-ul, 4096 de puncte pe banda utilizabilă).
- Zgomotul de fond este nivelul median al acelui spectru. Pentru fiecare frecvență urmărită, pluginul ia cel mai înalt punct pe ±6,25 kHz (un canal de 12,5 kHz) și îl compară cu zgomotul. O frecvență al cărei nivel e cu cel puțin **Detection Threshold** dB peste zgomot are semnal.
- VFO-ul merge pe prima frecvență cu semnal și **rămâne acolo cât are semnal**. Când semnalul de pe ea se termină, pluginul așteaptă **Hold Time**; dacă frecvența e tot liniștită și alta are semnal, VFO-ul trece pe cea mai puternică dintre ele. Dacă niciuna nu are semnal, VFO-ul rămâne unde e. Dacă pui VFO-ul cu mâna pe o frecvență urmărită care are semnal, acea transmisie e cea selectată și VFO-ul nu trece pe una mai puternică cât ține ea.
- Se pot urmări doar frecvențele din banda afișată. Una din afara ei apare ca „Out of band".
- Se detectează doar nivelul semnalului. Pluginul nu se uită la mod, modulație sau conținutul transmisiei.

## Grupuri

| Grup | Frecvențe |
|---|---|
| **VHF**, **UHF**, **Airband** | Câte 7 frecvențe introduse de tine pentru fiecare din VHF, UHF și Airband (MHz, 5 zecimale), fiecare cu bifă. **Current** copiază în casetă frecvența curentă a VFO-ului. Micul buton **S** din stânga casetei (select) duce VFO-ul pe acea frecvență, iar pluginul rămâne pe ea cât are semnal, chiar dacă alta a avut semnal prima. Airband e banda aviației (118 până la 137 MHz, AM); selectarea grupului Airband trece SDR# pe AM, selectarea oricărui alt grup îl trece pe NFM (îl schimbi manual dacă ai nevoie de alt mod). La selectarea unui grup se setează și lățimea de bandă a filtrului: 6,25 kHz la dPMR446, 10 kHz la CB și Airband, 12,5 kHz la PMR446, FRS/GMRS, VHF și UHF. Butonul **i** deschide o fereastră cu limitele benzilor și sensul lui Out of band. Grupul UHF preia frecvențele salvate de vechiul grup Manual. |
| **PMR446** | Cele 16 canale PMR446, de la 446,00625 la 446,19375 MHz din 12,5 în 12,5 kHz (canalul 9 e 446,10625 MHz). Fiecare canal are bifă, toate bifate implicit. |
| **dPMR446** | Cele 32 de canale dPMR446, de la 446,003125 la 446,196875 MHz din 6,25 în 6,25 kHz. Fiecare canal are bifă; la prima pornire sunt bifate canalele 1, 3, 11, 16, 17, 22, 28 și 30. Semnalul se caută la ±3,125 kHz de canal. Pluginul doar găsește semnalul și acordează pe el; nu decodează dPMR. |
| **FRS/GMRS** | Cele 22 de canale FRS / GMRS (FM, 12,5 kHz): canalele 1 până la 7 sunt de la 462,5625 la 462,7125 MHz din 25 în 25 kHz, canalele 8 până la 14 de la 467,5625 la 467,7125 MHz din 25 în 25 kHz, canalele 15 până la 22 de la 462,5500 la 462,7250 MHz din 25 în 25 kHz. Fiecare canal are bifă; la prima pornire sunt bifate canalele 1 până la 7 și 15 până la 22. Canalele 8 până la 14 sunt la circa 5 MHz de celelalte, deci încap în același spectru doar când el e atât de lat (altfel starea lor e **Out of band**). |
| **CB** | Cele 40 de canale CB europene, de la 26,965 la 27,405 MHz, din 10 în 10 kHz (canalele 23, 24 și 25 nu sunt în ordinea frecvenței: 27,255, 27,235 și 27,245 MHz; canalul 22 e 27,225 MHz). Fiecare canal are bifă; la prima pornire sunt bifate doar canalele 9, 19 și 22. Semnalul se caută pe ±5 kHz în jurul canalului, nu ±6,25 kHz, pentru că canalele sunt la doar 10 kHz distanță. |

**Avertisment (PMR446 și CB):** multe canale bifate, mai ales în grupul CB (40 de canale), pot produce lag în SDR#. Bifează doar canalele de care ai nevoie; butonul cu pătrat tăiat le debifează pe toate, iar la prima pornire a CB sunt bifate doar canalele 9, 19 și 22.

Se urmărește doar grupul selectat. Selectarea unui grup pune VFO-ul pe prima frecvență bifată și centrează spectrul: la VHF, UHF și Airband pe **mediana** frecvențelor bifate **după valoare**, nu după ordinea în care au fost introduse (cu două, cea mai mare; cu trei, cea din mijloc; cu patru, cea mai mare din cele două din mijloc; cu cinci, a treia), la PMR446 și CB pe mijlocul dintre cea mai mică și cea mai mare (la PMR446 cu toate canalele bifate, 446,100 MHz). O frecvență departe de centru poate ieși din banda afișată. Nu se mișcă nimic dacă nicio frecvență nu e bifată sau sursa nu poate fi tunată.

## Ferestre

- **Rotița mouse-ului:** când fereastra pluginului sau cea de status are bară de scroll verticală, rotița deasupra ei o derulează, fără să selectezi întâi bara. Deasupra unui slider sau a unei casete de frecvență rotița continuă să schimbe acel control.
- **Fereastra pluginului:** meniul principal → Plugins → `Navigation : Multi-Watch`. Conține **Enabled**, **Force Free Tuning**, grupul, cele două reglaje, frecvențele și un buton care arată sau ascunde fereastra de status.
- Fereastra de status **Multi-Watch Listening** (butonul cu iconița cu bare): **Listening** arată frecvența pe care e VFO-ul (la PMR446 și CB: `Ch n - frecvență`). Dedesubt, câte un rând pentru fiecare frecvență bifată din grup, cu starea și nivelul în dB peste zgomot:
  - **SIGNAL**: are semnal (rândul e bold; aceste rânduri sunt primele în listă, cel ascultat în fruntea ei, marcat cu `>`);
  - **Idle**: fără semnal;
  - **Out of band**: frecvența e în afara benzii afișate;
  - **Off**, **No frequency**: nebifată sau 0 MHz.

  Fereastra are scroll vertical când e prea mică pentru listă.

## DMR Decoder

Multi-Watch nu schimbă modul SDR# pentru DMR: pluginul [DMR Decoder](https://github.com/ms74ro/Advanced-DMR-Decoder-for-SDRSharp) decodează singur un semnal DMR pe frecvența ascultată și are setările lui pentru audio (de exemplu **Voice in NFM** și **Mute DMR Idle in NFM**). Multi-Watch doar citește dacă acel plugin e instalat și activat, iar fereastra de status arată o linie când nu e (nu la grupurile CB și Airband, pe care DMR Decoder nu le decodează): „DMR Decoder plugin not installed", „DMR Decoder is not enabled" sau „DMR Decoder cannot be read". Nu se arată nimic cât e instalat și activat.

## CTCSS DCS Squelch

Când pluginul [CTCSS DCS Squelch](https://github.com/ms74ro/CTCSSDCS-for-SDRsharp) e instalat și activat, tonul sau codul pe care îl detectează pe frecvența ascultată se scrie după acea frecvență în fereastra de status cât ține semnalul, de exemplu `CTCSS 88.5` sau `DCS D023N`. Multi-Watch doar citește ce a detectat acel plugin după ce VFO-ul a ajuns pe frecvență; nu se arată nimic când pluginul lipsește sau nu e activat, sau când n-a detectat nimic. Doar frecvența ascultată îl arată: VFO-ul e acordat pe ea, iar pluginul detectează numai pe semnalul acordat.

## Reglaje

| Reglaj | Ce face |
|---|---|
| **Enabled** | Pornește sau oprește urmărirea. |
| **Force Free Tuning** | Bifat implicit. Cât Multi-Watch e activ, ține stilul de tuning al SDR# pe Free și restaurează stilul anterior când Multi-Watch e dezactivat sau bifa e scoasă. În stilul Center, orice tuning mută centrul spectrului, deci frecvențele urmărite ies din banda citită de plugin. Se restaurează doar un stil schimbat de acest plugin. |
| **Auto watch** | Debifat implicit; doar pentru grupurile VHF, UHF și Airband, independent pentru fiecare. În loc de cele șapte frecvențe tastate, urmărește orice semnal găsit într-un interval, cele mai puternice șapte cel mult, și ascultă cel mai puternic; frecvențele găsite apar în fereastra de status și se uită după timpul de menținere. Cele șapte casete de frecvență sunt dezactivate cât e bifat. Bifarea ia intervalul din spectrul pe care îl arată SDR# în acel moment (la Airband doar partea din 118 - 137 MHz, banda de voce, iar casetele nu primesc nimic în afara ei; VHF și UHF nu au limită); cele două casete **Interval (MHz)** (De la, Până la) de sub frecvențe îl ajustează, iar fiecare grup își păstrează intervalul. Când intervalul se schimbă sau se selectează grupul, pluginul mută spectrul și VFO-ul în mijlocul intervalului; când intervalul e mai lat decât poate arăta SDR# (depinde de rata de eșantionare), spectrul începe de la capătul de jos și se caută doar în acea parte (fereastra de status o arată). Frecvența unui semnal se rotunjește la 25 kHz la Airband (canalele de 8,33 kHz nu se disting) și la 6,25 kHz la VHF și UHF. **Ignore (MHz)** (sub interval): frecvențe pe care Auto watch le sare, de exemplu o stație mereu pornită; câte o listă pentru VHF, UHF și Airband (salvată). **+** adaugă frecvența pe care e acordat SDR# (cea selectată în spectru, rotunjită la 25 kHz la Airband, 6,25 kHz la VHF și UHF) sau una nouă tastată în casetă și **+** (sau Enter); se alege una din listă (sau se tastează) și **-** o șterge. Un semnal la cel mult jumătate de pas (12,5 kHz la Airband, 3,125 kHz la VHF și UHF) de ea nu se urmărește. Pentru a ignora un interval întreg (dispozitive IoT pe 433 sau 868 MHz, de exemplu) îl scrii ca `433.05-434.79` și apeși **+**; se șterge la fel. Cât caseta e goală și nefolosită arată câte intrări (frecvențe sau intervale) sunt ignorate în grup (`n ignored`); textul dispare când faci clic în casetă. Caseta și butoanele sunt dezactivate cât Auto watch nu e bifat. || | Frecvențele urmărite (vezi mai sus). |
| **Group** | Frecvențele urmărite (vezi mai sus). |
| **Detection Threshold** | 3 până la 30 dB peste zgomot, implicit 9 dB. Mai jos = mai sensibil, dar zgomotul poate declanșa detecția. Butonul de reset (săgeată circulară, în coloana butoanelor **Current**) readuce acest reglaj și Hold Time la valorile implicite. |
| **Freq. Manager** | Grupul din Frequency Manager care se selectează când se selectează acest grup Multi-Watch. Lista e caseta Group a Frequency Manager din SDR# (citită din nou la fiecare deschidere); **(no change)**, implicit, lasă Frequency Manager așa cum e. Fiecare grup Multi-Watch își ține alegerea lui, salvată sub `plugin.multiwatch.frequencyManagerGroup.*`. Dacă **Show on spectrum** e bifat în Frequency Manager, Multi-Watch îl debifează și îl bifează la loc după schimbarea grupului, ca intrările de pe spectru să urmeze grupul. Rămâne nefolosită (**Frequency Manager not found**) dacă Frequency Manager nu se găsește în SDR#. Când SDR# pornește cu pluginul activ, grupul ales pentru grupul Multi-Watch curent se selectează singur în Frequency Manager (se reîncearcă până la 10 secunde cât timp Frequency Manager nu e gata). |
| **Auto gain (optimization)** | Debifat implicit; disponibil doar când sursa SDR# e Airspy în modul de gain Sensitive sau Linear (cursorul Gain unic) sau RTL-SDR cu Tuner AGC oprit (cursorul RF Gain), altfel e gri. Cât se ascultă o transmisie: când receptorul e supraîncărcat de semnal (receptorul aproape de emițător: împrejurimile semnalului, la 20 - 60 kHz de fiecare parte, sunt cu 7 dB sau mai mult peste zgomot cât semnalul e cu cel puțin 40 dB peste el, sau vârful e peste -10 dBFS) gain-ul scade cu un pas la fiecare jumătate de secundă până nu mai e, iar un semnal puternic care își lasă împrejurimile curate nu e atins, iar când semnalul e detectat dar se pierde mereu (3 pierderi în 4 secunde) gain-ul crește câte un pas, cel mult 5 pași peste setarea ta și niciodată cât semnalul e prea puternic. Când nicio frecvență nu a avut semnal cât **Hold Time**, revine setarea ta de gain (și când caseta e debifată, pluginul dezactivat sau SDR# închis). Un gain mutat de tine cu mâna cât e schimbat devine setarea ta. Cât lucrează, fereastra **Multi-Watch Listening** arată o linie `Auto gain: 9 (-3)`: gain-ul curent și schimbarea față de setarea ta. |
| **Check for Updates** | Debifat implicit. O dată pe zi pluginul întreabă GitHub (github.com/ms74ro) care e cea mai nouă versiune și, dacă există una mai nouă, afișează „(vX available)” lângă numărul versiunii, care devine link către pagina de descărcare. Nu se descarcă și nu se instalează nimic. Verificarea trimite o cerere web de pe calculatorul tău, de aceea e debifată implicit. |
| **Hold Time** | 100 până la 5000 ms, implicit 1500 ms. Cât poate sta liniștită frecvența ascultată înainte ca VFO-ul să treacă pe alta. |
| **M1 până la M4** | Patru butoane mici lângă potențiometrul Detection Threshold, memorii pentru **Detection Threshold** și **Hold Time** împreună. Clic dreapta salvează cele două setări de acum; un clic aduce înapoi cele salvate; Shift + clic dreapta golește memoria. O memorie încă goală e estompată și nu face nimic la clic; tooltip-ul arată ce conține o memorie. Se salvează la ieșire. |
| **Freq 1 până la 7 (MHz)** | Frecvențele grupului VHF, UHF sau Airband, fiecare cu bifă. |
| **Ch 1 până la 16 / 22 / 32 / 40** | Canalele PMR446, FRS / GMRS, dPMR446 sau CB, fiecare cu bifă. Butonul cu pătrat tăiat, în dreapta butonului ferestrei de status, le debifează pe toate (se vede doar la aceste grupuri cu canale). |

Reglajele se salvează în `SDRSharp.config`, sub `plugin.ms74ro.multiwatch.*`, când se închide SDR# (cele salvate de o versiune anterioară sub `plugin.multiwatch.*` sunt preluate).

## Instalare

1. Închide SDR#.
2. Extrage arhiva ultimei versiuni și copiază folderul `ms74ro.MultiWatch` în folderul `Plugins` al instalării tale SDR# (pentru rulare e nevoie doar de `SDRSharp.MultiWatch.dll`).
3. Pornește SDR#: pluginul e în meniul **Plugins**, ca **Multi-Watch**. Bifează **Enabled** în fereastra lui ca să înceapă urmărirea.

## Notă legală

Ascultarea comunicațiilor radio poate fi reglementată. Verifică regulile care se aplică unde locuiești.
