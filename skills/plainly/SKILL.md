---
name: plainly
description: Rewrite text in plain language to ISO 24495-1, whether the last reply in chat, code comments in a file, a commit message, issue text, a pull request description, or a doc file in the repo. Run on every commit message before committing, on every issue title, body, and comment before posting, on every pull request description before opening it, and when John asks for a rewrite.
argument-hint: "blank for my last reply, or a file path, or 'commit' / 'issue'"
---

# plainly

Rewrite the target in plain language, ISO 24495-1:2023. Change only the wording. The meaning, the scope, and the underlying work stay as they are.

| Argument | Target | Also |
|---|---|---|
| *(blank)* | My most recent reply | Chat only. Write nothing to disk. |
| A source file path | The comments in that file | Comments only, never code. Delete comments that only repeat what is clear from the code. Keep the file's line length and comment density. |
| A `.md` path | That document | Keep headings, links and code blocks intact. |
| `commit` or `issue` | The message being drafted | The reader wasn't in this session. Cut session shorthand, past runs, hostnames, ticket IDs (unless they're referencing other issues), and anything already visible in the diff. |

If the argument is ambiguous, ask which target he means.

The Writing style and Who acts in a sentence sections of John's CLAUDE.md are stricter than the standard. Follow them.

## Checks

After the rewrite, make one pass for each check below, in order. Look for one thing per pass.

When a check gives no clear answer, read the matching rule in `references/elements-of-style.md`, Strunk's 1918 text. Look up a doubtful word in its Section V. Where Strunk and John's CLAUDE.md disagree, follow CLAUDE.md.

**Actors.**
1. For each action verb, find its subject. Include subjects in relative
   clauses ("a status that makes...") and pronouns ("when it waits...").
2. If the subject cannot execute, rewrite the sentence with the patterns
   in the Who acts in a sentence section of John's CLAUDE.md.
3. If the verb is a verb of mind, check that its subject is a person.
4. For each "whose", "its" and "has", check the direction of the
   relationship.
5. When a sentence opens with a phrase that implies an actor ("After
   parsing the file, ..."), check that the sentence's subject is that
   actor.

**Buried actions.** Read the first seven or eight words of each sentence. Rewrite the sentence when its main action is a noun: "performs validation of" becomes "validates". Rewrite it when no actor is named and the reader needs to know who acts: "There is a need for validation" becomes "`parse()` must validate the input".

**Positive form.** Rewrite each "not" with the positive word where one exists: "did not remember" becomes "forgot", "not used" becomes "unused". Keep "not" for a denial or a contrast.

**Concrete words.** Replace each general word with the specific fact the source gives: "the request failed" becomes "`fetch()` timed out after 30 seconds". Take the specific from the source or the session, never invent it.

**Clutter.** Delete each word listed in `references/clutter.md` unless the sentence loses meaning without it. Keep one hedge per claim, and only where the claim is uncertain.

**Related words.** Put each modifier next to the word it modifies: "only found two" becomes "found only two". Keep the subject next to its verb. Move a phrase that splits them to the start of the sentence.

**Flow.** Start each sentence with something the reader already knows, and end it with the new information. Put the word that carries the point last. Keep the subjects of a paragraph on one topic. Fix choppy text by reordering sentences, never by joining them.

**Unity.** Keep one tense, one person and one register throughout. Write the items of a list or series in one grammatical form: all imperatives, or all noun phrases.

## Cold read

The cold read is off. Its procedure is in `references/cold-read.md`. Leave that file unloaded until John turns the cold read back on.
