# AURA CRM

CRM za AURA parfeme: porudžbine, parfemi i zalihe po zapremini, kupci i loyalty klub, promocije, povrati, objave i reklame, sajt, brand story, pakovanje, zadaci, tim chat i obaveštenja.

- Aplikacija: GitHub Pages (statična stranica), baza: Supabase (tabele `a_*`).
- Prijava: korisničko ime + šifra (nalog `ime@complete-crm.local` u Supabase Auth).
- Šema baze: `schema.sql`. Edge funkcije: `aura-shopify`, `aura-push`, `aura-meta`, `aura-ai`.
- Javna forma za povrat i reklamaciju: `povrat.html`.
- Shopify: CRM → Porudžbine → Shopify veza (Client ID i Client secret iz Shopify Dev Dashboard-a). Tajna `AURA_SHOPIFY_SHOP` = `prodavnica.myshopify.com`.
- Meta reklame: tajne `AURA_META_TOKEN` i `AURA_META_AD_ACCOUNT_ID`.
