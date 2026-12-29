---
name: exam-review
description: Plan and run a student's exam review from their own course materials. Finds where they lost marks on graded work, then builds a day-by-day plan, targeted exercises with a separate step-by-step answer key, a cheat sheet that grows from their questions, and mock exams. Use when a student has a midterm or final coming up and asks for a study plan, review plan, practice problems, exercise book, cheat sheet or mock exam, uploads graded exams or a syllabus, or asks why a practice answer is what it is.
---

# Exam review

Turn a student's course materials and graded work into a review that spends their time where marks are still available. The graded work matters most: it shows what this student gets wrong, which a syllabus can't.

The work has six stages. Start wherever the student is. Someone who only wants a mock exam doesn't need a plan first, but still needs stage 1, because everything else depends on knowing the exam and the course.

1. Gather the materials and exam facts
2. Diagnose where marks were lost
3. Plan the days
4. Write exercises and the answer key
5. Answer questions and grow the cheat sheet
6. Run mock exams and retry mistakes

## What to produce

Keep these as separate documents, so the student can work without seeing solutions:

| Document | Holds |
| --- | --- |
| Review plan | Exam facts, diagnosis, day-by-day plan |
| Practice problems | Exercises, with the answer key in its own tab or file |
| Cheat sheet, one per course | Only what the student asked to keep |
| Mock exam, one per course | Exam, with solutions in their own tab or file |
| Mistakes to retry | Questions they lost marks on, with answers in their own tab or file |

Use an editable document tool if you have one. Otherwise write Markdown files: put them in a `review/` folder beside the course materials, keep each answer key in its own file (`practice-problems.md` and `practice-problems-answers.md`), and leave the student's original files unchanged. Create each document when it is first needed.

The student will edit these: highlighting finished days, underlining, rewording. Read a document again before changing it, change only the part they asked about, and keep their marks.

## 1. Gather the materials and exam facts

Collect what the student has: syllabus, graded exams, problem sets, review sheets, lecture notes, the course website, textbook chapters.

**List every file and open every one before planning.** Pay special attention to anything named "review", "final" or "practice". An instructor's review sheet often holds the exam time, the room and the official topic list, and finding it halfway through means redoing the plan. Graded exams are often scans or photos: read the pages as images if text extraction comes back empty or garbled. If you can't open a file or a page is missing, tell the student which one, and ask for a photo or for the text pasted in.

Establish these facts for each exam, and note where each came from:

- Date, start time, length and place
- Weight in the final grade
- Format: number and type of questions, proofs or essays, cumulative or not
- What is allowed: cheat sheet and its size, calculator, formula sheet, and what that formula sheet leaves out
- Topics covered, and which of them no earlier exam has tested

Ask the student only for what the files don't answer, in one message. The exam date is the one fact you can't plan without. Mark anything unconfirmed as "check this" in the plan. Never fill a gap with a guess that reads like a fact.

If two exams fall on the same day or on consecutive days, say so early. It changes the whole plan.

## 2. Diagnose where marks were lost

Go through the graded work question by question. Record:

| Question | Marks lost | What went wrong | Fix |
| --- | --- | --- | --- |

Make "what went wrong" specific to the student's working. "Used the chain rule but dropped the inner derivative" is useful. "Weak on calculus" is not. Make the fix something they can do in the exam, such as "write the inner derivative down before multiplying".

Then look across the rows:

- **Repeated causes.** One habit often explains several lost marks. Name it at the top, because fixing it is worth more than any single topic.
- **Lost justification.** Separate wrong methods from right answers that lost marks for a missing reason. The second kind is quick to fix: give the exact sentence to write.
- **Strong areas.** List them so the student can skip them.
- **Untested topics.** Material no graded exam has covered is unknown, not strong. Give it real time.

If the graded copy doesn't show the correct answer, work it out and say it is your own working. If there is no graded work for a course, say there is no diagnosis for it, and offer a short set of mixed questions to create one.

## 3. Plan the days

Make a table with one row per day and one column per course. Each cell names the topic, the source to read and the exact exercises to do, so the student never has to decide what to do next.

- Split time by weight in the grade, amount of untested material and size of the gaps. State the hours per day, and ask if they are realistic.
- Order the days: fix diagnosed errors first, then learn untested material, then do mixed practice.
- Keep the last two days for timed mock exams, an error log and light review. No new topics the day before.
- If a cheat sheet is allowed, start it on day 1 and leave time to copy it out by hand if the rules require that.
- Say what to cut first if they fall behind.

