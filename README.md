# Energie+ — site de génération de leads

Site B2B de génération de leads pour **Energie+**, société privée
accompagnant les exploitations agricoles et forestières dans l'installation de
systèmes de **séchage solaire par insufflation d'air**, financés via le
dispositif public des **Certificats d'Économies d'Énergie (CEE)** — opération
standardisée **AGRI-EQ-110**.

> Energie+ est un professionnel privé accompagnant ses clients dans le
> cadre du dispositif public des CEE. Ce site n'est pas un site
> gouvernemental et n'utilise aucun symbole officiel de la République française.
> Les montants en euros affichés sont des estimations non contractuelles, sous
> réserve d'éligibilité ; seuls les kWh cumac sont des données officielles.

## Stack

| | |
|---|---|
| Framework | Next.js 14 (App Router) + TypeScript |
| Styling | Tailwind CSS + composants type shadcn/ui (Radix) |
| Formulaires | react-hook-form + zod |
| Animations | CSS (révélation au scroll, `prefers-reduced-motion` respecté) |
| Icônes | lucide-react |
| Police | Manrope via `next/font/google` |
| Tests | Vitest |
| Déploiement cible | Vercel (aucune dépendance spécifique à Vercel) |

## Installation

```bash
npm install
cp .env.example .env.local   # optionnel — voir « Variables d'environnement »
npm run dev                  # http://localhost:3000
```

## Scripts

```bash
npm run dev        # serveur de développement
npm run build      # build de production
npm run start      # sert le build de production
npm run lint       # ESLint (next lint)
npm run typecheck  # tsc --noEmit
npm run test       # tests unitaires (Vitest)
```

## Structure

```
app/
  layout.tsx                      Layout racine (police, metadata, tracking, JSON-LD)
  page.tsx                        Homepage généraliste "/"
  solutions/[slug]/page.tsx       Page solution (generateStaticParams depuis data/operations.ts)
  merci/page.tsx                  Page de remerciement + events de conversion
  mentions-legales/page.tsx       Placeholder RGPD/légal (à compléter)
  politique-de-confidentialite/page.tsx
  api/leads/route.ts              Réception des leads (POST)
  sitemap.ts / robots.ts
components/                       Sections & composants UI (components/ui/*)
data/
  operations.ts                   Modèle de données des opérations CEE (extensible)
  site.ts                         Config éditoriale + placeholders TODO
  form-options.ts                 Options partagées des formulaires
lib/
  cee-calculator.ts               calculateCumac() — kWh cumac = coefficient x kW
  cee-calculator.test.ts          Test unitaire (barème officiel AGRI-EQ-110)
  lead-sink.ts                    Interface LeadSink + Supabase / Resend / fichier local
  utm.ts                          Capture/persistance des paramètres UTM
  submit-lead.ts                  Helper client d'envoi vers /api/leads
types/
  operation.ts / lead.ts          Types + schéma zod partagé
```

## Ajouter une opération CEE

Tout se pilote depuis **`data/operations.ts`**. Ajoutez un objet au tableau
`operations` : la homepage (catalogue + segmentation par profil) et la route
`/solutions/[slug]` se mettent à jour automatiquement. Utilisez
`status: "coming-soon"` pour afficher une carte grisée « Bientôt disponible »
sans page dédiée.

Les barèmes (kWh cumac par kW) doivent être repris **exactement** de la fiche
officielle, sans arrondi.

## Gestion des leads (`LeadSink`)

`lib/lead-sink.ts` expose une interface `LeadSink { save(lead): Promise<void> }`.
Les sinks sont choisis automatiquement selon les variables d'environnement
présentes. Supabase et Resend se **cumulent** (`MultiLeadSink`) : le lead est
stocké en base et notifié par email, et la requête réussit si au moins un des
deux fonctionne.

| Sink | Condition d'activation |
|---|---|
| `SupabaseLeadSink` | `SUPABASE_URL` **et** `SUPABASE_ANON_KEY` définis |
| `ResendLeadSink` | `RESEND_API_KEY` défini |
| `LocalFileLeadSink` | aucun des précédents, hors Vercel — écrit dans `.data/leads.json` (gitignored) |
| `ConsoleLeadSink` | aucun des précédents, sur Vercel — `/api/leads` répond 503 |

Quel que soit le sink, chaque lead est aussi journalisé (`console.info`). En
local, une écriture de secours dans `.data/leads.json` évite toute perte ; sur
Vercel, si aucun sink n'a abouti, l'API répond 503 pour que le visiteur soit
invité à appeler plutôt que de croire sa demande enregistrée.

### Table Supabase attendue

```sql
create table leads (
  id bigint generated always as identity primary key,
  created_at timestamptz not null default now(),
  source text, form_variant text,
  nom text, prenom text, email text, telephone text,
  code_postal text, ville text,
  structure_type text, project_type text, product_type text,
  power_kw numeric, building_area text, message text,
  operation_code text, variant_key text, zone text, estimated_cumac numeric,
  page_url text, landing_page text, referrer text,
  utm_source text, utm_medium text, utm_campaign text,
  utm_content text, utm_term text,
  user_agent text, ip text
);
```

