# Mise en place de GTM avec les modèles ETW

Ce guide part d'un conteneur GTM existant et va jusqu'à la publication. Il vaut pour WordPress, WooCommerce et PrestaShop.

Ne publiez rien avant l'étape 8.

## 1. Importer le modèle

| Site | Modèle |
|---|---|
| Vitrine | `etw-ga4-base-v1.0.json` |
| Boutique | `etw-ga4-ecommerce-v1.0.json` (il contient déjà Base) |

Le fichier se télécharge depuis la page de réglages de l'extension ETW GTM, ou depuis le dossier `gtm/` de ce dépôt.

Dans GTM :

1. Ouvrir **Administration > Importer un conteneur** et choisir le fichier.
2. Choisir un espace de travail.
3. Choisir **Fusionner**. **Remplacer** supprime les balises, déclencheurs et variables déjà présents.
4. Lire le détail des modifications, puis confirmer.

## 2. Renseigner l'ID de mesure GA4

1. Dans GA4, ouvrir **Administration > Flux de données**, puis le flux du site, et copier l'ID de mesure `G-…`.
2. Dans GTM, ouvrir la variable `CFG - GA4 Measurement ID`.
3. Remplacer `G-XXXXXXXXXX` par cet ID et enregistrer.

Tant que la valeur d'origine est en place, le déclencheur `BASE - BLOCK - Measurement ID not configured` bloque toutes les balises du modèle. Il ne détecte pas un ID mal recopié : relire la valeur.

Lors d'un nouvel import, l'option qui remplace les éléments en conflit remet `G-XXXXXXXXXX`. Il faut alors saisir l'ID de nouveau.

### Les autres variables

Les variables `DLV - …` sont des variables de couche de données (*Data Layer Variables*). Elles lisent les valeurs envoyées par le site : `DLV - form.id` lit `form.id` dans le `dataLayer`. Il n'y a rien à y saisir. Les champs attendus sont décrits dans [DATALAYER-CONTRACT.md](DATALAYER-CONTRACT.md).

## 3. Éviter les doublons

- Garder une seule balise Google pour cet ID. Le modèle fournit `BASE - Google tag`.
- Retirer les autres injections de GTM ou de GA4 : thème, autre extension, champ de scripts, CMP.
- Dans GA4, ouvrir le flux de données, puis les réglages des **mesures améliorées**.

GA4 peut collecter seul des événements que le modèle sait aussi envoyer :

| Mesure améliorée | Événement GA4 | Événement du modèle | Effet si les deux sont actifs |
|---|---|---|---|
| Interactions avec des formulaires | `form_start`, `form_submit` | `form_start`, `form_submit` | Même nom : compté deux fois |
| Téléchargements de fichiers | `file_download` | `file_download` | Même nom : compté deux fois |
| Clics sortants | `click` | `outbound_click` | Deux noms pour une même action |
| Recherche sur le site | `view_search_results` | `search` | Deux noms pour une même action |

Les événements de formulaire, de téléchargement et de clic ne partent du modèle que si le site les pousse dans le `dataLayer`. Les extensions ETW ne le font pas d'elles-mêmes. Pour chaque ligne, garder une seule source : si le site pousse l'événement, désactiver la mesure améliorée correspondante.

## 4. Relier le site

1. Ouvrir les réglages de l'extension :
   - WordPress : **Réglages > ETW GTM**, ou le menu commun ETW si ETW Plugin Manager est actif ;
   - PrestaShop : **ETW Google Tag Manager > Configurer**.
2. Saisir l'ID du conteneur `GTM-…`. Ce n'est pas l'ID `G-…` de l'étape 2.
3. Choisir le chargement **CMP/API**.
4. Enregistrer, puis vider les caches du site.

En mode CMP/API, GTM ne se charge pas tant que la CMP ne l'a pas autorisé. En mode Automatique, il se charge immédiatement.

Sur PrestaShop, ETW Brownie CMP impose le mode CMP/API quand sa connexion GTM est active, et envoie lui-même les quatre signaux de l'étape 5.

## 5. Raccorder le consentement

**Le modèle ne gère pas le consentement.** Ses balises n'ont aucune vérification supplémentaire configurée (« Non défini » dans GTM). La CMP a deux rôles :

1. **Autoriser le chargement de GTM** avec `window.etwConsent.setGtmConsent(true, 'nom-cmp')`, et `false` après un refus ou un retrait. Voir [CMP-API.md](CMP-API.md).
2. **Piloter Consent Mode v2** avec quatre signaux : `analytics_storage`, `ad_storage`, `ad_user_data`, `ad_personalization`.

L'état par défaut doit être défini avant toute balise de mesure, puis mis à jour à chaque choix du visiteur. Si la CMP fournit un modèle de balise GTM, le déclencher sur **Consent Initialization - All Pages**, qui passe avant tous les autres.

Un conteneur déjà chargé reste dans la page après un retrait. La mise à jour des signaux est donc indispensable.

