# AI Features That Actually Matter

**Not gimmicks. Not auto-quiz generators. Real pedagogical leverage.**

## 1. Semantic Knowledge Graph

Automatically extract concepts from Drupal content and build a graph of relationships.

- Input: Lesson text, video transcripts, quiz questions
- Output: Concept nodes with edges (prerequisite, reinforces, applies)
- Use case: When a student struggles with "Neural Networks", AI identifies missing "Backpropagation" prerequisite and recommends remedial content.

## 2. Socratic Intervention Engine

Detect struggle from LRS signals (time-on-task, incorrect attempts, hesitation) and offer a hint – never the answer.

- Detectors: high time with no progress, rapid wrong answers, repeated failure, mid-lesson abandonment
- Actions: guiding question, simpler example, prerequisite review, micro-practice, escalate to instructor
- Prompt rule: LLM is forbidden to output the answer; must ask a Socratic question.

## 3. Teacher Copilot

Answer for instructors:
- "Which 12 students are at risk this week, and why?"
- "What is the shortest effective intervention for each?"
- "Which assignment instructions cause confusion?"

Powered by actools_views + AI inference over LRS data.

## 4. Semantic Course Debugger

AI scans a course before it is published and flags:
- Missing prerequisite explanations
- Cognitive jumps (too advanced too fast)
- Duplicate content
- Weak alignment between outcomes and assessments
- Inaccessible wording

## 5. Learner Memory Layer

A personal AI companion that remembers:
- What the learner misunderstood last week
- Which explanation style worked
- What goals they stated
- Which misconceptions recur

Stored as encrypted per-user concept mastery embeddings.

## 6. Simulation / Role-Play Assignments

AI-driven negotiation, clinical interview, sales call, or code review. Output is structured feedback tied to rubric criteria.

## Not Building (Yet)

- Autonomous high-stakes grading (e.g., denying a certificate)
- Opaque "adaptive learning" black boxes
- AI that replaces instructors