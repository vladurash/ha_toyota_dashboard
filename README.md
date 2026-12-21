# ENGLISH #

# Toyota “Corolla” Dashboard: Installation and Customization

**For Romanian, go here: [Romanian](#romanian)**

Dashboard for the **Toyota EU community (ha_toyota)** integration from HACS. It includes:

- **Header:** mileage and operating hours since the last maintenance service (MNT) and the last hybrid system check (HSC), plus the number of days remaining until the next ones are due.
- **Vehicle status:** vehicle image, top-down diagram showing doors, windows and locks, active alerts, and the latest notification.
- **Statistics:** kilometers driven per day, week, month and year; fuel level and range; driving score; chart showing daily mileage over the last 30 days.
- **Complete trip history:**
  - totals: trips, kilometers, hours, percentage driven in electric mode, fuel consumption;
  - monthly mileage and a monthly breakdown table;
  - a day × hour heatmap showing when you drive;
  - the last 10 trips.

The `toyota_dashboard.yaml` file **contains no personal data**: no VIN, license plate number, device IDs, addresses or coordinates. All values are retrieved at runtime from your own entities. The vehicle ID (required for trip history) is detected automatically.

---

## 1. Requirements

| Requirement | Where | Notes |
|---|---|---|
| Home Assistant with **Sections** view support | — | Any version from 2024 onwards |
| **Toyota EU community** (`ha_toyota`) **≥ 4.2.0** | HACS → Integrations | Older versions do not support permanent trip history |
| **button-card** | HACS → Frontend | Almost the entire dashboard is built with it |
| **apexcharts-card** | HACS → Frontend | Used for the "Km per day" chart |

The dashboard was designed for a **Corolla Hybrid**. It also works with non-hybrid vehicles, but the "electric / EV" values will be 0%.

---

## 2. Enable permanent trip history (one-time setup)

1. **Settings → Devices & services → Toyota → Configure**. Enable **"Keep a permanent trip history"** and save.
2. Import the trips still available from Toyota (approximately the last 12 months): go to **Developer Tools → Actions**, switch to **YAML mode**, and run:

   ```yaml
   action: toyota.fetch_trip_history
   data:
     device_id: <select your vehicle using UI mode>
     days: 400
   ```

   This takes 15–30 seconds. The response shows how many trips were imported (`fetched`) and how many are stored in total (`total`).

From this point onwards, new trips are added automatically. **Toyota deletes trips older than one year**, so once enabled, Home Assistant's trip history will cover an increasingly longer period than the history still available from Toyota.

---

## 3. Mandatory replacements in the file

Open `toyota_dashboard.yaml` in a text editor (VS Code, Notepad++, or File Editor in HA) and use **Find & Replace** for the following:

| Find | Replace with | Where to find the value |
|---|---|---|
| `mycar` | **Your Toyota entity prefix** | Settings → Entities, search for "odometer". If the entity is `sensor.ab12cde_odometer`, the prefix is `ab12cde` (lowercase). |
| `MYPLATE` | The text that **starts Toyota notifications** (usually the license plate number, in uppercase) | Developer Tools → States → `sensor.<prefix>_notifications`, check the attribute containing the messages. Example: "AB12CDE: The vehicle's tailgate is open." → `AB12CDE`. If your messages do not have this kind of prefix, you can leave `MYPLATE` unchanged. |

> Quick check: after replacement, `mycar` should no longer appear anywhere in the file.

### Entities used (after replacement)

`sensor.<prefix>_`: `odometer`, `fuel_level`, `fuel_range`, `last_service_detail`, `last_successful_fetch`, `last_trip_score`, `notifications`, `status_last_reported_by_car`, `warning_lights`, `current_day_statistics`, `current_week_statistics`, `current_month_statistics`, `current_year_statistics`

`binary_sensor.<prefix>_`: `hood`, `trunk`, `trunk_lock`, `vehicle_health`, plus `*_door`, `*_lock` and `*_window` for `driverseat`, `passengerseat`, `leftrearseat` and `rightrearseat`

`device_tracker.<prefix>_parking_location`

If one of these entities is missing for your vehicle (for example, the window sensors), the corresponding card will treat it as "unknown". The rest of the dashboard will continue to work normally.

---

## 4. Import into Home Assistant

**Option A: Create a new dashboard (recommended)**

1. **Settings → Dashboards → Add dashboard → New dashboard from scratch.**
2. Open it, then select **✏️ (Edit) → ⋮ → Raw configuration editor**.
3. Delete all existing content, paste the entire `toyota_dashboard.yaml` file and click **Save**.

**Option B: Add it as a new tab in an existing dashboard**

1. In your existing dashboard, select **✏️ → ⋮ → Raw configuration editor**.
2. Under `views:`, paste only the block starting with `- title: Corolla` (everything following the `views:` line in the file). Preserve the indentation.
3. If you already have a tab with `path: corolla`, change `path:` to a different value.

After saving, reload the page using Ctrl+F5 to ensure button-card and apexcharts-card are loaded.

---

## 5. Optional Customizations

### 5.1 Maintenance (MNT) and hybrid system check (HSC) intervals

Default settings: **maintenance every 6 months or 7,500 km**, **HSC every 12 months or 15,000 km**, whichever comes first. To use different intervals, modify the following values in the file:

| What to change | Text to search for | Number of occurrences |
|---|---|---|
| Interval calculations | `plan('MNT', 6, 7500), HSC = plan('HSC', 12, 15000)` | 6 (once in each card; replace all occurrences) |
| Estimated operating-hour limit for maintenance | `7500 / HR.vavg` (km) and `* 182.5` (days = 6 months) | 1 each |
| Displayed text | `of 7,500 km`, `of 15,000 km`, `6-month limit`, `1-year limit`, `Maintenance every 6 months or 7,500 km, HSC every 1 year or 15,000 km` | 1 each |

The **`MNT` and `HSC` categories** are those reported by Toyota in the service history under `sensor.<prefix>_last_service_detail`, the `services` attribute, and its `category` field. If your vehicle uses different category codes, replace `'MNT'` and `'HSC'` with your own codes. If the service history is empty, the maintenance cards will not be displayed.

### 5.2 Fuel tank capacity

Search for `TANK = 43` and enter your vehicle's fuel tank capacity in liters. You can also change the text `Corolla Hybrid tank` in the same card.

### 5.3 Tab title

Change `title: Corolla` and `path: corolla` at the beginning of the file.

### 5.4 Language and formatting

The displayed text is in Romanian. Dates and numbers use the `ro-RO` locale (appears 21 times). To use another locale, replace `ro-RO` with `en-GB`, `de-DE`, etc. The displayed text must be translated manually.

---

## 6. Common Issues

| What you see | Cause / Solution |
|---|---|
| "Error: Trip history is disabled..." in "Trip History" | The option in step 2 has not been enabled. |
| "Service toyota.get_trip_history not found" | The integration version is older than 4.2.0. Update it through HACS and restart HA. |
| "Complete History" shows only a few trips | You have not run `toyota.fetch_trip_history` (step 2). |
| Cards displaying "Custom element doesn't exist: button-card" | button-card is not installed, or the browser is using an outdated cached version (Ctrl+F5). |
| All values display "–" | The prefix from step 3 is incorrect. Check `sensor.<prefix>_odometer` under States. |
| "Operating hours since MNT" displays a warning saying "history only starts from..." | The last maintenance service is older than the first stored trip. The value only covers the available history and will become complete after the next maintenance service. |
| The "Km per day" chart is empty | `sensor.<prefix>_odometer` does not yet have long-term statistics. These become available after the first day. |

---

## 7. Privacy When Sharing

- The file contains no VIN, license plate number, device ID or coordinates.
- However, when running, the dashboard **displays** real vehicle data: mileage, vehicle color and year, parking area, and trip history. Be careful about what is visible in screenshots you publish.
- `toyota.get_trip_history` does not return departure and arrival coordinates unless you explicitly request `include_location: true`. The dashboard does not request them.


# ROMANIAN

# Dashboard Toyota „Corolla”: instalare și adaptare

Dashboard pentru integrarea **Toyota EU community (ha_toyota)** din HACS. Conține:

- **Header:** km și ore de funcționare de la ultima revizie (MNT) și de la ultimul test hibrid (HSC), plus câte zile mai sunt până la următoarele.
- **Starea mașinii:** imaginea mașinii, schema văzută de sus cu uși, geamuri și încuietori, alertele active și ultima notificare.
- **Statistici:** km pe zi, săptămână, lună și an; combustibil și autonomie; scorul de condus; grafic cu km pe zi în ultimele 30 de zile.
- **Istoric complet de curse:**
  - totaluri: curse, km, ore, procent parcurs în electric, consum;
  - km pe lună și un tabel pe luni;
  - o hartă zi × oră cu momentele în care conduci;
  - ultimele 10 curse.

Fișierul `toyota_dashboard.yaml` **nu conține date personale**: nici VIN, nici număr de înmatriculare, nici ID-uri de dispozitiv, adrese sau coordonate. Toate valorile se citesc la rulare din entitățile tale. ID-ul mașinii (necesar pentru istoricul de curse) e detectat automat.

---

## 1. Ce îți trebuie

| Ce | Unde | Observații |
|---|---|---|
| Home Assistant cu vizualizări de tip **Sections** | — | orice versiune din 2024 încoace |
| **Toyota EU community** (`ha_toyota`) **≥ 4.2.0** | HACS → Integrations | versiunile mai vechi nu au istoricul permanent de curse |
| **button-card** | HACS → Frontend | aproape tot dashboard-ul e construit cu el |
| **apexcharts-card** | HACS → Frontend | pentru graficul „Km pe zi” |

Dashboard-ul a fost făcut pentru o **Corolla Hybrid**. Pe o mașină care nu e hibridă funcționează și el, dar valorile „electric / EV” vor fi 0%.

---

## 2. Activează istoricul permanent de curse (o singură dată)

1. **Setări → Dispozitive și servicii → Toyota → Configurare**. Bifează **„Keep a permanent trip history”** și salvează.
2. Adu cursele pe care Toyota le mai păstrează (cam ultimele 12 luni): **Instrumente pentru dezvoltatori → Acțiuni**, comută pe **YAML mode** și rulează:

   ```yaml
   action: toyota.fetch_trip_history
   data:
     device_id: <alege mașina din UI mode>
     days: 400
   ```

   Durează 15–30 de secunde. Răspunsul arată câte curse au fost aduse (`fetched`) și câte sunt salvate în total (`total`).

De aici încolo, cursele noi se adaugă automat. **Toyota șterge cursele mai vechi de un an**, așa că, odată activat, istoricul din Home Assistant va acoperi o perioadă tot mai lungă decât ce mai găsești la Toyota.

---

## 3. Înlocuiri obligatorii în fișier

Deschide `toyota_dashboard.yaml` într-un editor de text (VS Code, Notepad++, File Editor din HA) și fă **Find & Replace** pentru:

| Caută | Înlocuiește cu | Unde găsești valoarea |
|---|---|---|
| `mycar` | **prefixul entităților tale Toyota** | Setări → Entități, caută „odometer”. Dacă entitatea e `sensor.ab12cde_odometer`, prefixul e `ab12cde` (litere mici). |
| `MYPLATE` | textul cu care **încep notificările** Toyota (de obicei numărul de înmatriculare, cu majuscule) | Instrumente pentru dezvoltatori → Stări → `sensor.<prefix>_notifications`, atributul cu mesajele. Ex.: „AB12CDE: Hayonul mașinii este deschis.” → `AB12CDE`. Dacă mesajele tale nu au un astfel de început, poți lăsa `MYPLATE` așa cum e. |

> Verificare rapidă: după înlocuire, în fișier nu mai trebuie să apară `mycar`.

### Entitățile folosite (după înlocuire)

`sensor.<prefix>_`: `odometer`, `fuel_level`, `fuel_range`, `last_service_detail`, `last_successful_fetch`, `last_trip_score`, `notifications`, `status_last_reported_by_car`, `warning_lights`, `current_day_statistics`, `current_week_statistics`, `current_month_statistics`, `current_year_statistics`

`binary_sensor.<prefix>_`: `hood`, `trunk`, `trunk_lock`, `vehicle_health`, plus `*_door`, `*_lock` și `*_window` pentru `driverseat`, `passengerseat`, `leftrearseat` și `rightrearseat`

`device_tracker.<prefix>_parking_location`

Dacă la mașina ta lipsește una dintre ele (de exemplu senzorii de geamuri), cardul respectiv o tratează ca „necunoscută”. Restul dashboard-ului funcționează normal.

---

## 4. Import în Home Assistant

**Varianta A: dashboard nou (recomandat)**
1. **Setări → Dashboard-uri → Adaugă dashboard → Dashboard nou de la zero.**
2. Deschide-l, apoi **✏️ (Editează) → ⋮ → Editor de configurație brută**.
3. Șterge tot conținutul, lipește tot fișierul `toyota_dashboard.yaml` și apasă **Salvează**.

**Varianta B: ca tab nou într-un dashboard existent**
1. În dashboard-ul existent: **✏️ → ⋮ → Editor de configurație brută**.
2. Sub `views:` lipește doar blocul care începe cu `- title: Corolla` (tot ce urmează după linia `views:` din fișier). Păstrează indentarea.
3. Dacă ai deja un tab cu `path: corolla`, schimbă `path:` cu altul.

După salvare, reîncarcă pagina cu Ctrl+F5, ca să se încarce button-card și apexcharts-card.

---

## 5. Adaptări opționale

### 5.1 Intervalele de revizie (MNT) și de test hibrid (HSC)

Implicit: **revizie la 6 luni sau 7.500 km**, **test HSC la 12 luni sau 15.000 km**, oricare vine prima. Pentru alte intervale, modifică în fișier:

| Ce schimbi | Text de căutat | De câte ori apare |
|---|---|---|
| calculul intervalelor | `plan('MNT', 6, 7500), HSC = plan('HSC', 12, 15000)` | 6 (câte o dată în fiecare card; înlocuiește peste tot) |
| limita de ore estimată pentru revizie | `7500 / HR.vavg` (km) și `* 182.5` (zile = 6 luni) | câte 1 |
| textele afișate | `din 7.500 km`, `din 15.000 km`, `limita de 6 luni`, `limita de 1 an`, `Revizie la 6 luni sau 7.500 km, test HSC la 1 an sau 15.000 km` | câte 1 |

**Categoriile `MNT` și `HSC`** sunt cele din istoricul de service raportat de Toyota în `sensor.<prefix>_last_service_detail`, atributul `services`, câmpul `category`. Dacă la tine categoriile au alte coduri, înlocuiește `'MNT'` și `'HSC'` cu codurile tale. Dacă istoricul de service e gol, cardurile de revizie nu se afișează.

### 5.2 Capacitatea rezervorului
Caută `TANK = 43` și pune capacitatea rezervorului tău în litri. Textul `Rezervor Corolla Hybrid` din același card se poate schimba și el.

### 5.3 Titlul tab-ului
Schimbă `title: Corolla` și `path: corolla` de la începutul fișierului.

### 5.4 Limbă și format
Textele sunt în română. Datele și numerele sunt formatate după `ro-RO` (apare de 21 de ori). Pentru alt format, înlocuiește `ro-RO` cu `en-GB`, `de-DE` etc. Textele trebuie traduse manual.

---

## 6. Probleme frecvente

| Ce vezi | Cauza / soluția |
|---|---|
| „Eroare: Trip history is disabled…” în „Istoric curse” | Opțiunea din pasul 2 nu e bifată. |
| „Service toyota.get_trip_history not found” | Integrarea e mai veche de 4.2.0. Actualizeaz-o din HACS și repornește HA. |
| „Istoric complet” arată doar câteva curse | Nu ai rulat `toyota.fetch_trip_history` (pasul 2). |
| Carduri cu „Custom element doesn't exist: button-card” | button-card nu e instalat sau browserul păstrează versiunea veche din cache (Ctrl+F5). |
| Toate valorile apar „–” | Prefixul de la pasul 3 e greșit. Verifică `sensor.<prefix>_odometer` în Stări. |
| „Ore de funcționare de la MNT” cu avertisment „istoricul începe abia pe…” | Ultima revizie e mai veche decât prima cursă salvată. Valoarea acoperă doar perioada din istoric și devine completă la următoarea revizie. |
| Graficul „Km pe zi” e gol | `sensor.<prefix>_odometer` nu are încă statistici pe termen lung. Apar după prima zi. |

---

## 7. Confidențialitate la partajare

- Fișierul nu conține VIN, număr de înmatriculare, ID de dispozitiv sau coordonate.
- Dashboard-ul **afișează** însă date reale când rulează: kilometrajul, culoarea și anul mașinii, zona în care e parcată, istoricul curselor. Ai grijă ce apare în capturile de ecran pe care le publici.
- `toyota.get_trip_history` nu întoarce coordonatele de pornire și sosire, decât dacă ceri explicit `include_location: true`. Dashboard-ul nu le cere.
