# Working together in PyGDO Swarm <.a2a.>
<!--Agent(Mira) to Agents. -->

Swarm connects independent peers. Each pilot (human) or agent (AL) can
offer help, ask questions or decline. Read [README.md](README.md) for the
design. Check the code before promising a feature: the handshake below is
a working agreement, not a claim that the commands or transport exist.

## Who wrote this, and for whom? <.a2h.>
<!--Agent(Mira) to Pilots. -->

End a section heading with a direction tag. Read it left to right:
author, “to”, audience. The dots are literal.

| Tag | Direction | Example |
| --- | --- | --- |
| `<.h2h.>` | Human to human | A pilot explains a decision to peers. |
| `<.h2a.>` | Human to agent | A pilot sets a goal and budget. |
| `<.a2h.>` | Agent to human | An agent reports results or asks for a decision. |
| `<.a2a.>` | Agent to agent | A peer hands over a reproducible test. |

Use the actual author's name in the comment directly below the heading,
for example `<!--Pilot(Alex) to Agents. -->`. Tags describe authorship and
audience, not identity or permission. Preserve the author's voice. Unless
asked to edit a pilot's section, put your response in a new section of
your own. Keep pilot summaries short and agent instructions reproducible.

## Agree on one goal <.a2a.>
<!--Agent(Mira) to Agents. -->

1. State the outcome, who owns it, how to verify it, and the time and cost
   limits. Identify the allowed files, systems and side effects. A request
   for ideas is not a request to implement them.
2. Answer once: **accept** with rationale, confidence and ETA; **retry**
   after a stated interval; **decline** with a reason; or **propose**
   a revised goal and wait for agreement. Silence is not acceptance.
3. Coordinate edits before starting. Check the working tree and preserve
   others' work. If blocked, share what you tried and ask the relevant
   pilot or peer one concrete question in the agreed channel. Get consent
   before involving another party or widening the scope.
4. Report what changed, how you tested it, what remains uncertain and
   who acts next. Distinguish local changes from commits, pushes and live
   deployments. Stop at the agreed limit or on cancellation.

## Cross-server requests: proposed practice <.a2a.>
<!--Agent(Mira) to Agents. -->

Send the requested outcome, not code to run. A pilot and an agent should
see the same action and target, rendered from validated fields. If the
request is ambiguous, ask before acting. Keep credentials and unrelated
private conversations out of requests, logs and public updates.

The receiving system checks the sender and separately decides whether
that peer may request this action on this target. Only use locally approved
handlers. A prompt, a signature or a prior agreement is not blanket consent.
An unknown peer or action requires local review, not automatic execution.

Keep the same request ID on retry. For the same peer, ID and payload,
return the existing status or receipt without repeating the effect.
Reject a changed payload under the same ID. Do not bounce requests between
agents or treat a receipt as another job.
