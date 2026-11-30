## AI Prompt

<Context>
I am a first-semester student in the CPA (Computer Programming and Analysis) program at Seneca Polytechnic.

I am working on a team project for a course called CEP (Essential Tooling for Programmers) with two teammates.

<Task>
I need you to evaluate our project based on the professor's grading rubric, our GitHub repository, and our presentation video.
[YouTube link]: https://youtu.be/3Qrcq-WUHts?si=dEgGiGvtcPBLjv-X
[GitHub repo Link]: https://github.com/keyun5528/Group9-Project2

Please provide a score for each category, an overall suggested grade, specific strengths, and areas for improvement.

The AI evaluation and reflection sections have not been completed yet. Therefore, please ignore the ai-evaluation and reflection folders, as well as the reflection.md file in the main branch.

We still need to complete these two sections before submitting our work. Some issues remain open, and some branches have not yet been merged into main. Please do not deduct marks simply because these tasks are still incomplete.

[Grading Rubric (each category is worth 25 points, total out of 50):]

Content & Presentation (25 points)

Is the AI topic recent (within the last 6–12 months)?
Is the information accurate and well-explained in simple, clear language?
Is the video organized and within the 2:30–3:00 minute time limit?
Does the group explain why this AI topic matters to society?
Does the video end with a thoughtful discussion question?
Do all team members participate in the video?

GitHub Collaboration (25 points)

Is the repository organized and easy to navigate?
Did all team members make commits?
Are GitHub Issues, branches, and pull requests used?
Does the README contain all required information (team names, topic summary, YouTube link, discussion question, sources)?
Is the Discussion board used for team communication or peer responses?

<Format>
1. Show me the scores for Content & Presentation and GitHub Collaboration.
2. Show me the overall suggested grade.
3. Identify the specific strengths of our project.
4. Identify the areas for improvement.

<Constraints>
Make sure you access our repository and thoroughly review its files, branches, issues, commits, pull requests, and Discussion board.

Also, access the YouTube link and watch our presentation. Review the presentation and each team member's script.

Please base your evaluation on our actual work and provide specific evidence to support your scores. If any content cannot be accessed, clearly mention it rather than making assumptions.

# AI Evaluation of Presentation Video and GitHub Repository (AI-2: Claude)

**Project:** Google SynthID Detector: Expanding AI Content Verification to the World
**Team:** Group 9 (Muhammed Awwal Damilare Alimi, Keyun Fu, Indra Nara Rudianto)
**Rubric:** Content & Presentation (25) + GitHub Collaboration (25) = 50

## Scope of Review
Reviewed: README, SOURCES.md, repository structure, all three presentation scripts
(part1/part2/part3), research-notes folder listing, Issues (14 total: 9 closed,
5 open), Pull Requests, Discussions (5 threads), and the Contributors list.
Not reviewed: the YouTube video itself (the AI could not access it). Video length,
delivery, audio/visual quality, and speaker participation on screen were therefore
not verified and were judged only from the scripts and README.
Per instructions, the incomplete `ai-evaluation` and `reflection` work, the open
issues for those tasks, and unmerged branches were NOT counted against the team.

## Scores

| Category | Score |
|---|---|
| Content & Presentation | **21 / 25** |
| GitHub Collaboration | **22 / 25** |
| **Overall suggested grade** | **43 / 50 (86%)** |

## 1. Content & Presentation (21 / 25)

| Rubric question | Assessment |
|---|---|
| Recent topic (6-12 months)? | Yes. SynthID Detector expanded globally on October 7, 2026, only weeks ago. Excellent. |
| Accurate and clearly explained? | Mostly. Facts match reputable coverage (partner-only detection by Google, OpenAI, NVIDIA, Kakao; no watermark does not prove human-made; edits can weaken watermarks). Some wording is technical (see below). |
| Organized, 2:30-3:00? | Well organized into three parts with natural transitions ("So how does SynthID actually work?" / "So, what does this mean for ordinary users and society?"). The scripts total roughly 400-450 words, which fits about 2:45-3:00 at a normal pace. Actual length not verified. |
| Why it matters to society? | Yes. Part 1 covers the trust crisis, deepfake scams and misinformation; Part 3 covers the benefit to ordinary users and its limits. Part 3's societal discussion is short and could go deeper. |
| Thoughtful closing question? | Yes. "If AI-generated content has no detectable watermark, should we automatically trust it as real?" is delivered at the end of Part 3 and follows directly from the limitation explained in Part 2. |
| All members participate? | Scripts exist for all three members (Parts 1, 2, 3) and the README assigns each a part. On-screen participation not verified. |

