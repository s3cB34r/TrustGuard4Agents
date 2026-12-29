# TrustGuard for Agents

[![Licence : MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Version](https://img.shields.io/badge/version-0.1-blue.svg)
![UNKNOWN? → fail closed](https://img.shields.io/badge/UNKNOWN%3F_%E2%86%92_fail_closed-red)

**Bienvenue !** Si votre agent IA installe des outils, des paquets
ou des modèles en votre nom, TrustGuard vous offre un moyen simple
et auditable de décider ce qui entre — et ce qui reste dehors.
Commencez par le [guide de démarrage rapide](#quickstart) ci-dessous,
lisez les règles complètes dans [`SPEC.md`](SPEC.md) et adaptez la
procédure à votre propre configuration. TrustGuard est gratuit et
open source sous la [licence MIT](LICENSE).

Une procédure de porte de sécurité fail-closed pour les
configurations d'agents IA qui installent des outils, des paquets et
des modèles tiers.

**Langues :** [English](README.md) | [Deutsch](README.de.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Español](README.es.md) | [Português](README.pt.md) | **Français** | [Русский](README.ru.md) | [العربية](README.ar.md)

## Le problème

Les agents IA installent de plus en plus de logiciels au nom de
leurs opérateurs : des outils depuis des dépôts, des paquets depuis
des registres, des poids de modèles depuis des hubs — souvent avec
guère plus qu'un coup d'œil rapide à un README. Une seule exécution
d'un scanner n'est pas une procédure d'approbation, et « aucun
résultat » n'est pas la même chose que « vérifié et sûr ».

## L'idée

TrustGuard est une **procédure**, pas un framework ni un logiciel.
Chaque artefact externe — un outil, un dépôt, un paquet, un modèle
local — passe par un ensemble fixe d'étapes **avant** d'être
installé ou exécuté. Chaque étape produit l'un des quatre verdicts
suivants :

| Verdict | Signification |
|---|---|
| **PASS** | Toutes les étapes obligatoires ont été exécutées, aucun résultat critique ouvert, preuves documentées. |
| **WARN** | Résultats ou lacunes avec un risque limité et explicitement nommé. À utiliser uniquement avec l'approbation explicite du propriétaire. |
| **BLOCKED** | Aucune licence, une vulnérabilité critique atteignable, une exfiltration de données inexpliquée, un contrôle du risque d'exécution échoué — ou le propriétaire dit non. |
| **UNKNOWN** | Une étape n'a pas été exécutée, un outil manquait, ou la source n'a pas pu être vérifiée. |

Trois règles tiennent l'ensemble :

1. **UNKNOWN est fail-closed.** Il ne devient jamais silencieusement
   PASS.
2. **Le pire état pertinent d'une seule étape décide du verdict
   global.** Un bon résultat à une étape n'efface jamais un BLOCKED
   ou un UNKNOWN à une autre.
3. **WARN exige une décision humaine.** Seul le propriétaire peut
   approuver un WARN — et une approbation ne lève jamais un BLOCKED
   ni un UNKNOWN.

Chaque exécution de la porte est **journalisée** : ce qui a été
vérifié, quelle version et quel hash, quand, les résultats par
étape, le verdict global et qui a effectué la vérification.

TrustGuard ne remplace pas les scanners. Il orchestre les scanners
open source existants et l'approbation humaine en une seule
procédure de décision auditable.

## Contenu du dépôt

- **`SPEC.md`** — la spécification complète de la porte : étapes
  0–8, logique des verdicts, règles de décision, exigences de
  journalisation, escalade.
- **`templates/adoption-prompt.md`** — un modèle de prompt à
  copier-coller qui permet à un second agent (ou à un agent
  relecteur) d'adopter la même porte dans son propre environnement.
- **`templates/gate-log-template.md`** — un modèle de journal vide
  pour consigner les exécutions de la porte.
- **`examples/synthetic-run.md`** — un exemple d'exécution de la
  porte entièrement fictif, pour que vous puissiez voir le format
  avant votre première exécution réelle.
- **`LICENSE`** — MIT.

## Quickstart

1. **Lisez `SPEC.md`** et décidez quelles étapes sont obligatoires
   pour chaque classe d'artefact dans votre environnement (outil,
   paquet, modèle).
2. **Faites l'inventaire** de votre environnement : système
   d'exploitation, runtimes, scanners déjà disponibles, logiciels
   déjà installés. Tout ce que vous ne pouvez pas vérifier commence
   comme UNKNOWN.
3. **Mettez en place un journal de porte** à l'aide de
   `templates/gate-log-template.md`, dans le registre qu'utilise
   votre configuration.
4. **Vérifiez votre configuration de scanner** sur un exemple
   synthétique délibérément vulnérable avant de lui confier de
   vrais candidats.
5. **Exécutez la porte sur tout ce qui est nouveau**, sans
   exception — y compris tout scanner que vous souhaitez installer
   pour exécuter la porte elle-même.

Pour diffuser la porte vers un autre agent de votre configuration,
remettez-lui `templates/adoption-prompt.md` avec les espaces
réservés remplis.

## Adaptation

La procédure est délibérément indépendante de l'environnement.
Chaque configuration doit définir elle-même : les étapes
obligatoires par classe d'artefact, l'endroit où vit le journal de
porte et la manière dont le propriétaire accorde (ou refuse) une
approbation WARN. Ces décisions appartiennent à vos propres notes
d'exploitation, pas à cette spécification.

## Licence

MIT — voir [LICENSE](LICENSE).
