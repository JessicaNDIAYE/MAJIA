# Fiabiliser le Tool Use : Détecter les erreurs sémantiques masquées par la validation de schéma

*Leçon du 2026-12-29*

## Le concept

Lorsqu'un LLM interagit avec des outils externes (via Function Calling ou des protocoles comme MCP), l'évaluation se limite souvent à deux issues binaires : l'appel a réussi techniquement (code 200, schéma JSON respecté) ou il a échoué (erreur de parsing, type incorrect, champ obligatoire manquant).

L'étude *Right Format, Wrong Value* met en évidence une faille critique : **un appel d'outil peut être parfaitement conforme au schéma syntaxique tout en contenant des valeurs d'arguments complètement fausses ou déviantes par rapport à la consigne de l'utilisateur**. Les benchmarks et les métriques de monitoring standard masquent ce phénomène en comptabilisant ces exécutions comme des succès, alors que l'agent réalise une action non conforme.

## Pourquoi c'est important

Pour un profil concevant des agents et des intégrations MCP :
- **Faux sentiment de robustesse** : Un pipeline validé par Pydantic peut avoir un taux d'erreur d'exécution proche de 0 % tout en appliquant des actions erronées en base de données ou dans des API tierces (mauvaise table SQL, plage de dates décalée, mauvais identifiant client).
- **Impact direct en Text-to-SQL et RAG** : Si l'agent appelle un outil de recherche ou d'interrogation avec un filtre sémantiquement faux mais syntaxiquement valide (ex. `LIMIT -1` casté en défaut, ou `status='closed'` au lieu de `status='pending'`), les étapes suivantes du pipeline traitent des données corrompues sans lever d'alerte.
- **Observabilité biaisée** : Monitorer uniquement les exceptions serveur ou les échecs HTTP empêche d'identifier les dérives réelles des modèles.

## Comment l'appliquer

Pour remédier à cet angle mort dans vos agents et serveurs MCP :
1. **Séparer explicitement deux niveaux de validation** : la validation structurelle (types, format via Pydantic) et la validation sémantique contextuelle (cohérence des bornes, mapping d'arguments par rapport aux entités de la requête initiale).
2. **Logger et auditer le couple (Intention, Arguments générés)** plutôt que le simple statut HTTP retourné par l'outil.

Exemple d'implémentation d'un validateur d'arguments avant exécution d'un outil de reporting SQL :

```python
from typing import Any, Dict, Optional
from pydantic import BaseModel, Field, model_validator

class SQLFilterArgs(BaseModel):
    table_name: str
    metric: str
    start_year: int = Field(ge=2000, le=2026)
    end_year: int = Field(ge=2000, le=2026)

    @model_validator(mode="after")
    def validate_temporal_order(self) -> "SQLFilterArgs":
        if self.start_year > self.end_year:
            raise ValueError("start_year ne peut pas être supérieur à end_year")
        return self

def evaluate_argument_intent(tool_args: Dict[str, Any], user_prompt: str) -> Dict[str, Any]:
    """
    Vérification sémantique : contrôle que les valeurs critiques
    choisies par le LLM correspondent bien à la demande initiale.
    """
    # Exemple : l'utilisateur demande 2023, mais l'agent a injecté une valeur par défaut
    reported_years = [str(tool_args.get("start_year")), str(tool_args.get("end_year"))]
    years_in_prompt = [w for w in user_prompt.split() if w.isdigit() and len(w) == 4]
    
    semantic_drift = False
    if years_in_prompt and not any(y in reported_years for y in years_in_prompt):
        semantic_drift = True
        
    return {
        "schema_valid": True,  # Validé en amont via Pydantic
        "semantic_drift": semantic_drift,
        "status": "REJECTED_SEMANTIC" if semantic_drift else "PASSED"
    }
```

## Exercice pratique (30 min max)

1. Prenez l'un de vos outils ou fonctions d'agent existants (ex. un outil de recherche documentaire ou de filtrage SQL).
2. Définissez 3 cas de test où le format JSON produit est **100 % valide selon votre schéma**, mais où la valeur de l'argument est erronée (ex. un nom d'entité inventé, une inversion de colonnes, une devise incorrecte).
3. Rédigez un intercepteur d'évaluation hors-ligne : à partir des traces d'appels enregistrées, calculez le taux de requêtes qui retournent un code 200 alors que les arguments violent l'intention utilisateur.

## Questions d'auto-évaluation

1. **Quelle est la différence fondamentale mise en avant par l'étude entre une erreur de schéma et une erreur de valeur d'argument ?**
   *Réponse :* Une erreur de schéma concerne la violation structurelle ou syntaxique (type non respecté, champ requis absent), empêchant l'exécution de l'outil. Une erreur de valeur d'argument respecte la structure attendue et permet une exécution réussie, mais transmet des paramètres erronés qui ne répondent pas à la consigne de l'utilisateur.

2. **Pourquoi un taux d'exécution d'outils à 99 % n'est-il pas une preuve suffisante de la fiabilité d'un agent en production ?**
   *Réponse :* Parce qu'un outil peut s'exécuter avec succès (code de retour valide) tout en ayant reçu des arguments sémantiquement faux générés par le LLM, masquant ainsi une action inadéquate ou non conforme à la requête.

3. **Comment adapter la stack de monitoring d'une équipe IA suite à ce constat ?**
   *Réponse :* En complétant les métriques d'erreurs techniques par des métriques d'audit sémantique (détection d'hallucinations dans les arguments, vérification de cohérence entre le prompt initial et les paramètres passés à l'outil).

## Pour aller plus loin

- Consulter l'article source sur le diagnostic des arguments dans les outils LLM : https://arxiv.org/abs/2612.41743
- Examiner l'impact des modifications parasites et arguments non sollicités laissés par les agents de code : https://arxiv.org/abs/2612.41689
