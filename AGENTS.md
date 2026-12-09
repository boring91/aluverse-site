# Rules
---

## Rules for development
* Use bun
* Never use `interface` always use `type`
* Never use `any` always defined types
* Never set return types to functions (unless absolutely necessary)

## Rules for SEO when generating content
* Write high-quality, original content that answers user questions
* Target specific keywords using tools like Google Keyword Planner, Ahrefs, or Ubersuggest
* Aim for search intent — match your content to what users are looking for
* Update content regularly to keep it fresh

## Review findings

- Check each finding against the code before acting. Reviewers are sometimes wrong.
- Fix a finding only when you can say which real user hits it and how, in normal use. Skip edge cases like crashes between steps, double failures, absurd inputs, rare timing bugs, and minor issues that clear on retry.
- Pick the smallest fix. Use something that already exists before adding a lock, retry loop, queue, table, or abstraction.
- When you skip a finding, say why. In a local review, put the reason in your report. On a pull request, reply in the review thread.
