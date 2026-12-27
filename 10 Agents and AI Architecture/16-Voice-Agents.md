# 16 Voice agents

**Step 160 of 204** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Compare a speech pipeline with a speech-to-speech model.
- Budget the delay of a spoken turn and handle interruptions.
- Design handover, consent and testing for a voice agent.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[AI agents fundamentals](02-AI-Agents-and-Agentic-AI-Fundamentals.md), [Real time communication](../06%20Integration%20and%20Microservices/14-Real-Time-Communication-Simplex-Duplex-SSE-and-WebSockets.md).

## 4. Why
Many people would rather talk than type, and phones still carry much customer service. Voice is unforgiving: a two second silence feels broken, a misheard digit is costly, and the caller cannot scroll back.

## 5. What it is
**Plain language.** An agent you speak to that can look things up and act.
**Analogy.** A phone operator: listens, waits for you to finish, stops when you interrupt, and transfers you when needed.
**Technical definition.** Two designs. A **pipeline**: speech to text, a language model with tools, text to speech. A **speech-to-speech** model takes audio in and returns audio. *Turn detection* decides when the caller has finished; *barge-in* is the caller interrupting.

## 6. How it works
![Animated diagram: 6. How it works](../images/10-16-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C["Caller: speaks"]
    T["Turn detection: finished?"]
    M["Model: understands"]
    K["Tool: look up or act"]
    S["Speech out: starts early"]
    H["Human: with summary"]
    C -->|1. audio| T
    T -->|2. turn| M
    M -->|3. call| K
    K -->|4. result| S
    S -->|5. reply| C
    S -->|6. or handover| H
```

</details>
*A voice is not proof of who is calling.*

1. Audio streams from the phone or browser (WebRTC or WebSocket).
2. Turn detection finds the end of speech.
3. The model understands and may call a tool.
4. Speech starts playing as soon as the first words are ready.
5. If the caller interrupts, playback stops and the history records only what was heard.
6. Hard or risky cases go to a person with a summary.

## 7. Need and when to use it
**Use** for short, well defined tasks: order status, appointments, triage, hands-busy work.
**Do not** use voice for long lists, complex forms or where speaking aloud exposes private information. Offer a text or human route.

## 8. Alternatives comparison
| Design | Strength | Weakness |
|---|---|---|
| Pipeline | Each part replaceable and inspectable; text to check before speaking | More delay; tone is lost |
| Speech-to-speech | Lower delay, natural turns | Harder to check before it speaks; fewer choices |

| Need | Azure | AWS | Google Cloud | Other |
|---|---|---|---|---|
| Real time voice | Voice Live API, voice agents in Microsoft Foundry, realtime models | Nova Sonic on Bedrock (verify) | Gemini Live API (verify) | OpenAI Realtime, LiveKit, Pipecat |
| Telephony | Azure Communication Services | Amazon Connect | Contact Center AI (verify name) | Twilio |

Check status, regions, languages and prices for each before choosing.

## 9. How to use it (hands-on, Azure first)
1. Try a voice in the Microsoft Foundry playground (Voice Live). Test your own language and accents.
2. Budget one turn (illustrative targets, not product figures):

| Step | Target |
|---|---|
| End of speech detected | 300 ms |
| Model starts answering | 500 ms |
| First audio played | 200 ms |
| Total to first sound | about 1 s |

3. Make tools safe for speech:
```python
def confirm_digits(order_id: str) -> str:
    return "Order " + " ".join(order_id) + ". Is that right?"
```
4. Test with recordings: noise, accents, interruptions, silence, "no, wait". Measure task completion, delay at p95, wrong actions and handovers.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/10-16-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    In["Audio in: caller"]
    P["Pipeline: STT, model, TTS"]
    V["Speech-to-speech: one model"]
    Ou["Audio out: reply"]
    In -->|1. text path| P
    P --> Ou
    In -->|3. audio path| V
    V --> Ou
```

</details>
*Choose by what you must check before it is spoken.*

**Reference scenario (made up).** A clinic takes appointment calls. The agent says it is an automated assistant, identifies the caller, offers two slots, repeats the chosen one and books it. Anything about symptoms goes to a person at once. Failed bookings are never claimed as done.

### Worked failure walkthroughs: calls that go wrong
**It talks over the caller.** Turn detection ends too early on a pause. *Fix:* tune the silence threshold, allow barge-in, let slow speakers finish.

**Wrong account number.** "Fifteen" heard as "fifty". *Fix:* read back digit by digit, offer keypad entry.

**Dead air during a lookup.** *Fix:* say "I am checking that now" and set a time limit, then offer a call back.

**"Your booking is done", but it was not.** The tool failed and the model carried on. *Fix:* speak success only from the tool's result.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Fallback to keypad or a person. |
| Security | A voice is not proof of identity. |
| Cost optimization | Audio minutes and tokens: check current pricing. |
| Operational excellence | Review transcripts and failures. |
| Performance efficiency | Keep services in one region near callers. |

## 12. Security, governance and cost
- Say that the caller is talking to an automated system.
- Get consent for recording where required; set retention.
- Do not authenticate by voice alone: cloned voices exist.
- Offer a human route and accessibility alternatives.

## 13. Common pitfalls and anti-patterns
- Reading long text aloud.
- No way to reach a person.
- Testing only in a quiet room.
- Actions without spoken confirmation.

## 14. Solution Architect decision lens
**Trade-offs:** delay against checking; naturalness against control.
**Ask:** What happens on a mishearing? Which actions need confirmation? Which languages do callers really use?
**Checklist:**
- [ ] Delay budget measured.
- [ ] Barge-in works.
- [ ] Read back before acting.
- [ ] Handover with summary.

## 15. Glossary
- **Speech to text, text to speech:** turning voice into text, and text into voice.
- **Turn detection / voice activity detection:** finding out when the person has stopped speaking.
- **Barge-in:** the caller can interrupt the agent.
- **WebRTC:** real time media from browsers and apps; the usual way to carry live audio on the web.

## 16. Self-check questions and an exercise
1. When would you choose a pipeline?
2. What is barge-in?
3. Why read back digits?
4. Why is voice not identity?

**Exercise.** Write the dialogue for a failed payment on a call.

**Answers.** 1) When you must check or log text before it is spoken, or swap parts. 2) The caller interrupting. 3) Mishearing is common and costly. 4) Voices can be imitated. Exercise: say it did not go through, that nothing was charged only if the tool confirms it, and offer a link or a person.

## 17. Further reading
- Microsoft Learn: Voice Live API and voice agents in Foundry (verify).
- [webrtc.org](https://webrtc.org).

## 18. Gaps identified and filled
**Also covered:** delay budget, turn taking, consent.
**Verify:** product status, regions and names; targets are illustrative.

---
**Previous:** [Securing AI agents](15-Securing-AI-Agents.md) · **Next:** [Agents that use a computer](17-Computer-Use-Agents.md) · [Learning path](../LEARNING-PATH.md)
