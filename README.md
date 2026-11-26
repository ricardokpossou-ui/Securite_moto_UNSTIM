# SécuMoto UNSTIM

**Analyse et modélisation d'un dispositif de sécurisation des motos par démarrage biométrique**

| | |
|---|---|
| **Matière** | Génie Logiciel |
| **Étudiant** | KPOSSOU Ricardo |
| **Enseignant** | M. CAPO-CHICHI |
| **Établissement** | ENSGMM, UNSTIM (Abomey, Bénin) |
| **Date** | Novembre 2026 |

## Contexte

L'UNSTIM a enregistré quatre vols de moto en janvier 2025. La présidente des étudiants a lancé un hackathon pour sécuriser les motos par un démarrage biométrique. Ce projet présente l'analyse complète du dispositif et sa modélisation UML.

## Principe du dispositif

Chaque moto à démarreur électrique reçoit un module embarqué composé d'un capteur d'empreinte, d'un clavier de secours (code PIN), d'un immobilisateur, d'un avertisseur (buzzer et LED) et d'un module GSM.

- 3 échecs d'empreinte consécutifs : bascule vers le code PIN.
- 3 échecs de PIN consécutifs : verrouillage de 10 minutes, alarme et SMS au propriétaire.
- Le démarrage fonctionne sans réseau ; les événements sont synchronisés avec le serveur central dès que la connexion revient.

## Contenu du rendu

Le document PDF `SecuMoto_UNSTIM_Genie_Logiciel_KPOSSOU_Ricardo.pdf` contient :

1. Mots-clés et thème
2. Analyse et identification des besoins
3. Étude de faisabilité et planification
4. Conception générale (architecture, modules, tables de la base de données)
5. Composants du dispositif et rôle de chacun
6. Schéma de fonctionnement et scénarios (nominal, alternatifs, exceptions)
7. Les diagrammes UML (voir ci-dessous)
8. Vérification de cohérence et conclusion

## Diagrammes UML

Les cinq diagrammes sont réalisés sur Lucidchart, dans un seul document, à raison d'une page par diagramme :

1. Diagramme de cas d'utilisation
2. Diagramme de classes
3. Diagramme d'activité
4. Diagramme de séquence
5. Diagramme de composants

**Lien vers les diagrammes :** [Ouvrir sur Lucidchart](https://lucid.app/lucidchart/9f0c43a6-105f-4940-887e-f0d35a69f3bc/edit?invitationId=inv_e1fa0df0-98a3-43d7-8b0f-1336aed457bd)

## Acteurs

Propriétaire, Conducteur délégué, Agent de sécurité, Administrateur et Service SMS (acteur secondaire, externe).
