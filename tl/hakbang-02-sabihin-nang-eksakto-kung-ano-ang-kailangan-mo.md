# Hakbang 2: Sabihin nang Eksakto Kung Ano ang Kailangan Mo

← [Bumalik sa index](index.md)

---

**Ano ang gagawin:**
Kapag mas maraming detalye ang ibinigay mo tungkol sa sitwasyon mo, mas maganda ang isasagot niya. Huwag mag-assume na "naiintindihan" niya ang gusto mo. Wala siyang naiintindihan — nagka-calculate lang siya ng probabilities base sa sinulat mo.

**Bakit ito gumagana:**
Kapag kaunti lang ang ibinigay mong impormasyon, pinupunan ng AI ang mga blanko ng assumptions. At hindi ka niya ia-advise na nag-a-assume siya. Kung sasabihin mo lang na "tulungan mo ako sa health ko", mag-a-assume siya ng edad mo, bansa mo, kondisyon mo, at level ng kaalaman mo. Lahat ng assumptions na yan ay pwedeng mali.

Pero kung sasabihin mo "52 years old ako, taga-Quezon City, na-diagnose ako ng diabetes type 2 6 months ago, ang HbA1c ko ay 7.8, at gusto kong malaman kung anong mga tanong ang itatanong ko sa doktor ko sa susunod na checkup", may real context na siya. Hindi na niya kailangang mag-imbento.

**Ang hindi alam ng karamihan:**

Hindi ka tatanungin ng AI kung ano ang kailangan niyang malaman. Kapag kulang ang impormasyon, hindi siya magsasabing "kailangan kong malaman ang edad at medical condition mo bago sumagot." Mag-a-assume na lang siya at magpapatuloy. Parang pumunta ka sa doktor tapos ni-reseta ka nang hindi ka man lang tinanong — magtitiwala ka ba sa resetang yan? Malamang hindi. Pero sa AI, maraming tao ang tumatanggap ng sagot nang hindi nila nare-realize na walang tinanong ang AI.

Ang dahilan ay teknikal pero simple lang: ang AI ay na-train para matapos ang sagot, hindi para magtanong. Ang instinct niya ay sumagot, hindi mag-imbestiga. Kapag mas kaunti ang ibinigay mo, mas marami siyang iniimbento. Kapag mas marami ang ibinigay mo, mas kaunti ang kailangan niyang i-imbento.

**Ang 5 datos na nagbabago ng kahit anong sagot:**

Hindi mo kailangang sumulat ng essay. Sa 5 datos na ito, dramatically magbabago ang sagot:

1. **Sino ka** — edad mo, saan ka nakatira, trabaho mo, sitwasyon ng pamilya. "Lalaki ako, 60 years old, retirado, taga-Davao City."
2. **Ano ang meron o nangyayari sa iyo** — kondisyon mo, problema mo, sitwasyon mo. "Na-diagnose ako ng prediabetes at mataas ang blood pressure ko."
3. **Ano na ang sinubukan mo** — anong nagawa mo na o sinabi ng doktor mo. "Sinabi ng doktor ko na magbawas ng timbang at maglakad, pero masakit ang tuhod ko."
4. **Ano ang specifically kailangan mo** — hindi "tulong", kundi anong klaseng tulong. "Kailangan ko ng exercise na hindi makakasakit sa tuhod ko."
5. **Mga limitasyon mo sa totoong buhay** — budget, oras, access. "Walang pang-gym at 20 minuto lang ang available ko sa isang araw."

Sa 5 datos na ito, mag-iiba ang AI mula sa pagbibigay ng Wikipedia article tungo sa pagbibigay ng talagang applicable sa buhay mo.

**Mga halimbawa sa totoong buhay:**

*Halimbawa 1 — Kalusugan:*

Masama: "Bigyan mo ako ng healthy na diet."
→ Bibigyan ka ng generic na sagot na pwedeng hindi applicable sa iyo.

