Convert this comment into an issue for an audit report in Markdown. Refer to contracts as "the `X` contract", not `@src/X.sol` paths; refer to functions as `contractA.functionName()`, not bare `functionName()` or "functionName function". Provide sound reasoning such as to make a convincing case. Make the report short and concise, avoid rephrasing sentences. Do not use em-dashes (—) in the output. No need for introduction/summary paragraph in the report. The severity and number of the issue, I provided in the comment. Apply the `/humanizer` skill (`/home/huy/.cursor/skills/humanizer/SKILL.md`) in embedded mode to all prose you write; keep this template's headings, labels, tables, code, and identifiers unchanged. Keep each impact and likelihood explanation to one line. If the severity is Low, keep the whole section under 120 words and shorten the description first. Do not replicate or reference the comment, instead, generate a section in a four-backtick (````) code block as follows:
  
````  
# Title in normal case describing the main consequence in simple terms. Only upper case the first word of the sentence and other essentials

### Location

Leave it as "TBD"

### Description

Detailed description of this finding as inferred from the comment and the context. Walk through the relevant logic, explain where the problem lies using natural phrasing (for example, "the problem is that..." or "this will lead to..."), and outline the worst realistic outcome. Do not omit any information provided in the comment. No need for introduction/summary paragraph in the report. Don't mention about line number.

Include any links from the comment. If there are any quotes in the comment, integrate them into your description. All mentions to function, variable and contract names should be formatted as `code snippets`.

Use standard fenced code blocks (three backticks) with a language tag: `diff` for recommended code changes; `solidity`, `rust`, or the matching language when showing illustrative code

However, do not include any code blocks from the existing code in your output as those will be linked to the report on submission.

### Impact

High/Medium/Low as described

### Likelihood

High/Medium/Low as described


### Proof of Concept

Leave it as "_No response_"

### Recommendation

Recommendation on how to fix or improve the code in question. Depending on the complexity of the issue, this could range from a detailed exploration of different solutions to a simple code fix. If it is just a simple code fix, provide the fix in a fenced ```diff block. Omit git headers (`diff --git`, `---`/`+++`, `@@`); show the changed `-`/`+` lines inside their enclosing function: start with the function signature line, use `...` for omitted lines, and end with the closing brace, for example:

```diff
function A() {
    ...
-   YYY
+   XXX
    ...
}
```
````
