# LLM-Generation of Developer Onboarding Documentation
The project is to evaluate the correctness and rework cost of LLM-generated developer onboarding documentation of a simple open source project by comparing it with existing human-written documentation.

---

## SafeHaven

**SafeHaven** is an open source project designed to be a crowdsourced disaster management platform.

---

## Project Result Recreation
Project files are located in `.proj_files/`

### Running the original project
```bash
# Clone the repository
git clone https://github.com/gaberoun/SafeHaven-LLM-docs

cd SafeHaven-LLM-docs
cd public

# Run index.html Locally
```

### Utilized LLMs 
**Claude Sonnet 5.5**: https://platform.claude.com/docs/en/models/sonnet-5-5/overview

**Gemini 4 Hydrogen**: https://aistudio.google.com/docs/models/gemini-4-hydrogen


### Points to remember
1. Copy the formulated prompt from `./proj_files/prompt.txt` and insert it into each model.  
2. Take note of the generation time before extract the generated Markdown file.
3. Use a text editor that marks document changes and previews Markdown files for easier tracking of revisions.