# Run your own LLM on Colab

A Google Colab notebook that loads an open-weight language model onto a Colab GPU with llama.cpp and lets you chat to it.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Criftal/run-your-own-llm-on-colab/blob/main/run-your-own-llm-on-colab.ipynb)

**To use it:** open it in Colab, set the runtime to an A100 GPU with High-RAM on, then choose Runtime → Run all. You need paid Colab compute units.

- Runs Qwen4-35B by default, in an abliterated version (one with most of its refusals removed). The original Qwen4-35B, a larger model and any other GGUF repo on Hugging Face can be picked in cell 1.
- Picks the most precise version that fits the GPU, from a 24 GB L4 to an 80 GB A100.
- Shuts the machine down after 30 idle minutes, so it doesn't keep using compute units.
- Other code in the notebook can call the model through an OpenAI-style API.

Abliterated models rarely refuse or warn you, so check anything important and take responsibility for how you use the output.

**Status:** tested with a tiny stand-in model and a simulated GPU, not yet on a real A100.

The models are downloaded from Hugging Face when you run the notebook and have their own licences.
