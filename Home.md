# Café Concept

Dépôt de la vitrine Café Concept. Le site rassemble la carte, le service traiteur et le contact dans une page Next.js. Les composants de présentation de la page d’accueil organisent les sections et leurs animations.

## Retrouver les fichiers

- [Page d’accueil](https://github.com/zakariagharzouli/cafeconcepte/blob/main/src/app/page.tsx). Assemblage du menu, de la partie traiteur, des avis et du contact.
- [Application Next.js](https://github.com/zakariagharzouli/cafeconcepte/tree/main/src/app). Pages et routes applicatives.
- [Fichiers publics](https://github.com/zakariagharzouli/cafeconcepte/tree/main/public) · [Modèles Prisma](https://github.com/zakariagharzouli/cafeconcepte/tree/main/prisma) · [Manifeste](https://github.com/zakariagharzouli/cafeconcepte/blob/main/package.json).

## Développer en local

Depuis un clone, utiliser Bun et un shell capable d’exécuter les scripts déclarés dans le manifeste. L’installation puis le démarrage du serveur utilisent les commandes suivantes.

~~~sh
bun install --frozen-lockfile
bun run dev
~~~

La commande de développement lance Next.js sur le port 3000. Pour vérifier le formulaire de contact, préparer une base de développement et la configuration adaptée à l’environnement avant de soumettre un message d’essai. Tester aussi la navigation et la lecture de la carte sur mobile.

[Adresse de prévisualisation renseignée dans le dépôt](https://cafeconcepte.vercel.app) · [Dépôt](https://github.com/zakariagharzouli/cafeconcepte)
