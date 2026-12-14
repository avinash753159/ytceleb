# Copyright review before release

Use this with the [production brief](../FINAL_ASSEMBLY_PROMPT.md) and [two review passes](EDITING_CRAFT.md#two-review-passes). The goal is to keep the story, timing and sound intact while resolving every affected section. Apply this process to each new film and recut. The owner's current instructions control the scope of external actions.

## 1. Prepare for a replacement before editing

- Give each shot and audio cue an ID. Record its source, source in/out, timeline in/out, frame rate, purpose, rights basis, commercial scope, territories, expiry, required credit and where the evidence is stored. Check embedded music separately. Resolve missing permissions or substitute material before upload.
- Look up previous claims against the underlying work in the team's private history. For an important scene with limited alternatives, plan a second way to tell it, such as an original diagram or independently licensed footage. A different uploader may be using the same work.
- Keep the editable timeline, clean picture, separate narration, interviews, music and effects, captions, chapter list and a copy of the exact master. Record its revision and SHA-256. Run both local review passes. A short clip, credit, crop, filter or speed change cannot establish permission.

## 2. Check a private upload

1. Confirm upload authorization for this film, the intended channel and the exact file. Check for a matching upload or unfinished transfer first. Resume or inspect an existing copy where possible. Leave existing public uploads alone.
2. For an authorized new review, upload as **Private** and verify the actual visibility. If a tool can only upload Unlisted, use a supported private workflow or stop at local delivery. Never assume an old script has the right default.
3. Wait for processing and [YouTube Studio Checks](https://support.google.com/youtube/answer/57407?hl=en) to finish. In Studio, inspect Content → Restrictions → Copyright → See details for the exact video. Check ad suitability and monetization separately where available. A successful transfer, an API processing result or a local scan alone leaves copyright review **pending**.
4. Record the channel, video ID, master hash, visibility, time checked, review result and restrictions privately. If Studio is unavailable, record what remains unverified. A screenshot can support a repair plan. Only report a clean result after checking the entire current revision.

## 3. Map every claim to the edit

Keep a private, shared history across episodes. Copy the [blank CSV](CLAIM_HISTORY_TEMPLATE.csv) outside both repositories. Keep the completed log, screenshots, review links, correspondence and license evidence out of public git.

- Record **one row per claim and time range**. Use a local claim key if Studio supplies no ID. Capture the work, claimants, match type, all displayed ranges, policy by territory, effect on earnings and product tagging, and evidence reference. Mark unseen fields unknown. Keep separate rows for overlapping claims. Log a clean check in the revision record even when there are no claim rows.
- From a screenshot, transcribe every visible line, including ranges split across lines. Verify the title, runtime and revision against the master. Flag cropped panels and missing endpoints. Confirm the full list in Studio before closing the review.
- Preserve the displayed times. Convert to timeline frames using the actual project timebase. Inspect both boundaries by eye and ear, including partial frames, fades, overlays and overlapping audio. Map every intersecting shot or cue and locate other uses of the same source. Count overlapping time only once when estimating the total repair duration.
- For each range, record what the viewer must understand, the proposed substitute, proof of permitted use, who verified it, the replacement revision and the next check result. Append new outcomes and retain prior evidence. Use history to prioritize review. An earlier clean check cannot license a source.

**Worked example.** A 9:45 film has one visual claim with ten separate ranges totaling 1:33. Create ten rows under one claim key. A 0:00–0:22 opening needs a new hook that fits the existing first line. A 1:19–1:48 explanation might need several new shots and a diagram. Watch each passage in context before choosing visuals. Preserve cleared audio and aim to return to the original cut on the same frame. Review all ten repairs, including the short ones.

## 4. Repair in the editable project

| Finding | Editorial action | Verify |
|---|---|---|
| Visual match | Replace the complete matched picture with original or appropriately licensed material that supports the same point. Preserve cleared audio and shot length where possible. | The same words still make sense over the new image. Check transitions and any repeated source frames. |
| Music or other audio match | Isolate the affected track. Replace the cue with cleared music or rebuild the sound. If embedded in an interview, obtain a cleared recording or use sourced original narration. | Listen for residual music, missing syllables, altered meaning, lost ambience and mismatched levels. |
| Picture and sound match | Rebuild both layers. Use an original explanation and a new visual sequence when needed. | Check factual accuracy, sync and the handoff to the next scene. |
| Licensed material flagged or match uncertain | Compare the precise use against the license and collect evidence. Escalate to the owner before any dispute or appeal. | Keep the issue open until its disposition is verified. Handle a takedown or strike separately. |
| Ad suitability or another restriction remains | Identify the separate reason shown in Studio. Record unknown or unavailable status explicitly. | A copyright check alone cannot establish earning eligibility. |

Default to local replacement. Avoid removing a whole narrated passage just to lose a few frames. [Studio edits](https://support.google.com/youtube/answer/2902117?hl=en) can be irreversible. Obtain specific approval before editing an existing upload, deleting a version, disputing a claim or accepting an unresolved restriction.

## 5. Recheck the exact release candidate

1. Export a new revision and hash. Rebuild the edit list, captions, chapter times, source records, credits and portable project from that revision. If timing changed, remap every later range. Inspect the repaired sections and adjoining cuts, repeat both review passes and compare the MP4 with the four stems.
2. Within the authorized review scope, upload the corrected file privately. [A new upload gets a new video URL](https://support.google.com/youtube/answer/55770?hl=en). Link it to the previous revision in the private log. Repeat the complete Studio check for all old and new claims. If an issue recurs, investigate the source or select a different cleared alternative. Stop and report blockers when no supported repair remains.
3. Hold release while checks, evidence, playback review or material restrictions remain unresolved. Record any owner-approved exception explicitly. Report the actual effect of each [claim](https://support.google.com/youtube/answer/6013276?hl=en), including regional blocks, diverted revenue and unavailable product tagging. Do not promise future clearance or earnings. Later claims remain possible.
4. For authorized Unlisted delivery, change the **same verified private upload** to **Unlisted**. Confirm channel, video ID, playback, restrictions, visibility and link again. Share only that link with the approved recipient when sending is authorized. Keep superseded uploads private unless directed otherwise. Public release requires separate authorization.

## Handoff record

Report the revision and duration, completed local checks, Studio check time, claims found and resolved, remaining restrictions by territory, monetization and product status, final visibility, verified link if authorized, and next action. Distinguish local completion, review pending, repair needed and verified delivery. Keep the full record private.
