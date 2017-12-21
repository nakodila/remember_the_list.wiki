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
            subtasks: [1, 2, 7]
            done: false
          },
          34: {
            id: 34,
            body: "Buy milk!",
            author_id: 11,
            subtasks: null
            done: false
          },
          1: {
            id: 1,
            body: "Study for Assessment",
            author_id: 11,
            subtasks: [9, 45]
            done: false
          }
         },
        subtasks: {
           9: {
            id: 9,
            body: "Review React",
            author_id: 11,
            done: false
           }, 
           45: {
             id: 45,
             body: "Review Redux",
             author_id: 11,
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