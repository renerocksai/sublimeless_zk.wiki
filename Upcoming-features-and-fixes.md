
# sublimeless_zk-pre-0.7

![about](https://user-images.githubusercontent.com/30892199/39946430-6d1a819e-556e-11e8-9126-62056d7dc3bc.png)

* Unicode styling fixes
* #37 session restore
* **GOTO open tab / heading**

![demo_goto_480](https://user-images.githubusercontent.com/30892199/39727737-2ac96b06-5254-11e8-965e-b93ad1156a0e.gif)

* #39 Find in files finds all files that contain all the search terms entered, in any order (AND search)
* #45 allow to search for quoted (fixed) strings
    * search for "hello world" will not find `hello new world`.
* #42 seconds_in_ids = true by default
* Auto-Toc insertion not confused by unicode characters anymore
* #36 insert link with title honored at implicit note creation via title click
* #51 slash in filename crashes the program
* #52 bib file conversion `false` by default
* #53 shortcut for renaming notes 
    * shortcut for remove section numbers renamed to <kbd>ctrl/cmd</kbd> + <kbd>shift</kbd> + <kbd>V</kbd>
* #54 Show title of note in "show referencing notes" results for note-id
* #48 auto-save when quitting: don't ask if auto-save is active
    * also don't ask when opening a new folder then
    * also don't ask when closing a tab then
* #56 underlines don't go away if text is changed
* #58  themes multiple fonts!!!

![multi-fonts](https://user-images.githubusercontent.com/30892199/39946122-3fea61ae-556d-11e8-84d5-6e7438f0b96e.png)

* C64 Color Scheme 😎 

![c64](https://user-images.githubusercontent.com/30892199/39946199-93733e86-556d-11e8-96e3-af2761ed8641.png)

* #55 list of all un-referenced notes    
* #60 saved searches improvements
    * =refcount(min:0, max:1000){sortby: id|title|mtime|**refcount**, order=asc|desc}
    * [! {sortby: id|title|mtime, order=asc|desc}
    * general at end of every search : {sortby: id|title|mtime, order=asc|desc}

![demo_refcounts](https://user-images.githubusercontent.com/30892199/39945692-ae6504e2-556b-11e8-8199-cf76363447ec.gif)

* #38  list of recently edited/added notes in current notes folder  /  sort by mtime

![demo_mostrecent](https://user-images.githubusercontent.com/30892199/39945645-93a14f08-556b-11e8-9e8a-a79fcf249304.gif)
  