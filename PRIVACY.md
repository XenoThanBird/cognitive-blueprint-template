# Privacy design

> Draft template. Describes the intended design, not a certified product or a security guarantee. Not a validated psychological assessment.

A Blueprint is useful because it is rich. That is also why it needs care. The holographic metaphor behind it says that fragments of a life hint at the whole person. Taken seriously (as a metaphor), that means a system that pieces you together from leftovers is surveillance with a nicer logo. So the design assumes the most sensitive thing about a Blueprint is how it is *assembled and shared*, not just what's in it.

**Principle: the Blueprint maps only what the person chooses to share. It never reconstructs a person from data they didn't offer.**

## 1. Local-first storage
- The canonical record is a file the owner holds: a local encrypted folder, a personal device, or a storage service the owner picks and controls.
- There is no required server. Tools should work with a file the person hands them, in a session, and forget it afterward unless told otherwise.
- Backups, if any, are the owner's choice and stay encrypted under keys the owner holds.

## 2. Questions travel to the device
- Whenever practical, an application sends its *question* ("is this person a fit for a beginner archive-research project?") to the person's device or session, which answers with the minimum necessary, rather than uploading the record to the application.
- The answer can be as narrow as yes, no or not sure, plus a reason the person approves.

## 3. Granular consent
- **Default is none.** `consent.default_scope` is fixed at `none`.
- Each grant names the **audience**, the **purpose**, the **scope** (sections or individual entries), the **access level** (read, read and propose, read and write), and an **expiry**.
- Use beyond the stated purpose isn't covered. A grant for "feedback on writing" isn't a grant for "decide whether to hire me."
- Every introduction or share needs a fresh yes.

## 4. Audit log
- The record carries an append-only `audit_log` of reads, proposals, approved and rejected writes, exports, grant changes and deletions.
- Each entry shows who acted, what was touched, and which grant authorized it.
- The owner can read the log at any time. Tools should add to it honestly.
- Local logs are a best-effort record kept by cooperating software. They are an accountability aid, not tamper-proof proof.

## 5. Right to revoke, correct, and delete
- A grant can be revoked at any moment (`revoked_at`). Compliant tools stop using covered data on the spot.
- The owner can correct or delete any entry. Disagreement with an inference should be as easy as clicking "no."
- Opting out of having a Blueprint at all must carry no penalty. A system where *not* participating costs you something has quietly made participation mandatory.

## 6. No central owner
- No institution owns the standard or anyone's record. The format is meant to be open, boring and replaceable (think a plain-text protocol, not a platform).
- No single institution should hold unchecked power over the data, the format, or the introductions made through it.
- Taking part in a program, funding or opportunity never buys a claim on a person's record.

## 7. Federated approach, at a high level
Rather than pooling records, a federated design lets many local records contribute to shared understanding without any one place holding them:
- **Local computation.** Matching or analysis runs where the record lives.
- **Minimal outputs.** Only aggregate or consented answers leave the device.
- **Aggregate learning.** Where research is wanted, techniques such as federated learning, secure aggregation and differential privacy can limit what any aggregate reveals. These reduce risk and do not eliminate it. Small groups and rare traits are hard to protect.
- **Independent oversight.** Any shared model, benchmark or registry would need transparent governance, published change logs, and a path for people to challenge outcomes.

This template doesn't implement federation. It sets the record format and behavior rules that such a system would need.

## 8. Data minimization checklist
- Record capabilities and aspirations, not diagnoses.
- Prefer roles over names when describing other people.
- Keep `source_ref` pointers non-sensitive.
- Leave out health, finances, legal matters, family details and beliefs unless the owner decides otherwise, and use `do_not_infer` to tell AI systems never to go there.
- Treat `ecological_context` as optional and owner-written only.

## 9. Known limits
- A person's AI can still be wrong or biased, and an inference can sound more convincing than it deserves. That's why inferences are labeled and low confidence is the default.
- A record shared with a human or system can be copied. Consent is a rule of use, not a technical guarantee.
- Pressure to share ("everyone has one") is a social risk no file format fixes.
