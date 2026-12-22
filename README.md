# Doruk Özcan

**Computer Engineering graduate working on product and data analytics, backend and applied ML.** Istanbul / Izmir, Turkey.

I like product questions that data can settle: what a game's continue offer actually does, whether an A/B test's split can be trusted, whether a data migration balances. I answer them with data anyone can re-run and code with tests. Most recently I worked part-time at **Amadeus** on airline data migrations, running balance checks and tracing failing packages with my own SQL queries.

🎓 B.S. Computer Engineering, Bahçeşehir University (2021-2026, full scholarship) &nbsp;·&nbsp; ☁️ AWS Certified Machine Learning Engineer - Associate

---

## Selected work

| Project | What it is | Stack |
|---|---|---|
| **[Pixel Flow: First 100 Levels](https://github.com/dorukozcan/pixel-flow-first-100)** | Independent player study of a mobile puzzle game. I played 100 levels on a new account with screen recording on and logged 115 attempts and 22 continue offers. On level 90 I was 10 coins short of the 900-coin continue three times; on the next attempt I bought a 300-coin extra tray and won. I proposed a test of a tray reminder at the start of the retry for players who can afford the tray but not the continue. Not affiliated with Loom Games. | Python · Swift (on-device OCR) · experiment design |
| **[Royal Kingdom: First 100 Levels](https://github.com/dorukozcan/royal-kingdom-first-100)** | Independent player study of a mobile match-3 game. I played 100 levels on a new account, logged 179 attempts and 82 continue offers, mostly from screen recordings, checked the log against the game's own first-try counter and coin balance, and proposed one A/B test from the pattern. Not affiliated with Dream Games. | Python · Swift (on-device OCR) · experiment design |
| **[Color Block Jam: First 100 Levels](https://github.com/dorukozcan/color-block-jam-first-100)** | Independent player study of a mobile puzzle game. I played 100 levels on a new account and logged 102 attempts, 6 time-outs and the full-screen ads from screen recordings. When I closed the 900-coin time-out offer, the next screen kept the price and either reminded me of the event progress at stake or upgraded the offer to 65 seconds in total and 3 rockets; I proposed a test of the two. Not affiliated with Rollic. | Python · Swift (on-device OCR) · experiment design |
| **[Cookie Cats A/B Test](https://github.com/dorukozcan/cookie-cats-ab-test)** | Re-analysis of a 90,189-player test of a mobile puzzle game's first gate: day-7 retention was 0.82 pp lower with the gate at level 40 (p = 0.002). A data check found an overall sample ratio mismatch (p = 0.009), concentrated among players with fewer than 30 recorded rounds. Recommendation: keep the first gate at level 30. | pandas · SciPy · bootstrap · Matplotlib |
| **[Car Selection System](https://github.com/dorukozcan/car-selection-system)** | Capstone of a 6-person Industrial and Computer Engineering team; I built the full software system. Ranks 1,819 used cars on 18 criteria with CRITIC-weighted TOPSIS, cross-checked by VIKOR and MOORA; a YOLOv8n classifier recognises the brand from a photo (89.5% top-1, 11 brands). Four services in Docker Compose, 28 tests in CI. | FastAPI · PostgreSQL · React · YOLOv8/ONNX · Docker |
| **[Istanbul Apartment Price Prediction](https://github.com/dorukozcan/istanbul-apartment-price-prediction)** | Data Mining course project on 24,767 listings: EDA, feature engineering and a three-model benchmark. LightGBM: R² 0.85 (5-fold CV, log price), 21% MAPE on a held-out set. | pandas · scikit-learn · LightGBM |
| **[Weather-Aware Travel Agent](https://github.com/dorukozcan/weather-aware-travel-agent)** | LangChain tool-calling agent on GPT-OSS 120B (Groq) that plans trips around the forecast; an LLM-as-judge critic grades every plan. Gradio demo on Hugging Face Spaces. | LangChain · Groq · Gradio · OpenWeatherMap |
| **[Puzzle Game Hub](https://github.com/dorukozcan/android-puzzle-game-hub)** | Native Android hub bundling ten mini-games behind one launcher. University team project. | Java · Android SDK |
| **[Highly Available WordPress on AWS](https://github.com/dorukozcan/aws-highly-available-wordpress)** | Multi-AZ infrastructure: custom VPC, private RDS, golden AMI, Application Load Balancer, Auto Scaling Group. | AWS · Nginx · Linux |
| **[P2P Encrypted Chat](https://github.com/dorukozcan/p2p-encrypted-chat)** | Serverless LAN chat: UDP peer discovery, direct TCP and Diffie-Hellman key exchange. Co-authored course project; my co-author later rewrote it with AES-256. | Python · sockets · cryptography |
| **[Readers-Writers Lock](https://github.com/dorukozcan/readers-writers-semaphore)** | Semaphore-based readers-writers lock, plus a starvation-free turnstile variant and a demo that measures the difference. | Java · concurrency |

## Experience

**Amadeus**, Software Developer (Part-Time), Data Migration Team *(Sep 2025 - Mar 2026)*  
Ran balance checks in three airlines' data migrations, through rehearsals and three production cutovers, in a team of about 15. Traced failing packages with my own SQL queries, wrote Python scripts to preview and summarise migration data, and documented findings in Confluence for engineering and business teams. Also validated Java/Spring Boot REST endpoints with Postman and maintained Kubernetes YAML configurations.

**Vestel**, Software Developer Intern, TV Software *(Jun - Aug 2025)*  
Internal developer tools in Python and C++; extended the resource merger to handle SVG and PNG assets. Build automation with GNU Make and Jenkins CI; static analysis with Cppcheck and pylint.

**Evkal**, Software Developer Intern *(Mar - Jun 2022, Mar - Jun 2024)*  
Responsive web and mobile interfaces from Figma designs with React and React Native.

## Toolbox

**Product & experiments** A/B test analysis (sample ratio checks, bootstrap intervals, sample size) · experiment design · product teardown from screen recordings  
**Languages** Python · SQL · Java · C++ · JavaScript  
**Backend & data** FastAPI · REST · SQLAlchemy · Pydantic · PostgreSQL · MySQL · SQL Server · pandas · NumPy  
**ML** scikit-learn · LightGBM · YOLOv8 classification (ONNX) · model evaluation and validation  
**LLM & agents** LangChain · tool calling · LLM-as-judge evaluation · Groq · Gradio · Hugging Face Spaces  
**Infrastructure** AWS (EC2, VPC, RDS, ALB, S3) · Docker / Docker Compose · Kubernetes (YAML) · Linux · Jenkins · GitHub Actions  
**Ways of working** Git · Agile/Scrum · Jira · Confluence · Postman · pytest · Claude Code

## Reach me

[LinkedIn](https://linkedin.com/in/doruk-ozcan) · [dorukozcan_@outlook.com](mailto:dorukozcan_@outlook.com)

Open to new-grad product, data and engineering roles, especially in mobile games.
