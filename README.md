# vjepa2

Video understanding with Meta's [V-JEPA 2](https://github.com/facebookresearch/vjepa2) model, packaged as a tool for AI agents.

## What it does

- **Action recognition:** detects the physical action in a short video clip, for example "Putting something into something".
- **Video embeddings:** turns each clip into a 1024-number vector for comparing or searching videos.
- **Agent tool:** returns results as JSON, ready for LangChain, LangGraph or any tool-calling LLM.

## Quick start

Open `notebooks/vjepa2.ipynb` in Jupyter or Google Colab and run all cells. Missing packages are installed automatically.

- Default model: ViT-L (runs on CPU or a T4 GPU)
- Larger model: ViT-g (set `PRESET = "vitg-384"`; needs a GPU with 24 GB or more)

## Requirements

- Python 3.10+
- `torch`, `transformers>=4.53`, `av`, `huggingface_hub`

## Example result

| Action | Probability |
| --- | --- |
| Stuffing [something] into [something] | 54.1% |
| Putting [something] into [something] | 31.8% |
| Attaching [something] to [something] | 2.6% |

## Credits

Model by Meta FAIR: [V-JEPA 2 paper and code](https://github.com/facebookresearch/vjepa2).
