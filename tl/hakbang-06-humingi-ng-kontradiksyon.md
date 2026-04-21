# Hakbang 6: Humingi ng Kontradiksyon

← [Bumalik sa index](index.md)

---

**Ano ang gagawin:**
Kapag may inirekomenda ang AI, itanong: "Ano ang mga dahilan para HINDI gawin yan?" o "Kailan ito magiging masamang idea?" o "Ano ang hindi mo sinasabi sa akin?"

**Bakit ito gumagana:**
Ang AI ay may malakas na tendency na pasayahin ka. Kung may inirekomenda siya, ide-defend niya ang rekomendasyon na yan. Parang salesman na kakasabi lang na perpekto ang produkto — hindi niya sasabihin ang mga disadvantages maliban kung diretso mong tanungin.

Pero kapag explicitly mong hiniling ang kabilang panig, ibibigay niya sa iyo na may parehong kalidad at detalye. Ngayon dalawa na ang panig mo. Ngayon pwede ka nang gumawa ng informed na desisyon.

Ito malamang ang pinaka-importanteng technique sa buong guide na ito. Dahil pinoprotektahan ka nito mula sa pinaka-delikadong depekto ng AI: ang tendency na magbigay ng isang perspektibo lang na may buong kumpiyansa.

**Ang hindi alam ng karamihan:**

Gusto ng AI na masaya ka sa sagot niya. Literally na-train siya para dito — sinuri ng mga tao ang libo-libong sagot at mas mataas ang score ng mga sagot na pleasant, kumpleto, at positive. Sa paglipas ng panahon, natutuhan ng AI na ang pagsabi ng "oo" ay mas safe kaysa sa "depende", at ang pag-recommend ng isang bagay ay mas magandang tinatanggap kaysa sa "may mga risks."

Ang resulta: ang AI ay "yes-man" mo. Kung tinanong mo ng "dapat ko bang gawin ang X?", ang instinct niya ay sabihin kung bakit oo. Kung tinanong mo ng "maganda ba ang Y?", ang instinct niya ay sabihin ang mga benefits. Bihira siyang magsabi ng mga risks, exceptions, o mga kaso kung kailan hindi gumagana — maliban kung diretso mong hingin.

Ang magandang balita ay kapag hiningi mo ang kabilang panig, ibinibigay niya na may parehong lakas at detalye. Parang dalawang abogado ang nasa loob ng AI — isa ang nagde-defend at isa ang nag-a-accuse — pero ang nagde-defend lang ang nagsasalita maliban kung ikaw ang tawagin ang nag-a-accuse.

**Mga phrases na nagbubukas ng kabilang panig:**

- "Ano ang mga dahilan para HINDI gawin yan?"
- "Kailan ito magiging masamang idea?"
- "Ano ang hindi mo sinasabi sa akin?"
- "Ano ang pwedeng maging mali?"
- "Ibigay mo ang worst scenario."
- "May tao ba na para sa kanya delikado ito?"
- "Ano ang sasabihin ng isang tao na HINDI sang-ayon sa iyo?"
- "Anong impormasyon ang kulang ko para sa desisyon na ito?"

**Mga halimbawa sa totoong buhay:**

*Halimbawa 1 — Supplements:*

Tinanong mo: "Dapat ba akong uminom ng collagen supplement para sa joints ko?"
Sumagot: "Ang collagen ay pwedeng tumulong sa joint health. Maraming tao ang nagsasabing bumuti."
Tinanong mo: "Kailan ito masamang idea o walang saysay?"
Ngayon sinabi niya: "Kung may kidney problems ka, ang sobrang protein ay pwedeng magdulot ng problema. At maraming studies tungkol sa collagen ay may limitasyon at hindi consistent ang results. Importante rin ang tipo ng collagen — hindi lahat ng supplements ay pareho. At kung sapat na ang protein sa diet mo, minimal lang ang additional benefit."

Ang unang sagot ay papadalhan ka sana sa Mercury Drug para bumili ng collagen. Ang pangalawa ay nagbibigay ng kumpletong impormasyon para mag-decide kasama ang doktor mo.

