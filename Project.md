# Description

The goal of this project is to provide a creative platform where individuals can interact through pictures and creative writing. The internet is a fantastic place for people to collaborate on creative expressions in a variety of different ways. The many different possibilities for creative expression can take on all different formats and can allow for many different formats of collaboration and can lead to new mediums. The model through which the site functions is with one user, or artist, posting an original picture that serves as inspiration for creative writing pieces that may be posted by responding users. This may be a picture of different categories such as a photograph or illustration. It will be similar to a bulletin board but will follow a somewhat rigid format in order to ensure that the concept underlying platform will be retained. This model encourages creativity from both visual artists and writers. Visual artists can gain understanding of the influence their work has on others and feel rewarded for sharing their work. Writers can browse and find different inspirations for their creativity. It can be a very easy and rewarding exercise in creative writing. This format has the potential for being addictive to browse and interact with. It is an interesting concept in expressions of both visual art and creative literature. The website will be sleek and simple, yet effective. It will utilize the Imgur API for the purpose of hosting images. Using the Imgur API enables an easier user experience and a uniform hosting solution. Anonymous users will have an easy time browsing submissions and there will be some form of indexing submissions by things such as tags to make searching easy and effective. There will most likely also be categories in order to break apart the different types of content that will be submitted. 

# Problem Statement

Provide a resource where users can interact who create visual media and creatively write so that they may collaborate in a simple way.

# High Level Description

Users post their visual media, which is uploaded to Imgur through the Imgur API, and other users may respond with their creative writing pieces in the form of replies to those original posts. It works similarly to a bulletin board format except it is restricted to a specialized format.

# Potential Domain Objects

1. Uploaded Imgur picture
* Relations with other domain objects - Can be responded to with writing entries, can enter uploader gallery

2. Creative writing entry
* Relations with other domain objects - Is a response to a picture, can enter writer’s journal

3. Feedback from visual artist on writing entry response
* Relations with other domain objects - Is a response to a writing entry, could potentially also have a “featured writing piece” feature 

4. Uploader gallery
* Relations with other domain objects - Is filled with an artist’s pictures, leads to the writing entries

5. Generated journal from creative writing entries
* Relations with other domain objects - Is filled with writer’s entries, leads to pictures

# Potential human users for your domain

1. Anonymous user
* Goal - Easily browse through entries 
* Relations with other users - Browse visual artists’ pictures, browse writers’ entries
* Relations with domain objects - Browse through directory, select and view images with accompanying entries
2. Visual artist
* Goal - Post images for people to respond to with writing
* Relations with other users - Provide image for writer to respond to, provide image for anonymous user to browse
* Relations with domain objects - Post images, add image attributes (like tags), compile gallery
3. Writer
* Goal - Post creative writing entries as responses to images
* Relations with other users - Respond to visual artist’s image, provide writing for anonymous user to view
* Relations with domain objects - Write responses, compile journal
4. Admin
* Goal - CRUD images, writing, users
* Relations with other users - CRUD users, CRUD images and writing
* Relations with domain objects - CRUD images, CRUD writing