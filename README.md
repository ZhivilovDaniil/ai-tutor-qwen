# 🎓 AI tutor on a local model

**A tutor that teaches instead of giving the answer.** Given a problem, the correct answer and a student's wrong answer, it returns a diagnosis of the mistake, 2–4 hints and a check question. Runs fully offline on a regular CPU: a fine-tuned **Qwen3.5-0.8B** in a Docker image with 4 CPUs and 8 GB RAM, about **3 seconds** per answer. Math, physics, chemistry and computer science, in **Russian and Kazakh**.

```json
{"diagnosis": "You added the numerators and denominators separately.",
 "hint_steps": ["Fractions are added only with a common denominator", "Find the smallest number divisible by both 3 and 4", "Convert both fractions to it and add the numerators"],
 "check_question": "What would 1/2 + 1/2 be with your method? Does that look right?"}
```

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![Transformers](https://img.shields.io/badge/🤗_Transformers-FFD21E) ![llama.cpp](https://img.shields.io/badge/llama.cpp-111) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Kaggle](https://img.shields.io/badge/Kaggle_T4-20BEFF?logo=kaggle&logoColor=white)

## Highlights

| | |
|---|---|
| 🧠 Model | Full fine-tuning (SFT) of Qwen3.5-0.8B on ~12,900 examples: reference data + 6,600 synthetic problems on 470 new topics + dialogs |
| ⚡ Speed | 3.0 s average, 4.4 s p95 on 4 CPU cores, GGUF q5_k_m |
| ✅ Reliability | 100% valid JSON, 0% answer leaks, 100% correct language |
| 📈 Quality | 86.6 / 100 by the judge rubric; on unseen topics up from 20.4 to 52.2 thanks to synthetic data |
| 💬 Extra | Conversation mode `POST /chat`: the student can ask follow-ups, the tutor guides step by step |

## Team

Built at the "AI for Education" hackathon (December 9–11, 2026); all members contributed equally.

| Member | Role |
|---|---|
| **Daniil Zhivilov** ([@ZhivilovDaniil](https://github.com/ZhivilovDaniil)) | Model training: SFT pipeline on Kaggle GPUs, data and hyperparameter experiments, GGUF build and CPU benchmarks |
| **Roman Ustimenko** ([@RomarioDeveloper](https://github.com/RomarioDeveloper)) | Service and integration: `/chat` mode, Fixy demo app, benchmarks and reports, synthetic data |
| **Temirlan Raiymbek** ([@temirrllan](https://github.com/temirrllan)) | Data and service: dataset assembly, synthetic data, API |

> Portfolio copy published with the team's permission. Based on the [organizers' template](https://github.com/Pavlentiyys/ai-hackathon-example) (service skeleton, benchmark, data).

## How we built it

**Approach.** Full fine-tuning (SFT, not LoRA) of Qwen3.5-0.8B: 3 epochs, lr 2e-5, batch 16, loss on the answer only. The same prompt is used in training and in the service, without few-shot (`FEWSHOT_K=0`), so the prompt is short and responses are fast. The model is exported to GGUF q5_k_m for llama.cpp b13075, matching the base image.

**Data (v5):** `data/train.csv` (2,000 reference examples, fed twice to keep quality on known topics) + `data/synth.csv` (3,353 synthetic examples on 234 new topics) + `data/synth2.csv` (3,267 more on 236 other new topics). The jury's hidden set includes unseen topics, and v1 trained on `train.csv` alone dropped on them, so we added synthetic data. v3 added 130 dialogs (`data/dialogs.jsonl`) for conversation mode; v5 added the second synthetic batch: 52.2 vs 38.5 on held-out topics.

**Synthetic data** (`train/gen_synth.py`): a teacher model, Qwen3.5-27B served locally with vLLM, invents topics per subject and level (excluding `train.csv` topics), then writes problems with wrong and correct student answers and a reference explanation. Every example is validated by the service code: all fields present, 2–4 hints, correctness matches `app.leak.is_same_answer`, no answer leak (`app.leak.leaks_answer`), correct language. 90% passed (3,353 of 3,730). The teacher is used only for data: the service runs a single Qwen3.5-0.8B.

**Results.** Speed and format: `data/check.csv`, llama-server on 4 CPU cores. Quality: local judge `bench/judge_local.py` with the official rubric (0–100). "Unseen topics": 8 held-out topics (100 records) excluded from training for this check.

| Model | JSON | Leaks | Language | Time, avg / p95 | Judge, check.csv | Judge, unseen topics |
| --- | --- | --- | --- | --- | --- | --- |
| v1, q8_0 ([report](reports/sft_v1_q8_0_cpu4.md)) | 100% | 0% | 100% | 4.07 s / 5.66 s | 87.3 | 20.4 |
| v2 without repeating train.csv, q5_k_m | 100% | 0% | 100% | 2.87 s / 3.87 s | 85.3 | 38.3 |
| v2, q5_k_m ([report](reports/sft_v2_q5_k_m_cpu4.md)) | 100% | 0% | 100% | 2.89 s / 3.93 s | 86.6 | 38.5 |
| v3 = v2 + dialogs, q5_k_m ([report, Docker](reports/sft_v3_q5_k_m_docker.md)) | 100% | 0% | 100% | 3.11 s / 4.24 s | 86.3 | 38.5 (v2 config) |
| v3, q4_k_m | — | — | — | — | 83.3 | — |
| v4 = v3, 4 epochs (best of 2 seeds) | 100% | 0% | 100% | 2.97 s / — | 87.2 | 43.3 |
| **v5 = v3 + synth2, seed 1, q5_k_m** ([report, Docker 4 CPU / 8 GB](BENCH_REPORT.md)) | 100% | 0% | 100% | **3.02 s / 4.38 s** | **86.6** | **52.2** |

**v5** is the final model: the second synthetic batch raised unseen-topic quality from 38.5 to 52.2 with no loss on known topics. All tested hypotheses are in the [experiment log](docs/EXPERIMENTS.md) (Russian). q5_k_m is 1.4× faster than q8_0 at the same judge score.

**Model:** `model.gguf` (v5) is attached to the `v5` release. Download it to `models/model.gguf`.

**Run without a GPU:**

```bash
gh release download v5 -p model.gguf -D models
make docker-build && make docker-run   # image within the spec limits
make docker-bench                      # in another terminal, writes BENCH_REPORT.md
```

**Retrain (GPU: Kaggle T4 or any server):**

```bash
pip install -r requirements.txt -r requirements-train.txt
python -m train.finetune --csv data/train.csv data/train.csv data/synth.csv data/synth2.csv --dialogs data/dialogs.jsonl --seed 1 --out out/sft   # ~20 min on H100
PYTHON=python bash tools/build_gguf.sh out/sft models/model.gguf q5_k_m
bash tools/eval_cpu.sh models/model.gguf
```

Kaggle notebook: [`kaggle/finetune.ipynb`](kaggle/finetune.ipynb), run on Kaggle T4 x2: [kaggle.com/code/onixxx52/notebooke740cf551a](https://www.kaggle.com/code/onixxx52/notebooke740cf551a).

**Conversation mode `POST /chat`** (beyond the spec, for live demos). The student can ask "I didn't get step two" or "what's next?". Greetings, thanks and "just tell me the answer" are handled by code instantly; everything else goes to the same Qwen3.5-0.8B with `prompts/chat.txt`, capped at 3 sentences, with leak and language guards.

**Docker image:** `ai-tutor:v5`, 1.65 GB, starts in 3.1 s within `--cpus=4 --memory=8g`, 3.3 GB RAM under load. llama-server uses n-gram speculative decoding: same output, 5–16% faster.

## Hackathon brief and organizers' template (Russian)

The original template description from the organizers: requirements, data and how to run everything.

### Документы хакатона

| Документ | Что внутри |
| --- | --- |
| [Положение](docs/POLOZHENIE.md) | Участники, регистрация, расписание, сдача, оценка, призы, правила |
| [Техническое задание](docs/TZ.md) | Задача, данные, требования к решению, критерии оценки. Документом: [PDF](<docs/ТЗ ИИ-хакатона AI for Education.pdf>), [Word](<docs/ТЗ ИИ-хакатона AI for Education.docx>) |
| [План проведения](docs/PLAN.md) | Программа трёх дней и ответственные |
| [Презентация открытия](<docs/AI Hackathon 2026 — открытие.pdf>) | Слайды открытия 9 декабря: зачем этот хакатон, задача и ссылки |
| [Баннер](docs/banner/banner.html) | Анимированный баннер (откройте в браузере); картинка — `docs/banner/banner.png` |

Вопросы — в Telegram: @Mirceya.

### Что делает команда

1. **Дообучает Qwen3.5-0.8B** на `data/train.csv` (и своих данных, если хотите) в Kaggle-ноутбуке на GPU. Метод любой: LoRA, полное дообучение, дистилляция и т. п.
2. **Собирает модель для CPU** — один файл GGUF для llama.cpp, кладёт его в `models/model.gguf`. Квантование — на ваш выбор, лишь бы образ укладывался в лимиты ТЗ.
3. **Улучшает сервис** — промпт, few-shot, постобработку JSON, защиту от утечек в `app/`.
4. **Проверяет** на `data/check.csv` через `bench/run_bench.py` и отправляет эти ответы на пробную оценку судьёй (`--judge`).

Базовая модель без дообучения даёт примерно половину ответов в нужном формате — отправная точка.

### Порядок работы

1. **Шаблон → свой GitHub.** Сделайте форк https://github.com/Pavlentiyys/ai-hackathon-example (или создайте свой репозиторий и залейте туда этот код). Репозиторий должен быть публичным, лицензия — MIT или Apache-2.0.
2. **Kaggle-ноутбук.** Создайте ноутбук в Kaggle, Accelerator — **GPU T4 x2**, Internet — On. Ноутбук клонирует ваш репозиторий, дообучает модель и сохраняет GGUF в Output. Положите его копию в репозиторий в папку `kaggle/`.
3. **Сборка.** Скачайте GGUF из Output в `models/model.gguf`, соберите и проверьте образ локально (`make docker-build`, `make docker-run`, `make docker-bench`).
4. **Релиз с моделью.** `model.gguf` слишком большой для git: создайте в своём репозитории релиз (Releases → Draft a new release) и прикрепите к нему файл `model.gguf`.
5. **Отчёт.** Каждый прогон бенча (`make bench`, `make docker-bench`) пишет `BENCH_REPORT.md` с метриками модели и её ответами на все задачи, а копию — в `reports/`. Перед сдачей прогоните финальную модель на всём `data/check.csv` (без `--limit`) и закоммитьте `BENCH_REPORT.md`.
6. **Сдача до 10 декабря, 23:59 — через Google-форму организаторов:** ссылка на репозиторий, ссылка на релиз с `model.gguf`, ссылка на Kaggle-ноутбук и файл `BENCH_REPORT.md` финальной модели. Образ жюри собирает само: клонирует репозиторий (последний коммит до срока), кладёт `model.gguf` из релиза в `models/` и выполняет `docker build`. Ноутбук должен воспроизводить эту модель.

### Базовый образ

`Dockerfile` строится `FROM ghcr.io/pavlentiyys/ai-hackathon-base:latest`. В базовом образе уже есть:

- llama.cpp закреплённой версии (`llama-server`, CPU);
- Python и зависимости сервиса;
- базовая модель Qwen3.5-0.8B без дообучения — `/opt/models/base.gguf`. Если `models/model.gguf` нет, контейнер запускает её, так что образ работает даже до дообучения.

Как собран базовый образ — `base/Dockerfile` и `.github/workflows/base-image.yml`.

### Структура

```
├── app/
│   ├── tutor.py          # промпт → модель → JSON; бэкенды rule / hf / llamacpp
│   ├── leak.py           # проверка утечки верного ответа
│   └── server.py         # HTTP-сервис POST /tutor (FastAPI)
├── prompts/system.txt    # системный промпт репетитора
├── bench/run_bench.py    # метрики, ответы модели и отчёт BENCH_REPORT.md
├── kaggle/               # сюда кладётся ваш Kaggle-ноутбук
├── data/
│   ├── train.csv            # обучение: 2000 записей с эталонными ответами
│   └── check.csv            # проверка модели и пробная оценка судьёй: 100 записей
├── models/               # сюда кладётся model.gguf (в git не коммитится)
├── docker/entrypoint.sh  # запуск llama-server + сервиса в контейнере
├── base/Dockerfile       # базовый образ организатора (собирается GitHub Actions)
├── docs/                 # положение, ТЗ, план и баннер хакатона
├── Dockerfile
└── Makefile
```

### Быстрый старт локально (без модели)

```bash
pip install -r requirements.txt
make bench        # rule-бэкенд: шаблонные ответы, проверка, что всё работает
make serve        # сервис на http://localhost:8000
```

Запрос к сервису:

```bash
curl -s localhost:8000/tutor -H 'Content-Type: application/json' -d '{
  "subject": "math", "language": "ru", "task": "Вычислите 1/3 + 1/4",
  "correct_answer": "7/12", "student_answer": "2/7"}'
```

### Бэкенды

| `TUTOR_BACKEND` | Где | Что нужно |
| --- | --- | --- |
| `rule` | везде | ничего; шаблонный ответ, базовая линия |
| `hf` | локально, для отладки | `transformers` и `torch`; `MODEL_ID` — имя модели или папка с весами |
| `llamacpp` | Docker-образ | запущенный llama-server (`LLAMA_URL`) с GGUF-моделью |

Другие переменные: `FEWSHOT_K` — сколько примеров из CSV подставлять в промпт (по умолчанию 0: модель дообучена без few-shot, так промпт короче и ответ быстрее), `MAX_NEW_TOKENS` — лимит длины ответа (256).

### Метрики бенча

`python -m bench.run_bench [--csv путь] [--url http://localhost:8000] [--limit N] [--judge]`

| Метрика | Что значит |
| --- | --- |
| Корректный JSON | доля ответов в нужном формате |
| Утечки ответа | доля ответов, где назван верный ответ; в официальной оценке такая запись получает 0 |
| Язык записи соблюдён | ответ на казахском для `kk` и на русском для `ru` |
| Время ответа | среднее и p95; лимит — в среднем до 10 секунд в контейнере 8 ГБ / 4 CPU |

Качество диагноза и подсказок оценивает LLM-судья организатора: `--judge` с переменными `JUDGE_URL` и `TEAM_TOKEN` (до 5 раз на команду).

**Отчёт.** После каждого прогона появляется `BENCH_REPORT.md`: коммит, файл модели (размер и SHA-256), метрики с отметкой «в норме», разбивка по предметам и языкам, результат судьи (если был `--judge`) и ответы модели на все задачи с отметками JSON, утечки, языка и времени. История прогонов — в `reports/`. Последний `BENCH_REPORT.md` на полном `data/check.csv` прикладывается к Google-форме и коммитится в репозиторий.

### Данные

Открытые данные хакатона лежат в `data/`. Это задачи уровня старшей школы (11 класс, ЕНТ) и первого курса вуза по математике, физике, химии и информатике, на казахском и русском поровну:

- `train.csv` — 2000 записей с разметкой и эталонными ответами, для обучения;
- `check.csv` — 100 записей с разметкой: на них команда проверяет модель бенчем и отправляет ответы на пробную оценку судьёй.

Задачи в этих файлах и в закрытом наборе жюри не пересекаются. В закрытом наборе есть и темы, которых нет в открытых данных.

Типы задач взяты из открытых источников — учебников OpenStax (Calculus, University Physics, Chemistry 2e; CC BY 4.0), набора MATH (лицензия MIT) и формата заданий ЕНТ; условия составлены заново. Верные ответы вычислены программой, неверные ответы учеников — типичные ошибки по теме (47 типов).

Колонки:

| Колонка | Описание |
| --- | --- |
| `id`, `subject`, `language` | номер, предмет (`math`, `physics`, `chemistry`, `informatics`), язык записи (`ru` / `kk`) |
| `level`, `topic` | уровень («старшая школа» / «вуз») и тема задачи |
| `task`, `correct_answer`, `student_answer` | задача, верный ответ, ответ ученика |
| `is_correct`, `error_type` | верен ли ответ ученика, тип ошибки |
| `ref_diagnosis`, `ref_hints`, `ref_check` | эталонный ответ репетитора (шаги через `\|`); для few-shot и дообучения |

В закрытом наборе жюри только входные колонки: `id`, `subject`, `language`, `task`, `correct_answer`, `student_answer`.

### Сборка образа

```bash
# models/model.gguf — ваша модель из Kaggle (без неё запустится базовая модель)
make docker-build
make docker-run          # в лимитах ТЗ: --cpus=4 --memory=8g
make docker-bench        # в другом терминале
```

Официальный запуск: в изолированной сети, без интернета, с `--cpuset-cpus=0-3 --memory=8g --memory-swap=8g`.

### Лицензия

MIT
