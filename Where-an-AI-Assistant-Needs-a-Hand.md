# Where an AI Assistant Needs a Hand

**Applied Intelligence Academy | Field Note 001 | December 2026**

## At a glance

| Task | What the AI handled | Where a person stepped in | Bottom line |
| --- | --- | --- | --- |
| Starbucks | Placed two authorized coffee orders. | Darrell picked up both orders. | Two other attempts ended without an order or a charge. |
| Walmart | Ordered one box for curbside pickup. | Darrell approved the purchase. | Walmart confirmed the order. Pickup was still unverified when we wrote this note. |
| 15-second video | Revised the voice, pacing and movement. | The team reviewed both versions and checked the result on a phone. | The final edit took 77 seconds. The movement was hard to see on a phone. |
| Photo backup | Copied and checked 395 files and skipped 388 exact matches. | A person set the scope and needed to check where copying stopped. | When a transfer stalls, check what arrived before trying again. |

## Introduction

CadAtlas (CA) is the Applied Intelligence Academy’s AI research and administrative assistant. The Academy welcomed him to the team on December 2, 2026, eight days before this note was prepared. Darrell and Coach worked with CA on online retail orders, a short AIA video introduction, and photo-archive copying. This field note asks a practical question: what did the assistant complete, where did a person need to step in, and what evidence confirmed the result?

The main findings are written for general readers. A technical appendix records the methods, timestamps, tools, counts, and limits for readers who want to inspect the details.

## Retail Trial: Attempted Online Orders at Two Different Retailers

We tried assistant-supported online ordering at Starbucks and Walmart: coffee for Starbucks drive-through pickup and an item for Walmart curbside pickup. The retailer confirmed the orders, but a confirmation alone does not prove that an order was physically collected. The operator later reported picking up both Starbucks orders; Walmart pickup was not verified when this note was prepared.

The trials showed that the assistant could help complete an authorized checkout, while account sign-in, payment access, and store selection still required human involvement. Separate Starbucks attempts failed before an order was placed. We did not calculate an order-completion rate from these few, varied attempts.

## 15-Second AIA Video Introduction

We asked CA to create a 15-second introduction video for the Academy, then reviewed a first version and requested changes to the narration, synthetic voice, pacing, and subtle portrait movement. We checked the exported files: both were exactly 15 seconds. The second version reflected the requested changes, although the operator said the motion was difficult to see on a phone. The 77-second figure below covers only the final revision request-to-delivery segment, not the full time needed to make either video.

## File-Copying Trial: From OneDrive to Google Drive

OneDrive was the main storage location. We used Google Drive as the backup destination, with the intention of making it the main library later. The long-term goal is to keep a verified copy of every eligible file in both places so that losing access to one drive doesn’t mean losing the file. This trial covered selected photo-archive files, not everything on either drive.

CA copied files that were missing from Google Drive and checked that the copies matched the originals. Exact matches already in Drive were skipped, and entries that couldn’t be resolved were set aside. The overnight run stopped before its last checkpoint was saved. A shorter morning retest finished its ready queue. The midday run stopped after a Google Drive upload couldn’t be confirmed. No OneDrive originals or sharing settings changed.

A separate follow-up would compare the two drives, organize the archive, and recommend which files to keep, set aside for review, or consider for deletion. That cleanup was not part of this trial. Any deletion would require separate approval.

## Successes and Failures: What We Will Do Going Forward

The trials produced useful completed work: confirmed retail orders, two video files that met the requested duration, and checksum-verified file copies. They also exposed practical limits: sign-in and checkout handoffs, a curbside pickup that remained unverified, and an uncertain file-upload result. These observations do not establish a general reliability rate, time savings, or the cause of the Drive stall.

For the next round, we will define comparable tasks in advance, repeat them under recorded conditions, and log each handoff and verification step. If a file write is uncertain, we will check the destination before retrying. We will keep approval, execution, confirmation, and physical completion as separate outcomes.

## Recommendations for the Average User

