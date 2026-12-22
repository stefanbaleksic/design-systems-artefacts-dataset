# Artefakti: AI kodiranje, prvo merenje (T1), 12. 12. 2026.

Dva AI kodera (ChatGPT/Codex gpt-6.2-sol i Qwen3.6:35b). Skup: 55 repozitorijuma (seme 20261212; dizajn sistemi 44, UI biblioteke 8, javni sektor 3), stavke R1–R9 (da / ne / nejasno i doslovan dokaz). Protokol (kodbuk v0.2) je zaključan. Nema ljudskih kodera u ovom merenju; ovo nije dokaz pouzdanosti kodbuka.

## Tok
- Pilot (28 jedinica, kodbuk v0.1): sirovo slaganje nisko jer ChatGPT daje "nejasno" tamo gde Qwen daje "ne" (snimak je sažet). Qwen: 23 od 252 nedoslovnih dokaza.
- Izmene u v0.2: "ne" znači nije vidljivo u snimku; "nejasno" samo za dvosmislen trag; dokaz se prepisuje doslovno (pravilo 8); R8 obuhvata sve priložene package.json.
- Validacija (27 jedinica, v0.2): kapa ChatGPT–Qwen 0,78–1,00 po stavkama (R9 sve "ne"); Qwen 3 od 243 nedoslovna dokaza.
- T1: 27 validacionih i 28 pilot jedinica ponovo kodirano pod v0.2 (stari pilot rezultati su u results_pilot_v01).

## T1 (55 jedinica), kapa ChatGPT–Qwen (n poređenih sa da/ne)
R1 0,77 (n = 38; ChatGPT nejasno 17), R2 1,00, R3 0,93, R4 0,96, R5 0,91, R6 1,00, R7 0,88, R8 1,00, R9 1,00. Dokazi: ChatGPT 0 nedoslovnih, Qwen 3 od 495.

## Slaganje sa skriptom (kapa)
R2 0,93–0,96, R3 0,73–0,76, R5 0,74–0,82, R6 1,00, R7 0,78–0,81, R9 1,00. Razlike u definiciji: R1 oko 0 (skripta broji CSS promenljive), R4 0,48–0,49, R8 0,12 (skripta gleda samo koren package.json, a koder sve priložene).
