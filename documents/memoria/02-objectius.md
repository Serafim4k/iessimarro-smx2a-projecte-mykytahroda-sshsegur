# 2. Objectius i indicadors

## Objectiu general

Definir una proposta viable i documentada per a l'administració remota segura d'un servidor Linux mitjançant SSH en una xarxa de laboratori aïllada.

## Objectius específics i indicadors

| Codi | Objectiu específic | Indicador de compliment |
| --- | --- | --- |
| OE1 | Identificar els equips, els usuaris, els serveis i els límits de la xarxa de proves. | L'inventari i el diagrama descriuen el servidor, el client, els comptes, els serveis i els límits de la xarxa. |
| OE2 | Analitzar els riscos principals de l'accés remot i prioritzar mesures proporcionades. | La matriu inclou almenys tres riscos amb probabilitat, impacte i mesura de mitigació. |
| OE3 | Especificar una configuració d'OpenSSH que limite l'accés a usuaris autoritzats i preferisca claus públiques després de verificar-les. | La proposta identifica els comptes permesos, desactiva l'accés directe de root i condiciona el bloqueig de contrasenyes a la verificació prèvia de la clau i de la recuperació. |
| OE4 | Definir regles de tallafoc que permeten l'accés SSH només des de la xarxa del laboratori. | La regla proposada limita l'origen al segment autoritzat i preveu una comprovació des d'un origen permés i un de denegat. |
| OE5 | Preparar una matriu de proves per comprovar la connectivitat, l'autenticació, els accessos rebutjats i els registres, sense executar-la en sistemes de tercers. | La matriu conté precondicions, passos, resultats esperats i lloc per a l'evidència; el resultat real continuarà pendent fins a executar-la. |

Els indicadors defineixen com es verificarà cada objectiu. Cap objectiu es marcarà com a assolit sense evidència de la comprovació corresponent. Aquests objectius desenvolupen els cinc objectius específics del Document de Repte.
