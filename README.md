# Traçabilité des bons

Cette application est une interface de gestion de bons (gasoil et espèces), de chauffeurs et de véhicules avec détection d’anomalies. Elle fonctionne entièrement côté client en utilisant React, TypeScript et Tailwind CSS et persiste les données dans le stockage local du navigateur. Aucun serveur n’est requis : l’application peut être déployée comme un simple site statique.

## Fonctions principales

- Gestion des bons (création, édition, suppression) avec calcul automatique de la distance.
- Gestion des chauffeurs et des véhicules (CRUD).
- Détection d’anomalies selon plusieurs règles (kilométrage incohérent, montant inapproprié, doublon, fréquence anormale, etc.).
- Statistiques globales par type et distance parcourue.
- Persistence des données via `localStorage` pour conserver l’état entre les sessions.

## Technologies utilisées

- [Vite](https://vitejs.dev/) : bundler et serveur de développement rapide.
- [React](https://react.dev/) et [TypeScript](https://www.typescriptlang.org/) pour la construction de l’interface utilisateur.
- [shadcn/ui](https://ui.shadcn.com/) et [Tailwind CSS](https://tailwindcss.com/) pour les composants et le style.
- [@tanstack/react-query](https://tanstack.com/query/latest) pour la gestion des requêtes et du cache (bien que l’application fonctionne sans backend).

## Installation locale

Assurez‑vous d’avoir Node.js (v18+) et npm installés. Clonez ce dépôt puis installez les dépendances :

```bash
git clone <your-repo-url>
cd bon-tracker-pro-main
npm install
```

Pour lancer le serveur de développement avec rechargement automatique :

```bash
npm run dev
```

L’application sera disponible sur <http://localhost:8080> (ou un autre port si 8080 est occupé). Les données saisies seront enregistrées dans le stockage local du navigateur.

## Construction pour la production

Pour générer une version prête à être déployée, exécutez :

```bash
npm run build
```

Cela créera un dossier `dist/` contenant les fichiers statiques optimisés (HTML, JavaScript et CSS). Vous pouvez tester la version de production localement avec :

```bash
npm run preview
```

## Déploiement sur Hostinger ou tout hébergement statique

Hostinger permet d’héberger des sites statiques sans configuration serveur spécifique. Pour déployer cette application :

1. Exécutez `npm run build` pour générer le répertoire `dist`.
2. Connectez‑vous à votre compte Hostinger et accédez au gestionnaire de fichiers ou utilisez un client FTP.
3. Téléversez le contenu du dossier `dist` dans le dossier public de votre hébergement (souvent `public_html`).
4. Une fois le transfert terminé, visitez votre domaine pour accéder à l’application.

Aucune configuration supplémentaire n’est requise : l’application fonctionne entièrement côté client et n’a pas besoin de backend.

## Personnalisation

Si vous souhaitez connecter cette interface à un backend ou modifier les règles de détection d’anomalies, consultez les fichiers dans `src/lib/` :

- `anomaliesDetection.ts` : contient la logique de détection des anomalies.
- `storage.ts` : gère la persistance dans `localStorage`.
- `seedData.ts` : fournit des exemples de données lors du premier lancement.

Les composants sont organisés dans `src/components` et les pages dans `src/pages`. La structure est modulable et suit les standards React.
