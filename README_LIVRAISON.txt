Atelier DevSecOps – Machnaoui Abdellatif

Le dossier devsecops-java contient le projet corrigé (branche fix/admin-access).
Le fichier devsecops-java.bundle contient l'historique local du laboratoire.
Pour inspecter l'historique : git clone -b fix/admin-access devsecops-java.bundle devsecops-historique
Les captures PNG sont de véritables captures du terminal local ; les fichiers TXT sont les journaux correspondants.
Aucun dépôt GitHub distant n'a été créé, et les tests Maven, scans Trivy et CodeQL n'ont pas pu être exécutés dans cet environnement.
Sur une machine avec Java 21, Maven 3.9+ et accès réseau, exécuter mvn -B clean verify depuis le projet corrigé.
Suivre le support de cours pour les vérifications restantes sur GitHub Actions et les Security Gates.
Ne pas déployer les états vulnérables du laboratoire. Ne jamais fusionner la branche de régression.
