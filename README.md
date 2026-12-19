# LLM Demo — Colab T4 GPU Server + Prompt Playground

Run an open-weights 4B–8B model on Google Colab's free T4 GPU via Ollama + Cloudflare Quick Tunnel (no API keys or ngrok signup) and stream responses in `playground.html`.

## Quickstart
1. [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hisyamstark/llm-demo/blob/main/colab/ollama_t4_server.ipynb) — open `colab/ollama_t4_server.ipynb` in Google Colab.
2. Set **Runtime → Change runtime type → T4 GPU**, pick a model, and **Run all**.
3. Copy the printed `https://<random>.trycloudflare.com` URL.
4. Open `playground.html` in your browser, paste the URL, click **Connect**, and start prompting.
