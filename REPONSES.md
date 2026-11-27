# TP8 – Stratégies GitHub Actions

**Q1.** 6 jobs, soit 2 systèmes x 3 versions de Python : ubuntu-latest avec 3.11, 3.12 et 3.13, et windows-latest avec 3.11, 3.12 et 3.13.

**Q2.** 6 jobs au total. La matrice de base en donne 6, exclude en retire 1 (windows-latest avec 3.11), ce qui fait 5, puis include en ajoute 1 (ubuntu-latest avec 3.14, experimental: true), car 3.14 ne correspond à aucune combinaison de départ.

**Q3.** Exclure la combinaison 3.14 n'aurait aucun effet : le job 3.14 serait quand même créé. exclude est évalué avant include, donc au moment de l'exclusion la combinaison 3.14 n'existe pas encore et il n'y a rien à retirer. GitHub ne signale aucune erreur.

**Q4.** Avec fail-fast: true, le job windows-latest Python 3.12 a échoué (test_break) et le job windows-latest Python 3.13, encore en cours, a été annulé : 4 jobs réussis (Ubuntu), 1 échoué et 1 annulé. Avec fail-fast: false, les deux jobs Windows ont échoué et aucun job n'a été annulé : 4 jobs réussis, 2 échoués, 0 annulé. Avec true, on gagne du temps et des minutes de CI mais on ne connaît pas l'état de toutes les combinaisons ; avec false, on obtient la liste complète des combinaisons qui échouent. On choisit true pour un retour rapide sur une pull request ou quand tout échec bloque de toute façon la fusion, et false pour un diagnostic complet de compatibilité (release, test nocturne).

**Q5.** (1) Maîtriser les coûts et les quotas : limiter le nombre de runners utilisés en même temps, surtout les runners Windows (plus chers) et les limites de jobs simultanés du compte ou de l'organisation. (2) Protéger les ressources partagées (base de données de test, API externe limitée, environnement de recette) contre la saturation, et éviter de bloquer les pipelines des autres équipes. Observation : avec max-parallel: 2, jamais plus de 2 jobs ne tournaient en même temps ; par exemple, ubuntu 3.11 et 3.12 ont démarré ensemble, et ubuntu 3.13 n'a démarré qu'après la fin de ubuntu 3.11.
