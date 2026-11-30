# Optimisation de l'inférence des agents LLM par la gestion du cache KV des schémas d'outils

*Leçon du 2026-11-30*

## Le concept

Lorsque les agents LLM manipulent un grand nombre d'outils (fonctions, APIs, requêtes SQL), l'ensemble des schémas descriptifs de ces outils doit être injecté dans le contexte ou géré au niveau du cache KV (Key-Value Cache). Des recherches récentes montrent que les outils non invoqués encombrent de 77% à 86% du cache des schémas. La technique de l'éviction de cache KV consciente de la pertinence des outils (« Tool-Relevance-Aware Cache Eviction ») permet d'analyser les appels réels par rapport aux schémas exposés pour purger dynamiquement le cache des éléments inutiles.

## Pourquoi c'est important

En tant qu'ingénieure IA, vous savez que la latence et le coût de l'inférence augmentent avec la taille du contexte. Dans les pipelines RAG complexes, les architectures d'agents multi-outils et les intégrations MCP, le volume des schémas textuels envoyés sature la mémoire du cache KV. Réduire cette empreinte mémoire améliore directement le débit d'exécution, diminue la latence globale et optimise les coûts d'utilisation des LLM tout en préservant la précision des appels d'outils.

## Comment l'appliquer

Pour appliquer ce concept dans vos pipelines d'agents :
1. **Auditez vos définitions d'outils** : Analysez le pourcentage de schémas d'outils réellement invoqués par rapport à ceux exposés à chaque tour de dialogue.
2. **Filtrez dynamiquement le contexte** : Avant d'appeler le LLM, utilisez un classifieur léger ou une heuristique sémantique pour ne retenir que les schémas pertinents pour la requête en cours.
3. **Adaptez la gestion du cache KV** : Intégrez une logique d'éviction basée sur l'analyse des appels réels versus les schémas exposés pour libérer l'espace mémoire inutile.

## Exercice pratique (30 min max)

1. Prenez l'un de vos agents actuels qui expose plus de 10 outils différents.
2. Enregistrez les traces des 20 dernières exécutions pour identifier les outils qui ne sont jamais ou très rarement appelés ensemble.
3. Concevez une fonction de filtrage simple en amont de votre prompt qui retire dynamiquement les schémas des outils non pertinents pour le tour utilisateur en cours, et mesurez l'impact sur la taille du payload envoyé.

## Questions d'auto-évaluation

**1. Quel pourcentage du cache des schémas est généralement encombré par des outils non invoqués selon les études récentes ?**
*Réponse :* Entre 77% et 86%.

**2. Quel est le principal avantage de l'éviction de cache KV consciente de la pertinence des outils ?**
*Réponse :* Elle réduit l'empreinte mémoire du cache KV pour les schémas d'outils, ce qui optimise l'inférence des agents et diminue la latence.

**3. Sur quelle base cette méthode d'éviction prend-elle ses décisions ?**
*Réponse :* Elle se base sur une analyse comparative des appels réels versus les schémas exposés.

## Pour aller plus loin

Pour approfondir ce sujet, consultez la ressource suivante issue de notre veille :
- [Tool-Relevance-Aware Cache Eviction with Conformal Guarantees for Agentic Inference](https://arxiv.org/abs/2611.34954)
