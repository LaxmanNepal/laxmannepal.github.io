# Computer Operator Study Data

The learning page reads JSON files from this folder. Keep the JSON files UTF-8 encoded.

## How to add content

1. Upload a JSON file into this folder.
2. Add its exact filename to the matching array in `catalog.json`.
3. Commit both files. The page loads the listed files automatically.

GitHub Pages is a static host, so the browser does not automatically discover every file in a folder. The catalog is the content manifest.

## Supported files and formats

### Subjective notes
```json
[
  {
    "id": "unique-id",
    "subject": "Computer Fundamentals",
    "topic": "Computer Introduction",
    "title": "Computer भनेको के हो?",
    "duration": "३ MIN READ",
    "summary": "छोटो व्याख्या यहाँ लेख्नुहोस्।",
    "points": ["मुख्य बुँदा १", "मुख्य बुँदा २"],
    "memoryTip": "याद गर्ने सूत्र वा ट्रिक"
  }
]
```

### Objective notes (flashcards)
```json
[
  {
    "id": "unique-id",
    "subject": "Computer Fundamentals",
    "question": "प्रश्न यहाँ लेख्नुहोस्?",
    "answer": "उत्तर",
    "explanation": "उत्तरको कारण वा थप व्याख्या"
  }
]
```

### Subjective exam
```json
[
  {
    "id": "unique-id",
    "subject": "Computer Fundamentals",
    "question": "विस्तृत उत्तर लेख्नुहोस्।",
    "marks": 5,
    "instruction": "उत्तर लेख्ने निर्देशन",
    "answerOutline": "उत्तरका मुख्य संकेत"
  }
]
```

### Objective exam
```json
[
  {
    "id": "unique-id",
    "subject": "Computer Fundamentals",
    "question": "सही विकल्प छान्नुहोस्?",
    "options": ["विकल्प A", "विकल्प B", "विकल्प C", "विकल्प D"],
    "answerIndex": 1,
    "explanation": "सही उत्तरको व्याख्या"
  }
]
```

Important: `answerIndex` is zero-based: A=0, B=1, C=2, D=3. Each file must contain a JSON array. Use a unique `id` for every item. Do not upload private or confidential information; GitHub Pages content is publicly accessible.