> Adaptez les politiques RLS à votre besoin (insertion via clé anon, ou
> passez à une clé `service_role` côté serveur).

## Variables d'environnement

Voir **`.env.example`**. Toutes optionnelles. Résumé :

| Variable | Rôle |
|---|---|
| `NEXT_PUBLIC_SITE_URL` | URL publique (metadata, sitemap, robots) |
| `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_LEADS_TABLE` | Sink Supabase |
| `RESEND_API_KEY`, `LEAD_NOTIFICATION_EMAIL`, `LEAD_NOTIFICATION_FROM` | Sink Resend |
| `NEXT_PUBLIC_GTM_ID` | Google Tag Manager |
| `NEXT_PUBLIC_META_PIXEL_ID` | Meta Pixel (`Lead` sur `/merci`) |
| `NEXT_PUBLIC_GADS_CONVERSION_ID`, `NEXT_PUBLIC_GADS_CONVERSION_LABEL` | Conversion Google Ads sur `/merci` |

## Tracking & SEO

- Emplacements GTM / Meta Pixel / Google Ads dans `components/Analytics.tsx`
  (chargés seulement si l'ID correspondant est défini) et
  `components/ConversionEvents.tsx` (déclenché sur `/merci`).
- `generateMetadata()` par page, JSON-LD `Organization` (layout), `Service`
  (homepage) et `FAQPage` (sections FAQ).
- `app/sitemap.ts` et `app/robots.ts` générés dynamiquement.
- Image Open Graph 1200×630 générée par `app/opengraph-image.tsx` (bloc-marque).
  Pour un visuel fourni : déposer `app/opengraph-image.png` et supprimer le `.tsx`.

## Déploiement Vercel

1. Importer le dépôt dans Vercel (framework détecté : Next.js).
2. Renseigner les variables d'environnement souhaitées (au minimum
   `NEXT_PUBLIC_SITE_URL` ; pour la production, configurer Supabase **ou**
   Resend — le fichier local n'est pas persistant sur Vercel).
3. `Build command` : `next build` (par défaut). `Output` : automatique.
4. Déployer. Aucune configuration spécifique à Vercel n'est requise : le projet
   peut aussi être déployé sur toute plateforme supportant Next.js 14.

## Points à compléter avant mise en ligne (`TODO`)

Recherchez `TODO: placeholder à remplacer par Yohan/Energie+` dans le
code. Principaux éléments :

Identité renseignée : raison sociale **Energie+**, SIRET
901 997 403 00026, RCS Créteil, siège 187 rue de Courcelles 75017 Paris,
téléphone 07 68 96 15 73, email contact@energies-plus.fr, domaine de
production `www.energies-plus.fr`.

Déjà renseigné / rédigé (rien d'inventé) : identité complète, n° TVA
intracommunautaire (calculé depuis le SIREN), hébergeur (Vercel Inc.),
pages Mentions légales et Politique de confidentialité rédigées d'après le
fonctionnement réel du site, image Open Graph générée, mécanique réseaux
sociaux + `sameAs` JSON-LD (s'activent dès qu'une URL est saisie),
section témoignages masquée tant qu'aucun verbatim réel n'est fourni.

Restent à fournir par Energie+ (données qui ne peuvent pas être
déduites — voir `data/site.ts`) :

- **Mentions légales** : forme juridique + capital social (`legal.legalForm`,
  `legal.capital`), directeur de la publication (`legal.publicationDirector`),
  assureur RC pro + n° de police (`legal.insurer`, `legal.insurancePolicy`),
  confirmation du n° de TVA.
- **RGPD** : durée de conservation si ≠ 3 ans, liste finale des sous-traitants
  selon l'outil de leads branché (Resend / Supabase / CRM), décision cookies.
- Horaires d'ouverture réels (`contact.hours` — valeur par défaut posée).
- Chiffres clés homepage (`stats`) — laissés `null`, masqués tant que vides.
- Réseaux sociaux (`socials.linkedin` / `facebook` / `youtube`).
- Témoignages réels (`testimonials`) + note d'avis vérifiable (`rating`).
- Logos clients autorisés → `public/logos/` + `NAMED_CLIENTS[].logo`
  (`data/references.ts`).
- Photos de chantier réelles (remplacent les placeholders Unsplash).
- Logo Energie+ : intégré en PNG détouré (`public/logo.png`, `public/logo-white.png`). Un SVG vectoriel officiel, s'il existe, est à substituer dans `components/Logo.tsx`.
- Photos de chantier réelles : les visuels Unsplash (hero, catalogue, segments) sont des placeholders.
- Agenda : `site.booking` dans `data/site.ts` (lien Google Agenda + version intégrée).
- Confirmation de la liste des fiches CEE du catalogue (`data/operations.ts`).
- Variables Vercel : `NEXT_PUBLIC_SITE_URL=https://energies-plus.fr`,
  Resend **ou** Supabase pour la collecte des leads, et le cas échéant
  `NEXT_PUBLIC_GTM_ID` / `NEXT_PUBLIC_META_PIXEL_ID` /
  `NEXT_PUBLIC_GADS_CONVERSION_ID` + `NEXT_PUBLIC_GADS_CONVERSION_LABEL`.