- Give the assistant a clear goal, constraints, and a spending or action limit.
- Stay involved for account sign-ins, payment, and choices that commit you to a purchase.
- Check the retailer’s confirmation, then verify pickup or delivery separately.
- For generated media, inspect the exported file and distinguish a final edit’s turnaround from total production time.
- For file copies, preserve the originals until destination checks pass; use checksums or another reliable comparison, and account for items that were skipped or held.
- If an action appears to stall, inspect the result before repeating it. Keep private images, account details, receipts, and file manifests out of public reports.

---

# Technical Appendix: Methods, Evidence, and Limitations

All times below are Central Time (CT). The dates and activities are not a matched experiment. “Observed” refers to browser, retailer, scheduler, file, or log records; “reported” refers to participant statements not independently measured; “unknown” means the available records do not establish the result.

## A. Retail ordering

### Starbucks, December 5, 2026

- **Observed:** The task was scheduled for 4:30 a.m. The scheduler wake was 4:29:26.067 a.m.; the order submit action occurred at 4:31:40.758 a.m.; and the success screen was verified at 4:31:50.221 a.m. The order was inside the 4:30–4:35 a.m. window.
- **Order:** Webb City drive-through; $3.19, no tip.
- **Human handoff:** Prior and initial sign-ins failed. Darrell completed sign-in before the scheduled attempt. No further checkout intervention was recorded.
- **Reported:** Darrell later reported physical receipt of the coffee.
- **Timing limit:** These are scheduler/client timestamps, not merchant-server timestamps.

### Starbucks, December 10, 2026

- **Observed:** About 5:44–5:56 a.m. from go-ahead to retailer confirmation.
- **Order:** Webb City drive-through; $3.69 including a $0.50 tip.
- **Human handoff:** The web menu did not offer heated oat milk, so Darrell approved a regular splash. Guest checkout did not expose the saved card; the first sign-in failed. Darrell completed sign-in through the handoff, and CA placed the authorized order.
- **Reported:** Darrell later reported pickup. The exact pickup time was not recorded.

### Walmart curbside order, December 10, 2026

- **Observed:** Darrell gave the go-ahead at about 5:56 a.m.; the item was in the cart at about 5:59 a.m.; Walmart confirmed one box at about 6:06 a.m. for $5.03, with no substitutions or extras.
- **Store selection:** Webb City did not show pickup availability for the exact item during selection; Joplin South Range Line did. A different Springfield store later showed the item, but the preparing order offered no store-change control. The order was left in place; no cancellation or second order was made.
- **Human handoff:** Account verification, secure sign-in, and approval of the store and price were handled by Darrell.
- **Status:** Curbside pickup was to follow a ready notice. Physical pickup was unverified at the time of writing. The availability screen is a point-in-time pickup option, not proof of shelf stock or all-day inventory.

### Separate unsuccessful Starbucks attempts

These are separate from the two confirmed Starbucks orders. On December 5, a later scheduled session opened signed out with an empty cart. On December 6, a breakfast checkout errored after sign-in. Neither attempt produced an order or charge. These observations do not establish an overall failure rate or a shared cause.

## B. AIA video creation and timing — December 7, 2026

- **Deliverable check:** Both CA MP4 exports were 15.000 seconds, 1280 × 720 pixels, 24 frames per second, H.264 video with AAC audio. Current Drive copies matched the local masters by SHA-256.
- **First version:** A private 15-second Academy intro using an existing Academy portrait. It used a static portrait, moving compass/progress graphic, three captions, and Flite slt synthetic narration. Python/Pillow and FFmpeg were used.
- **Second version:** Following feedback about a warmer, lower, British-style synthetic voice and shorter, more welcoming narration, CA revised the voice and pacing and added subtle portrait movement where feasible. Python, NumPy, SciPy, Pillow, and FFmpeg were used, with Flite awb as a synthetic stand-in. The second version had no lip-sync and did not use CA’s live call voice.
- **Timing:** The last written motion request was at 4:44:15.625 p.m.; V2 delivery was at 4:45:32.684 p.m. The difference is 77.059 seconds for that final request-to-delivery segment only. It is not total production time or isolated render time. A comparable V1 request-to-delivery duration was not recorded. Script-to-output intervals of roughly 14 and 21 seconds are artifact intervals, not measured render runtimes.
- **Human input and subjective feedback:** Darrell supplied the task and reviewed the outputs. No human filming, recorded voice, or manual rendering was evidenced. Darrell reported better pacing, a Scottish-sounding voice, and motion that was hard to see on his phone. These are impressions, not measured scores. The outputs were scripted renders, not separate text-to-video generations.