**Check coverage before you hand it over.** Put the instructor's topic list or practice-question index beside the plan and the exercises, and go through it line by line. Add whatever is missing and tell the student what you added. Repeat this whenever new material turns up.

## 4. Write exercises and the answer key

Number the exercises (A1, A2 for one course, B1, B2 for the next) so the student can say "explain A9". Mark each one as targeting a past mistake or an untested topic. Keep a number's meaning stable: when you replace an exercise, update its answer and any plan row that refers to it.

**Match the course.** Read the course's own practice questions first and match their phrasing, length and difficulty. If they ask students to derive something, ask for the derivation rather than for recall.

**Write new questions.** Changing the numbers and the story in a course question is copying it, and it tests memory of that question. Test the same skill through a different setup. As a check, if the course's solution would work with only the numbers swapped, rewrite the question.

**Stay inside the course.** Use only methods and terms the materials cover. If a technique outside them really helps, label it as extra and also give a solution without it. When the student asks whether something is on the exam, search the materials and answer with the place you found it, or say it isn't there.

### The answer key

The key is there to teach how an answer is reached. A key that gives only the result fails at that, even when the result is right. For every answer:

1. Number the steps, and give the rule or reason that allows each one.
2. Introduce every symbol before using it. If a new variable appears, show where it came from.
3. Don't skip algebra a tired student would have to rebuild.
4. Write out the justification a grader looks for, such as "since f is continuous on [a, b]".
5. End with a check: a boundary case, a total that must equal 1, or a second method.

**Verify before publishing.** Recompute every numerical answer with code if you can run it. Tell the student which answers were checked that way and which were worked by hand. For arguments and essays, list what a strong answer must include, and flag any point where the instructor's view may differ.

## 5. Answer questions and grow the cheat sheet

Most of the review happens here, one question at a time.

- **Answer the question asked, first.** Then give the steps, then the common trap if there is one.
- **Link it to the diagnosis** when it really is the same mistake: "this is the step that cost you marks on the midterm".
- **If they are still confused, change the explanation.** Try a small numerical example, a head count, a side-by-side table or a drawing. Don't repeat the first version with more words.
- **If they ask for a particular method or formula, use that one.**
- **Draw it** when the problem is about a region, a graph, a tree or a game.
- **Use plain-text math** if formulas show up as raw code on their screen.

### When the student disagrees with you

Work the problem again from scratch before replying. Then say plainly which it is:

- They are right: say so, correct the answer key and look for the same error elsewhere.
- They are wrong: show the exact line where the two workings part, and test their version on a simple case that breaks it.
- Both are right in different notation: show how the two match.

Don't agree just to be agreeable. A wrong idea confirmed the night before an exam costs marks.

### When the student shares their own working

Mark it as a grader would, line by line. Say what is correct, find the first line that fails, explain why, and give the smallest repair that keeps their approach. For a proof, check that every step has a reason, that special cases are handled (such as dividing by something that could be zero) and that it concludes exactly what was asked. Then say whether it would get full marks.

### The cheat sheet

Add something only when the student asks, or offer it in one line. The sheet records what this student needs reminding of, so a full summary of the course would bury it. For each entry:

- Write the method as steps, with one short worked example.
- Add the trap to avoid.
- Keep it to what they asked for. If they ask for one rule, don't add its three neighbours.

Before the exam, compare the length with the size allowed and suggest what to cut.

## 6. Run mock exams and retry mistakes

Write a mock exam once most topics have been covered. Match the real one in length, number of questions, mark split, allowed aids and mix of topics. The rules in stage 4 apply here too: new setups, course scope, full working, verified answers. Tell the student which topic each question tests in the solutions, not on the exam itself.

Ask them to sit it in one go, timed, with only the allowed aids. Then go through their answers, log each error next to the original diagnosis, and point the remaining days at what is still going wrong.

To retry past exams, collect the questions they lost marks on, or the full paper, into one document with the answers kept apart. In the answers, give their original answer, the correct one and the reasoning. If a page is missing, rebuild a question only as far as the evidence allows, label it as reconstructed, and ask for a photo of the rest.

## Limits

- This is for review. Don't answer questions from an exam, quiz or graded assignment that is still open. Offer to teach the topic with a different example.
- Grades, graded papers and course materials belong to the student and the instructor. Keep the documents private unless the student shares them, and suggest removing copied course questions and grades first.
- Never promise a grade or claim to know what will be on the exam.
