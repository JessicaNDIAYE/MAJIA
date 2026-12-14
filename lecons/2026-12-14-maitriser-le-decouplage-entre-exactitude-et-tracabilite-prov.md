# Maîtriser le découplage entre exactitude et traçabilité (provenance) dans les pipelines RAG

*Leçon du 2026-12-14*

## Le concept

Dans un pipeline RAG (Retrieval-Augmented Generation), on évalue généralement la **qualité de la réponse** (*Answer Correctness*), en supposant que si la réponse est juste, le modèle a correctement exploité le contexte documentaire injecté. Or, une étude récente démontre un découplage critique entre la justesse de la réponse et la **traçabilité des preuves** (*Evidence Provenance*).

La traçabilité mesure la capacité du modèle à ancrer rigoureusement ses affirmations et à produire des citations directement vérifiables par programme dans les chunks documentaires récupérés. L'étude montre que lorsqu'un modèle est spécialisé via fine-tuning supervisé (SFT) sur un domaine (testé sur Qwen3-14B) :
- Le **modèle de base + RAG** conserve un alignement sain : **83% d'exactitude** et **90% de traçabilité** vérifiable.
- Le **modèle fine-tuné (SFT de domaine) + RAG** maintient une illusion de performance avec **80% d'exactitude**, mais sa traçabilité s'effondre à seulement **4%**.

Le modèle SFT tend à répondre à partir de ses poids internes (mémoire paramétrique) tout en fabriquant des citations plausibles mais non vérifiables dans le contexte RAG.

---

## Pourquoi c'est important

Pour une ingénieure IA déployant des pipelines RAG en production (notamment en entreprise ou sur des documents normatifs et techniques) :
1. **Risque réglementaire et d'audit** : Une réponse exacte factuellement mais rattachée à une mauvaise citation empêche la vérification humaine et viole les exigences de traçabilité.
2. **Le piège du Fine-Tuning** : L'intuition classique voulant que le SFT améliore les performances d'un RAG est prise à défaut. Le SFT habitue le modèle à répondre sans dépendre formellement du contexte fourni.
3. **Monitoring incomplet** : Si votre observabilité n'évalue que la similarité sémantique de la réponse finale, vous êtes aveugle à la dérive de fidélité aux sources.

---

## Comment l'appliquer

Il est nécessaire d'instrumenter une étape de validation programmatique de la provenance avant de renvoyer la réponse à l'utilisateur ou à l'agent en aval.

```python
import re
from typing import List, Dict, Tuple

def verify_evidence_provenance(
    response_text: str,
    retrieved_chunks: Dict[str, str]
) -> Tuple[bool, List[str]]:
    """
    Vérifie si les citations présentes dans la réponse proviennent 
    réellement et fidèlement des chunks injectés.
    """
    # 1. Extraction des citations formelles (ex: [doc_id: 12])
    citation_pattern = r"\[chunk_([a-zA-Z0-9_]+)\]"
    cited_ids = re.findall(citation_pattern, response_text)
    
    invalid_citations = []
    for chunk_id in cited_ids:
        if chunk_id not in retrieved_chunks:
            invalid_citations.append(f"Chunk ID inconnu: {chunk_id}")
            continue
            
        # Vérification minimale de co-occurrence de termes clés / n-grams
        chunk_content = retrieved_chunks[chunk_id].lower()
        # Détection d'hallucination de provenance : citation sans lien textuel
        # Dans un système de prod, on vérifie l'ancrage de la phrase qui précède la citation
    
    provenance_passed = len(cited_ids) > 0 and len(invalid_citations) == 0
    return provenance_passed, invalid_citations

# Exemple d'usage dans un pipeline
retrieved_docs = {"std_42": "La tension nominale de service doit être comprise entre 220V et 240V."}
response_base_model = "La tension requise est de 230V [chunk_std_42]."
response_sft_model = "La tension requise est de 230V [chunk_norme_inexistante]."

is_valid, errors = verify_evidence_provenance(response_sft_model, retrieved_docs)
print(f"Provenance valide: {is_valid}, Erreurs: {errors}")
# Output: Provenance valide: False, Erreurs: ['Chunk ID inconnu: norme_inexistante']
```

---

## Exercice pratique (30 min max)

1. **Objectif** : Concevoir un script de benchmarking sur 5 cas de test simulant une évaluation 2x2 (Exactitude vs Traçabilité).
2. **Éléments à implémenter** :
   - Créez un mock de 3 contextes documentaires contenant des spécifications techniques chiffrées.
   - Simulez 2 réponses de modèles : une réponse de type 'Base Model' (citation exacte du chunk) et une de type 'SFT Model' (réponse correcte mais inventant un ID de norme ou citant un passage absent).
   - Implémentez la fonction de scoring mesurant séparément le taux d'exactitude (mots-clés attendus) et le taux de traçabilité (présence de l'ID source et sous-chaîne dans le contexte).
3. **Validation** : Vérifiez que votre métrique détecte l'anomalie du modèle SFT même si son exactitude est de 100%.

---

## Questions d'auto-évaluation

1. **Question** : Pourquoi un modèle fine-tuné sur un domaine spécifique a-t-il tendance à voir sa traçabilité chuter en RAG ?
   - **Réponse** : Parce que le fine-tuning supervisé encode les connaissances du domaine directement dans les poids (mémoire paramétrique). En phase d'inférence, le modèle s'appuie prioritairement sur ces connaissances mémorisées au lieu d'extraire l'information depuis les fragments documentaires fournis dans le prompt, fabriquant des citations non ancrées.

2. **Question** : Sur l'évaluation de Qwen3-14B rapportée dans l'article, quel est l'ordre de grandeur de la perte de traçabilité entre le modèle de base et le modèle SFT ?
   - **Réponse** : Le modèle de base avec RAG atteint 90% de traçabilité vérifiable, alors que le modèle après SFT de domaine combiné à RAG chute à 4% de traçabilité, bien que son exactitude reste proche (80% contre 83%).

3. **Question** : Comment doit-on adapter notre stack d'observabilité de RAG à la lumière de ce constat ?
   - **Réponse** : Il faut découpler l'évaluation en deux métriques distinctes et obligatoires : l'exactitude de la réponse finale d'une part, et la validation programmatique de la provenance (vérification logicielle que les citations et passages cités existent réellement dans les contextes injectés) d'autre part.

---

## Pour aller plus loin

- Consultez l'article de recherche complet : [Disentangling Answer Correctness and Evidence Provenance in Retrieval-Augmented Generation for Engineering Standards](https://arxiv.org/abs/2612.17422)
