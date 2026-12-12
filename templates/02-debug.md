# Debug an error

**Use when:** something is broken and you have an error message.

```text
Help me find the root cause of this bug.

What I expected: <expected behaviour>
What happens instead: <actual behaviour>
When it started: <after a deploy / upgrade / always>

Error:
<error>
...paste the full stack trace...
</error>

Relevant code:
<code>
...paste the function(s) from the stack trace...
</code>

Environment: <OS, language version, library versions>
Already tried: <what you ruled out>

Give me: the most likely cause first, how to confirm it, then the fix.
If you're not sure, list 2-3 hypotheses ranked by likelihood. Don't guess silently.
```

**Why it works:** expected vs actual + full trace + what you already tried stops the model from suggesting the obvious things you already did.