## 6. Rendre les détails visibles dans GA4

GA4 enregistre les événements reçus, mais ses rapports n'affichent pas tous leurs paramètres. Certains demandent une **dimension personnalisée**.

| Paramètres du modèle | Dans les rapports GA4 |
|---|---|
| `form_id`, `form_name` | Dimension personnalisée à créer |
| `lead_type`, `cta_id`, `cta_name`, `cta_location` | Dimension personnalisée à créer : ces noms sont propres au modèle ETW |
| `search_term` | Dimension existante « Terme de recherche » |
| `currency` | Dimension existante « Devise » |
| `file_name`, `file_extension`, `link_url`, `link_text`, `link_domain` | Dimensions existantes, à contrôler (voir ci-dessous) |

Pour les fichiers et les liens, Google décrit le remplissage de ces dimensions par les mesures améliorées. Si l'événement vient du modèle et que la mesure améliorée est désactivée, vérifier dans un rapport que la dimension se remplit.

Pour créer une dimension, avec le rôle Éditeur au minimum :

1. Dans GA4, ouvrir **Administration > Affichage des données > Définitions personnalisées**.
2. Cliquer sur **Créer des dimensions personnalisées**.
3. Choisir la portée **Événement**.
4. Dans **Paramètre d'événement**, saisir le nom exact, par exemple `form_id`. Il ne se modifie plus ensuite, la portée non plus.
5. Enregistrer.

- Créer ces dimensions dès la mise en place. Selon une source tierce, elles ne s'appliquent pas aux données déjà reçues.
- Les valeurs arrivent dans les rapports après 24 à 48 heures. Sans attendre, cliquer sur un événement dans DebugView affiche ses paramètres.
- Une propriété standard est limitée à 50 dimensions de portée événement. Ne créer que celles des événements réellement envoyés par le site.

## 7. Tester

Dans GTM, cliquer sur **Prévisualiser** et saisir l'adresse du site. Dans GA4, ouvrir **Administration > DebugView**.

Les deux premiers points valent pour une CMP en mode basique. En mode avancé, GTM se charge avant le choix : vérifier alors que les signaux sont à `denied`.

- [ ] Avant tout choix : aucun appel à `googletagmanager.com` (mode CMP/API, onglet Réseau du navigateur).
- [ ] Après un refus : toujours aucun appel.
- [ ] Après un accord : un seul conteneur chargé et un seul `page_view` par page.
- [ ] Les quatre signaux ont la valeur attendue dans l'onglet de consentement de l'aperçu.
- [ ] Une recherche sur le site déclenche `search`.
- [ ] Chaque formulaire, téléchargement ou clic suivi n'apparaît qu'une fois.
- [ ] Après un retrait : les signaux repassent à `denied`.
- [ ] Boutique : parcours complet jusqu'à `purchase`, avec les montants vérifiés.

Si DebugView reste vide, vérifier d'abord que les cookies de mesure ont été acceptés : sans cet accord, les événements n'y apparaissent pas.

## 8. Publier

1. Dans GTM, cliquer sur **Envoyer**, puis choisir de publier et créer une version.
2. Relire les modifications de l'espace de travail.
3. Donner un nom clair à la version, puis publier.
4. Refaire un test rapide sur le site, sans l'aperçu.

En cas de problème : **Versions**, ouvrir la version précédente, puis la publier.

## Sources

Pages Google consultées le 24 décembre 2026. Les libellés peuvent changer dans les interfaces.

- [Mesures améliorées](https://support.google.com/analytics/answer/9216061?hl=fr)
- [ID de mesure](https://support.google.com/analytics/answer/9539598?hl=fr)
- [Import et export d'un conteneur](https://support.google.com/tagmanager/answer/6106997?hl=fr)
- [Consentement dans GTM](https://support.google.com/tagmanager/answer/10718549?hl=fr)
- [Consent Mode](https://developers.google.com/tag-platform/security/guides/consent)
- [Aperçu GTM](https://support.google.com/tagmanager/answer/6107056?hl=fr)
- [Dimensions personnalisées : création](https://support.google.com/analytics/answer/14239696?hl=fr)
- [Dimensions personnalisées : limites](https://support.google.com/analytics/answer/14240153?hl=fr)
- [Dimensions existantes](https://support.google.com/analytics/answer/9143382?hl=fr)
- [DebugView](https://support.google.com/analytics/answer/7201382?hl=fr)
- [Publication](https://support.google.com/tagmanager/answer/6107163?hl=fr)

Le double comptage de l'étape 3 est déduit des noms d'événements identiques. Ces pages n'en parlent pas : le vérifier dans DebugView.

L'absence d'effet rétroactif des dimensions personnalisées (étape 6) vient d'une source tierce, [Analytics Mania](https://www.analyticsmania.com/post/not-set-in-google-analytics/). Aucune page Google consultée ne le confirme.
