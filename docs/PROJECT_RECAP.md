# Projet Bestway Hydrojet Pro — récapitulatif technique

Dernière mise à jour : 29 novembre 2026  
Dépôt publié : [Estcool9/New_bestway_spa](https://github.com/Estcool9/New_bestway_spa)  
Branche par défaut : `main`  
Pré-release : [v1.6.0-beta.4](https://github.com/Estcool9/New_bestway_spa/releases/tag/v1.6.0-beta.4)  
PR vers le projet d’origine : [M1R4G376/New_bestway_spa#38](https://github.com/M1R4G376/New_bestway_spa/pull/38)

## Objectif

Conserver l'intégration Bestway existante (compte Bestway Connect et ancienne méthode visitor-ID), tout en ajoutant une communication locale pour le Bestway Hydrojet Pro. L'objectif est de ne pas dépendre du cloud Bestway lorsque le contrôleur est joignable sur le réseau local.

## Fonctionnalités publiées

- Client local Gizwits GAgent : découverte UDP sur le port 12414 et commandes/états TCP sur le port 12416.
- Décodage du datapoint Hydrojet Pro observé en packet version 4.
- Sélection automatique du transport local pour les entrées Bestway Connect disposant de l'adresse MAC du spa ; repli sur le cloud si la découverte et la lecture initiales échouent.
- Commandes locales pour alimentation, chauffage, filtration, hydrojet, bulles/vague et température cible.
- Confirmation des commandes par ACK GAgent puis lecture réelle de l'état. Une commande non confirmée déclenche une erreur Home Assistant au lieu d'être présentée comme réussie.
- Retour du snapshot complet qui a confirmé l'écriture et publication directe dans le DataUpdateCoordinator. Cela évite de relancer immédiatement une deuxième lecture qui pouvait brièvement réintroduire l'ancien état dans l'interface (clignotement ON → OFF → ON).
- Conservation des entités et du domaine d'intégration existants : `new_bestway_spa`.
- Température locale réglée par pas d'un degré sur les deux entités `number` et `climate`. Le chemin cloud conserve son pas historique de 0,5 °C.
- API Climate mise à jour vers `native_current_temperature`, `native_target_temperature` et `native_temperature_unit`.
- Notes de protocole, plan de validation matérielle, tests automatisés et workflow de pré-release avec validation préalable.

## Fichiers principaux

| Fichier | Rôle |
|---|---|
| `custom_components/new_bestway_spa/local_api.py` | Découverte, session GAgent, lecture, écriture et confirmation des états Hydrojet Pro |
| `custom_components/new_bestway_spa/__init__.py` | Choix du transport local puis repli cloud |
| `custom_components/new_bestway_spa/switch.py` | Commandes marche/arrêt et synchronisation sans seconde lecture immédiate |
| `custom_components/new_bestway_spa/select.py` | Niveaux de bulles Off/L1/L2 |
| `custom_components/new_bestway_spa/number.py` | Consigne de température en degrés entiers sur LAN |
| `custom_components/new_bestway_spa/climate.py` | Thermostat, pas de 1 °C sur LAN et API native récente de Home Assistant |
| `custom_components/new_bestway_spa/manifest.json` | Version publiée `1.6.0-beta.4` |
| `tests/test_local_api.py` | Tests du protocole et de l'encodage |
| `docs/PROTOCOL.md` | Notes sur les trames et datapoints observés |
| `docs/HYDROJET_PRO_LAN.md` | Installation et fonctionnement du backend local |
| `docs/TEST_PLAN.md` | Vérifications automatisées et matérielles |
| `docs/PROJECT_RECAP.md` | Ce récapitulatif |

## Matériel observé et limites

La compatibilité a été observée sur un seul Bestway Hydrojet Pro :
- Wi-Fi firmware : `04X3000B`
- MCU : `D3071011`
- TRD : `P3A30005`
- protocole : Gizwits GAgent, packet version 4

Le propriétaire a confirmé que les commandes physiques du spa fonctionnent. Le correctif de synchronisation a été déployé ; il reste à confirmer sur l'interface qu'il a supprimé le bref retour à OFF après une activation. La compatibilité avec d'autres versions matérielles Hydrojet Pro ou d'autres modèles Bestway n'est pas établie.

## Vérification logicielle et publication

Au 29 novembre 2026 :
- 9 tests unitaires du protocole passent.
- `compileall` passe.
- Hassfest passe, y compris dans le workflow de pré-release.
- Le workflow `Cut Release` est passé : validation, mise à jour du manifeste, création du tag et génération du ZIP.
- Pré-release publique `v1.6.0-beta.4` : [page GitHub](https://github.com/Estcool9/New_bestway_spa/releases/tag/v1.6.0-beta.4).
- Le contrôle HACS séparé reste bloqué par deux paramètres du dépôt GitHub : Issues désactivées et aucun topic valide. Ce résultat ne signale pas une erreur du manifeste ou de l'intégration ; le Marketplace custom source et le ZIP de release sont publiés.
- L'instance Home Assistant du propriétaire avait `1.6.0-beta.3` déployé ; la release `beta.4` est le paquet public correspondant avec version de manifeste mise à jour.
- Home Assistant Container 2026.11.3 charge l'intégration. Les attributs en direct `target_temp_step` et `number.step` ont été contrôlés à 1 ; les avertissements Climate ciblés étaient absents.

## Installation de la pré-release

Ajouter `https://github.com/Estcool9/New_bestway_spa` depuis **Settings → Marketplace → Add from link**, puis activer l'utilisation des pré-releases lorsque l'option est disponible. L'installation manuelle est aussi possible depuis [New_bestway_spa.zip](https://github.com/Estcool9/New_bestway_spa/releases/download/v1.6.0-beta.4/New_bestway_spa.zip).

Ne pas installer simultanément deux copies du domaine `new_bestway_spa`. Une installation issue du projet amont doit être sauvegardée puis remplacée, et non dupliquée.

Le Marketplace communautaire n'est pas une validation officielle par Home Assistant. Le code est exécuté au sein de Home Assistant et doit être considéré comme du code communautaire.

## Prochaines étapes

1. Confirmer sur le tableau de bord que le switch ne clignote plus après une activation.
2. Confirmer visuellement que le thermostat propose uniquement des pas de 1 °C.
3. Tester le fork sur un deuxième contrôleur Hydrojet Pro/firmware si disponible.
4. Conserver la PR #38 ouverte vers le dépôt d'origine et attendre sa revue avant toute intégration upstream.

## Confidentialité

Ne jamais publier le MAC du spa, l'adresse IP privée, les identifiants Bestway, les jetons ou les données réseau personnelles dans les issues, les PR ou les journaux publics.
