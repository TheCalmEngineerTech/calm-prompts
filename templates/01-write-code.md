# Write code

**Use when:** you want new code (a function, endpoint, script, component).

```text
Write a <language> <function / class / script> that <does what>.

Why: <what it's for, who uses it>. 

Context:
- Stack: <language + version, framework, libraries we already use>
- Where it lives: <file / module / service>
- Existing code it must fit with:
<code>
...paste the relevant code...
</code>

Requirements:
- Input: <shape, types, example>
- Output: <shape, types, example>
- Edge cases: <empty input, errors, limits>
- Must not: <add new dependencies / change the public API / ...>

Format:
- One code block with the full file, then 3 bullets on design choices.
- Include tests with <pytest / jest>.

Done means: tests pass and the edge cases above are handled.
```

**Why it works:** the model knows your stack, your constraints and what "done" means, so it doesn't invent a generic version.
