# Connexion d’une CMP à ETW GTM

## ETW Brownie CMP (PrestaShop)

ETW GTM 1.3.1 détecte le module autonome `etwbrowniecmp`. Lorsque sa connexion GTM est activée (`ETWBROWNIE_GTM`), le mode effectif devient CMP/API sans modifier le réglage GTM enregistré. Brownie utilise l’API ci-dessous, envoie les quatre signaux Google avant le chargement du conteneur, et propose les modes basique et avancé. Sans connexion Brownie active, le réglage GTM enregistré s’applique. Ce mécanisme est propre à PrestaShop ; WordPress conserve son intégration CMP/API existante.

`Module::getInstanceByName('etwgtm')->getCmpIntegration()` fournit les métadonnées de découverte PHP (version de l’interface, API navigateur, événement prêt, mode effectif, activation, finalités). Les services réels et leurs règles doivent être vérifiés dans le conteneur GTM ; cette liste de finalités n’est pas un inventaire automatique des balises.

## Autres CMP

Sélectionner **CMP/API — attendre une autorisation** dans la configuration du module. Dans ce mode, ETW prépare le `dataLayer`, mais ne télécharge pas GTM et ne rend pas son iframe `noscript` avant une décision positive.

## Contrat navigateur

```js
window.etwConsent.getState();
// { gtm: 'pending' | 'granted' | 'denied', source: string, updatedAt: string|null }

window.etwConsent.setGtmConsent(true, 'nom-cmp');  // charge GTM une seule fois
window.etwConsent.setGtmConsent(false, 'nom-cmp'); // refuse ou signale un retrait

const unsubscribe = window.etwConsent.subscribe(function (state) {
  console.log(state);
});
```

Une CMP chargée avant l’API peut attendre l’événement suivant :

```js
window.addEventListener('etw:consent-api-ready', function () {
  window.etwConsent.setGtmConsent(cmpHasGtmConsent(), 'nom-cmp');
}, { once: true });
```

L’appel accepte uniquement les booléens JavaScript `true` et `false`. Toute autre valeur est rejetée et GTM reste bloqué. Le paramètre `source` est limité à 64 caractères et ne doit contenir aucune donnée personnelle.

## Responsabilités de la CMP

Cette première version de l’API contrôle le chargement de GTM, pas l’intégralité du cycle de consentement. La CMP doit encore :

- recueillir, mémoriser et documenter la décision ;
- gérer les finalités détaillées et Consent Mode v2 ;
- empêcher les scripts et iframes tiers chargés hors de GTM ;
- traiter le retrait du consentement et la suppression des cookies concernés.

Un conteneur déjà chargé ne peut pas être retiré de la page. Après révocation, les balises doivent respecter l’état de consentement mis à jour ; un rechargement peut être nécessaire pour retrouver un état strictement non chargé.
