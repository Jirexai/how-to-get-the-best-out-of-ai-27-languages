# Hakbang 9: Tandaan na Bawat Usapan ay Nagsisimula Mula sa Zero

← [Bumalik sa index](index.md)

---

**Ano ang gagawin:**
Kapag nagsimula ka ng bagong usapan, bigyan siya ng context. Huwag mag-assume na naaalala niya ang pinag-usapan niyo kahapon.

**Bakit ito gumagana:**
Walang memory ang AI sa pagitan ng mga usapan (maliban kung specifically designed ang system para dito). Sa tuwing magbubukas ka ng bagong chat, parang kausap mo ang isang tao na kaka-silang lang. Matalino siya, marami siyang alam sa maraming topic, pero absolutely wala siyang alam tungkol sa iyo.

Ibig sabihin kailangan mong bigyan ng context sa bawat beses. Hindi kailangang mahaba — 2 o 3 sentences na may essential information.

**Ang hindi alam ng karamihan:**

Maraming tao ang nag-aakala na "kilala" sila ng AI dahil maganda ang usapan nila noon. Hindi ganun. Kapag sinara mo ang chat window at nagbukas ng bago, literally nawala lahat sa AI. Hindi niya alam ang pangalan mo, hindi niya alam ang pinag-usapan niyo, hindi niya alam ang medical condition mo, wala siyang alam. Parang ang taong kausap mo ay nawala at pinalitan ng kambal na hindi ka pa nakita kailanman.

Hindi ito bug — by design ito. Karamihan ng AI services ay ginagawa ito para protektahan ang privacy mo (hindi permanent na iniimbak ang conversations mo). May ilang mas bagong services na nag-aalok ng "memory" sa pagitan ng conversations, pero hindi ito universal at hindi palaging gumagana nang maayos.

Ang practical consequence ay ikaw ang responsable sa pagbibigay ng context sa simula ng bawat usapan. Hindi ito abala — kailangan ito para gumana nang maayos ang tool.

**Paano magbigay ng context nang mabilis:**

Hindi mo kailangang sumulat ng mahabang paragraph. Ang formula na 2-3 sentences ay gumagana:

"Ako si [sino ka at anong nangyayari]. Noong huli, nag-usap kami tungkol sa [topic]. Ngayon gusto ko ng [ano ang kailangan mo]."

Mga halimbawa ng mabilis na context:

- "Ako si Maria, 55 years old, may diabetes type 2. Noong huli tinulungan mo akong mag-plano ng low-carb meals. Ngayon gusto ko ng ideas para sa almusal."
- "Naghahanap ako ng trabaho na cleaning sa Makati. Ready na ang resume ko. Ngayon kailangan kong mag-practice para sa interview."
- "Ang anak kong 12 years old ay bagsak sa Math. Na-download na namin ang Khan Academy. Anong lessons ang unahin niya para sa Grade 6?"

Sa 2 sentences na yan, meron na ang AI ng lahat ng kailangan niya para magbigay ng useful sagot mula sa unang message.

**Mga halimbawa sa totoong buhay:**

*Halimbawa 1 — Follow-up sa kalusugan:*

Masama: "Ituloy mo yung kahapon."
→ Hindi niya alam kung ano ang pinag-uusapan mo. Mag-iimbento o hihingin niyang ipaliwanag.

Maganda: "Kahapon nag-usap tayo kung paano bawasan ang carbs sa diet ko para i-control ang diabetes. Napag-usapan namin na papalitan ko ang white rice ng brown rice at magdadagdag ng gulay. Ngayon gusto kong i-plano ang hapunan ng buong linggo."
→ Nagpapatuloy nang perpekto dahil binigay mo ang kailangan niya.

*Halimbawa 2 — Tuloy-tuloy na project:*

Masama: "Natapos mo na ba yung pinapagawa ko?"
→ Walang siyang ideya kung ano ang pinapagawa mo. Wala siyang naaalala.

Maganda: "Nag-oorganisa ako ng health event sa simbahan namin sa April 15. Meron na kaming venue at petsa. Kailangan ko ng tulong para gumawa ng poster na may impormasyon."
→ Agad na nakatulong sa poster dahil binigay mo ang lahat ng kailangang impormasyon.

*Halimbawa 3 — Homework ng anak:*

Masama: "Tulong sa homework."
→ Hindi niya alam kaninong homework, anong subject, anong grade level, o anong klaseng tulong.

Maganda: "Ang anak ko ay Grade 4 at may homework sa Science tungkol sa water cycle. Kailangan niyang gumawa ng drawing na may explanation. Pwede mo bang ipaliwanag ang water cycle para matulungan ko siyang i-drawing ang bawat step?"
→ Nagbibigay ng malinaw na step-by-step explanation na pwede mong gamitin para i-guide ang anak mo.

**Isang useful trick: i-save ang context mo sa Notes ng phone**

Kung madalas mong ginagamit ang AI para sa parehong topic, isulat ang context mo nang isang beses at i-save sa Notes ng phone mo. Sa tuwing magbubukas ka ng bagong chat, i-copy at i-paste lang sa simula. Nakakatipid ng oras at siguradong palaging may tamang impormasyon ang AI.

Halimbawa, pwede mong naka-save:
"Ako si Maria, 62 years old, taga-Cebu City. May diabetes type 2 ako 4 years na, ang HbA1c ko ay 7.5. Umiinom ako ng metformin 1000mg at losartan para sa blood pressure. Ang doktor ko ay si Dra. Santos sa barangay health center."

Sa tuwing magbubukas ka ng chat tungkol sa kalusugan mo, i-paste mo muna yan bago mag-tanong. Sa 5 segundo, binigyan mo ng context na magbabago ng sagot niya.

**"Paano kung gusto kong maalala niya ang mga bagay?"**

May mga AI services na nag-aalok ng "memory" o "custom instructions." Kung available sa service na ginagamit mo, pwede mong i-configure ang basic data na palaging alam niya (pangalan mo, medical condition, lungsod). Hanapin sa settings ang options tulad ng "memory", "custom instructions", o "personalization."

Pero hindi lahat ng services ay merong ganito, at hindi lahat ay maganda ang implementation. Ang pinaka-sure na paraan ay magbigay ng context sa simula ng bawat usapan.

**Simpleng panuntunan:** Simulan ang bawat bagong usapan ng 2-3 sentences na summary kung sino ka at ano ang kailangan mo. Parang nagpapakilala ka sa bagong kakilala — hindi ito abala, kailangan ito. At kung madalas mong ginagamit ang AI, i-save ang context mo sa Notes ng phone para i-copy at i-paste.

---

← [Nakaraang hakbang](hakbang-08-humingi-ng-priority.md) | [Susunod na hakbang →](hakbang-10-ikaw-ang-boss-hindi-ang-ai.md)
