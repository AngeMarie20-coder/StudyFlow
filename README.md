# StudyFlow

Première version locale de StudyFlow.

## Utilisation
1. Décompresse le dossier.
2. Ouvre `index.html` dans Chrome ou un autre navigateur.
3. Sur téléphone, tu peux utiliser le menu du navigateur « Ajouter à l'écran d'accueil » si disponible.

## Fonctionnalités
- Planification des tâches du lendemain.
- Suivi : à faire, terminé, partiellement terminé, non terminé.
- Statistiques de la journée.
- Bilan écrit et historique.
- Sauvegarde locale via `localStorage`.

## Limite actuelle
Cette version sauvegarde les données dans le navigateur de l'appareil. Elle ne synchronise pas encore le téléphone et le PC. La prochaine étape est l'intégration de Supabase (authentification, base de données et règles de sécurité RLS). Ne place jamais une clé `service_role` dans le code du site.