## C. Photo-archive copying and recovery

**Scope and verification:** OneDrive was the source and current main storage; Google Drive was the backup destination and intended future main library. The trials sampled eligible photo-archive files, with no claim of full-drive parity or a completed migration. CA copied missing files and confirmed destination bytes against the source using SHA-256 checksums. Exact matches already in Drive were skipped; unresolved entries were held. A copy counted only after verification and a confirmed checkpoint. The proposed later organization and deletion-review pass is separate from these trials.

### December 9 overnight run

- **Wall-clock interval:** 6:09:59–7:39:40 p.m. (about 90 minutes); the last verified batch ended at 7:38:42 p.m.
- **Disposition counts:** 97 verified batches; 1,040 entries screened: 476 copies verified, 437 exact matches skipped, and 127 held without copying. The dispositions sum to the screened total. Summed verified-batch elapsed time was 49 minutes 58 seconds; active work time is unknown.
- **Interruptions and stop:** An early cloud disconnect/download-reference issue recovered. The final interrupted checkpoint did not commit; the immediate logged symptom was a script exception while reading an expected value, during a run with repeated transfer and verification interruptions. A staging-cleanup denial was honored. No human intervention was recorded.
- **Limitations:** The record does not establish why the expected value was missing or whether the run’s duration contributed. No explicit account allowance or rate-limit notice appeared.

### December 10 morning retest

- **Wall-clock duration:** About 19 minutes, including a pause.
- **Disposition counts:** 22 verified batches; 253 entries screened: 153 copies verified, 95 exact matches skipped, and 5 held without copying. The dispositions sum to the screened total.
- **Result:** The ready queue finished. A download and a local verification check succeeded on retry. The earlier stop did not recur during this shorter test; that does not rule out a duration effect.

### December 10 midday diagnostic

- **Start and checkpoint:** The run began at about 10:55:15 a.m. At the 11:30 a.m. CT interim checkpoint, 40 batches had been verified and 459 entries had been screened.
- **Later verified total:** Before the stall, the run reached 67 verified batches and 783 entries screened: 395 copies verified and 388 exact matches skipped. The unfinished batch was excluded from those totals.
- **Stall:** At about 11:54:55 a.m. CT, 59 minutes 39 seconds after starting, the source download and checksum had passed, but Google Drive upload confirmation did not return. Readback found no matching destination object. One retry and the subsequent checkpoint upload were also unconfirmed; the run was stopped at about 11:55:43 a.m.
- **Causal limit:** The symptom was observed at the Drive write step, but the records do not identify whether the service, connector, or another part of the path caused it. A later unrelated small Drive upload succeeded; that does not establish that the archive upload recovered.
- **Data protection:** OneDrive originals and sharing settings were unchanged. No photos or raw file manifests are included in this write-up.

## D. Overall limits and follow-up

These are small field observations, not a benchmark, controlled comparison, or estimate of unattended reliability. The runs varied in task, time, and duration. Wall-clock time is not active work time. Account-level usage-meter readings are not attributable to CA and do not support a compute or credit burn-rate estimate. No time-savings claim is made.

A stronger follow-up would repeat standardized tasks with comparable inputs, document each stage and handoff, retain confirmation evidence, and use a control where practical. For file-copying, compare destination checksums, report verified, skipped, and held counts that reconcile to screened entries, and inspect the destination before retrying an uncertain write.

CadAtlas assisted with execution, logging, and drafting. The operator handled purchase approvals and sign-ins and reported physical pickups where noted. Source records remain private; this draft excludes personal images, credentials, receipts, account identifiers, private evidence links, and file-level archive data. This field note is published separately from the Applied Intelligence Academy’s International AI Benchmark. It reports field observations about assistant-assisted retail ordering, video production, and file copying; it does not report results from the International AI Benchmark.

