# Celeb Workout | Production playbook

The editor kit and ytceleb share this workflow. Start with the [production brief](../FINAL_ASSEMBLY_PROMPT.md) and [Phelps film breakdown](EDITING_CRAFT.md). Keep their copies identical in both repositories.

## 1. From idea to delivery

**Michael Phelps — The Last Stroke (Cinematic Mix)** runs 19:33. Plan around 20 minutes when earned. Build from timecoded interviews. Write original Brian narration that helps the viewer see a decision. Mark where a score swell carries a reaction, where only the recorded sound should remain and how the final image answers the opening.

| Stage | Decision | Evidence to keep |
|---|---|---|
| Select | Which viewer question can we answer better than the earlier uploads? | Comment examples, coverage limitations and a concrete scene |
| Research | Which claim could change the story? | Timecoded testimony, source links, dates and rights status |
| Script | Does each scene advance the question? | Scene order, original analysis and an ending that recalls the opening |
| Produce | Does each picture show the right person, action and time? | Narration takes, interview windows, cue sheet and edit list |
| Review | Can a viewer follow the argument and hear every word? | Preview, technical report, contact sheets, complete playback and listening notes |
| Copyright review | What did Studio flag on this revision? | [Private upload, repairs and recheck](COPYRIGHT_REVIEW.md) with evidence for each range and a separate earnings check |
| Deliver | Can the owner upload and another editor revise the film? | Master, upload kit and tested portable files |
| Learn | What held attention and what earned revenue? | Authorized Studio metrics and one measurable next test |

Use [tools by purpose](TOOLS.md), [growth and Shorts guidance](GROWTH_SHORTS_EVALS.md) and [historical channel analysis](CHANNEL_ANALYSIS.md). The production brief controls where older examples conflict. Shorts and release schedules depend on scope. No guide authorizes external actions on its own.

## 2. Choosing the next film

Treat the November channel snapshot as historical. Recheck current demand, recent uploads, requests and criticism. Compare like-aged videos. Test a role-led title when a role matters. A distinctive sports rivalry or career setback can carry a stronger story than a role name.

## 3. Upload kit

- Lead with the person and the contradiction. For example, “Michael Phelps Won With Flooded Goggles. Then He Lost by 0.05 Seconds.” Test one change against a comparable alternative.
- Give the first two description lines a specific question and the evidence viewers will see. Include accurate chapters from 00:00, primary sources, music credits, disclosure where applicable and a question connected to a scene.
- Deliver one finished cover and check it at 168×94. Add variants for a requested test. Use an actual face, meaningful object or documented moment. Before/after imagery requires evidence for both images. The Phelps cover pairs his face with the race image and “HE COULDN’T SEE”. Pick a new visual question for each episode. Measure results before drawing performance conclusions.
- Provide an English SRT and one related episode for the end screen. Review [growth guidance](GROWTH_SHORTS_EVALS.md) for eligible ad opportunities and optional Shorts. Never pad a film for a break.

## 4. Evals

### 4a. Before publication

Use the [two review passes](EDITING_CRAFT.md#two-review-passes). Use the [copyright review](COPYRIGHT_REVIEW.md) and keep the [claim history](CLAIM_HISTORY_TEMPLATE.csv) private. Block publication on unsupported claims, unresolved rights or missing playback sign-off. Report a local render separately from release approval. Check story clarity, timing, original analysis and readability. A shorter film, authentic SD material or a complete interview thought can be appropriate.

### 4b. Post-publish (from analytics at 48h, 7d, 28d)

| Metric | Target to start (replace with our 60th percentile after 6 weeks) |
|---|---|
| Views/day vs baseline (median of last 10 long-form) | >= 1.15 |
| CTR (impressions click-through) | 4-6% (third-party benchmark) |
| Average view percentage | compare against similar-length episodes; 30s retention >= 70% |
| Likes per 1k views | track trend week over week |
| Subs gained per 1k views | track trend week over week |
| RPM | track trend; health/fitness third-party range is $1.2-5 |
| Shorts viewed vs swiped away (Studio, manual) | >= 70% viewed |

---

## 5. The learning loop (how it gets better every week)

1. **Monday:** `python growth/weekly_tracker.py --token <token_youtube_celebworkout.pickle>` (public stats work with no token).
2. Fill `growth/video_tags.csv` for every new video: `id,title_formula,hook,thumb_style,celebrity_type,length_bucket`.
3. The report scores every new video against the baseline and every tag value against the others.
   A tag value with 3+ videos at median score >= 1.15 becomes the default. Keep 20% of slots for new ideas.
4. Inspect retention at the first interview, title, chapter changes, quiet passages and final callback. Record the three largest drops and what the viewer saw and heard in private review notes.
5. Feed `LESSONS.md` and the winning tags into next week's briefs and the script prompt.
6. Keep raw reports and private analytics local. Share only approved, non-sensitive lessons.



Use the [thumbnail tools](../growth/thumbnail/README.md) only within an authorized workflow. Review candidates locally before changing anything live.
