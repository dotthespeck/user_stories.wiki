    ActiveRecord::Schema.define(version: 20150104031344) do

      # These are extensions that must be enabled in order to support this database
      enable_extension "plpgsql"

      create_table "parts", force: :cascade do |t|
        t.string  "text",    null: false
        t.integer "type_id", null: false
      end

      add_index "parts", ["text", "type_id"], name: "index_parts_on_text_and_type_id", unique: true, using: :btree

      create_table "saved_stories", force: :cascade do |t|
        t.string  "story"
        t.integer "type_id"
      end

      add_index "saved_stories", ["story"], name: "index_saved_stories_on_story", unique: true, using: :btree

      create_table "types", force: :cascade do |t|
        t.string "name", null: false
      end

      add_index "types", ["name"], name: "index_types_on_name", unique: true, using: :btree

      create_table "votes", force: :cascade do |t|
        t.integer "saved_story_id"
        t.string  "ip_address"
      end

      add_index "votes", ["saved_story_id", "ip_address"], name:    "index_votes_on_saved_story_id_and_ip_address", unique: true, using: :btree

    end