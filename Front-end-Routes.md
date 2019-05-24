Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar on left`
    + `All notes index NavBar on inner left`
    + (main component goes here)
   

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Homepage`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/allnotes`
  + `NotesIndex`
    + `NewNote`
+ `/notebooks`
  * `NotebookListContainer`
    * `NotebookListItem`
    * `NotebookForm`

  * `notebooks/noteID/`
    * `NoteListContainer`
       * `NoteListItem`
       * `NoteForm`

    * `notebooks/noteID/tags/tagID`
        * `TagListContainer`
           * `TagForm`
           * `TagListItem`





