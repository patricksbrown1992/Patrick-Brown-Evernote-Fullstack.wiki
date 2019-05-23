```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'buzz_lightyear
        notebookIds: 3
      },
      2: {
        id: 2,
        username: "woody",
        notebookIds: [1, 2, 8],
      }
    },
    notebooks: {
      5: {
        id: 5,
        name: "To infinity",
        author: "buzz_lightyear"
      },        
      43: {
        id: 43,
        username: "Thar's a snake in ma boot",
        author: "woody"
      }

    },
    notes: {
      2: {
        note_id: 2,
        notebookId: 5,
        title: "And Beyond!",
        body: "There seems to be no sign of intelligent life anywhere"
      },
      4: {
        note_id: 4,
        notebookId: 43,
        title: "You. Are. A. Toy!",
        body: "Reach for the sky!"
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username or password"],
    notebook: ["Notebook name cannot be blank"],
    notes: ["Note requires a body"]
  },
  session: { currentUserId: 1 }
}
```