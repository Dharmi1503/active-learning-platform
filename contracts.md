HANDOFF 1: LLM → Backend
{ "row_id": 1, "text": "some text", "ai_label": "Positive", "confidence": 0.94 }

HANDOFF 2: Backend → Uncertainty Engine
{ "dataset_id": 1, "rows": [{ "row_id": 1, "confidence": 0.94 }] }

HANDOFF 3: Uncertainty Engine → Frontend
{ "uncertain_samples": [{ "row_id": 5, "ai_label": "Neutral", "confidence": 0.45 }] }

HANDOFF 4: Frontend → Backend
{ "corrections": [{ "row_id": 5, "human_label": "Negative" }] }

HANDOFF 5: Retraining → Dashboard
{ "cycle": 2, "accuracy_before": 0.71, "accuracy_after": 0.79, "samples_corrected": 180 }
