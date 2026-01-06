# Premium MCQ Quiz Generator

A modern, glassmorphism-inspired MCQ quiz generator that allows users to create and take quizzes by pasting a JSON configuration.

## Support for Explanations

The generator now supports an optional `explanation` field for each question. This explanation is displayed to the user after they select an answer, providing context and helping with the learning process.

## JSON Format Example

```json
[
  {
    "question": "Which animal is known as the king of the jungle?",
    "options": ["Tiger", "Lion", "Elephant"],
    "answer": "Lion",
    "explanation": "The Lion is often referred to as the king of the jungle because of its strength, majesty, and position at the top of the food chain in its habitat."
  },
  {
    "question": "What is the capital of Japan?",
    "options": ["Beijing", "Seoul", "Tokyo"],
    "answer": "Tokyo",
    "explanation": "Tokyo has been the capital of Japan since 1868, when the Emperor moved there from Kyoto."
  },
  {
    "question": "What is 2 + 2?",
    "options": ["3", "4", "5"],
    "answer": "4",
    "explanation": "Basic arithmetic: 2 + 2 equals 4."
  }
]
```

## JSON Schema

Use this schema to validate your quiz data:

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "MCQ Quiz Data",
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "question": {
        "type": "string",
        "description": "The question text."
      },
      "options": {
        "type": "array",
        "items": {
          "type": "string"
        },
        "description": "An array of possible answers.",
        "minItems": 2
      },
      "answer": {
        "type": "string",
        "description": "The exact string match of the correct option."
      },
      "explanation": {
        "type": "string",
        "description": "An optional explanation shown after an answer is selected."
      }
    },
    "required": ["question", "options", "answer"]
  }
}
```

## Features

- **Modern UI**: Beautiful glassmorphism design with a premium feel.
- **Responsive**: Works on desktop and mobile devices.
- **Immediate Feedback**: Shows whether the answer is correct or incorrect instantly.
- **Explanations**: Provides context for each answer to enhance learning.
- **Progress Tracking**: Visual progress bar to see how far you are in the quiz.
- **Score Summary**: Detailed result screen with a performance-based message.
