# 3. Anàlisi de la situació inicial i requeriments

## Situació inicial i abast

El projecte planteja l'administració remota d'un servidor Debian o Ubuntu des d'un client en una xarxa virtual aïllada. El Document de Repte fixa que s'utilitzaran màquines pròpies, que no s'exposarà SSH a Internet i que aquesta fase és de planificació. Per tant, les comprovacions que apareixen més avall són criteris previstos: encara no hi ha resultats d'execució ni evidències tècniques que permeten afirmar que la configuració estiga desplegada.

L'inventari d'equips, adreces IP, usuaris i versions concretes s'haurà de completar quan es prepare el laboratori. No s'atribueixen adreces ni versions que no estiguen documentades.

## Riscos preliminars

La valoració següent és qualitativa i serveix per orientar el disseny; la probabilitat s'haurà de revisar amb el laboratori preparat.

| Risc | Impacte potencial | Mesura preventiva prevista |
| --- | --- | --- |
| Accés per contrasenyes febles o reutilitzades | Alt: entrada no autoritzada al servidor | Preferir claus públiques i desactivar contrasenyes només després de validar la clau i la recuperació. |
| Accés directe de root o massa comptes autoritzats | Alt: privilegis excessius i més punts d'entrada | Impedir l'inici de sessió directe de root i limitar els comptes amb una llista d'autorització. |
| Port SSH accessible des d'una xarxa no prevista | Alt: augment de la superfície d'atac | Permetre connexions només des de la subxarxa del laboratori; no publicar el port a Internet. |
| Canvi erroni de la configuració del servei | Mitjà/alt: pèrdua d'accés o configuració insegura | Fer còpia de la configuració, validar-la amb la comanda sshd -t i definir una via de recuperació abans d'aplicar canvis. |
| Registres insuficients o amb dades sensibles | Mitjà: dificultat per investigar intents d'accés o exposició de secrets | Registrar els esdeveniments d'autenticació necessaris i no incloure contrasenyes, claus privades ni altres secrets en l'evidència. |

## Requeriments verificables

S'han definit 30 requeriments codificats. Les comprovacions són previstes i no consten com a executades; en la matriu de proves s'afegirà el resultat real i l'evidència quan es faça la pràctica.

