# Doruk Özcan

**Computer Engineering graduate — backend, data, applied ML and LLM agents.** Istanbul, Turkey.

I build the unglamorous middle of data products: the API that serves the model, the pipeline that cleans the data before it, and the tests that keep both honest. Most recently at **Amadeus**, writing SQL consistency checks and Python automation for production data migrations.

📍 Istanbul / Izmir &nbsp;·&nbsp; 🎓 B.S. Computer Engineering, Bahçeşehir University (2021–2026) &nbsp;·&nbsp; ☁️ AWS Certified Machine Learning Engineer – Associate

---

## What I've built

| Project | What it is | Stack |
|---|---|---|
| **[Cookie Cats A/B Test](https://github.com/dorukozcan/cookie-cats-ab-test)** | A/B test of a mobile puzzle game's first gate (90,189 players): day-7 retention fell 0.82 pp with the gate at level 40 (p = 0.002). A data check found a sample ratio mismatch among players who never reached a gate. Decision memo in the README. | pandas · SciPy · bootstrap · Matplotlib |
| **[Weather-Aware Travel Agent](https://github.com/dorukozcan/weather-aware-travel-agent)** | LangChain tool-calling agent on LLaMA 3.3 70B (Groq) that plans trips around the forecast; an LLM-as-judge critic grades every plan. | LangChain · Groq · Gradio · OpenWeatherMap |
| **[Car Selection System](https://github.com/dorukozcan/car-selection-system)** | Capstone. Ranks 1,819 used cars on 18 criteria with CRITIC-weighted TOPSIS, cross-checked by VIKOR and MOORA; a YOLOv8n classifier recognises the brand from a photo (89.5% top-1, 11 brands). Four services in Docker Compose. | FastAPI · PostgreSQL · React · YOLOv8/ONNX · Docker |
| **[Istanbul Apartment Price Prediction](https://github.com/dorukozcan/istanbul-apartment-price-prediction)** | Data mining over 24,767 listings: EDA, feature engineering, three-model benchmark. LightGBM: R² 0.85 (5-fold CV, log price), 21% MAPE on holdout. | pandas · scikit-learn · LightGBM |
| **[Highly Available WordPress on AWS](https://github.com/dorukozcan/aws-highly-available-wordpress)** | Multi-AZ infrastructure: custom VPC, private RDS, golden AMI, ALB, Auto Scaling Group. | AWS · Nginx · Linux |
| **[P2P Encrypted Chat](https://github.com/dorukozcan/p2p-encrypted-chat)** | Serverless LAN chat: UDP peer discovery, direct TCP, Diffie–Hellman key exchange + AES-256. Co-authored course project. | Python · sockets · cryptography |
| **[Readers–Writers Lock](https://github.com/dorukozcan/readers-writers-semaphore)** | Semaphore-based readers–writers lock, plus a starvation-free turnstile variant and a demo that measures the difference. | Java · concurrency |
| **[Puzzle Game Hub](https://github.com/dorukozcan/android-puzzle-game-hub)** | Native Android hub bundling ten mini-games behind one launcher. | Java · Android SDK |

## Experience

**Amadeus** — Software Developer, Data Migration Team *(Sep 2025 – Mar 2026)*  
Production data-migration cutovers: SQL consistency checks and Python automation to validate and reconcile migration data, Java backend support, Kubernetes YAML configuration, Agile/Scrum with Jira and Confluence.

**Vestel** — Software Developer Intern, TV Software *(Jun – Aug 2025)*  
Internal developer tooling in Python and C++. Extended the resource merger to handle SVG and PNG assets; build automation with GNU Make and Jenkins CI; static analysis with Cppcheck and pylint.

**Evkal** — Software Developer Intern *(Mar–Jun 2022, Mar–Jun 2024)*  
Responsive web and mobile interfaces from Figma designs with React and React Native.

## Toolbox

**Languages** Python · SQL · Java · C++ · JavaScript  
**Backend & data** FastAPI · REST · SQLAlchemy · Pydantic · PostgreSQL · MySQL · pandas · NumPy  
**ML** scikit-learn · LightGBM · YOLOv8 classification (ONNX) · model evaluation and validation  
**LLM & agents** LangChain · tool calling · LLM-as-judge evaluation · Groq · Gradio · Hugging Face Spaces  
**Infrastructure** AWS (EC2, VPC, RDS, ALB, S3) · Docker / Docker Compose · Kubernetes · Linux · Jenkins · GitHub Actions  
**Ways of working** Git · Agile/Scrum · Jira · Confluence · Postman · pytest

## Reach me

[LinkedIn](https://linkedin.com/in/doruk-ozcan) · [dorukozcan_@outlook.com](mailto:dorukozcan_@outlook.com)

Open to new-grad product, data and engineering roles, especially in mobile games.
