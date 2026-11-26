# Self-Guided AI Adoption

[Русская версия](README.ru.md)

Help a working professional learn to use AI by completing a task they already do. Start with one workflow and agree on a usable result, such as a reconciled register or a procedure the team can repeat. The kit is designed for small, informal pilots across different professions.

## The three objects

| Object | Used by | Purpose |
| --- | --- | --- |
| A. [Manager meta-prompt](manager-meta-prompt.md) | Manager | Interviews the manager and generates B and C from the same course plan. |
| B. [Student start page](demo/README.html) | Employee | Introduces the course through a familiar workflow and lets the employee prepare a personalized prompt or a continuation package. |
| C. [Student prompt](demo/student-prompt.md) | Employee and their AI tutor | Starts and runs the course in a fresh chat. It also works on its own. |

## Set up a course

1. Paste the entire manager meta-prompt into a fresh AI chat. Describe the role, recurring tasks, a representative workflow, target skills, available learning time, permitted tools and data, and the work products you need. A sanitized job description or existing procedure is enough to start.
2. Review the proposed course. Check that its mandatory rules reflect your policy and that each required work product has practical acceptance criteria. Confirm which language versions to generate. The programme groups concrete tasks around practical outcomes. Each set has inputs, steps, a work product and a check the employee can apply. The chat returns a matching HTML page and Markdown prompt for each selected language, as files or complete text to save.
3. Share the HTML and matching student prompt with the employee. The employee opens the page in a browser, optionally adds personal context, and pastes the full prepared prompt into a **fresh chat** in an approved tool. The employee can also start directly from the Markdown prompt.

The AI tutor picks a relevant task set, works through one task at a time and helps the employee check the output. The manager sets requirements and receives work products through the usual review process. The pilot needs no separate instructor, exam, certificate, or staff rating. Personal learning notes and screening responses stay with the employee.

## Move between chats

Ask the tutor for `EXPORT_STATE` after a meaningful work session. Save the full Markdown State Report locally. To resume, open a fresh chat and provide the **full Student Prompt**, the **latest State Report**, and any relevant work files or approved excerpts. The demo page can combine the prompt and report for you. Keep copies of any material the next chat will need. References alone give the tutor no access to a file.

The HTML runs locally without a server, account, or network requests. The external AI chat may require Internet access. Use organization-approved tools and inputs, retain normal review and sign-off, and share synthetic examples when the data rules are unclear. The demo makes no claims about time saved or improved performance.

## Try the demo

Download [README.html](demo/README.html) using GitHub’s raw-file download and open it in a browser. The demo has five task sets covering workflow mapping, reconciliation, source checks and delegation, moving to a fresh chat, and finishing and improving a project. Start with the synthetic reconciliation in T02 to find a missing document and an amount mismatch. Try the start flow, or paste the [standalone student prompt](demo/student-prompt.md) into a fresh chat. The [Russian demo](demo/README.ru.html) has the same course and state format.

## Related work

- Role-based practice and repeatable work routines informed the choice to start with a real work task. [Microsoft Learning Agent](https://learn.microsoft.com/en-us/viva/learning/learning-agent-overview) · [OpenAI Academy learning paths](https://openai.com/index/expanding-openai-academy-with-new-learning-paths/) · [Prompts for Champions](https://academy.openai.com/public/resources/3-prompts-champions)
- Bounded delegation, clear task descriptions and review informed the checks in the student prompt. [Anthropic AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations)
- Adaptive explanations, short questions and tutor-design prompts informed both conversations. [Mollick and Mollick, *Instructors as Innovators*](https://arxiv.org/abs/2407.05181) · [Microsoft Tutor Prompt](https://github.com/microsoft/prompts-for-edu/blob/main/Students/Prompts/Tutor.MD) · [Tutor Blueprint](https://bloom.study/ai-prompts/tutor-blueprint)
- Standalone browser files, outcome-first course generation and Markdown progress provided precedents for local delivery and portable state. Here the page starts the course, and the employee can carry a full state snapshot into an ordinary chat. [Tutor Builder](https://github.com/klauswong/tutor-builder) · [Anything-to-Course](https://github.com/lowwwbank/anything-to-course) · [Learning Coach Skill](https://github.com/cheng-dp/learning-coach-skill) · [Socrates Tutor](https://opencode.terrychan.org/mafasak1ng/socrates-tutor) · [Offline HTML AI Course](https://github.com/abedinm/ai-course-chatgpt)

[MIT License](LICENSE)
