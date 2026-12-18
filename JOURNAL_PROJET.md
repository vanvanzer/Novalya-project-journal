# Journal de passation — NOVALYA STUDIO

Dernière mise à jour : 18 décembre 2026

Ce dépôt contient uniquement le journal public de coordination. Le code source du site reste dans un dépôt privé séparé.

## Règles obligatoires pour tous les assistants

1. Lire ce journal avant toute intervention.
2. Ne jamais rendre public le dépôt contenant le code source du site.
3. Ne jamais publier de mot de passe, clé API secrète, token, identifiant sensible, URL privée de service ou donnée personnelle.
4. Travailler dans une branche dédiée et proposer une Pull Request pour les changements de code.
5. Ne jamais fusionner, déployer, modifier les paramètres de sécurité ou toucher aux secrets sans accord explicite de l'utilisateur.
6. Après chaque intervention, mettre à jour ce même fichier avec la date, les fichiers/actions concernés, le résultat et les étapes restantes.
7. Avant de modifier quoi que ce soit, vérifier les derniers commits et ce journal pour éviter les doublons ou d'écraser le travail d'un autre assistant.
8. Le journal est un outil de passation : il ne synchronise pas automatiquement les assistants et ne donne pas accès au dépôt privé.

## Objectif du projet

NOVALYA STUDIO est une boutique en ligne. L'utilisateur souhaite une interface simple à administrer, un espace client et des fonctions de gestion du contenu. Il utilise principalement un iPhone ou un iPad et préfère des manipulations guidées, étape par étape. Éviter de lui demander d'écrire ou de modifier du code manuellement.

## État connu au 18 décembre 2026

- Le site possède une boutique et un espace d'administration.
- Une intégration d'authentification client avec Supabase a été ajoutée au site et déployée.
- Les fonctions prévues dans l'espace client sont : création de compte, connexion, demande de réinitialisation du mot de passe par e-mail, changement du mot de passe et déconnexion.
- Le parcours complet n'a pas encore été validé avec un vrai compte et un e-mail reçu.
- L'utilisateur a signalé l'erreur « Invalid API key » lors de la création de compte.
- Le code client a été vérifié : il contient une URL de projet et une clé publishable fournies auparavant par l'utilisateur. Cela ne prouve pas que la clé est toujours valide ou correspond encore au projet Supabase.
- Aucun changement de code ni nouveau déploiement n'a été effectué pour résoudre cette erreur à ce stade.
- Étape de diagnostic prévue : demander une capture de la page des clés API Supabase qui montre uniquement la clé publique « sb_publishable_ » et le projet associé. L'utilisateur doit masquer toute clé secrète, service_role, mot de passe ou autre secret. Comparer les informations avant toute modification.
- Le dépôt de code reste privé. Ce dépôt public ne contient pas le code du site.

## À faire ensuite

1. Diagnostiquer l'erreur « Invalid API key » en comparant la clé publique actuellement affichée dans le bon projet Supabase avec celle utilisée par le site.
2. Si une correction est nécessaire, expliquer précisément le changement proposé et obtenir l'accord de l'utilisateur avant de modifier le code ou de déployer.
3. Tester le parcours complet avec l'utilisateur : inscription, éventuelle confirmation par e-mail, connexion, mot de passe oublié, puis changement de mot de passe.
4. Si les e-mails n'arrivent pas, vérifier les paramètres de confirmation et les journaux d'authentification Supabase avant d'envisager un service SMTP personnalisé.
5. Continuer à enrichir ce journal après chaque intervention, sans y ajouter de secrets.

## Historique de coordination

- 18 décembre 2026 : dépôt public de journal créé pour permettre aux assistants autorisés de consulter les consignes et l'état du projet sans exposer le code source.
- 18 décembre 2026 : l'intégration de l'espace client Supabase a été déployée. Le test réel du parcours et le diagnostic de l'erreur « Invalid API key » restent à faire.
