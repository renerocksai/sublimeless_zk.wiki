## New features:

* Re-organized the README
    * jump (more) straight into usage
    * configuration at the bottom, to not scare off novice users
* #64 : instant theme switching
    * when switching
    * after editing current theme
* #62 : move line up / down via shortcut
    * Move line up: <kbd>ctrl/cmd</kbd> + <kbd>shift</kbd> + <kbd>U</kbd>
    * Moe line down: <kbd>ctrl/cmd</kbd> + <kbd>shift</kbd> + <kbd>D</kbd>
* #65 : fixed regressions: crash pressing ESC at new note / rename note

* more strict about indented code blocks and fenced code blocks: 
    * they require an empty line before them
    * for convenience, the empty line may contain whitespace
    * this enables list continuations:

```markdown
    * such as in this bulleted list 
      item continued on next line
    * second item
```

* list recently viewed notes #66

Example:

```markdown
# Recently Opened Notes

## Last hour
* [[201804250103]] Working with Bibliographies
* [[201804141018]] Welcome
* [[201804250052]] Creating a Link
* [[201804250048]] Working with Notes
* [[201804250059]] Working with Tags
* [[201804250100]] Advanced Tag Search

## Last 24 hours

## Last 7 days

## Last 30 days
```


