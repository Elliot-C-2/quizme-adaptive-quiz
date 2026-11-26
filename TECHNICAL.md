# QuizMe: Technical Details

This page explains how QuizMe is built inside Bubble. For an overview of the app, see the [README](README.md).

---

## Data model

QuizMe stores its data in three Bubble data types.

**Content_Item:** one row of the content bank
- topic, subtopic, difficulty
- key_content: the facts sent to GPT
- sample_question, option_a to option_d, correct_option, explanation: a worked example
- source_reference, row_id

**Quiz:** one quiz session
- topic, starting_difficulty, current_difficulty, status (In Progress / Completed / Abandoned)
- score, questions_answered
- consecutive_correct, consecutive_wrong: used for adaptive difficulty

**Quiz_Response:** one answered question
- question_text, option_a to option_d, correct_option, explanation
- selected_option, is_correct
- question_number, difficulty_at_time
- links to its quiz, student and content_item

---

## Calling the OpenAI API

The app calls the OpenAI Chat Completions endpoint through Bubble's API Connector.

- The request includes the chosen content item's `key_content` as the course material GPT must use.
- The request sets `response_format: {"type": "json_object"}`, which makes GPT always reply with valid JSON.
- The system prompt tells GPT to return exactly these fields:

```json
{
  "question": "…",
  "option_a": "…",
  "option_b": "…",
  "option_c": "…",
  "option_d": "…",
  "correct_option": "A",
  "explanation": "…"
}
```

---

## Reading GPT's reply

Bubble can't read nested JSON fields directly from this reply, so a short JavaScript function parses it and sends the values back into a Bubble workflow:

```javascript
var obj = JSON.parse(properties.param1);
bubble_fn_js_parse_question({
  output1: obj.question,
  output2: obj.option_a + "|" + obj.option_b + "|" + obj.option_c + "|" + obj.option_d,
  output3: (obj.correct_option || "").replace(/[^A-Da-d]/g, "").toUpperCase().slice(0, 1),
  output4: obj.explanation
});
```

- The four options are joined with `|`, then split back into four fields in Bubble.
- `correct_option` is cleaned to a single capital letter (A–D), in case GPT adds extra text such as "Option B".

---

## Answering a question

Answering takes two steps: tapping an option only highlights it, and the **Submit** button does the scoring. Re-tapping an option is harmless, and all the scoring logic sits in one place.

When Submit is clicked, the workflow runs in this order:

| Step | What it does |
|---|---|
| 1 | Saves the chosen option and whether it was correct |
| 2 | If correct: adds 1 to score, adds 1 to the correct streak, resets the wrong streak |
| 3 | If wrong: adds 1 to the wrong streak, resets the correct streak |
| 4 | Medium → Hard, if 2 correct in a row |
| 5 | Easy → Medium, if 2 correct in a row |
| 6 | Medium → Easy, if 2 wrong in a row |
| 7 | Hard → Medium, if 2 wrong in a row |
| 8 | Clears the selected option for the next question |
| 9 | Shows the feedback screen |

**Why steps 4–7 are in this order:** Bubble runs the steps one after another. If "Easy → Medium" ran before "Medium → Hard", a single answer could jump a student from Easy straight to Hard. Checking the higher level first means difficulty only ever moves one level at a time.

The Submit button only works when no answer has been saved yet for that question, which stops a double-click from scoring the same question twice.

---

## Loading the next question

When **Next Question** is clicked:

1. If 10 questions have been answered, the quiz is marked complete and the summary screen opens.
2. Otherwise, the app searches for a content item in the same topic and current difficulty that **hasn't been used in this quiz**.
3. If there isn't one, it searches the same topic at any difficulty.
4. If there's still nothing, the quiz ends early.
5. The chosen item is sent to OpenAI, and the reply is parsed as described above.

---

## Screens

The app is a single page with four screens: topic selection, quiz, feedback and summary. Only one shows at a time, controlled by a page state called `active_screen_`.
