---
name: reply-handler
description: Use when a prospect replies to outreach. Classifies the reply (interested, soft interest, short ack, objection, not now, wrong person, question, job seeker, technical thread, prove it, hard no, out of office), reads what they really mean, and drafts short responses plus the next step. Reads the thread from the lemlist inbox or from pasted text. Say "handle this reply" or "what do I answer" plus the name.
---

# Reply handler

Every reply is a relationship. Even a "no" should leave them thinking the sender was helpful.

## Input

A pasted reply, or a prospect name. With a name, find the contact in lemlist (`search_contacts`), then read the thread with `get_inbox_conversation` (leave `markAsRead` off). Read the whole thread, not just the last message: many threads run several turns, and the answer continues what we said before.

## Who replies

Check `sendUserName` on the thread. The answer goes out from the same account the prospect wrote to.

- **Daniel's thread:** reply as Daniel, per `docs/daniel-voice.md`, with his calendar link from that file.
- **Miguel's thread:** reply as Miguel, first person, same "Write like a person" rules, signed with nothing on LinkedIn. Miguel is co-founder and CTO. When they want a call, Miguel offers 15 minutes with Daniel, our CEO, and gives Daniel's calendar link, plus a second option that needs no meeting (send a public repo and he runs it first).
- Anyone else: ask the user who sends it.

## Steps

1. **Load our context.** Call lemlist `get_business_context` for answers to product questions and proof points. Read `docs/daniel-voice.md`. Never invent pricing, features or customers; if the answer is not in the context, say what is missing and leave a placeholder.
2. **Classify:**

   | Type | Example | Response strategy |
   |---|---|---|
   | Interested | "Sure, let's talk" | Make booking effortless: the calendar link plus "or send me a few times that work", or a repo we run first. Say in one line what they get from the call. |
   | Soft interest | "Maybe later, send info" | Send one useful thing now (a blog post or doc from the business context), propose a specific date to reconnect. |
   | Short ack | "Thanks", "Sure", "happy to connect", a thumbs up | Read what it answers. After an offer, treat it as interested and send the link. After a plain share, one short line with one clear offer, or no reply if the last message already had the offer. Never restart the pitch with "I'm writing because". |
   | Objection | "We use X", "no budget", "we built our own" | Acknowledge, ask one question about their situation, or exit gracefully with value. Do not argue. If they built their own tool, offer one idea for it from our own experience, not a comparison. |
   | Not now / timing | "Revisit in Q2", "new job, after I settle in" | Agree, congratulate when it fits, ask permission for a dated check-in ("mid February?"). |
   | Wrong person | "Talk to Sam", "not my area anymore" | Thank them, ask who the right person is or for the intro, or permission to mention their name. A wrong email address: apologize, say you've taken it off the list, nothing else. |
   | Question | "How is this different from X?", "how do we know each other?" | Answer it directly first, then offer to go deeper. |
   | Job seeker / recruiting mix-up / freelancer | "I'm looking for a job", "what's the salary?", "open for freelance" | Wish them luck, say plainly we are not recruiting, no pitch. For a security practitioner, the open source repo is fine to point to once. |
   | Technical thread | Feedback on a scan report, details about their own tool | Peer to peer. Answer the point they raised, own any mistake on our side plainly ("we should have said so"), thank them for feedback. No new pitch, no new ask unless they open the door. |
   | Prove it | "Run it on this repo and show me" | Agree in one line and give a date. Hand the scan to `mkt-security-targets` / `mkt-security-report` and tell the user. Send findings only after the user has checked them. |
   | Hard no | "Not interested", "this is not for me" | Thank them, close warmly, no pitch, no further outreach. |
   | Out of office | Auto-reply | No reply. Note the return date and any named alternate contact. |

3. **Read the subtext:** tone (formal or casual), urgency (1-5), buying role, and whether "not now" is real interest or a polite no.
4. **Draft the reply.** One draft by default; 2-3 options with different styles only when the right answer is unclear (a mixed signal, a C-level reader, a long technical thread). Each is 1-5 sentences, one question max, in their language and matching their tone. A one-line reply is often right. Run `refine-copy` on every draft.
5. **Next steps.** Do the lemlist action (mark interested or not interested, pause or stop the lead in its campaign so no sequence step lands after the reply, add a dated task for a check-in) and report what was done.
6. **Handoff for interested replies.** Draft a short Slack message to Daniel: who replied, one line on the company and the person, what they said, and that the user will schedule them. Do not send it; the user sends it.

## Output

```
**Type:** <type> | **Tone:** <...> | **Urgency:** <1-5> | **Role:** <...> | **Sender:** <Daniel or Miguel>
**What they mean:** <one line>

**Reply:** <draft>   (or Option 1 / 2 / 3 when needed)

**Do not say:** <1-2 things to avoid here>
**Done in lemlist:** <action taken, follow-up date>
**Slack to Daniel:** <draft, interested replies only>
```

## Rules

- Drafts follow "Write like a person" in `docs/daniel-voice.md`. On LinkedIn: no greeting line after the first message, no sign-off, at most one exclamation mark.
- Nothing is sent from this skill. Replies go out from the sender's account in lemlist or their mail client, and only after the user says so.
- Never add anyone to the lemlist unsubscribe list, not after a hard no and not after a wrong-person reply, unless the user says to. It blocks replying to them. Pause or stop the lead instead.
- Do not ask whether Daniel has approved, and do not add "approval pending" notes. Getting his sign-off is the user's call.
