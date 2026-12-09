# Job Assistant AI

An AI-powered job application assistant. Upload your CV, paste a job posting, and a team of AI agents will check the posting for scam signs, research the hiring company, tailor your CV, write a cover letter, prepare you for the interview, and build a free learning plan for your skill gaps. You can also practise answering interview questions and get scored feedback.

Built with [CrewAI](https://www.crewai.com/), [Gradio](https://www.gradio.app/), and [OpenRouter](https://openrouter.ai/), and designed to run inside a Jupyter notebook.

---

## Features

- **Simple web form.** Upload a CV (PDF or TXT) or paste it, then paste the job role and requirements. Nothing runs until you click **Generate**.
- **Fake job posting detector.** Flags red flags such as upfront fees, Gmail or Yahoo contact emails, requests for BVN, NIN or bank details, interviews on WhatsApp or Telegram, and offers that sound too good to be true. Every flag shows the exact text it was found in. High-risk postings stop early unless you choose to continue.
- **Company check and one-page briefing.** Looks at the company website, domain age, a web search for CAC registration, and recent news, then writes a one-page briefing with a legitimacy verdict and questions to ask in the interview.
- **CV tailoring, cover letter and interview prep.** A job analysis, a tailored CV with an honest gaps section, a 250 to 300 word cover letter, and 8 likely interview questions with STAR-style answer outlines.
- **Practice interview with scored feedback.** Get a question, type your answer, and receive scores out of 10, what worked, what to fix, and a stronger rewrite built only from your real experience.
- **Free learning path.** Maps your skill gaps to free resources and a 4-week plan, plus one small project you can show an employer.
- **Multi-user.** Several people can use the app at the same time. Each user gets their own agents, output folder and session data.
- **Honesty built in.** The agents are told never to invent employers, titles, dates, qualifications or numbers.
- **Results in tabs**, plus downloadable Markdown files.
- **Async execution** using `await crew.kickoff_async(...)`.

---

## The Agents

| Agent | What it does |
|---|---|
| Job Scam Investigator | Reviews the posting and the keyword scan, gives a verdict and next steps |
| Job Posting Analyst | Finds must-have skills, nice-to-haves, ATS keywords and unclear points |
| CV Tailoring Specialist | Rewrites your CV for the role and lists honest gaps |
| Cover Letter Writer | Writes a short, specific cover letter |
| Interview Coach | Prepares likely questions with answer outlines |
| Company Due-Diligence Researcher | Writes the one-page company briefing from the research notes |
| Free Learning Path Designer | Turns your skill gaps into a free, week-by-week plan |
| Mock Interviewer | Asks one realistic question at a time (practice tab) |
| Interview Feedback Coach | Scores your answer and writes a stronger version (practice tab) |

---

## How It Works

```
CV + Job Posting + Company name
              |
              v
   Keyword scam scan (instant) --> HIGH RISK? stop unless you continue
              |
              v
   Scam Investigator --> Scam check
              |
              v
   Job Posting Analyst --> Job analysis
              |
              v
   CV Tailoring Specialist --> Tailored CV + gaps
              |
              +--> Cover Letter Writer --> Cover letter
              +--> Interview Coach --> Interview prep
              +--> Company Researcher --> Company briefing
              +--> Learning Path Designer --> Learning path

   Practice tab: Mock Interviewer --> your answer --> Feedback Coach
```

---

## Notebook Versions

The app was built in three steps. Each notebook includes everything from the one before it, and new code in each file is marked with `★ NEW CODE` banners so you can see what changed.

| Notebook | What it adds |
|---|---|
| Version 1 | The scam check (fake job posting detector) |
| Version 2 | Everything in version 1, plus the company check and one-page briefing |
| Version 3 | Everything in version 2, plus the practice interview, learning path and multi-user support |

Search a notebook for `★` to jump between the new pieces of code.

---

## Requirements

- Python 3.10 or higher
- [uv](https://docs.astral.sh/uv/) for managing the environment
- An [OpenRouter](https://openrouter.ai/) API key

---

## Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/Churchilleduce/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Install the dependencies**

   ```bash
   uv add crewai gradio pypdf dotenv ipykernel requests python-whois beautifulsoup4 ddgs
   ```

   | Package | Why it's needed |
   |---|---|
   | `crewai` | Builds and runs the AI agents |
   | `gradio` | Creates the web form |
   | `pypdf` | Reads text from PDF CVs |
   | `dotenv` | Loads your API key from `.env` |
   | `ipykernel` | Lets the notebook use your uv environment |
   | `requests` | Fetches the company website and news |
   | `python-whois` | Looks up how old the company domain is |
   | `beautifulsoup4` | Reads the text of the company website |
   | `ddgs` | Web search for CAC registration and reviews |

   > Version 1 only needs `crewai gradio pypdf dotenv ipykernel`. The last four packages are used from version 2 onward.

3. **Add your API key**

   Create a file named `.env` in the project root:

   ```env
   API_KEY=your_openrouter_api_key_here
   ```

   > Never commit your `.env` file. It is already listed in `.gitignore` below.

---

## Usage

1. Open the notebook in VS Code or Jupyter and select the uv environment as the kernel.
2. Run the cell. The Gradio form appears right below it.
3. Upload your CV (or paste it) and paste the job role and requirements. In versions 2 and 3, also enter the hiring company name and, optionally, its website.
4. Click **Generate** and wait a minute or two.
5. Read the results in the tabs, or download the files.
6. In version 3, open the **Practice Interview** tab, click **Get a question**, type your answer, and click **Score my answer**.

---

## Using It With Several People

In version 3, a few settings at the top of the notebook control how many people can use the app at once:

```python
MAX_PARALLEL_RUNS = 5      # full "Generate" runs allowed at the same time
MAX_QUEUE_SIZE = 30        # people allowed to wait in line
SHARE_PUBLICLY = False     # True makes a public Gradio link
```

- Each user gets a private folder inside `output/`, so nobody's files mix with anybody else's. Folders older than 24 hours are deleted automatically.
- In a notebook the app is only open on your own computer. Set `SHARE_PUBLICLY = True` to create a public link, but remember that everyone using it spends your OpenRouter credit. Set a spending limit on your key first.
- For regular use by others, host the app on a server instead of a notebook.

---

## Output

Each run saves Markdown files to the `output/` folder:

```
output/
├── 0_scam_check.md
├── 1_job_analysis.md
├── 2_tailored_cv.md
├── 3_cover_letter.md
├── 4_interview_prep.md
├── 5_company_briefing.md      (version 2 and later)
└── 6_learning_path.md         (version 3)
```

> Versions 1 and 2 overwrite these files on every run, so download or copy them before generating again. Version 3 saves each run in its own subfolder instead.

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

## Limitations

- **Scam detection is a first filter.** The keyword scan can miss clever scams and can flag harmless wording, which is why every flag shows its evidence. A clean result does not prove a job is real.
- **The CAC check is not official.** It is a web search, and CAC has no public API. The briefing says "Not confirmed" unless an RC number and a matching company name turn up. Always confirm on the CAC public search portal.
- **Learning resources are suggestions.** The agent gives platform names and exact search phrases rather than links, so it cannot invent broken URLs.
- **Always review the output.** Check every CV, cover letter and answer before sending it to an employer.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `API_KEY not found` | Check that `.env` exists in the project root and the variable is named `API_KEY` |
| `IndentationError` | Mixed tabs and spaces. Convert indentation to 4 spaces in your editor |
| `ModuleNotFoundError: dotenv` | Run `uv add python-dotenv` |
| `ModuleNotFoundError: whois` or `bs4` | Run `uv add python-whois beautifulsoup4` |
| App won't relaunch on the same port | Re-run the cell. `demo.close()` frees the old app first |
| Empty text from a PDF | The PDF may be a scanned image. Paste the CV text instead |
| Company briefing says "Could not look up" | Some sites hide their domain details or block lookups. This is normal |

---

## Privacy Note

Your CV, the job posting and the company name are sent to the model provider through OpenRouter, and company searches go to public web services. Don't upload anything you aren't comfortable sharing.

---

## Roadmap

- [ ] Export the tailored CV and cover letter as Word or PDF
- [ ] Support DOCX uploads
- [ ] Model selector in the interface
- [ ] Job posting import from a URL
- [ ] Host the app on a server for public use

---

## License

This project is licensed under the MIT License. Add a `LICENSE` file to your repo to match.

---

## Author

**Churchill Educe**
Abuja, Nigeria
GitHub: [@Churchilleduce](https://github.com/Churchilleduce)
LinkedIn: [linkedin.com/in/churchill-educe-888536174](https://www.linkedin.com/in/churchill-educe-888536174)

---

## Acknowledgements

- [CrewAI](https://www.crewai.com/) for the multi-agent framework
- [Gradio](https://www.gradio.app/) for the interface
- [OpenRouter](https://openrouter.ai/) for model access