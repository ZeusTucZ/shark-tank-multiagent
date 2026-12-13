# Shark Tank | Multi-agent pitch simulator

**English** · [Español](README.es.md)

Pitch a startup in a 3D Unity studio. Three AI judges evaluate the same idea from different perspectives, ask follow-up questions and decide whether to invest. A fourth agent plays the entrepreneur and can help you draft answers. You decide what to say and which deals to accept.

## Demo

**Full simulation (3:51)** · Silent video · Spanish on-screen dialogue

Follow Puente’s pitch through the judges’ questions and a counteroffer. The walkthrough shows two outcomes, from a pitch that ends without funding to an accepted offer.

https://github.com/user-attachments/assets/10c74ae7-b78e-4f66-8a9b-c6504018c21d

Team **Tokens de Neil** built this simulation for the Endava challenge in the Multi-Agent Systems Modeling with Computer Graphics course at Tecnológico de Monterrey, Campus Monterrey.

[Explore the system architecture](#system-architecture)

## Try a pitch

After [setup](#setup), choose **English** in the language selector. The Spanish labels below also help you navigate the original interface.

1. Choose **Jugar** (Play), then **Usar ejemplo** (Use example) to load **Puente**. For your own startup, enter at least a name and description. You can also supply the target market, revenue model, traction, funding request and use of funds.
2. Write an opening pitch or leave it blank for the entrepreneur agent to draft. Select **Iniciar** (Start).
3. Advance dialogue with **Space**, **Enter** or a click. When a judge asks a question, type your answer or select **IA** to generate an editable suggestion. Press **Enter** to send it.
4. Review offers by amount, equity and conditions. Accept one or propose new terms. A judge can accept, counter or walk away. Other judges can improve their offers.

The judges have up to three rounds. In the final round, each remaining judge must invest or withdraw. An accepted deal ends the simulation successfully. If everyone withdraws, return to the menu to try another pitch.

## Setup

Use Unity **6000.3.7f1** with the Universal Render Pipeline and Python **3.13**. The launcher accepts Python 3.10–3.13. You also need internet access and credentials for an Azure OpenAI deployment.

1. Clone the repository and enter the project directory.

   ```sh
   git clone https://github.com/ZeusTucZ/shark-tank-multiagent.git
   cd shark-tank-multiagent
   ```

2. Copy [Agentes/.env.ejemplo](Agentes/.env.ejemplo) to `Agentes/.env`. Set `AZURE_API_KEY` to your own key. Leave `NGROK_AUTH_TOKEN` empty for local connections between agents. Keep the file private.
3. Check `AZURE_ENDPOINT` and `AZURE_DEPLOYMENT` in **all four** [agent notebooks](Agentes/). They reference the course resource and the deployment name `gpt-4.1-mini`. If you use another resource, replace both values with your endpoint and deployment name. A key alone does not change the endpoint.
4. In Unity Hub, select **Add project from disk** and choose the folder containing `Assets`, `Packages` and `ProjectSettings`. Open [SharkTank.unity](Assets/Scenes/SharkTank.unity) and press **Play**.
5. Allow a few minutes on the first launch. Unity imports assets, then the launcher creates `Agentes/.venv`, installs [Python dependencies](Agentes/requirements.txt) and starts the agents. Wait for the connection status before starting a pitch.

**Privacy and cost.** Local mode keeps communication between agents on your machine. Model requests still send pitch details and answers to Azure and may incur charges. Use fictional data for demos. Providing an ngrok token opens a public tunnel to the agent services. Leave it blank unless you need remote access.

## System architecture

![Unity polls the FastAPI service, which coordinates the financial, technical and market judges. All three judges and the entrepreneur use Azure OpenAI. One optional ngrok tunnel routes requests to four services via port 8080.](docs/architecture.svg)

[Unity’s launcher](Assets/Scripts/LanzadorAgentes.cs) starts [correr_local.py](Agentes/correr_local.py). The Python runner starts each judge in a separate process, waits for their health checks, then runs the entrepreneur and the FastAPI service.

During a round, the service calls `POST /evaluate` on each active judge in turn. Unity polls `GET /consultar_historial?desde=N` for new messages and updates the scene. When a judge asks a question, the player can request a draft from the entrepreneur agent before sending a reply.

| Component | Responsibility | Local port |
| --- | --- | --- |
| [Entrepreneur and API](Agentes/4_emprendedor_servicio_unity.ipynb) | Drafts pitches and answers, coordinates judges and manages session state | 8000 |
| [Financial judge](Agentes/1_juez_financiero.ipynb) | Evaluates the business model and financial case | 8001 |
| [Technical judge](Agentes/2_juez_tecnologico.ipynb) | Evaluates feasibility and implementation | 8002 |
| [Market judge](Agentes/3_juez_mercado.ipynb) | Evaluates customers and market demand | 8003 |
| [Gateway](Agentes/correr_local.py) | Routes requests through a single optional ngrok tunnel | 8080 |

In [Assets/Scripts](Assets/Scripts/), `ServicioCliente` handles HTTP requests, `RondaManager` updates the scene as decisions arrive, and `FormularioIdea` handles input and negotiation. `DialogoNovela` displays dialogue and `VozAnimalese` generates character sounds.

### How ngrok routes a pitch

The [local runner](Agentes/correr_local.py) uses one tunnel for four services. It chooses the judge URLs at startup. Unity selects its own connection separately.

1. **Start the judges.** Each judge runs in a separate process. The runner waits for all three local `GET /status` checks to pass within a shared 180-second deadline. If a local judge never starts, startup stops.
2. **Choose the judge routes.** The runner starts the gateway on `127.0.0.1:8080`. If ngrok opens, it checks `/financiero/status`, `/tecnologico/status` and `/mercado/status` through the public URL. All three must pass. If the tunnel is disabled, unavailable or fails a check, all judge calls use loopback addresses for that run. This check happens at startup, so a later tunnel outage may require a restart.
3. **Connect Unity.** The runner records the selected mode and URLs in `Agentes/logs/conexion.json`. [LanzadorAgentes](Assets/Scripts/LanzadorAgentes.cs) uses `localhost:8000` by default, even when judge traffic uses ngrok. Set `unityPorNgrok = true` to use the tunnel’s `/servicio` route when available.

**Trace a request.** The coordinator sends `POST /tecnologico/evaluate` through the tunnel. The gateway removes `/tecnologico`, forwards the JSON body to `http://127.0.0.1:8002/evaluate` and relays the response. Unity receives the resulting dialogue on its next history poll. An unknown prefix returns `404`. The gateway preserves upstream HTTP errors and returns `502` if it cannot reach the target.

**Exposure.** The gateway has no application-level authentication. The tunnel exposes all four routes even when Unity connects locally. For a local demo, run without an ngrok token. Azure model requests still require internet access.

### Service API

With Play mode running locally, open [the status endpoint](http://localhost:8000/estado) to check the service. The API uses Spanish route names in both interface languages.

| Request | Purpose |
| --- | --- |
| `GET /estado` | Check service availability |
| `POST /iniciar_pitch` | Start a session with a custom or sample idea |
| `GET /consultar_historial?desde=0` | Read messages, round, judge states and outcome. Increase the offset to request later messages. |
| `POST /sugerir` | Draft an answer for review |
| `POST /responder` | Submit the player’s answer |
| `POST /negociar` | Respond to an offer |
| `POST /reiniciar` | Stop and reset the session |

### Optional Google Colab setup

Add `AZURE_API_KEY` and `NGROK_AUTH_TOKEN` to Colab Secrets for each notebook. Run notebooks 1–3 first. Copy their public URLs into step 7 of notebook 4, then run it. Copy the service URL printed in step 10. In Unity, open **Opciones → Opciones avanzadas → Usar agentes en Colab** and paste the service URL. This setup requires enough simultaneous ngrok sessions for the notebooks.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Python cannot be found | Verify that `py -3.13` on Windows or `python3` on macOS or Linux starts a supported interpreter. Restart Unity after installing Python. |
| A judge fails to start | Inspect `Agentes/logs/juez_*.log` and check whether another process is using ports 8000–8003 or 8080. |
| Azure rejects a request | Check that the key, endpoint and deployment name belong to the same resource in every notebook. |
| A yellow warning mentions ngrok | The runner can fall back to local connections. For remote use, check the token and close conflicting sessions. |
| There is no background music | The show soundtrack is excluded. The simulation runs without it. |

## Credits

Lorenzo Orrante Román led the project. Neil Rodriguez and Ismael Alvarez developed the agents, Diego Uzcátegui built the scene and visualization, and Cesar Torres handled documentation and quality.

See [asset credits and licenses](ASSETS.en.md) and the [scene class diagram](Entrega_Escena/06_diagrama_clases_escena.png).