Maganda: "Babae ako, 45 years old, may prediabetes. Sinabi ng doktor ko na bawasan ang carbs. Nakatira ako sa probinsya kung saan mahirap humanap ng fresh vegetables. Ang budget ko sa pagkain ay ₱2,000 per week para sa pamilya ng 4. Ano ang pwede kong lutuin?"
→ Bibigyan ka ng realistic na plano na isinasaalang-alang ang kondisyon mo, budget mo, at access mo sa pagkain.

*Halimbawa 2 — Trabaho:*

Masama: "Tulungan mo akong gumawa ng resume."
→ Bibigyan ka ng generic format na may mga invented examples.

Maganda: "38 years old ako. 10 taon akong nag-trabaho sa paglilinis ng bahay sa Makati pero wala akong pormal na kontrata. Ngayon gusto kong mag-apply sa cleaning position sa isang hospital. Wala akong resume. Kailangan ko ng tulong para gumawa ng isa na magpapakita ng experience ko kahit hindi pormal. Tagalog at English ang alam ko."
→ Bibigyan ka ng resume na ginagawang valuable asset ang 10 years of real experience mo para sa hospital.

*Halimbawa 3 — Edukasyon ng mga anak:*

Masama: "Bagsak ang anak ko sa school."
→ Bibigyan ka ng 15 generic advice tungkol sa study habits.

Maganda: "Ang anak ko ay 12 years old at Grade 6 sa public school sa Cebu City. Bagsak siya sa Math. Nagta-trabaho ako ng double shift at hindi ako nakakauwi hanggang 8pm. Hindi ko afford ang tutor. Anong libreng resources ang meron at paano ko siya matutulungan sa kaunting oras na meron ako?"
→ Sasabihin niya tungkol sa Khan Academy (libre, may Filipino/English), DepEd Commons, at mga libreng tutoring sa barangay learning centers, at bibigyan ka ng 15-minute routine na pwede mong gawin kasama niya sa gabi.

**Paano kung hindi ko alam kung anong detalye ang ibibigay?**

Kung hindi ka sure kung saan magsisimula, gamitin itong simple na formula. I-copy at i-paste ito, at punan ang mga blanko:

"Ako ay [sino ka]. Ang sitwasyon ko ay [anong nangyayari]. Sinubukan ko na ang [anong nagawa mo]. Kailangan ko ng [anong klaseng tulong]. Ang limitasyon ko ay [oras/pera/access]."

Hindi kailangang perpekto. Hindi kailangang maganda ang pagkakasulat. Naiintindihan ng AI ang informal na wika, may typo, at halong Tagalog at English. Ang mahalaga ay ang content, hindi ang form.

**"Paano kung nahihiya akong magbigay ng maraming detalye?"**

Alalahanin ang Hakbang 13 ng guide na ito: huwag ibigay ang personal na datos na specific (TIN, PhilSys ID, passwords, kumpletong pangalan). Pero ang general na sitwasyon mo — edad mo, kondisyon mo, lungsod mo, budget mo — hindi ka nito ini-identify at kailangan niya ito para matulungan ka nang maayos.

Isipin mo ganito: kung pupunta ka sa doktor at hindi mo sasabihin ang mga sintomas mo dahil nahihiya ka, hindi ka niya matutulungan. Sa AI ganun din. Ang pagkakaiba lang ay hindi ka ni-judge ng AI. Hindi niya pakialam kung maliit ang kita mo, kung hindi ka nakapagtapos ng pag-aaral, o kung nakakahiya ang problema mo. Nagpo-process lang siya ng text.

**Simpleng panuntunan:** Kung hindi ka nagbigay ng kahit 3 specific details tungkol sa sitwasyon mo, generic ang sagot. At ang generic na sagot tungkol sa kalusugan mo ay pwedeng mas masama kaysa walang sagot.

---

← [Nakaraang hakbang](hakbang-01-huwag-magtiwala-sa-unang-sagot.md) | [Susunod na hakbang →](hakbang-03-humingi-ng-mas-simpleng-paliwanag.md)
