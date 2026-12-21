# Contrat dataLayer ETW — v1.0

Ce contrat est indépendant du CMS. `etw_platform` est une métadonnée de diagnostic ; aucune balise GTM ne doit l'utiliser comme condition.

## Enveloppe commune

```js
dataLayer.push({
  event: 'generate_lead',
  event_id: 'identifiant-unique',
  etw_contract_version: '1.0',
  etw_platform: 'prestashop',
  lead: { type: 'contact_form', form_id: 'contact' }
});
```

Avant tout événement e-commerce, pousser `dataLayer.push({ ecommerce: null })`, puis l'événement. `event_id` sert au diagnostic. Pour `purchase`, la déduplication repose sur un `transaction_id` stable et non vide.

## Socle Base

| Événement | Objet recommandé | Champs utiles |
|---|---|---|
| `generate_lead` | `lead` | `type`, `form_id`, `value`, `currency` |
| `form_start` | `form` | `id`, `name` |
| `form_submit` | `form` | `id`, `name` |
| `click_phone` | `link` | `text` uniquement, jamais le numéro |
| `click_email` | `link` | `text` non personnel, jamais l'adresse |
| `file_download` | `file`, `link` | `name`, `extension`, `url` assainie |
| `outbound_click` | `link` | `domain`, `url` assainie |
| `search` | `search` | `term` assaini |
| `cta_click` | `cta` | `id`, `name`, `location` |

Le Google tag gère `page_view`. Les formulaires et CTA métier doivent pousser le contrat depuis le site. Les déclencheurs DOM ne sont qu'un fallback local documenté : ils ne font pas partie du modèle portable.

```js
window.etwGtm.push('form_submit', {
  form: { id: 'contact', name: 'Contact principal' }
});
```

## Extension Ecommerce

Événements : `view_item_list`, `select_item`, `view_item`, `add_to_cart`, `remove_from_cart`, `view_cart`, `begin_checkout`, `add_shipping_info`, `add_payment_info`, `purchase`, `refund`, `view_promotion`, `select_promotion`, `add_to_wishlist`.

```js
dataLayer.push({ ecommerce: null });
dataLayer.push({
  event: 'add_to_cart',
  event_id: 'identifiant-unique',
  etw_contract_version: '1.0',
  etw_platform: 'prestashop',
  ecommerce: {
    currency: 'EUR', value: 24.90,
    items: [{ item_id: 'SKU-123', item_name: 'Produit', price: 24.90, quantity: 1 }]
  }
});
```

Règles monétaires : valeurs numériques, devise ISO 4217, prix unitaires HT après remise, `value = Σ(price × quantity)`, taxe et livraison séparées sur `purchase`/`refund`. `discount` est une remise unitaire. Les clés internes `_etw_*` ne sortent jamais du connecteur.

## Politique anti-PII

Sont interdits : nom de personne, e-mail, téléphone, adresse, code postal client, texte libre, identifiant client/utilisateur, jeton et donnée d'authentification. Un code coupon ou un terme de recherche ressemblant à un contact doit être supprimé. Une URL doit être débarrassée des paramètres susceptibles de contenir des données personnelles.

## Évolution

Une évolution additive compatible reste en `1.x`. Une modification de sens, de prix ou de structure obligatoire exige un contrat majeur. Les connecteurs annoncent leur version via `etw_contract_version`; les modèles GTM v1 ne doivent pas dépendre d'un champ ajouté ultérieurement.
