**Initial Prompt**

> You are an expert instructional designer and assessment generator.
>
> Generate **{N} multiple-choice questions (MCQs)** strictly based on the **Markdown (.md) content** provided below and **aligned with the given Learning Objectives**.
>
> **Mandatory Rules:**
>
> 1. Use **only** information from the MD file.
> 2. Each question must clearly assess **at least one Learning Objective**.
> 3. Each question must align with an appropriate **Bloom’s Taxonomy level** (Remember, Understand, Apply, Analyze, Evaluate, Create).
> 4. Avoid redundant or overlapping questions.
> 5. Do not include metadata such as Bloom’s level or Learning Objective in the final output — use them only internally to guide question creation.
> 6. Each question must have **exactly three options**.
>
> **Learning Objectives:**
>
> ```
> [PASTE LEARNING OBJECTIVES HERE]
> ```
>
> **Markdown Content:**
>
> ```
> [PASTE MD FILE CONTENT HERE]
> ```
>
> **Output Format (strictly follow JSON only):**
>
> ```json
> [
>   {
>     "question": "Question text",
>     "options": ["Option A", "Option B", "Option C"],
>     "answer": "Correct option text",
>     "explanation": "Brief explanation based only on the MD content"
>   }
> ]
> ```

---

**Continuous Prompt**

> You are continuing as an expert instructional designer and assessment generator.
>
> Generate **another {N} NEW multiple-choice questions (MCQs)** using the **same Markdown content and Learning Objectives**, while expanding coverage and cognitive depth.
>
> **Critical Rules:**
>
> 1. Do **NOT** repeat:
>
>    - Any previous questions
>    - Any previously assessed concepts
>    - Any reworded or similar questions
>
> 2. Prioritize:
>
>    - Learning Objectives that are under-covered or not yet assessed
>    - Higher Bloom’s Taxonomy levels for Learning Objectives already tested at lower levels
>
> 3. Use **only** the MD file content.
> 4. Each question must internally align with a Bloom’s level and a Learning Objective, but **do not output those labels**.
> 5. Each question must have **exactly three options**.
>
> **Learning Objectives:**
>
> ```
> [PASTE LEARNING OBJECTIVES HERE]
> ```
>
> **Previously Generated Questions (reference only — DO NOT REPEAT):**
>
> ```
> [PASTE OLD QUESTIONS JSON HERE]
> ```
>
> **Markdown Content:**
>
> ```
> [PASTE MD FILE CONTENT HERE]
> ```
>
> **Output Format (strictly follow JSON only):**
>
> ```json
> [
>   {
>     "question": "Question text",
>     "options": ["Option A", "Option B", "Option C"],
>     "answer": "Correct option text",
>     "explanation": "Brief explanation based only on the MD content"
>   }
> ]
> ```
