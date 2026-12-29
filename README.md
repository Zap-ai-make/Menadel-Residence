# Minadel Résidence

Site immobilier bilingue (français et anglais) : vente, location et gestion de biens.

## Contenu du site

- **Catalogue** et fiche détaillée de chaque bien
- **Location** courte et longue durée
- **Mise en vente**, expertise et gestion locative
- **Acheter depuis l'étranger** ou avec un représentant
- **Démarches administratives**
- **Partenariats** et contact

## Technologies

Next.js 16, React 19, TypeScript, next-intl, Leaflet (cartes), shadcn/ui, Tailwind CSS

## Installation

```bash
npm install
npm run dev
```

Le site s'ouvre sur http://localhost:3000.

Variables d'environnement lues par le code (à définir dans `.env.local`) :

- `ANTHROPIC_API_KEY`
- `NEXT_PUBLIC_SITE_URL`
- `NEXT_PUBLIC_WHATSAPP_NUMBER`

## Commandes utiles

| Commande | Rôle |
|---|---|
| `npm run build` | Compiler pour la production |
| `npm run lint` | Vérifier le code |

## Structure

- `src/app/[locale]` : pages, une version par langue
- `src/messages` : textes en français et en anglais
- `src/components` : composants d'interface
- `src/lib` : configuration, types et accès aux données
