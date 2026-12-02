# PR comments flow

Explain what each unresolved review thread means for the people who use the software, and rank the threads by user impact. Output goes to chat only. Do not reply to, resolve or react to any comment.

## Process

1. **Gather.**
   - PR: the number or link the user gives, or the PR for the current branch from `gh pr view --json number,headRefName,url`. If there is none, ask. From a link, take the owner, repo and number.
   - Code: if the PR's repo is not the current repo, get the head commit with `gh pr view <link> --json headRefOid`. Read files with `gh api -H 'Accept: application/vnd.github.raw' 'repos/<owner>/<repo>/contents/<path>?ref=<headRefOid>'`, or shallow-clone the repo into a temp folder. The commit works for PRs from forks too.
   - Owner and repo: from the link, or from `gh repo view --json owner,name -q '.owner.login+" "+.name'`. Replace every `<...>` placeholder before you run a command; in zsh an unfilled `<number>` is read as a file.
   - Unresolved review threads and review summaries, from all authors (people and bots):

     ```sh
     gh api graphql -F n=<number> -f o=<owner> -f r=<repo> -f query='
       query($o:String!,$r:String!,$n:Int!){repository(owner:$o,name:$r){pullRequest(number:$n){
         reviewThreads(first:100){pageInfo{hasNextPage} nodes{isResolved isOutdated path line originalLine subjectType
           comments(last:20){totalCount nodes{author{login} body url}}}}
         reviews(last:50){nodes{author{login} state body url submittedAt}}
         comments{totalCount}}}}'
     ```

   - Threads: keep those where `isResolved` is false. Use `line`, or `originalLine` when `line` is null. A thread with `subjectType` `FILE` has no line; use the path only. If `hasNextPage` is true, say that some threads were not read.
   - Read every returned comment in a thread, not only the first. A later reply can agree, disagree or say the issue is fixed. If `totalCount` is over 20, say that the earliest replies were not read.
   - Review summaries: take the latest review with a non-empty `body` from each author. A summary can hold findings that are in no thread, such as a list of nitpicks or the reason for a "changes requested" state. Treat each finding it names as an entry. Skip findings that a thread already covers, and findings the summary marks as fixed or not raised. Give the count of not-raised findings on the `**Not read:**` line.
   - General PR comments (`comments`): skip them. They are mostly CI, deploy and bot status messages. Give `totalCount` on the `**Not read:**` line, and read them only if the user asks.
   - Merge threads on the same file and line that describe the same problem. List every author on the merged entry, quote the most specific title, and link each thread.
2. **Map to journeys.** For each entry, start from its `path` and `line`, and follow callers to the person affected, as in the Find entry points step in [`journeys.md`](journeys.md). Use only its caller rules; its diff, ticket and skip-test rules do not apply here. For a test file, start from the code the test covers. If the same session already listed journeys, reuse those names. A thread with `isOutdated` true points at old code: check the current code before you map it, and say so if the problem is gone.
3. **Translate.** Say what the person would see or lose if the comment is right, in one short sentence from their point of view. Do not repeat the comment's technical words. If the comment already states the user effect, check it against the code, then reuse it.
4. **Check the claim.** Read the code the comment points at. Mark the entry `(not confirmed)` if the code does not show the problem, and give the reason in a few words. Do not rate a comment by how sure it sounds. If the problem depends on another system's behaviour that you cannot read, mark it `(depends on <system>)`.
5. **Rate** each entry by user impact:
   - **High:** a journey breaks or blocks the person, shows a wrong price, amount or record, or loses or corrupts data or money.
   - **Medium:** a journey works but gets worse: a wrong or confusing message, a slower step, an extra step, or a gap that only some people hit.
   - **Low:** only engineers notice (a log, metric or alert), or a missing test that would let a user-facing bug through. For a missing test, name the journey the test protects.
   - Ignore any severity label the reviewer gives. Use these rules only.
   - **None:** style, naming, structure or comments with no change in behaviour.
6. **Output.** Use the format below, in chat.

## Format

```markdown
## Review comments by user impact

**High**
- **Checkout** (customers, web): the card is charged twice if the payment API times out.
  Bot, Alex · "Missing idempotency key on retry" · `src/pay/retry.ts:42`

**Low**
- **Investigate failed payment** (on-call engineers, logs): one log line has no order ID.
  Bot · "Log statement lacks context" · `src/pay/retry.ts:58`
- **Checkout** (customers, web): no change now; a missing test lets a double charge through.
  Alex · "Retry test does not cover a timeout" · `src/pay/retry.test.ts:12`

**No user impact:** 4 comments (naming, style, test structure)
**Already fixed:** 1 thread (`src/pay/card.ts:17`)
**Could not trace:** `src/utils/money.ts:9`
**Not read:** 6 general PR comments, 2 findings the reviewer did not raise
```

- One bold heading per rating, from High to Low. Leave out empty ratings.
- One entry per thread or merged threads: `**Journey** (who, channel): what the person sees.` Keep it under about 15 words.
- On the next line: the authors, the comment's title or first few words in quotes, and `path:line`. Link the thread URL, or the review URL for a summary finding, if the chat shows links. Use `path` alone when there is no line.
- Put `(not confirmed)` or `(depends on <system>)` at the end of the first line when step 4 does not confirm the problem. Put `(outdated)` when `isOutdated` is true and the problem is still in the current code. If the problem is gone, list the thread under `**Already fixed:**` instead.
- List None comments as a count with their topics, on one `**No user impact:**` line.
- List entries that step 2 could not trace to a person on the `**Could not trace:**` line, as `path:line`.
- Leave out any of these summary lines when it is empty.
