# شرح الدوال — كيف بُنيت الخريطة؟ (FUNCTIONS.md)

> هذا الملف هو الدليل التعليمي للمشروع. يشرح **كل دالة** في `index.html`، وما يقابلها في ملف Folium المولّد (`traffic-cams/index.html` الأصلي) وفي النموذج `legacy/riyadh_ops_map_v6.html`.

---

## 1) الفكرة الأهم: ملف Folium الطويل ليس دوالاً كثيرة

ملف Folium الأصلي (3551 سطراً) يحتوي على **8 أوامر Leaflet فقط** تتكرر 150 مرة:

| الأمر في Folium | ماذا يفعل؟ | عدد المرات |
|---|---|---|
| `L.map("id", {...})` | إنشاء الخريطة | 1 |
| `L.tileLayer(url, {...})` | خريطة الأساس | 1 |
| `L.circleMarker([lat,lng], style)` | نقطة دائرية | 150 |
| `L.popup({maxWidth})` | حاوية نافذة | 150 |
| `$(`<div>…</div>`)[0]` | تحويل نص HTML إلى عنصر (jQuery) | 150 |
| `popup.setContent(el)` | وضع المحتوى داخل النافذة | 150 |
| `marker.bindPopup(popup)` | ربط النافذة بالنقطة | 150 |
| `.addTo(map)` | إضافة الطبقة للخريطة | مع كل طبقة |

الأسماء مثل `map_8d76c0ca…` و`circle_marker_83e5b08c…` هي **معرّفات عشوائية** يولّدها Folium لمنع تضارب المتغيرات؛ لا تحمل معنى. والكود النظيف يفعل الشيء نفسه بحلقة تكرار أو بـ `L.geoJSON`.

---

## 2) خريطة تدفق البيانات في هذا المشروع

```
data/centers.geojson ─┐
data/centers_metadata.csv ──(parseCSV + join عبر id)─► طبقة المراكز
data/zones.geojson ────────(pointToLayer → L.circle)─► نطاقات التغطية
data/route.geojson ────────(LineString)─────────────► مسار الدورية
data/incidents.geojson ────(ألوان حسب الأولوية)──────► البلاغات + الفلترة
                                                          │
                                                          ▼
                                              الخريطة + اللوحة والإحصاءات
```

قاعدة الإحداثيات: في GeoJSON الترتيب **`[خط الطول lng, خط العرض lat]`**، بينما في Leaflet **`[lat, lng]`**. عند استخدام `L.geoJSON` يتولى Leaflet هذا التحويل تلقائياً.

---

## 3) جدول الدوال في `index.html`

| الدالة | مسؤوليتها | ما يقابلها في Folium / v6 |
|---|---|---|
| `initMap()` | إنشاء خريطة Leaflet وضبط المركز والتكبير | `L.map(...)` (Folium سطر 63) / v6 سطر 105 |
| `addBaseLayers()` | إنشاء خرائط الأساس وإضافة الافتراضية | `L.tileLayer(...)` (Folium سطر 81) / v6 الأسطر 107–120 |
| `centerIcon()` | أيقونة HTML/CSS مخصصة للمركز عبر `L.divIcon` | بديل عن `L.marker` في v6 سطر 133 |
| `addCenters(gj, csvRows)` | رسم المراكز + ربط CSV + نوافذ وتسميات | 4 × `L.marker(...).bindPopup(...)` في v6 الأسطر 132–137 |
| `addZones(gj)` | تحويل نقاط GeoJSON إلى دوائر تغطية | `L.circle(...)` في v6 الأسطر 143–156 |
| `addRoute(gj)` | رسم الخط المتقطع لمسار الدورية | `L.polyline(...)` في v6 الأسطر 159–169 |
| `addIncidents(gj)` | رسم البلاغات وتلوينها وربط نوافذها | `L.geoJSON(incidentsGeoJSON, …)` في v6 الأسطر 174–224 |
| `priorityColor(p)` | إرجاع لون الأولوية | `getPriorityColor()` في v6 الأسطر 200–204 |
| `splitCsvLine(line)` | تقسيم سطر CSV مع دعم علامات الاقتباس | جديد (لا يوجد في v6) |
| `parseCSV(text)` | تحويل نص CSV إلى مصفوفة كائنات | جديد — أساس ربط الجداول |
| `applyIncidentFilter(value)` | إظهار/إخفاء البلاغات حسب الأولوية | جديد — الفلترة |
| `updateStats()` | تحديث بطاقات الإحصاءات والشريط العلوي | جديد |
| `addLayerControl(base, overlays)` | مبدّل خرائط الأساس والطبقات | `L.control.layers(...)` في v6 الأسطر 229–242 |
| `addCoordsReadout()` | عرض الإحداثيات مع الحركة والنقر | `map.on("click", …)` في v6 الأسطر 259–268 |
| `fitToData(collections)` | احتواء كل البيانات في الإطار مع حشو اللوحة | بديل محسّن عن `setView` اليدوي |
| `escapeHtml(value)` | منع حقن HTML من نصوص البيانات | جديد — أمان |
| `showLoadError(err)` | إظهار رسالة تشغيل الخادم المحلي | جديد |
| `init()` | نقطة البداية: تحميل البيانات ثم البناء | نهاية سكربت v6 |

---

## 4) شرح موجز لكل دالة مع مثال

