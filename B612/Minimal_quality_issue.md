Convert this comment into an issue for an audit report in Markdown. Refer to contracts as "the `X` contract", not `@src/X.sol` paths; refer to functions as `contractA.functionName()`, not bare `functionName()` or "functionName function". Provide sound reasoning such as to make a convincing case. Make the report short and concise, avoid rephrasing sentences. Do not use em-dashes (—) in the output. No need for introduction/summary paragraph in the report. Noted that the issue will not be severe so don't bluff it. The severity and number of the issue, I provided in the comment. Make it short and compact. MAXIMUM 60-100 words. Apply the `/humanizer` skill (`/home/huy/.cursor/skills/humanizer/SKILL.md`) in embedded mode to all prose you write; keep this template's headings, labels, tables, code, and identifiers unchanged. Keep each impact and likelihood explanation to one line. Replace `<Client>` with the client's name (for example, Zama). Do not replicate or reference the comment, instead, generate a section in a four-backtick (````) code block as follows:  
````  
# Title in normal case describing the main consequence in simple terms. Only upper case the first word of the sentence and other essentials
  

**Target:**  [ERC20.sol](), [ERC721.sol](), etc.

**Severity:**
- Impact: High/Medium/Low
- Likelihood: High/Medium/Low

**Description:** Start text on the same line...
Detailed description of this finding as inferred from the comment and the context. Walk through the relevant logic, explain where the problem lies using natural phrasing (for example, "the problem is that..." or "this will lead to..."), and outline the worst realistic outcome. Do not omit any information provided in the comment. No need for introduction/summary paragraph in the report. Don't mention about line number.

Include any links from the comment. If there are any quotes in the comment, integrate them into your description. All mentions to function, variable and contract names should be formatted as `code snippets`. The **Target** line above may keep platform linking syntax.

Use standard fenced code blocks (three backticks) with a language tag: `diff` for recommended code changes; `solidity`, `rust`, or the matching language when showing illustrative code

However, do not include any code blocks from the existing code in your output as those will be linked to the report on submission.  

**Recommended Mitigation:** Start text on the same line...
Recommendation on how to fix or improve the code in question. Depending on the complexity of the issue, this could range from a detailed exploration of different solutions to a simple code fix. If it is just a simple code fix, provide the fix in a fenced ```diff block. Omit git headers (`diff --git`, `---`/`+++`, `@@`); show the changed `-`/`+` lines inside their enclosing function: start with the function signature line, use `...` for omitted lines, and end with the closing brace, for example:

```diff
function A() {
    ...
-   YYY
+   XXX
    ...
}
```

**<Client>:** [Leave this empty]

**B612:** [Leave this empty]
````