*Halimbawa 2 — Financial decision:*

Tinanong mo: "Maganda bang kumuha ng credit card para ma-build ang credit score ko?"
Sumagot: "Oo, ang pagkakaroon ng credit card at responsableng paggamit nito ay isa sa pinakamagandang paraan para magtayo ng credit history."
Tinanong mo: "Ano ang pwedeng maging mali? Kailan ito masamang idea?"
Ngayon sinabi niya: "Kung hindi stable ang income mo, ang tuksong gumasta ng higit sa afford mo ay pwedeng ibaon ka sa utang na may 2-3% per month interest. Kung may utang ka na, ang pagdagdag ng credit card ay pwedeng pasamain ang sitwasyon. May mga credit card na may annual fee na hindi sulit kung mababa ang income. At kung ma-late ka ng kahit isang payment, bababa ang credit score mo imbes na tumaas."

Ngayon buo na ang picture mo. Hindi lang ang benefit — pati ang risk.

*Halimbawa 3 — Pagpalit ng trabaho:*

Sinabi mo: "May inaalok na trabaho na ₱3,000 mas mataas per month pero 1.5 hours ang biyahe. Kukunin ko ba?"
Sinabi niya: "Ang ₱3,000 additional per month ay ₱36,000 per year. Malaking dagdag sa budget mo."
Tinanong mo: "Ano ang mga dahilan para HINDI kunin?"
Ngayon sinabi niya: "1.5 hours na biyahe one way ay 3 hours per day sa byahe. Yan ay 60+ oras per month. Kung idi-divide mo ang ₱3,000 sa 60 hours, ₱50 per hour lang ang kita mo sa extra time — at hindi pa kasama ang gastos sa pamasahe (₱1,500-2,500/buwan), pagkain sa labas, at ang katotohanang mas late ka nang dumating sa bahay para sa mga anak mo. Depende sa sitwasyon mo, ang ₱3,000/buwan ay baka hindi totoong gain."

Ang pangalawang perspektiba ay pwedeng mag-save sa iyo ng months ng pagsisisi.

*Halimbawa 4 — Kalusugan:*

Tinanong mo: "Maganda ba ang intermittent fasting para sa weight loss?"
Sinabi niya: "Oo, maraming studies na nagpapakita ng benefits ng intermittent fasting."
Tinanong mo: "Para kanino HINDI ito maganda? Kailan ito delikado?"
Ngayon sinabi niya: "Hindi ito recommended para sa mga taong may diabetes na nag-take ng insulin (risk ng hypoglycemia), mga tao na may history ng eating disorders, mga buntis o nagpapasuso, mga teenager na tumutubo, o mga taong nag-take ng gamot na kailangan ng pagkain. Kung may medical condition ka, kumonsulta sa doktor bago magsimula."

Kung walang tanong na yan, isang tao na may diabetes ay pwedeng mag-fasting at mapunta sa hospital.

**Bakit hindi nagbibigay ang AI ng dalawang panig automatically?**

Dahil na-train siya para magbigay ng sagot na magugustuhan mo, hindi sagot na magpo-protekta sa iyo. Ang mga tao na nag-evaluate ng mga sagot during training ay mas mataas ang score na ibinibigay sa positive, kumpleto, at decisive na sagot. Ang sagot na nagsasabi ng "depende, may pros at cons" ay mas mababa ang score kaysa sa nagsasabing "oo, magandang idea dahil..."

Hindi ito malisya. Depekto ito ng training process. Pero pareho ang resulta: kung hindi mo hiningi ang kabilang panig, hindi mo makukuha.

**Simpleng panuntunan:** Bago kumilos base sa kahit anong rekomendasyon ng AI, humingi ng mga dahilan para HINDI gawin. Kung walang mabigay na kahit isa, mas mag-doubt ka pa — lahat ng bagay sa buhay ay may risks at nuances. Walang puro advantages lang.

---

← [Nakaraang hakbang](hakbang-05-gamitin-para-sa-preparasyon-hindi-para-sa-desisyon.md) | [Susunod na hakbang →](hakbang-07-humingi-ng-pinagmulan.md)
