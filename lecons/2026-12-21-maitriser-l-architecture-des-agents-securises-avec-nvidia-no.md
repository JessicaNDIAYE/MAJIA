# Maîtriser l'architecture des agents sécurisés avec NVIDIA NOCA

*Leçon du 2026-12-21*

## Le concept
Le framework NVIDIA-Labs Open Computer Agent (NOCA) introduit une architecture de rupture pour les agents autonomes interagissant avec des interfaces graphiques, des navigateurs ou des shells. Sa spécificité majeure réside dans le découplage strict entre la proposition d'action (générée par le LLM) et l'exécution réelle de cette action via des contrôles de sécurité externes.

## Pourquoi c'est important
En tant qu'ingénieure construisant des agents LLM et des pipelines RAG, la sécurité à l'exécution est critique. Laisser un modèle LLM exécuter directement des commandes shell ou manipuler un navigateur présente des risques majeurs de failles de type injection de prompt indirecte. NOCA résout ce problème en plaçant une barrière de validation imperméable entre la prise de décision de l'agent et l'environnement cible.

## Comment l'appliquer
Pour appliquer ce principe dans vos agents actuels, structurez votre code de boucle d'agent en deux phases distinctes :
1. **Génération (Non-privilégiée)** : Le LLM analyse l'état et retourne une structure JSON décrivant l'action souhaitée (ex: `{"action": "click", "target": "#submit"}`).
2. **Exécution (Privilégiée et Validée)** : Un module de contrôle externe analyse le JSON, vérifie les contraintes de sécurité (whitelist d'actions, paramètres autorisés) et exécute l'action de manière isolée.

```python
# Exemple conceptuel d'isolation des actions
def execute_agent_step(llm_response, safety_guardrails):
    proposed_action = parse_json_action(llm_response)
    
    # Validation externe avant exécution
    if not safety_guardrails.validate(proposed_action):
        raise SecurityError("Action non autorisée par les règles de sécurité.")
        
    return sandbox_environment.run(proposed_action)
```

## Exercice pratique (30 min max)
1. Reprenez un agent existant de votre stack qui interagit avec une API ou un outil.
2. Séparez la logique en créant une fonction de validation intermédiaire (un "guardrail") qui bloque toute commande non listée explicitement dans une whitelist.
3. Testez l'agent avec un prompt malveillant simulant une injection pour vérifier que le filtre bloque l'exécution avant l'appel final.

## Questions d'auto-évaluation
1. **Quel est l'objectif principal du découplage proposé par NOCA ?**
   - *Réponse :* Isoler les propositions d'actions du modèle des contrôles de sécurité externes pour éviter l'exécution non contrôlée de commandes.
2. **Pourquoi est-il risqué de laisser un LLM exécuter directement des actions sur un shell ?**
   - *Réponse :* En raison des risques d'injections de prompts indirectes capables de détourner le comportement du modèle vers des actions destructrices.
3. **Comment se positionne cette architecture par rapport aux API traditionnelles ?**
   - *Réponse :* Elle cible spécifiquement les flux de travail complexes et non structurés qui ne sont pas couverts nativement par les API applicatives traditionnelles.

## Pour aller plus loin
- [NVIDIA-Labs Open Computer Agent (NOCA): Secure, Scalable Computer Use](https://arxiv.org/abs/2612.29645)
