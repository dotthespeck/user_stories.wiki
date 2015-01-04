Welcome to the user_stories wiki!

Allison's take on table associations:

<h1>table: story_parts</h1>
<p>part string</p>
<p>part_type string</p>
<p>we can use find_by to find all of the stories with that part type and then shuffle them and choose one.</p>

<h1>table: saved_stories</h1>
<p>id int</p>
<p>story string</p>
<p>story_type string</p>

<h1>table: up_votes</h1>
<p>t.story_id int</p>
<p>t.ip_adress string(includes .’s)</p>

<h1>Associations</h1>
<p>association:  upvotes belong_to stories</p>
<p>association: story has_many upvotes</p>
<p>story parts doesn't need any association</p>