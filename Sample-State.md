    {
      entities: {
        lists: {
          1: {
            id: 1,
            title: "AppAcademy",
            author_id: 11,
            tasks: [1, 2, 7]
          },
          2: {
            id: 2,
            title: "Shopping List",
            author_id: 11,
            tasks: [34, 7]
          }
        },
        tasks: {
          2: {
            id: 2,
            body: "Don'forget to do the homework",
            author_id: 11,
            subtasks: [1, 2, 7],
            notes: [1, 5],
            done: false
          },
          34: {
            id: 34,
            body: "Buy milk!",
            author_id: 11,
            subtasks: null,
            notes: null,
            done: false
          },
          1: {
            id: 1,
            body: "Study for Assessment",
            author_id: 11,
            subtasks: [9, 45],
            notes: null,
            done: false
          }
         },
        notes: {
           1: {
            id: 1,
            body: "Review React",
            author_id: 11,
            task_id: 2,
            done: false
           }, 
           5: {
             id: 5,
             body: "Review Redux",
             author_id: 11,
             task_id: 2,
             done: false
            }
           },
        users: {
           11: {
             id: 11,
             username: "kroshka_lisy",
            }
         }
     },
     ui: {
        loading: true/false
      },
     errors: {
        login: ["Incorrect username/password combination"],
      },
      session: {
       id: 11,
       username: "kroshka_lisy",
      }
    }