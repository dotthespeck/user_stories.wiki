Welcome to the user_stories wiki!

Allison's take on table associations:

table: story_parts
part string
part_type string
#we can use find_by to find all of the stories with that part type and then shuffle them and choose one.

table: saved_stories
id int
story string
story_type string

table: up_votes
t.story_id int
t.ip_adress string(includes .’s)

association:  upvotes belong_to stories
association: story has_many upvotes
story parts doesn't need any association