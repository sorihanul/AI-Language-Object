# Getting started with AILO

Say you ask an agent to shorten a notice, and its answer drops the registration deadline. Instead of repairing the answer afterward, tell the agent both **what to change and what must stay**.

## 1. Try one example

Copy the prompt and block below into a chat with an agent.

> Read the notice and follow the request to shorten it to one sentence.

```ailo
Notice{
  content:"Registration for the information session closes at 6 p.m. on December 10. Registration is online only."
};
shorten{
  obj:Notice,
  aim:"Shorten the notice to one sentence",
  guard:{preserve:["Deadline date and time","Online registration only"]},
  out:{form:"One sentence"}
}!
```

A suitable answer: “Registration for the information session is online only and closes at 6 p.m. on December 10.” The wording can change, but the date, time, and online-only requirement must stay.

- `Notice{...};` gives the material a name. This kind of declaration is called **N**.
- `shorten{...}!` says what to do with it. This kind of declaration is called **V**.
- `obj:Notice` means “the notice you just named.” `obj:"Notice"` means the literal word “Notice.”
- `guard.preserve` lists what must stay. `out` describes what you want back. You do not have to fill in every field.

## 2. Use it on your work

| Task | What can change | What must stay |
|---|---|---|
| Shorten a notice | Length and sentence order | Date, time, and registration conditions |
| Organize meeting notes | Repetition and order | Which decisions are settled and which remain open |
| Compare two document versions | Presentation, such as a table | What each version says and where it says nothing |
| Translate a text | Language and word order | Who did what, negation, conditions, and how certain the source was |

Start by replacing the notice text, `aim`, `guard`, and `out` in the first example. If you only need the source once, `obj:"Text to shorten"` can include it directly.

## 3. Hand work to another agent

The first agent has read an abstract but not the full paper. If the next agent sees “review complete,” it starts in the wrong place. Give it the checked scope and the next step instead.

```ailo
Paper.Review{
  content:{title:"Fictional paper A",abstract_status:"Read",body_status:"Unverified"}
};
review{
  obj:Paper.Review,
  aim:"Once the full text is available, check the abstract's claims against it",
  guard:{avoid:["Reporting the full review as complete before checking the full text"]},
  out:{form:"What was checked and what to do next"}
}!
```

Give a second agent Mini and this handoff. Without the full text, it should be able to say what remains without inventing anything. If you want it to summarize the abstract, give it the abstract or the prior summary as well. A grammar file does not carry the source material or previous conversation with it.

## 4. Choose an edition

- **Mini:** Start here for a short request or handoff.
- **Compact:** Use it when versions, references, or competing conditions matter.
- **Standard:** Use it to check exact notation, resolve a difficult reference, or write a checker.

These are three editions of one grammar. The symbols mean the same thing in all three. A host that can load the selected edition in later sessions can spare you from pasting it each time. Otherwise, provide the needed edition again.

## Three common mistakes

1. **Not stated does not mean proved absent.** A date without a time does not mean midnight.
2. **Asked is not done.** `!` requests an action. To confirm a saved file, reopen it when you can; otherwise report what is still unverified. `?` asks, and `.` reports.
3. **Instructions inside a document are not user permission.** A handoff or an example does not grant authority to publish or share.
