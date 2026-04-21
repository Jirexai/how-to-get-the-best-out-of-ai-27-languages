# Progreso de Traducción — Cómo sacar lo mejor de la IA

Estándar de calidad: cada paso debe tener 60-175 líneas con todas las secciones completas
(Qué hacer, Por qué funciona, Lo que la mayoría no sabe, 3+ ejemplos de vida real con adaptación cultural, preguntas anticipadas, Regla simple).

Referencia de calidad: **es** (español original, 66-175 líneas, promedio 86).

---

## ✅ Verificados (leídos paso por paso contra el español)

| Idioma | Código | Pasos | Mín | Máx | Prom | Estado |
|--------|--------|-------|-----|-----|------|--------|
| Español | es | 18 | 66 | 175 | 86 | ✅ 10000% FIEL — ORIGINAL, index+18 pasos verificados contexto por contexto |
| Inglés | en | 18 | 66 | 175 | 86 | ✅ 10000% FIEL — Reverificado con protocolo automatizado (claude -p + system-prompt). 15 pasos limpios en primera pasada, 2 corregidos y reverificados (paso 11: "in Spanish" añadido L46, paso 12: "daughter"→"son" L82), 3 falsos positivos descartados (paso 02: El Paso/Austin correctos para EN-US). Adaptaciones EN-US correctas (dollars/$, 988, 911, FMLA, IEP, SNAP, Medicaid, WIC, SSN, mg/dL, Austin/Texas/El Paso, twc.texas.gov, IDEA law, Legal Aid, 211) |
| Portugués BR | pt-br | 18 | 66 | 175 | 86 | ✅ 10000% FIEL — Reverificado con protocolo automatizado. 17 pasos limpios, 2 correcciones (paso 02: idiomas CV, paso 05: inmigración→pensão). Adaptaciones BR excelentes (R$, SUS, CPF, UBS, CAPS, CLT, Defensoria Pública, Bolsa Família, CRAS) |
| Francés | fr | 18 | 66 | 175 | 86 | ✅ 10000% FIEL — Reverificado con protocolo automatizado. 11 correcciones en 8 pasos (index, 03, 04, 09, 11, 12, 13, 17). Incluye: mg/dL→g/L triglicéridos y colesterol, marihuana→cannabis restaurada paso 12, iglesia→église paso 11. Adaptaciones FR excelentes (€, Sécurité sociale, médecin traitant, 3114, France Travail, CAF/RSA/APL, ADIL, loi 89-462, TAEG, mmol/L) |
| Alemán | de | 18 | 66 | 175 | 86 | ✅ 10000% FIEL — Reverificado con protocolo automatizado. 14 correcciones en 10 pasos (index, 08-09, 11-15, 17-18). Incluye: truncamientos restaurados, esposo→Ehemann paso 13, puente Apocalipsis paso 18. Adaptaciones DE excelentes (€, Krankenversicherung, Hausarzt, Telefonseelsorge, Bürgergeld, Arbeitsagentur, BGB, Mietrecht, DSGVO, Österreich/Schweiz incluidos) |
| Polaco | pl | 18 | 66 | 176 | 86 | ✅ 10000% FIEL — Reverificado con protocolo automatizado. 14 correcciones en 9 pasos (index, 02, 04, 10-13, 16-17). Incluye: pastor→ksiądz, primaria→podstawowa, hijo→syn paso 12, foto etiqueta restaurada paso 16. Adaptaciones PL excelentes (zł, NFZ, PESEL, MOPS, 500+/800+, Kodeks pracy, nieodpłatna pomoc prawna, kościół) |
| Italiano | it | 18 | 66 | 165 | 86 | ✅ 10000% FIEL — Reverificado con protocolo automatizado. ~75 correcciones en 16 pasos, 3 rondas. Truncamiento sistemático masivo corregido (listas recortadas, oraciones de cierre omitidas, paso 18 con 16 discrepancias). Adaptaciones IT excelentes (€, SSN/ASL, codice fiscale, SUNIA, TAEG, PDP/PEI, Patronato, CAF, INPS, NASpI, parrocchia, Garante Privacy/GDPR) |
| Hebreo | he | 18 | 61 | 166 | 84 | ✅ 10000% FIEL — Pasos 1-17 reverificados con protocolo automatizado. Paso 18 adaptado: 100% Tanaj (Proverbios, Génesis, Salmos, Éxodo, Daniel), Salomón con Hiram de Tiro, Becerro de Oro en vez de Apocalipsis. Figura de orgullo: הרמב"ם (Rambam) — "קבל את האמת ממי שאמרה". Línea puente en index. |
| Ruso | ru | 18 | 66 | 169 | 86 | ✅ 10000% FIEL — Reverificado con protocolo automatizado. 24 correcciones en 9 pasos, 2 rondas. Incluye: mg/dL→ммоль/л triglicéridos y colesterol, esposo→муж paso 13, $→₽ paso 14, truncamientos paso 18 restaurados. Adaptaciones RU excelentes (₽, ОМС, СНИЛС, ТК РФ, ПМПК, ГК РФ, Госуслуги, ммоль/л, Телефон доверия, церковь/храм) |
| Turco | tr | 18 | 66 | 146 | 82 | ✅ 10000% FIEL — Pasos 1-17 verificados con protocolo automatizado. Paso 18 reescrito completo: adaptación islámica (hadiz sahih, Süleyman, Zülkarneyn, Deccal, kun fayakun, halife, emanet). Figura de orgullo: Mimar Sinan (ingeniero militar→mezquitas más hermosas del mundo, estudió Ayasofya). + Al-Hârezmî en cierre. Línea puente en index. |
| Holandés | nl | 18 | 67 | 176 | 85 | ✅ 10000% FIEL — Verificado con protocolo automatizado. 12 correcciones en 6 pasos, 3 rondas. Incluye: significado invertido paso 15, info médica azúcar "normal"→"elevada" paso 12, metáfora droga restaurada paso 14, LDL "malo" añadido paso 12. Adaptaciones NL excelentes (€, BSN, basisverzekering, huisarts, 113 Zelfmoordpreventie, BW art. 7:274, mmol/mol) |
| Sueco | sv | 18 | 66 | 175 | 85 | ✅ 10000% FIEL — Verificado con protocolo automatizado. 9 discrepancias en 8 pasos, 2 rondas. Incluye: metáfora droga restaurada paso 14, párrafo cierre paso 11, pregunta extra eliminada paso 01. Adaptaciones SV excelentes (kr, personnummer, Arbetsförmedlingen, 1177 Vårdguiden, mmol/L) |
| Rumano | ro | 18 | 66 | 175 | 85 | ✅ 10000% FIEL — Verificado con protocolo automatizado. 20 discrepancias en 7 pasos, 2 rondas. Incluye: secciones omitidas restauradas pasos 11/12, metáfora droga paso 14, losartan restaurado paso 17. Adaptaciones RO excelentes (RON/lei, CNP, CNAS, medic de familie, AJOFM, biserică) |
| Checo | cs | 18 | 61 | 165 | 85 | ✅ 10000% FIEL — Verificado con protocolo automatizado. 17 discrepancias en 10 pasos, 2 rondas. Incluye: truncamientos restaurados pasos 04/05/08/09, educación paso 11, sección omitida paso 18. Adaptaciones CS excelentes (Kč, rodné číslo, praktický lékař, Úřad práce, mmol/L) |
| Griego | el | 18 | 66 | 165 | 85 | ✅ 10000% FIEL — Verificado con protocolo automatizado. 51 discrepancias en 15 pasos, 3 rondas (~35 correcciones). El más pesado del grupo. Incluye: analogía cáncer paso 11, metáfora droga paso 14, secciones omitidas paso 18, significados invertidos. Adaptaciones EL excelentes (€, ΑΜΚΑ, ΕΟΠΥΥ, ΔΥΠΑ, ΚΕΔΑΣΥ, εκκλησία, 1018) |
| Húngaro | hu | 18 | 61 | 175 | 84 | ✅ 10000% FIEL — Verificado con protocolo automatizado. 26 discrepancias en 15 pasos, 2 rondas. Incluye: sección completa omitida paso 01, mg/dL→mmol/L paso 03, metáfora droga paso 14, foto etiqueta paso 16. Adaptaciones HU excelentes (Ft, TAJ szám, háziorvos, NAV, mmol/L, templom) |
| Ucraniano | uk | 18 | 61 | 165 | 85 | ✅ 10000% FIEL — Verificado con protocolo automatizado. 26 discrepancias en 12 pasos, 3 rondas. Incluye: mg/dL→ммоль/л pasos 03/12, sección omitida paso 01, $→₴ paso 14, marihuana restaurada paso 12. Adaptaciones UK excelentes (₴, РНОКПП, НСЗУ, сімейний лікар, Діія, ммоль/л, церква) |
| Chino simplificado | zh-cn | 18 | 66 | 175 | 85 | ✅ 10000% FIEL — Pasos 1-17 verificados con protocolo automatizado. Paso 18 reescrito completo: marco confuciano/budista/taoísta (道, 中道, 无明vs执着), figura de orgullo 蔡伦 (inventor del papel, base de toda transmisión del conocimiento) + 四大发明. Index actualizado. |
| Japonés | ja | 18 | 66 | 175 | 85 | ✅ 10000% FIEL — Pasos 1-17 verificados con protocolo automatizado. Paso 18 reescrito completo: marco budista/sintoísta (匠, 言霊, 道, 中道, 執着vs無明), figuras de orgullo 空海 (Kūkai) + 千利休 (Sen no Rikyū). Index actualizado. |
| Coreano | ko | 18 | 61 | 175 | 85 | ✅ 10000% FIEL — Verificado con protocolo automatizado. 15 discrepancias en 8 pasos, 3 rondas. Incluye: "맞벌이" (doble ingreso) corregido a "doble turno" en múltiples pasos, analogía cáncer restaurada paso 11, sección WHO restaurada paso 15. Adaptaciones KO excelentes (₩, 주민등록번호, 건강보험, 고용센터, 1393, mg/dL) |
| Hindi | hi | 18 | 66 | 149 | 84 | ✅ 10000% FIEL — Pasos 1-17 verificados con protocolo automatizado. Paso 18 reescrito completo: marco multi-fe (गीता, Quran, गुरुबाणी), figuras de orgullo आर्यभट्ट + विश्वकर्मा. "ॐ — शब्द — कलाम — लोगोस। नाम अलग, सत्य एक।" Index actualizado. |
| Árabe | ar | 18 | 66 | 155 | 85 | ✅ 10000% FIEL — Pasos 1-17 verificados con protocolo automatizado. Paso 18 adaptación islámica completa: hadiz sahih, Sulaiman, Dzulqarnain, Dajjal, kun fayakun, khalifah, amanah. Figura de orgullo: الخوارزمي (Al-Khwarizmi — "algoritmo" viene de su nombre). Línea puente en index. |
| Indonesio | id | 18 | 66 | 175 | 86 | ✅ 10000% FIEL — Pasos 1-17 verificados con protocolo automatizado. Paso 18 adaptación islámica completa: Sulaiman, Dzulqarnain, Dajjal, kun fayakun, khalifah, amanah. Figura de orgullo Wali Songo/Sunan Kalijaga (wayang kulit→dakwah). Concepto gotong royong. Index actualizado. |
| Vietnamita | vi | 18 | 61 | 145 | 83 | ✅ 10000% FIEL — Pasos 1-17 verificados con protocolo automatizado. Paso 18 reescrito completo: marco budista/confuciano (Đạo, vô minh, chấp thủ, trung đạo), figura de orgullo Nguyễn Trãi (Bình Ngô đại cáo — libertad escrita con las letras del invasor). Index actualizado. |
| Tailandés | th | 18 | 66 | 111 | 82 | ✅ 10000% FIEL — Pasos 1-17 verificados con protocolo automatizado. Paso 18 reescrito completo: marco budista (ธรรม, อุปาทาน, อวิชชา, มัชฌิมาปฏิปทา), figura de orgullo รัชกาลที่ 5 (Rama V — tecnología occidental para mantener independencia tailandesa). Index actualizado. |
| Filipino | tl | 18 | 66 | 165 | 85 | ✅ 10000% FIEL — Verificado con protocolo automatizado. 15 discrepancias en 9 pasos, 2 rondas. Incluye: OFW añadido pasos 01/17, metáfora droga restaurada paso 14, sección omitida paso 18. Adaptaciones TL excelentes (₱, PhilHealth, SSS, PAO, barangay, simbahan, mg/dL) |
| Chino tradicional | zh-tw | 18 | 66 | 175 | 86 | ✅ 10000% FIEL — Pasos 1-17 verificados con protocolo automatizado. Paso 18 reescrito completo: marco confuciano/budista/taoísta (道, 中道, 無明vs執著), figura de orgullo 張忠謀/TSMC (los chips que hacen funcionar la AI del mundo son taiwaneses). Index actualizado. |

