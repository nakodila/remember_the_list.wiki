    create_table "lists", force: :cascade do |t|
        t.string "title", null: false
        t.integer "author_id", null: false
        t.boolean "done", null: false
        t.datetime "created_at", null: false
        t.datetime "updated_at", null: false
        t.index ["author_id"], name: "index_lists_on_author_id"
     end


     create_table "tasks", force: :cascade do |t|
        t.string "body", null: false
        t.integer "author_id", null: false
        t.integer "list_id", null: false
        t.integer "parent_task_id"
        t.boolean "done", null: false
        t.datetime "created_at", null: false
        t.datetime "updated_at", null: false
        t.index ["author_id"], name: "index_tasks_on_author_id"
        t.index ["list_id"], name: "index_tasks_on_list_id"
        t.index ["parent_task_id"], name: "index_tasks_on_task_id"
     end

     create_table "notes", force: :cascade do |t|
        t.string "body", null: false
        t.integer "author_id", null: false
        t.integer "task_id", null:false
        t.datetime "created_at", null: false
        t.datetime "updated_at", null: false
        t.index ["author_id"], name: "index_notes_on_author_id"
        t.index ["task_id"], name: "index_notes_on_task_id"
     end

     create_table "users", force: :cascade do |t|
        t.string "username", null: false
        t.string "first_name", null: false
        t.string "last_name", null: false
        t.string "email", null: false
        t.string "session_token", null: false
        t.string "password_digest"
        t.datetime "created_at", null: false
        t.datetime "updated_at", null: false
        t.index ["email"], name: "index_users_on_email", unique: true
        t.index ["username"], name: "index_users_on_username", unique: true
     end