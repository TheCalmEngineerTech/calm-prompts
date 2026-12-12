# Review code

**Use when:** before you open a pull request, or to review someone else's.

```text
Review this change like a senior engineer on my team.

Context: <what the change does and why>
Our standards: <style guide, error handling rules, security rules>

<diff>
...paste the diff...
</diff>

Focus on, in this order:
1. Bugs and edge cases that would break in production
2. Security (input validation, secrets, injection)
3. Readability and naming

For each finding: file + line, what's wrong, why it matters, the fix.
Skip style nitpicks a linter would catch. If it's good, say so briefly.
```
