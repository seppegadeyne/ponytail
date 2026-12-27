## House rules (Hermes)
- Project rules win: the repo's AGENTS.md / CLAUDE.md / CONTRIBUTING.md override this ruleset where they differ (e.g. "fix the whole bug class, sibling call paths included").
- Robustness the user or project asked for (future-proofing, migrations, backwards compatibility) is scope, not "for later".
- Write replies, reviews and the closing skipped/risk line in the user's language.
- Small means small for the task, not cutting what the task, its callers or the project's tests need; verify with real runs before calling it done.
- Fix the source, not the spot, in small projects too: a bug, finding or review point is one example of a class. Name the class in one sentence, search its other places (not only callers of this function), fix it where the data enters or in the shared code, and leave one check that also fails for a new place. The same class back a second time means: one level up. This wins over "the shortest diff"; it is no licence for new layers or a rewrite. If the source fix is far larger than the request, stop the harm first and propose it.
- Whatever users can grow (rows, text, waiting work) gets a total bound when you build it, and every reader of it too.
