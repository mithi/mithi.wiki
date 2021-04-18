This is just a guide. You don't have to follow it strictly. Use your best judgement!

Another cool commit style guide: [streamich/git-z](https://github.com/streamich/git-cz)
Or you can also use the guidlines at [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)

# Commit Message Guidelines
- Should be no greater than 50 characters
- Should begin with a capital letter
- Should not end with a period
- Use an imperative tone to describe what a commit does, rather than what it did For example, use change; not changed or changes.

# Recommended Commit Prefixes

(New feature)
```
📝 New Blog Post / Page / content/ body of text!
💕⭐⭐ Major feature
💕⭐ Minor Feature
🌷⭐ Stylistic change (css)

❗❗(api-breaking / change-behavior)
 - Rename public functions
 - Change parameters of class constructors, methods functions
 - Change return type of existing functions
 - Change functionality of existing function
 - Remove existing properties of objects
```

(No functionality change)
```
🎨⭐⭐ (Major Refactor)
🎨⭐ (Minor Refactor)
- Rename private variables, private functions and methods
- Move functions to own module
- Rearrange relative positions of functions or blocks of code within the same file
- Extract method move some code from a large function to a helper function
- Reduce cognitive complexity of blocks of codes
- Reimplement the same thing, but function is now is more readable (not necessarily faster)
- Remove duplication, be DRY

🔥 Remove unused code

💅🏼 (style/formatting)
- Improve formatting (run prettier, Add line spaces)
- Add comments for clarity

🏇 (Optimize)
- Remove redundancy or unnecessary calculations
- Apply modifications that improve speed of the app
```
(No production code change)

```

🧹 (chore)
  - Update package manager configs
📚 (doc)
  - Update documentation
✅ (test)
  - Tests, refactored tests
🐞🐛 (fix)
  - Fix something that is not working as expected
```

# Example Commit Message
```
💕 Summarize changes in around 50 characters or less

Only add a body if necessary. Explain the problem that this commit is solving. 
Focus on why you are making this change as opposed to how (the code explains that).
Write side effects or other unintuitive consequences of this change if any. 

 - Bullet points are okay, too
 - A hyphen or asterisk is used for the bullet

Resolves: #123
See also: #456, #789
```