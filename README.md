# TP 28 — Lire l’analyse d’un projet Maven dans SonarQube

[Énoncé du TP sur MLIAEdu](https://mliaedu.toubkalit.com/student/courses/7/labs/272)

## Préparer une analyse locale

Le serveur SonarQube Community LTS de référence est lancé avec Podman sur `localhost:9000`. Les données, journaux et extensions sont conservés dans trois volumes.

![Page de connexion du serveur local](captures/01-connexion.png)

Créer le projet en mode manuel et renseigner `Student_class` comme nom et clé. L’analyse porte sur le code Spring Boot et Swagger du TP 6, fourni dans [Student_class](Student_class/). Pour lancer l’application, configurer `DB_USER` et `DB_PASSWORD` pour la base MariaDB `studentdb`.

![Sélection du mode de création manuelle](captures/02-creation-manuelle.png)

![Paramètres du projet Student_class](captures/03-student-class.png)

Choisir **Locally** pour suivre l’assistant d’analyse depuis le poste. Le jeton du scanner est limité au projet. Sa durée de validité, dans l’exemple documenté, est de 30 jours.

![Assistant d’analyse sur le poste local](captures/04-analyse-locale.png)

![Formulaire du jeton de projet](captures/05-jeton-projet.png)

La sortie Maven montre cinq tests réussis. SonarQube accepte ensuite le rapport transmis par le scanner.

![Tests et résultat de l’envoi du rapport Maven](captures/06-analyse-maven.png)

## Interpréter le Quality Gate et les problèmes

Le Quality Gate est validé. Le rapport affiche zéro bug, zéro vulnérabilité et 0 % de couverture mesurée. Le scanner n’a pas reçu de rapport de couverture.

![Quality Gate validé sur Student_class](captures/07-quality-gate.png)

Les trois éléments à examiner concernent la maintenabilité. Deux portent sur les types génériques et le dernier sur un constructeur vide.

![Problèmes de maintenabilité relevés par l’analyse](captures/08-issues.png)

La page des points sensibles n’affiche aucune revue en attente.

![Résultat de la revue des points sensibles](captures/09-security-hotspots.png)
