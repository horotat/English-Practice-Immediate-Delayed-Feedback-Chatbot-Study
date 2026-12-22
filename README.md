# Personalized language learning with an LLM chatbot: effects of immediate vs. delayed corrective feedback

This is the web app from our study. Students practised written English with a chatbot called Alex, which either corrected their grammar during the chat or listed their mistakes afterwards.

- **Project page:** <https://dev.ali.mk/English-Practice-Immediate-Delayed-Feedback-Chatbot-Study/>
- **Paper:** <https://doi.org/10.3389/feduc.2026.1703664>
- **Data and analysis:** <https://osf.io/m9qgf/>

> [!IMPORTANT]
> This is the code as it was used in late 2022. It does not run as it is: see [Before you start](#before-you-start).

## How the chatbot works

These diagrams are drawn from the code in [webapp.py](webapp.py) and [ben_v2.py](ben_v2.py).

Each student is in one of two groups:

- **Immediate:** the chatbot points out a mistake in its next message.
- **Delayed:** the chatbot says nothing about mistakes during the chat and shows a report at the end.

Both groups use the same correction system. Only the timing differs.

### One message

```mermaid
flowchart TD
    A(["Student sends a message"]) --> B{"Longer than 250 characters,<br/>or without any letters?"}
    B -->|"Yes"| C["Says that it does not understand"]
    B -->|"No"| D["T5 corrects the message,<br/>using the last 300 characters of the chat"]
    D --> E{"Did T5 change<br/>anything?"}
    E -->|"No"| R["GPT-3 writes a reply"]
    E -->|"Yes"| F["ERRANT finds and classifies the mistakes"]
    F --> G{"Any mistakes left after ignoring<br/>spelling, nouns, capitals and 'other'?"}
    G -->|"No"| R
    G -->|"Yes"| H["Picks the first mistake and<br/>a random type of feedback"]
    H --> I{"Which group?"}
    I -->|"Immediate"| J["GPT-3 writes a reply"]
    J --> K(["Feedback and reply are shown"])
    I -->|"Delayed"| L["Saves the feedback for the report"]
    L --> R
    R --> M(["Reply is shown"])
```

The chat ends once the student has written more than 1,000 characters.

| Type of feedback | Example |
|---|---|
| Correct form (`corrective`) | It's better to say: "It is about three **women**" |
| Mistake (`informative`) | "~~woman~~" is incorrect |
| Both (`combined`) | "~~woman~~" is wrong. You should say: "It is about three **women**" |

### The whole study

```mermaid
flowchart TD
    A["Student signs up with an invited email address"] --> B["App looks up the student's group"]
    B --> C["Consent form and profile"]
    C --> D["Introduction chat"]
    D --> E["Dashboard: 12 chats in 4 weeks"]
    E -->|"At most one chat a day"| F["Chat"]
    F --> G{"Which group?"}
    G -->|"Delayed"| H["Report with the mistakes"]
    G -->|"Immediate"| I{"All 12 done?"}
    H --> I
    I -->|"No"| E
    I -->|"Yes"| J["Final test: find the mistakes in<br/>sentences from the student's own chats"]
    J --> K["Survey"]
    K --> L["Account is locked"]
```

### The parts of the app

```mermaid
flowchart LR
    S(["Student's browser"]) <--> F["Flask app<br/><code>webapp.py</code>, <code>user/</code>"]
    F <--> M[("MongoDB<br/>accounts, chats, scenarios")]
    F <--> B["Chat logic<br/><code>ben_v2.py</code>"]
    B --> T["T5 model<br/>corrects the message"]
    B --> E["ERRANT<br/><code>gramformer.py</code><br/>classifies the mistakes"]
    B <--> G["OpenAI API<br/>writes the replies"]
```

## Before you start

Two things stop the app from running as it is:

1. **A missing file.** `webapp.py` imports `update_error_db` and `get_final_assessment_sentences` from `error_db.py`, which is not in this repository. They collect each student's mistakes and pick the sentences for the final test. To try only the chat, remove that import and the `/final_assessment/` route.
2. **A retired model.** The study used `text-davinci-003`, which OpenAI has shut down. Set `gpt_model` in `webapp.py` to a model that works with the Completions API, or update `gpt_response` in `ben_v2.py` to a newer API. The answers will differ from those in the study.

## How to run

### What you need

- Python 3.8, for example through [conda](https://docs.conda.io)
- [MongoDB Community](https://www.mongodb.com/try/download/community), running on the same computer
- An [OpenAI API key](https://platform.openai.com/api-keys)

### 1. Install the packages

```bash
conda create -n chatbot python=3.8
```

```bash
conda activate chatbot
```

```bash
pip install -r requirements.txt
```

```bash
python -m spacy download en
```

`env.yml` (macOS on Intel) and `conda_env_export.yml` (Linux) are exports of our own setups, kept for reference.

### 2. Make the participant list

Save a CSV file with one row per person. Only these people can sign up.

| Column | Value |
|---|---|
| `_id` | Class: `A`, `B`, `C`, `D`, `admin` or `test`. The app expects at least one row for each. |
| `email` | Email address |
| `condition` | `immediate` or `delayed` |

This file holds personal data. Keep it out of the repository. Git ignores names that start with `allowed_emails` or `participants`.

### 3. Set the environment variables

| Variable | Value |
|---|---|
| `OPENAI_API_KEY` | Your OpenAI API key |
| `FLASK_SECRET_KEY` | A long random string that protects the login sessions |
| `ALLOWED_EMAILS_CSV` | Path or link to the participant list |
| `LOCKED_PASSWORD` | A long random string. Accounts get this password when the study is over, so that nobody can log in again. |

[.env.example](.env.example) shows the format. The app does not read that file by itself.

### 4. Check the chat topics

At start-up, the app loads the topics and opening messages from our published Google Sheet. [materials/scenarios.csv](materials/scenarios.csv) is a copy. To use your own, change the address in `webapp.py` and `update_db.py`. The dates decide when each week opens. The dates in `user/models.py` and `templates/dashboard.html` are from our study too.

### 5. Start the app

```bash
FLASK_APP=webapp.py flask run
```

Then open <http://localhost:5000>. The first start takes a while, because it downloads the T5 model.

For a real study, run the app behind a web server with HTTPS. We used `gunicorn` (`gunicorn --workers 1 wsgi:app`) with `nginx`. Use one worker, because the app keeps the running chats in memory.

## Personal data

The app stores names, email addresses, profiles and full chats in MongoDB, and writes chats and email addresses to the `logs` folder. The student's first name and messages are also sent to OpenAI. Tell participants about this, and delete or anonymise the data when you no longer need it. Git ignores the `logs` and `data` folders.

The consent form in `templates/profile.html` is the one from our study, without the name of the partner university. Replace it with your own.

## Files

| Path | Content |
|---|---|
| `webapp.py`, `wsgi.py` | The web app and its pages |
| `ben_v2.py` | The chatbot: checks each message, gives feedback and asks GPT-3 for a reply |
| `gramformer.py` | Finds and classifies mistakes, based on [Gramformer](https://github.com/PrithivirajDamodaran/Gramformer) |
| `dataset.py`, `update_db.py` | Load the topics and the participant list, and record the chats |
| `user/` | Sign-up, login and profiles |
| `templates/`, `static/` | The web pages |
| `materials/scenarios.csv` | Topics and opening messages of the 13 chats |
| `docs/` | The project page |

## Cite

> M. Kamelabad, A., Turano, B., Lundin, M., & Skantze, G. (2026). Personalized language learning with an LLM chatbot: effects of immediate vs. delayed corrective feedback. *Frontiers in Education*, 11, 1703664. https://doi.org/10.3389/feduc.2026.1703664

```bibtex
@article{kamelabad2026,
  title   = {Personalized language learning with an LLM chatbot: effects of immediate vs. delayed corrective feedback},
  author  = {{M. Kamelabad}, Alireza and Turano, Beatrice and Lundin, Mattias and Skantze, Gabriel},
  journal = {Frontiers in Education},
  volume  = {11},
  pages   = {1703664},
  year    = {2026},
  doi     = {10.3389/feduc.2026.1703664}
}
```

## Licence and funding

The code is available under [CC BY 4.0](LICENSE).

This project received funding from the European Union's Horizon 2020 research and innovation programme under the Marie Skłodowska-Curie grant agreement [No. 857897](https://doi.org/10.3030/857897).
