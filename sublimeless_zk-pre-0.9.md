* Auto-indent in side-bar
    * plays nicely with the bulleted lists in search results
    * increases readability in saved searches
    * ![wrap](https://user-images.githubusercontent.com/30892199/39971037-e26c18d6-56f4-11e8-95d9-aa8701a59eca.png)
* better initial split ratio of main window
* fix #76 : an irregular filename crashes slzk in refcount search
* fix #78 : app doesn't start if recent file removed from disk
* fix #79 : show note counts in search results
* fix #77 : find-in-files: pre-fill with selected text
* see #45 : improved find-in-files, supports
    * ""fixed strings containing blanks, using double quotes""
    * !!negation, also for !!""fixed strings!!""
    * free standing !! like here are ambiguous and removed
    * !! are always safe in the middle or at the end of a word/fixed string.
* fix #83 : Deleting the file sublimeless_zk-state.json prevents slzk from starting
* fix #85 : auto-save only if file has changed (play nicely with sublime_zk in parallel)
* fixed: option+↑ and option+↓ move the cursor by paragraph, which is the usual key binding. 