**Why not full marks:**
- Part 1 is written as bullet notes with grammar slips (for example "it's images,
  videos, and voices" and "from humans'"), so it may sound less natural when spoken
  than Parts 2 and 3.
- Part 2 uses terms a general audience may not know ("secret key," "spectrogram")
  without a simple analogy.
- Part 3 cites a Full Fact report of real images being wrongly flagged, but that
  source is not listed in the README or SOURCES.md.
- Video length and delivery could not be verified.

## 2. GitHub Collaboration (22 / 25)

| Rubric question | Assessment |
|---|---|
| Organized and easy to navigate? | Yes. Clear folders (`presentation-materials`, `research-notes`, `ai-evaluation`, `reflection`) with the slides (.pptx) and three part scripts in `presentation-materials` and three research notes in `research-notes`. Minor redundancy: `reflection.md` at root plus a `reflection/` folder. |
| All members committed? | Yes. Contributors shows three members (keyun5528, IndraNara, muhawwally-sys). Commit messages show per-part work (e.g., "completed the first part...", "Added research notes for part 2", "Completed the script and research note of part 3"). Exact commit counts per member were not checked. |
| Issues, branches, pull requests? | Strong. 14 issues (9 closed), organized by task and labeled (documentation, presentation, planning, research, recording). Per-member branches such as `part2-Nara` and `part3-keyun` merged via pull requests (e.g., PR #18, PR #26). |
| README complete? | Yes. Team names and student numbers, topic, summary, YouTube link, discussion question, team contributions, and five sources with "Used for" notes. |
| Discussion board used? | Yes for team communication: 5 threads (topic brainstorming, presentation structure, updates, recording/presenting, reliable sources) with replies from teammates. No peer-response threads were visible. |

**Why not full marks:**
- Repository "About" section is empty (no description or topics).
- Issues were mostly opened by two members, and the work was concentrated in the
  final days, with many commits within the last 12 hours before review.
- No visible peer-response activity on the Discussion board.
- The Full Fact source used in the script is missing from the README sources.

## Strengths
1. Timely, highly relevant topic (October 2026 global launch) with clear societal
   importance.
2. Balanced, accurate coverage: explains both what SynthID does and where it fails
   (partner-only detection, edits, paraphrasing, removal tools).
3. Excellent, thought-provoking closing question tied directly to the main limitation.
4. Well-structured three-part flow with clear transitions and clear roles.
5. Complete README that satisfies every required element, plus a dedicated
   SOURCES.md with a purpose note for each source.
6. Professional GitHub workflow: labeled issues, feature branches, merged pull
   requests, and active use of Discussions for planning and communication.
7. Honest source handling (the watermark-removal claim is labeled as not confirmed
   by Google).

## Areas for Improvement
1. Rewrite Part 1 as full spoken sentences and fix grammar so it flows like Parts 2
   and 3.
2. Add a simple analogy in Part 2 (for example, an invisible signature hidden in the
   content) in place of "secret key" and "spectrogram" wording.
3. Expand the societal-impact section slightly (who benefits: journalists, schools,
   everyday users; who is still at risk).
4. Add the Full Fact article to README and SOURCES.md so every claim in the video is
   traceable.
5. Fill in the repository About section (short description and topics such as
   `synthid`, `ai-watermarking`, `ai-detection`).
6. Remove the duplicate reflection file/folder and tidy the root of the repository.
7. Spread commits and issue creation more evenly across all three members and over a
   longer period.
8. Add a Discussion post that shares the discussion question and invites responses.
9. Confirm the video runs between 2:30 and 3:00, all three members appear or speak,
   and it ends on the discussion question.
