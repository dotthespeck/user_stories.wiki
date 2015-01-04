Welcome to the user_stories wiki!

Allison's take on table associations:

table: story_parts
part string
part_type string
we can use find_by to find all of the stories with that part type and then shuffle them and choose one.

<p>table: saved_stories</p>
<p>id int</p>
<p>story string</p>
<p>story_type string</p>

table: up_votes
t.story_id int
t.ip_adress string(includes .’s)

association:  upvotes belong_to stories
association: story has_many upvotes
story parts doesn't need any association