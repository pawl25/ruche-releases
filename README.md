# 🐝 Ruche

Une salle de travail pour plusieurs agents IA sur un même projet, avec un orchestrateur qui confie chaque tâche à l'agent compétent le moins cher.

Ce dépôt contient uniquement les **installateurs** de Ruche.

## Télécharger

Dernière version : **[Releases › Latest](../../releases/latest)**

| Système | Fichier | Remarque |
|---|---|---|
| Windows | `Ruche Setup x.y.z.exe` | Installateur non signé : à l'avertissement SmartScreen, cliquez « Informations complémentaires » puis « Exécuter quand même ». |
| macOS (Apple Silicon) | `Ruche-x.y.z-arm64.dmg` | Non signé : la première fois, clic droit sur Ruche > « Ouvrir ». |
| Linux | `Ruche-x.y.z.AppImage` | `chmod +x Ruche-x.y.z.AppImage`, puis double-clic. |

## Mises à jour

Ruche vérifie au démarrage puis toutes les 4 heures s'il existe une nouvelle version.

- **Windows et Linux** : la mise à jour se télécharge toute seule et s'installe au prochain redémarrage, ou tout de suite avec le bouton « Redémarrer ».
- **macOS** : Ruche signale la nouvelle version et ouvre cette page pour la télécharger.