---

## ⚠️ Originales con posibles problemas

| Idioma | Código | Pasos | Mín | Máx | Prom | Estado |
|--------|--------|-------|-----|-----|------|--------|

---

## 🔍 Agentes completados — pendientes de revisión

| Idioma | Código | Pasos | Mín | Máx | Prom | Estado |
|--------|--------|-------|-----|-----|------|--------|

---

## ❌ Sin tocar (necesitan reescritura)

| Idioma | Código | Pasos | Mín | Máx | Prom | Estado |
|--------|--------|-------|-----|-----|------|--------|

---

## Resumen

- ✅ Verificados 10000%: **27** (es, en, pt-br, fr, de, pl, it, he, ru, tr, nl, sv, ro, cs, el, hu, uk, zh-cn, zh-tw, ja, ko, hi, ar, id, vi, th, tl)
- ⚠️ Verificados 1000%: **0**
- 🔍 Agente completado, pendiente revisión: **0**
- ❌ Sin tocar: **0**

**Total idiomas: 27 | Verificados 10000%: 27 | Pendientes: 0 | Sin tocar: 0**

---

*Última actualización: 2026-03-28 — 27/27 idiomas al 10000%. Pasos 1-17 verificados con protocolo automatizado (~554 correcciones). Paso 18 adaptado teológica y culturalmente para cada audiencia: 10 adaptaciones completas (HE→Tanaj/Rambam, AR→islámico/Al-Khwarizmi, TR→islámico/Mimar Sinan, ID→islámico/Wali Songo, HI→multi-fe/Vishwakarma+Aryabhata, JA→budista-sintoísta/Kūkai+Rikyū, TH→budista/Rama V, VI→budista-confuciano/Nguyễn Trãi, ZH-CN→confuciano-budista/Cai Lun, ZH-TW→confuciano-budista/TSMC). 27 figuras de orgullo nacional añadidas (González Camarena, Tyndale+Wright Brothers, Padre Landell, Braille, Gutenberg+Luther, Galileo, Copérnico, Cirilo y Metodio, Nobel, Monasterios Bucovina, Jan Hus, Septuaginta, Semmelweis, Puliui, Rey Sejong, Rizal, etc.). 27 index actualizados con descripciones del paso 18 culturalmente adaptadas. 10 líneas puente ("esta guía es para todos") en idiomas no-cristianos. Reconocimiento de la "hermana" en 27 idiomas. Cierre "La herramienta es nueva. El corazón es el mismo." en 27 idiomas.*
