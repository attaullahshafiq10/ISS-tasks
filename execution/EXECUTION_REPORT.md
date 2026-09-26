# Notebook Execution Report

Generated from the uploaded `ai-and-ml-security-minicourse-main.zip`.

## Executed successfully in this environment
- `Building Car Decision Tree Model.ipynb`
  - Fixed repository-relative data/model output paths.
  - Replaced deprecated `from sklearn.externals import joblib` with `import joblib`.
- `Building Spam Model.ipynb`
  - Fixed repository-relative data/model output paths.
  - Replaced deprecated `from sklearn.externals import joblib` with `import joblib`.
  - Fixed the feature-inspection helper: `MultinomialNB` does not expose `coef_`; the notebook now uses `feature_log_prob_` to compute class-difference weights.

The executed notebooks preserve cell outputs.

## Not executed end-to-end here
The other 18 notebooks depend on external/local components not available in this runtime, including:
- Ollama models/services (e.g. `gemma3:4b`, `llama-guard3`, Qwen3Guard).
- Local OpenAI-compatible model servers on `localhost` or a private LAN address.
- Hugging Face model downloads such as `meta-llama/Prompt-Guard-86M`.
- Presidio/spaCy model downloads.
- Arize/Phoenix + NeMo Guardrails services.
- `EvadeML-Zoo` and `steal_ml` directories that are not included in the uploaded archive.
- Foolbox/Keras/ImageNet model assets for the adversarial-examples notebook.

These notebooks are therefore left unchanged rather than generating misleading placeholder outputs.

## Important
The two executed notebooks used the repository root as the working directory so their `data/...` paths resolve correctly.
