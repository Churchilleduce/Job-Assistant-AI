# Job Assistant AI

An AI-powered tool that tailors your CV to a specific job. Upload your CV, paste the job posting, and a team of AI agents will produce a job analysis, a tailored CV, a cover letter, and interview prep, all in one click.

Built with [CrewAI](https://www.crewai.com/), [Gradio](https://www.gradio.app/), and [OpenRouter](https://openrouter.ai/), and designed to run inside a Jupyter notebook.

---

## Features

- **Simple web form.** Upload a CV (PDF or TXT) or paste it, then paste the job role and requirements. Nothing runs until you click **Generate**.
- **Four specialised AI agents** working one after another:
  | Agent | What it does |
  |---|---|
  | Job Posting Analyst | Finds must-have skills, nice-to-haves, ATS keywords and red flags |
  | CV Tailoring Specialist | Rewrites your CV for the role and lists honest gaps |
  | Cover Letter Writer | Writes a short, specific 250 to 300 word letter |
  | Interview Coach | Prepares 8 likely questions with STAR-style answer outlines |
- **Honesty built in.** The agents are told never to invent employers, titles, dates, qualifications or numbers.
- **Results in tabs**, plus downloadable Markdown files.
- **Async execution** using `await crew.kickoff_async(...)`.

---

## How It Works

```
CV + Job Posting
       |
       v
 Job Posting Analyst --> Job analysis
       |
       v
 CV Tailoring Specialist --> Tailored CV + gaps
       |
       +--> Cover Letter Writer --> Cover letter
       |
       +--> Interview Coach --> Interview prep
```

---

## Requirements
- Python 3.13 or higher
- [uv](https://docs.astral.sh/uv/) for managing the environment
- An [OpenRouter](https://openrouter.ai/) API key

---

## Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Install the dependencies**

   ```bash
   uv add crewai gradio pypdf dotenv ipykernel
   ```

   | Package | Why it's needed |
   |---|---|
   | `crewai` | Builds and runs the AI agents |
   | `gradio` | Creates the web form |
   | `pypdf` | Reads text from PDF CVs |
   | `dotenv` | Loads your API key from `.env` |
   | `ipykernel` | Lets the notebook use your uv environment |

3. **Add your API key**

   Create a file named `.env` in the project root:

   ```env
   API_TOKEN=your_openrouter_api_key_here
   ```

   > Never commit your `.env` file. It is already listed in `.gitignore` below.

---

## Usage

1. Open the notebook in VS Code or Jupyter and select the uv environment as the kernel.
2. Run the cell. The Gradio form appears right below it.
3. Upload your CV (or paste it) and paste the job role and requirements.
4. Click **Generate** and wait a minute or two.
5. Read the results in the tabs, or download the files.

---

## Output

Every run saves four Markdown files to the `output/` folder:

```
output/
├── 1_job_analysis.md
├── 2_tailored_cv.md
├── 3_cover_letter.md
└── 4_interview_prep.md
```

> Each run overwrites the previous files, so download or copy them before generating again.

---

## Configuration

You can change the model in the `LLM(...)` setup:

```python
llm = LLM(
    model="openrouter/openai/gpt-4o-mini",
    api_key=token,
    base_url="https://openrouter.ai/api/v1",
    temperature=0.3,
)
```

Swap `model` for any model available on OpenRouter. A lower `temperature` gives more consistent results.

---

## Project Structure

```
.
├── your_notebook.ipynb   # Main app (agents, tasks and Gradio UI)
├── output/               # Generated files (created automatically)
├── .env                  # Your API key (not committed)
├── .gitignore
├── pyproject.toml
└── README.md
```

---

## Recommended `.gitignore`

```gitignore
.env
.venv/
output/
__pycache__/
.ipynb_checkpoints/
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `API_TOKEN not found` | Check that `.env` exists in the project root and the variable is named `API_TOKEN` |
| `IndentationError` | Mixed tabs and spaces. Convert indentation to 4 spaces in your editor |
| `ModuleNotFoundError: dotenv` | Run `uv add python-dotenv` |
| App won't relaunch on the same port | Re-run the cell. `demo.close()` frees the old app first |
| Empty text from a PDF | The PDF may be a scanned image. Paste the CV text instead |

---

## Privacy Note

Your CV and the job posting are sent to the model provider through OpenRouter to generate the results. Don't upload anything you aren't comfortable sharing, and always review the output before sending it to an employer.

---

## Roadmap

- [ ] Export the tailored CV and cover letter as Word or PDF
- [ ] Support DOCX uploads
- [ ] Model selector in the interface
- [ ] Job posting import from a URL

---

## License

This project is licensed under the MIT License. Add a `LICENSE` file to your repo to match.

---

## Author

**Churchill Educe**
Abuja, Nigeria
GitHub: [@your-username](https://github.com/Churchilleduce)
LinkedIn: [linkedin.com/in/your-profile](https://www.linkedin.com/in/churchill-educe-888536174/)

---

## Acknowledgements

- [CrewAI](https://www.crewai.com/) for the multi-agent framework
- [Gradio](https://www.gradio.app/) for the interface
- [OpenRouter](https://openrouter.ai/) for model access