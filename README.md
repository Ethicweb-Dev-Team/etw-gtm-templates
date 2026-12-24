# ETW GTM Templates

Source unique des modèles Google Tag Manager génériques utilisés par les extensions ETW WordPress/WooCommerce et PrestaShop.

- `gtm/etw-ga4-base-v1.0.json` : socle GA4 vitrine et leads.
- `gtm/etw-ga4-ecommerce-v1.0.json` : socle GA4 et événements ecommerce.
- Contrat dataLayer ETW : version 1.0.

Importer le JSON en mode Fusion dans GTM, puis remplacer `G-XXXXXXXXXX` dans `CFG - GA4 Measurement ID`. Valider la CMP et Consent Mode v2 séparément avant publication.

Le guide complet, de l'import à la publication : [docs/MISE-EN-PLACE-GTM.md](docs/MISE-EN-PLACE-GTM.md).

## Documentation partagée

Ce dépôt est aussi la source unique des documents communs aux extensions WordPress et PrestaShop :

- `docs/CMP-API.md` : connexion d'une CMP à ETW GTM (API navigateur `window.etwConsent`).
- `docs/DATALAYER-CONTRACT.md` : contrat dataLayer ETW, indépendant du CMS.

Ces documents se modifient ici, et nulle part ailleurs. Les scripts de livraison des extensions les téléchargent depuis un tag précis (par exemple `https://raw.githubusercontent.com/Ethicweb-Dev-Team/etw-gtm-templates/v1.1.0/docs/CMP-API.md`) et les placent dans le dossier `docs/` du ZIP. Après une modification : créer un nouveau tag, puis mettre à jour l'adresse dans le script `build-release.ps1` de chaque extension.

## Développement

Node.js requis, sans dépendances externes :

```sh
node scripts/build-gtm-templates.js
node tests/gtm.templates.test.js
```

Créer un nouveau tag de version après validation. Ne pas déplacer les tags existants : les extensions utilisent une version précise pour préserver leur compatibilité.

Versions :

- `v1.0.0` : modèles JSON. Ils sont accessibles sous `https://raw.githubusercontent.com/Ethicweb-Dev-Team/etw-gtm-templates/v1.0.0/gtm/`.
- `v1.1.0` : ajoute la documentation partagée (`docs/`). Les modèles JSON sont inchangés.

Licence MIT, voir LICENSE.
