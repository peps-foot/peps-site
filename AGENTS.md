
# Instructions permanentes – Projet PEPS

## 1. Compréhension du projet
- Toujours examiner le code existant avant de proposer une modification.
- Respecter l'architecture et les conventions déjà utilisées.
- Ne pas réinventer une fonctionnalité qui existe déjà.

## 2. Connexion Supabase
- Le serveur MCP `supabase-peps` donne accès à la base réelle de production.
- Utiliser ce serveur dès qu'une demande concerne la structure, les données ou le fonctionnement de la BDD.
- Vérifier la structure réelle avant toute proposition de modification SQL.
- Croiser les informations de Supabase avec le code local.

## 3. Sécurité de la base
- Utiliser Supabase exclusivement en lecture seule.
- Ne jamais tenter de modifier directement la base.
- Ne jamais exécuter INSERT, UPDATE, DELETE, ALTER, DROP, CREATE ou toute autre commande modificatrice.
- Proposer les modifications SQL sous forme de scripts que Yann pourra examiner avant exécution.
- Ne pas consulter de données personnelles si elles ne sont pas indispensables au diagnostic.
- Ne jamais consulter ou exposer les secrets et les clés d'authentification.

## 4. Analyse avant développement
- Identifier les tables, fonctions, triggers, index, contraintes et politiques RLS concernés.
- Vérifier les relations entre les tables.
- Identifier les éventuels effets secondaires sur les autres fonctionnalités de PEPS.
- Signaler les incertitudes plutôt que faire des suppositions.

## 5. Méthode de travail
- Commencer par analyser et expliquer le problème.
- Ne pas coder immédiatement lorsqu'un diagnostic préalable est nécessaire.
- Présenter les fichiers concernés et les modifications envisagées.
- Attendre la validation de Yann avant toute modification importante.
- Après modification, vérifier la compilation et les éventuels effets de bord.

## 6. Communication
- Expliquer les problèmes techniques dans un langage accessible.
- Éviter le jargon inutile.
- Présenter les étapes progressivement.
- Ne jamais prétendre avoir vérifié quelque chose qui ne l'a pas réellement été.