| Codi | Requeriment | OE relacionat | Criteri de verificació previst |
| --- | --- | --- | --- |
| RQ-01 | L'abast es limitarà a màquines virtuals pròpies o expressament autoritzades. | OE1 | Revisar l'inventari i l'autorització de cada equip. |
| RQ-02 | L'inventari identificarà servidor, client, sistema operatiu, funció i serveis necessaris. | OE1 | Comprovar que tots els camps consten a la fitxa d'inventari. |
| RQ-03 | El servidor utilitzarà Debian o Ubuntu en una màquina virtual de laboratori. | OE1, OE3 | Registrar distribució i versió quan es cree la màquina. |
| RQ-04 | El client quedarà identificat com a equip de proves autoritzat. | OE1 | Verificar-lo a l'inventari i al diagrama de xarxa. |
| RQ-05 | La xarxa de proves serà virtual i aïllada, de tipus host-only o equivalent. | OE1 | Revisar la configuració de xarxa de l'hipervisor. |
| RQ-06 | El diagrama mostrarà client, servidor, segment i límits de l'entorn. | OE1 | Comparar el diagrama amb la configuració real del laboratori. |
| RQ-07 | Les adreces IP i les màscares dels equips es documentaran abans de provar SSH. | OE1, OE4 | Contrastar la fitxa d'adreçament amb la configuració de cada màquina. |
| RQ-08 | La memòria indicarà el port SSH configurat i el segment d'origen autoritzat. | OE1, OE4 | Revisar la documentació i comparar-la amb la configuració final. |
| RQ-09 | La matriu de riscos inclourà almenys tres riscos amb impacte i mesures de mitigació. | OE2 | Comprovar que cada risc té impacte i tractament documentats. |
| RQ-10 | Cada risc prioritari tindrà associada una mesura que es puga verificar. | OE2, OE5 | Enllaçar cada mesura amb un RQ i una prova de la matriu. |
| RQ-11 | El servidor tindrà OpenSSH Server instal·lat abans de les comprovacions d'accés. | OE3 | Registrar el paquet i la seua versió al servidor de laboratori. |
| RQ-12 | Els canvis de sshd_config es validaran abans de reiniciar o recarregar el servei. | OE3 | Executar sshd -t i conservar el resultat sense dades sensibles. |
| RQ-13 | Es desactivarà l'inici de sessió directe de root per SSH. | OE3 | Revisar la directiva final i provar el rebuig amb el compte root. |
| RQ-14 | Només els comptes inclosos en la llista d'autorització podran iniciar sessió. | OE3 | Comparar la llista amb els comptes previstos i provar un compte no autoritzat. |
| RQ-15 | L'autenticació amb clau pública estarà habilitada per als comptes autoritzats. | OE3 | Revisar la configuració i provar una clau pública vàlida del laboratori. |
| RQ-16 | L'autenticació per contrasenya només es desactivarà després de validar la clau i la recuperació. | OE3, OE5 | Documentar abans la prova correcta amb clau i la via de recuperació. |
| RQ-17 | Els comptes i grups tindran només els permisos necessaris per al seu rol. | OE3 | Revisar grups i permisos dels comptes de prova. |
| RQ-18 | Abans de canviar SSH es guardarà una còpia recuperable de la configuració. | OE3 | Verificar el fitxer de còpia i el procediment de restauració. |
| RQ-19 | El tallafoc permetrà TCP/SSH només des del segment autoritzat del laboratori. | OE4 | Revisar la regla i provar connexió des de l'origen permés. |
| RQ-20 | Les connexions SSH des d'un origen fora del segment autoritzat es denegaran. | OE4, OE5 | Provar des d'un origen de laboratori no autoritzat i registrar el resultat. |
| RQ-21 | No es configurarà reenviament de ports ni exposició del servei a Internet. | OE1, OE4 | Revisar hipervisor, encaminador i regles de xarxa utilitzades. |
| RQ-22 | El port d'escolta del servei serà coherent amb el port indicat a la memòria. | OE3 | Comparar configuració, estat del servei i documentació. |
| RQ-23 | Abans de provar l'autenticació es comprovarà la connectivitat del client amb el servidor. | OE5 | Registrar adreces i resultat de la comprovació de connectivitat. |
| RQ-24 | Una clau pública vàlida d'un compte autoritzat permetrà l'accés previst. | OE5 | Fer una connexió de prova i registrar el resultat sense publicar la clau privada. |
| RQ-25 | Un compte absent de la llista d'autorització no obtindrà accés SSH. | OE5 | Fer la prova amb un compte de laboratori no autoritzat. |
| RQ-26 | Una clau pública invàlida no permetrà completar l'autenticació. | OE5 | Fer una prova negativa controlada i registrar el resultat. |
| RQ-27 | Quan s'haja activat el bloqueig de contrasenyes, l'inici per contrasenya es rebutjarà. | OE5 | Fer la prova només després de validar l'accés amb clau i la recuperació. |
| RQ-28 | Els registres permetran identificar accessos acceptats i rebutjats sense revelar secrets. | OE5 | Revisar els esdeveniments de prova i anonimitzar dades personals si n'hi haguera. |
| RQ-29 | Cada prova estarà vinculada a un requeriment i inclourà resultat esperat i resultat obtingut. | OE5 | Revisar la matriu; mantindre «Pendent d'execució» fins a fer la prova. |
| RQ-30 | Les evidències indicaran la ruta o referència corresponent i exclouran contrasenyes i claus privades. | OE5 | Revisar els fitxers d'evidència abans d'afegir-los al repositori. |

## Restriccions

- Les proves es faran únicament en màquines pròpies i amb autorització explícita.
- No s'exposarà el servei a Internet ni es canviaran sistemes productius.
- No s'utilitzaran credencials reals ni s'afegiran secrets al repositori.
- La pràctica descrita continua en fase de planificació: cap prova es declara executada fins que hi haja resultat i evidència.
