# Disseny i verificació d'un accés remot segur amb SSH en una xarxa de laboratori

Projecte intermodular de SMX per a planificar una configuració segura d'OpenSSH en un servidor Linux de laboratori. El repositori recull el plantejament i les activitats previstes; l'execució del laboratori i les proves encara no consten com a realitzades. La carpeta de memòria conté l'estructura inicial de la Pràctica 5 i l'inventari de fonts disponibles.

## Alumne
- Alumne: mykytahroda
- Usuari GitHub: [@Serafim4k](https://github.com/Serafim4k)

## Rols simulats
- **Rol A — coordinació i documentació:** defineix l'abast, inventaria actius i riscos i redacta el Document de Repte.
- **Rol B — sistema i servei SSH:** planifica la preparació de Linux, gestiona els usuaris i proposa la configuració d'OpenSSH.
- **Rol C — xarxa i verificació:** documenta la topologia, el tallafoc i les proves des del client.

El projecte es realitza individualment per mykytahroda, que simula els tres rols exigits per la pràctica.

## Objectiu i abast
Dissenyar i validar, en una xarxa virtual aïllada i sota autorització, una línia base de seguretat per a l'administració remota amb SSH. No es provarà cap sistema de tercers ni s'exposarà el servei a Internet. Les proves només es marcaran com a realitzades quan hi haja resultats i evidències al repositori.

## Contingut del repositori
- **documents/document-repte.md** — context, abast, objectius, requisits i pressupost addicional previst.
- **documents/fitxes/** — tres fitxes d'activitat vinculades a incidències.
- **documents/cronograma.md** — calendari previst, responsables i dependències.
- **documents/memoria/README.md** — índex i inventari de les fonts de la memòria.
- **documents/memoria/** — fitxers inicials dels apartats 0–13 de la Pràctica 5.
- **configuracio/README.md** — planificació tècnica; encara no hi ha configuracions de laboratori.
- **favorits.md** — eines i tecnologies preferides.

## Planificació
- **A1 — Inventari de riscos:** 11/01/2027–15/01/2027, 3 hores, Rol A.
- **A2 — Reforç d'OpenSSH:** 01/02/2027–05/02/2027, 4 hores, Rol B.
- **A3 — Proves des del client:** 08/02/2027–12/02/2027, 3 hores, Rol C.
- **LL1 de la memòria — apartats 1–7:** 11/01/2027–29/01/2027.
- **LL2 de la memòria — apartats 8–13, resum, annexos i format final:** 30/01/2027–19/02/2027.

Les dates són planificades. Les incidències es mantenen obertes fins que el treball s'haja fet, revisat i documentat.
- **Tauler original de planificació:** [Pràctica 3 — SSH segur](https://github.com/users/Serafim4k/projects/2).
- **Tauler de seguiment de la memòria:** [Pràctica 4 — SSH segur (memòria)](https://github.com/users/Serafim4k/projects/3).

## Entorn i límits de seguretat
Les proves estan limitades a màquines virtuals pròpies en una xarxa host-only o equivalent. No s'inclouran claus privades, contrasenyes ni dades reals al repositori.
