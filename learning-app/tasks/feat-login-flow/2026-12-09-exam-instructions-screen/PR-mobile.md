# 2026-12-09 - exam-instructions-screen (mobile)

## Summary

Before this change, tapping Start on a mock exam showed a small confirm popup and the timer started straight away, so students never saw the exam rules. This PR adds an Exam Instructions screen that opens before every new attempt. It shows the general instructions and each subject's instructions as cards, with the steps laid out on a numbered timeline, and the exam only starts (and the clock only runs) when the student taps Start exam. The same screen is used for Retake on the result screen. The header shows just the exam name on one line, and the step numbers are always 1, 2, 3 in order, even when the text from the server repeats a number.

Resuming an exam that is already in progress still goes straight back in. All 200 tests pass, type check and lint are clean. This was checked with automated tests only, not on a device or against a live backend (see Test plan).

## What changed

### learning-app (mobile)
| File | Change |
|---|---|
| `src/app/mock-exams/instructions/[examId].tsx` (new) | The instructions screen. Back button, exam name on one line, a notice that the timer starts on Start, the instruction cards, and the Start exam button. If the instructions fail to load, the student can retry or start anyway. |
| `src/components/mock-exam/instruction-list.tsx` (new) | Shows the general cards first, then one card per subject item. Subjects with no items are skipped. |
| `src/components/mock-exam/instruction-block.tsx` (new) | One card: title, intro text, numbered steps, and the topic chip. Text with no steps is shown as plain markdown. |
| `src/components/mock-exam/instruction-step.tsx` (new) | One row on the timeline: yellow number badge, a line to the next one, then the title and text. |
| `src/components/ui/markdown-body.tsx` (new) | Renders markdown in the app's fonts and colours. |
| `src/utils/instruction-steps.ts` (new) | Splits instruction markdown into an intro and steps. Steps are numbered by position. |
| `src/services/mock-exam-api.ts` | New `getExamInstructions`, `hasNoInstructions` and the instruction types. |
| `src/hooks/use-mock-exam.ts` | New `useExamInstructions` query hook. |
| `src/utils/exam-format.ts` | New `compactMinutes` helper (see Notes). |
| `src/app/mock-exams/index.tsx` | Start on a new exam now opens the instructions screen instead of the confirm popup. Resume is unchanged. |
| `src/app/mock-exams/result/[attemptId].tsx` | Retake exam now opens the instructions screen. The old start call, loading state and error text were removed because the instructions screen does that now. |
| `package.json` | Added `react-native-markdown-display`. |
| `yarn.lock` | Lockfile update for the new package. |
| `__tests__/utils/instruction-steps.test.ts` (new) | Tests for the step parser and `compactMinutes`. |
| `__tests__/components/instruction-components.test.tsx` (new) | Tests for the four new components. |
| `__tests__/hooks/use-exam-instructions.test.tsx` (new) | Tests for the query hook. |
| `__tests__/screens/exams/mock-exam-instructions.test.tsx` (new) | Tests for the screen. |
| `__tests__/screens/exams/mock-exam-screens.test.tsx` | Updated for the new Start and Retake flow. |
| `__tests__/services/domain-apis.test.ts` | New case for the instructions request. |
| `__tests__/setup/fixtures.ts` | New instruction fixtures. |

## Why

Students were starting a timed exam without reading the rules, and the popup only said the question count and that the timer starts. The real work was the timeline layout, because the instructions come from the server as markdown and have to be split into steps. Getting the data is one small request.

## How

**Instructions screen**: It loads the exam list and the instructions for the exam id. Start exam calls the same start request as before and then replaces the screen with the exam, so Back never returns to the instructions mid-exam.

**Step parsing**: A step starts at a heading (`## Title`) or a line that is all bold (`**Title**`, `1. **Title**`). Everything until the next title is that step's text. Bold inside a normal sentence is not treated as a step. Text with no titles is shown as plain markdown.

**Step numbers**: Badges use the step's position, not the number typed in the text. The server text had several steps starting with "1.", which showed a column of 1s. Position numbering fixes that for any text.

**Header**: Only the exam name, on one line, cut off with "..." if it is too long. The question count and time chip was removed.

## Decisions made

**Number by position, not by the typed number.** The real data repeats numbers, so the typed number is ignored. The cost is that if an author deliberately numbers steps 1, 3, 5 they will show as 1, 2, 3, which is what we want for students.

**Skip the confirm popup.** The instructions screen already says the timer starts on Start, so the old popup would be asking twice.

**Retake goes through the instructions too.** A retake is a new attempt with a new clock, so it is treated the same as a first start.

## Notes

- **A badge on "General Exam Instructions" is not removed on purpose.** If the general block's heading is itself a step in the text, it gets badge 1 and the next step gets 2. If you want it shown as a plain heading with no badge, that is a small follow up.
- `compactMinutes` is no longer used by the screen after the header chip was removed. It is still exported and tested, so it can be deleted if nobody else wants it.
- Instruction text is whatever the server sends in `body`. I did not check the backend endpoint `/student/mock-exams/:examId/instructions` in this task.

## Next steps

- Decide whether to delete `compactMinutes` or keep it for tight spaces.
- Decide whether the general block's title should show as a plain heading with no badge.

## Test plan

**Automated tests (all passing, 200 tests in 31 suites):**
- [x] `__tests__/utils/instruction-steps.test.ts`: steps from numbered bold titles with nested bullets, headings with numbers inside, and steps numbered by position (a "3." heading shows as 1).
- [x] `__tests__/components/instruction-components.test.tsx`: card with steps and topic, plain markdown with fallback title, step row, and list order with empty subjects skipped.
- [x] `__tests__/hooks/use-exam-instructions.test.tsx`: loads and caches the instructions, and reports an error when the request fails.
- [x] `__tests__/screens/exams/mock-exam-instructions.test.tsx`: shows general and subject cards, the question count chip is gone, the exam starts only on Start, no-instructions message, retry or start anyway on load error, start error, and exam not found.
- [x] `__tests__/services/domain-apis.test.ts`: instructions request URL and `hasNoInstructions`.
- [x] `__tests__/screens/exams/mock-exam-screens.test.tsx`: Start and Retake open the instructions screen.
- [x] Type check (`npx tsc --noEmit`): no errors.
- [x] Lint (`npx expo lint`): no errors or warnings printed.

**Manual checks (local):**
- [ ] Visual check of the header and step numbers after the latest changes - not done by me, the tests cover the text but not the look. Please check on a device before merging.
- [ ] Full flow against a live backend (Start, then exam, then result, then Retake) - not run in this task, the screen tests cover it with mocked data.
- [ ] iOS - not run, only Android was open.
