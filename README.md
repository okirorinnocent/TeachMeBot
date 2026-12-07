# TeachMeBot

A simple command-line chatbot that answers questions from a local knowledge base and learns new answers from you. When it cannot find a close match, you can provide an answer and the bot saves it for future conversations.

## Features

- Matches questions against saved questions using Python's standard-library fuzzy matching.
- Prompts you to teach it when it does not know an answer.
- Saves learned question-and-answer pairs to `knowledge_base.json`.
- Includes a starter set of example questions and answers.

## Requirements

- Python 3.10 or later
- No third-party packages required

## Run

Clone or download this repository, then run the chatbot from the project directory (where `knowledge_base.json` is located):

```bash
python main.py
```

On some systems, use `python3` instead:

```bash
python3 main.py
```

## Use

Type a question at the `You:` prompt. If the bot finds a sufficiently close saved question, it displays that answer. Otherwise, you can enter an answer to teach it or type `skip` to continue without saving one.

Type `quit` to end the conversation. Learned answers are written to `knowledge_base.json` and are available the next time you run the chatbot.

## Project files

- `main.py` — chatbot, question matching, and learning flow.
- `knowledge_base.json` — starter questions and answers, plus anything you teach the bot.

The knowledge base is a JSON object containing a `questions` array. Each entry has a `question` and an `answer`:

```json
{
  "questions": [
    {
      "question": "What is Python?",
      "answer": "Python is a programming language."
    }
  ]
}
```

You can edit this file directly to add or change answers. Keep the JSON valid and preserve the `questions` structure.

## Project name

**TeachMeBot** describes the project's core idea: a chatbot that can be taught new answers. The repository is currently named `morning`; this README uses the recommended project name.