### `initMap()`
تنشئ كائن الخريطة في العنصر `#map`، بمركز الرياض `[24.7136, 46.6753]` وتكبير 11.
```js
map = L.map("map").setView([24.7136, 46.6753], 11);
```

### `addBaseLayers()`
كل `L.tileLayer` هو رابط صور البلاطات `{z}/{x}/{y}`. أضفنا Esri شوارع (افتراضي) وEsri أقمار وOpenStreetMap. تجنّبنا CARTO لأنه يعرض علامة «API KEY REQUIRED» بدون مفتاح، وخرائط Google في v6 تعمل لكن استخدامها بدون مفتاح غير مضمون.

### `centerIcon()`
`L.divIcon` يرسم علامة من HTML/CSS (درع 🛡️ داخل دائرة)، فلا نحتاج صور marker خارجية قد تختفي.

### `addCenters(gj, csvRows)` — أهم دالة لتعلّم الربط
1. نحوّل صفوف CSV إلى قاموس: `metaById[id] = row`.
2. نرسم GeoJSON بـ `L.geoJSON`.
3. في `onEachFeature` نأخذ `metaById[feature.properties.id]` ونبني النافذة.
هذا يحاكي ربط `centers.geojson` مع `centers_metadata.csv` عبر `id` في حزمة المادة.

### `addZones(gj)`
GeoJSON لا يدعم الدوائر القياسية، لذلك خزّنا المركز كنقطة مع خاصية `radius_m`، وفي `pointToLayer` أنشأنا `L.circle(latlng, { radius })`.

### `addRoute(gj)`
الهندسة `LineString` تُرسم تلقائياً كخط؛ ومرّرنا `style` متقطعاً `dashArray: "8 6"` مثل v6.

### `addIncidents(gj)` + `priorityColor()`
`pointToLayer` ترسم `circleMarker` بلون يُشتق من الخاصية `priority`، و`onEachFeature` تبني نافذة عربية.

### `applyIncidentFilter(value)`
بدل إعادة إنشاء الطبقة (الذي يكسر زر التحكم بالطبقات)، نمر على طبقات البلاغات بـ `eachLayer` ونضيف/نزيل كل طبقة من مجموعة GeoJSON نفسها. ثم نحدّث الإحصاءات.

### `parseCSV(text)` / `splitCsvLine(line)`
محلل CSV صغير يدعم الفواصل داخل الحقول المقتبسة. في مشروع أكبر نستخدم PapaParse، لكن هذا كافٍ تعليمياً.

### `addLayerControl(baseMaps, overlays)`
الطبقات المسجّلة هنا تظهر في أيقونة الطبقات أعلى اليسار؛ يمكن إظهار/إخفاء كل طبقة.

### `addCoordsReadout()`
حدث `mousemove` يعرض الإحداثيات لحظياً، وحدث `click` يثبت إحداثيات الموقع المحدد — تطوير لسلوك النقر في v6.

### `fitToData(collections)`
يجمع كل الميزات في `LatLngBounds` ثم `fitBounds` مع حشو يمين/أسفل حتى لا تحجب اللوحة الجانبية النقاط، مع معالجة خاصة للجوال.

### `init()`
تُنفّذ بالترتيب: الخريطة ← الأساس ← الأحداث ← تحميل الملفات الخمسة بالتوازي ← بناء الطبقات ← التحكم ← الضبط ← الفلترة الافتراضية. أي خطأ في التحميل يظهر رسالة واضحة بدل شاشة فارغة.

---

## 5) كيف تضيف بيانات بنفسك (تدريب سريع)

1. **مركز جديد**: افتح `data/centers.geojson` وأضف Feature:
   ```json
   { "type": "Feature",
     "properties": { "id": "c-north2", "name": "مركز شمال 2" },
     "geometry": { "type": "Point", "coordinates": [46.70, 24.80] } }
   ```
   ثم أضف صفاً بنفس `id` في `centers_metadata.csv`.
2. **بلاغ جديد**: أضف Feature في `incidents.geojson` مع `priority` واحدة من: `عاجل / متوسط / مستقر`.
3. **نطاق**: أضف Feature في `zones.geojson` وحدد `radius_m` و`color`.
4. احفظ وحدّث المتصفح (الخادم المحلي يعيد قراءة الملفات).

---

## 6) أوامر Leaflet الأساسية التي يجب حفظها

```js
const map = L.map("map").setView([lat, lng], zoom);
L.tileLayer(url, options).addTo(map);
L.marker([lat, lng]).addTo(map).bindPopup("نص");
L.circleMarker([lat, lng], { radius: 8, color }).addTo(map);
L.circle([lat, lng], { radius: 3000 }).addTo(map);          // أمتار
L.polyline([[lat,lng], [lat,lng]], { dashArray: "8 6" }).addTo(map);
L.geoJSON(data, { pointToLayer, onEachFeature, style }).addTo(map);
L.control.layers(baseMaps, overlays).addTo(map);
map.on("click", (e) => console.log(e.latlng));
map.fitBounds(bounds, { paddingBottomRight: [350, 30] });
```

---

## 7) لماذا الخادم المحلي إلزامي؟

`fetch("data/...")` لا يعمل عبر بروتوكول `file://` بسبب سياسة CORS في المتصفح. شغّل:

```powershell
python -m http.server 8013
```

ثم افتح `http://127.0.0.1:8013/`. وعند النشر على GitHub Pages يعمل كل شيء عبر `https` بشكل طبيعي.
