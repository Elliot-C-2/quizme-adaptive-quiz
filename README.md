# QuizMe: Adaptive AI Quiz App

QuizMe is a quiz web app that uses the OpenAI API to generate multiple-choice questions for students to revise with. It changes the difficulty as you play: get 2 questions right in a row and the questions get harder; get 2 wrong in a row and they get easier.

Built with Bubble (a no-code web app builder) and the OpenAI API, as a team project for the module **EP0413 Building Generative AI-Powered Chatbots** at Singapore Polytechnic (2026).

**Team:** Elliot Chang, Jack Lai

---

## Demo

<!-- To show the video here: edit this file on github.com and drag demo/quizme-demo.mp4 onto this line. -->

[Watch the demo video](demo/quizme-demo.mp4) (about 7 minutes, no sound, with on-screen captions)

The video shows a full 10-question quiz, the difficulty going up after 2 correct answers and down after 2 wrong answers, the end-of-quiz screen, and starting a new quiz on a different topic.

| Pick a topic | Answer a question | Get feedback | See your score |
|---|---|---|---|
| ![Topic selection](screenshots/1-topic-selection.png) | ![Question](screenshots/2-question.png) | ![Feedback](screenshots/3-feedback.png) | ![Quiz complete](screenshots/4-quiz-complete.png) |

---

## The problem

Students revising for tests often re-read their notes, which doesn't show them what they don't know yet. Practice worksheets are the same difficulty for everyone, and they rarely explain why an answer is right or wrong.

QuizMe tests you actively, adjusts to how well you're doing, and explains every answer.

---

## Features

- **4 topics:** Physics, Chemistry, Biology, and Gen AI & Chatbot Tech
- **3 difficulty levels:** Easy, Medium and Hard. You choose where to start.
- **Adaptive difficulty:** 2 correct answers in a row moves you up one level; 2 wrong answers in a row moves you down one level.
- **AI-generated questions:** every question is written by GPT at the moment you play.
- **Grounded in a content bank:** GPT writes each question from facts in our own 64-row content bank, not from its general knowledge. This keeps the questions accurate and on-topic.
- **Instant feedback:** after each answer you see whether you were right, the correct answer and an explanation.
- **No repeated questions** within a quiz.
- **10 questions per quiz**, then a summary screen with your score and options to retry the topic or choose a new one.

---

## How it works

```
1. You pick a topic and a starting difficulty
           |
2. The app picks an unused fact from the content bank
   that matches your topic and current difficulty
           |
3. That fact is sent to the OpenAI API with instructions
   to write one multiple-choice question about it
           |
4. GPT replies in a fixed JSON format:
   question, options A-D, correct answer, explanation
           |
5. A short JavaScript function reads the JSON and
   the question appears on screen
           |
6. You answer -> the app scores it, updates your streak
   and moves the difficulty up or down if needed
           |
7. Repeat until 10 questions are done -> summary screen
```

If every fact at your current difficulty has already been used, the app takes an unused fact from another difficulty level in the same topic. If none are left, the quiz ends early.

---

## The content bank

The questions come from a content bank that we wrote ourselves: [`content-bank/QuizMe_Content_Bank_v2.csv`](content-bank/QuizMe_Content_Bank_v2.csv)

| Topic | Rows | Subtopics |
|---|---|---|
| Gen AI & Chatbot Tech | 28 | 10 |
| Physics | 12 | 4 |
| Chemistry | 12 | 4 |
| Biology | 12 | 4 |
| **Total** | **64** | **22** |

Each row has a topic, subtopic, difficulty, the key facts that GPT is given, one fully worked example question, and the source it was checked against. The Gen AI & Chatbot Tech facts come from the EP0413 module lessons.

---

## Tools used

- **Bubble:** user interface, database and workflows
- **OpenAI Chat Completions API:** question generation, using JSON mode so every reply has the same structure
- **JavaScript:** reads GPT's JSON reply and passes it back into Bubble
- **Excel / Google Sheets:** building and checking the content bank

---

## Technical details

For the data model, the expected JSON format, the parser code, and the order of the scoring and difficulty steps, see [`TECHNICAL.md`](TECHNICAL.md).

---

## Notes

- Bubble apps can't be exported as source code, so this repository holds the documentation, demo, screenshots and content bank, not the app itself.
- The app is no longer live: the OpenAI API key used during the module has been retired.
