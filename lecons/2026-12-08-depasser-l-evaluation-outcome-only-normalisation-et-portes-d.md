# Dépasser l'évaluation outcome-only : normalisation et portes de qualité pour agents (TraceGate)

*Leçon du 2026-12-08*

## Le concept

En tant qu'ingénieure IA, évaluer un agent LLM se résume souvent à vérifier si la réponse finale correspond à l'attendu (évaluation *outcome-only*). L'article *TraceGate: Cross-Runtime Trace Normalization and Layered Quality Gates for Local Agents* démontre que cette approche est dangereuse : elle dissimule des pannes d'outils et des chemins d'exécution incomplets, laissant passer des réponses plausibles générées malgré un échec silencieux.

TraceGate propose un protocole local-first structuré en 3 niveaux :
1. Un **bridge** qui normalise les événements natifs et les workspaces hétérogènes.
2. Un **stockage append-only local** pour centraliser les traces.
3. Des **vérifications stratifiées** allant du statut plat jusqu'au graphe de trace typé.

## Pourquoi c'est important

Dans les pipelines RAG complexes, les intégrations MCP et les architectures d'agents multi-étapes, un agent peut réussir sa tâche par chance ou halluciner une réponse correcte tout en ayant échoué à exécuter correctement un outil critique (appel SQL raté, parsing HTML erroné). Sans observabilité fine du chemin d'exécution, le monitoring traditionnel (comme Langfuse) ne suffit pas si les traces entrantes sont disparates ou évaluées uniquement sur le résultat final. Instaurer des portes de qualité stratifiées permet d'intercepter les erreurs avant qu'elles n'impactent la production.

## Comment l'appliquer

Pour appliquer cette logique à votre équipe :
1. **Uniformisez l'ingestion des traces** : Normalisez les outputs de vos runtimes d'agents dans un format de graphe de trace typé (inspiré de Langfuse v4.95.0 et de son filtrage vers l'observation racine).
2. **Ajoutez des assertions intermédiaires (red-line gates)** : Inspiré du benchmark *Finance Last Exam*, intégrez des conditions d'échec strictes à chaque étape critique de l'agent, et non à la toute fin.

Exemple conceptuel d'une porte de qualité sur un appel d'outil :

```python
def quality_gate_step(trace_node):
    # Vérifie si l'outil sous-jacent a retourné une erreur silencieuse
    if trace_node.tool_called and not trace_node.tool_success:
        raise QualityGateError("Échec silencieux d'outil détecté malgré une réponse plausible.")
    return True
```

## Exercice pratique (30 min max)

1. **Cartographie** : Prenez l'un de vos pipelines d'agents actuels et identifiez tous les points où l'agent appelle un outil externe (scraping web, parsing HTML, requête SQL).
2. **Audit** : Analysez 5 traces historiques où l'agent a "réussi". L'outil a-t-il réellement renvoyé les données escomptées, ou l'agent a-t-il simplement contourné l'échec par une hallucination cohérente ?
3. **Spécification** : Rédigez une règle de validation intermédiaire (une porte de qualité) qui bloque l'exécution si l'outil échoue, indépendamment de la volonté du LLM de continuer.

## Questions d'auto-évaluation

1. **Pourquoi une évaluation purement 'outcome-only' est-elle trompeuse pour les agents complexes ?**
   - *Réponse* : Elle masque les pannes d'outils et les chemins d'exécution incomplets, validant des réponses finales qui peuvent être le fruit d'hallucinations malgré un échec technique sous-jacent.
2. **Quel est l'intérêt d'une architecture à 3 niveaux comme TraceGate pour les agents locaux ?**
   - *Réponse* : Elle permet de normaliser des logs hétérogènes (bridge), de garantir l'intégrité des données (stockage append-only) et d'appliquer des vérifications granulaires du statut plat jusqu'au graphe de trace.
3. **Comment le problème des logs disparates est-il résolu initialement ?**
   - *Réponse* : Grâce à un composant de normalisation (bridge) qui unifie les événements natifs et les workspaces de différents runtimes d'agents.

## Pour aller plus loin

- [TraceGate: Cross-Runtime Trace Normalization and Layered Quality Gates for Local Agents](https://arxiv.org/abs/2612.08011)
- [Langfuse v4.95.0 Release Notes](https://github.com/langfuse/langfuse/releases/tag/v4.95.0)
- [Finance Last Exam: Can Frontier Agents Survive Senior Review on Practitioner-Built Financial Work?](https://huggingface.co/papers/2612.10511)
