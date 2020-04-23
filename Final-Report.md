This is the final report for the capstone project Spectrum by Josh Hess.

## Contract Evaluation

### Primary Objectives
- Creation - The ability to create a new map resource of any size.
  - This is done in one of three ways and places. First in the screen that shows the maps associated with a given campaign allows one to load an already created map or to load one from a fresh template. Next in the map editor, there is a file tab that has a new button allowing one to launch into a fresh blank map. Below the new button are fields to change other properties such as the name and size of the map. There is also a duplicate button allowing a copy of the current map to made and loaded into the editor. 

- Customization - At least 12 different kinds of tiles to customize the map with.
  - The total amount of sprite resources I ended up with are as follows: 15 tiles, 21 items, 15 characters, and enemies. These can be found in the map editor among the associated tabs, or the assets folder in the root level of the project repo. All credit goes to the generous Calciumtrice over at opengameart.org for sharing the awesome pixel-art free of charge. You can find their stuff at https://opengameart.org/users/calciumtrice.

- Saving - The ability to save maps server side.
  - This is done from within the map editor. In the file tab, there is a save button that sends the map resource along with all the associated information to the server. The server then stores it in a mongo database.

- Loading - The ability to display all saved maps and load them into the editor.
  - In the campaign view, all the maps associated with that campaign are requested from the server and displayed.

- Resources - The ability to create maps (or other resources) in a different view than the map editor.
  - Currently, there are three create-able resources each having their own screens for creation. Campaigns can be created from the selection view, maps can be created from the campaign view and edited from the map editor. And characters can be created from the character editor.

- Grouping - The ability to group resources by their campaign.
  - As mentioned prior, campaigns are stored as resources each with a unique ID. This ID is stored along with other resources in the database to be able to sort or group resources by their campaign.

- Basic Viewing - While viewing a map the ability to switch between editor and view-only mode.
  - This is done through the viewer screen. The viewer screen is almost identical to the map editor screen except it has different UI elements. The viewer screen lacks the toolbar on the side and replaces it with an info bar on the top.

### Secondary Objectives
- Item Layer - A layer on top of the tilemap to place various items. ie rocks, trees, characters, and text.
  - This is achieved by a second _Asset_ layer that is functionally identical to the tile layer save for that it is rendered on top of the Tile layer and can have empty tiles.

- Characters - The ability to add characters to the map.
  - Characters can be made from the character editor which is accessible from within the map editor. As of now the only interactable or editable features of the character are the names, the image, and whether it is playable or not (this effectively determines whether it's an enemy or character). Once a character has been created it can be selected from the map editor and placed on the map. Only one instance of a character is allowed on the map at a time.

- Enemies - The ability to add enemies to the map.
  - Enemies are the same thing as characters. This is because there is no difference conceptually or functionally except that they can't be controlled by a player.

- Basic - Similar to before, but specifically for viewing the map with all other users on it.
  - Since the map saves the characters as a layer within the map the characters are always viewable from the map editor or the viewer screen.

- Player - Similar to basic viewing but allows simple interaction with the map. At a minimum the ability to move around their player.
  - Once a player has entered a session, the player can then control playable characters. A character can be set to be playable from the character creation screen.

- Game Master - Like player but allows complete interaction with the map. Additionally, any game master notes are only visible to the game master viewing mode.
  - The game master has identical controls as the player, except they are not limited to only playable characters. Thus the game master can move around any character on the map during a session.

### Tertiary Objectives
- Complete synchronization across all viewer modes in the same campaign.
  - While being a fairly ambitious goal, it is now complete. This was perhaps the most difficult functionality to add _(albeit far less time consuming)_. Within the server, there is a session manager class that keeps track of all open sessions and users in those sessions. From the map editor, a user can launch a session with the map they are editing. This sends a request to the server to create a session group for that user which includes the relevant details, such as the map to be used. Once the session is created the server sends back the session information which includes a unique 4 character code that can be used by other players to join the session.

- Service as a subscription model. This would include registering as a business with PayPal or some payment service. Integration of their API to the website. Having the website integrate into the backend project to allow paid-for members to access content from multiple devices.
  - This was not accomplished. It is, however, the next task I want to fulfill the project. This will be implemented side by side with a login and account/user information screen.

- A forum to allow users to share creations with a wider community.
  - This was pretty over ambitious and has not been accomplished. One day though...


## Final Reflections

This project was primarily built on principles I have learned before. I have made many websites within various frameworks both for school and as personal projects. For the most part, I'm already considerably competent with TypeScript, Vue, web servers, and the many other things that go into the web development process. This project was less about trying to learn new languages, frameworks, or theory. What I aimed to gain had more to do with project management and organization. I wanted to embark on a challenging journey that would force me to use many of the skills I've already learned in a useful and systematic way. I think the Spectrum project has posed such a challenge. Not only did it draw on my knowledge of web development to frame the project, but it also required the usage of techniques that go down to the core of application or game programming such as using graphics pipelines and rendering APIs. Since it used a web server with heavy storage requirements for the backend it also drew upon my knowledge of networking and interacting with databases. Since it was supposed to be hosted in the cloud it utilized my understanding of how to set up a Linux box with Nginx and proper security through SSL certificates. Since I wanted an automated build process to accompany the webserver hosted online I had to dig into my understanding of continuous development and integration. All of these tasks and more were demanded by the Spectrum project.

One thing I would have liked to do differently would be to have worked more consistently. I tended to work in considerable spurts of creative ambition. There would be weeks where I would literally devote all of my spare time to the project and other weeks where I would spend no time on the project. This ended up making it hard to stay task-oriented. Another thing I wish I would have done would be to have framed the entire UI from the beginning. In the first month, I had made wire-frame versions of the key pieces of UI. These ended up not being that useful since they tended to lack sufficient details. In addition, I ended adding a lot of UI I had not thought would be necessary. Part of this obviously requires practice in order to maintain an understanding of what will be necessary for any given design challenge. However, I believe a great more could have been done on my part through careful attention paid to my organization and procedure.

Moving into the future, I fully intend on seeing this product through to being a viable product. Right now, I believe it is a very successful prototype of functionality. However, I would like to continue to flesh out the feature set until it's able to compete in the market as a useful product. This includes various tasks that I won't cover here. 

In doing this project I felt a real appreciation for an art that I used to despise. I used to loath web development, viewing it as a _lesser_ form of programming. I thought truly impressive and beautiful code could only be written in lower-level languages such as C++ or C#. While I'll never lose my love for application programming and truly object-oriented languages, I have since begun to enjoy web dev and, in part through this project, hope to continue working on the web.

<sub>For evidence of each task see [this](https://drive.google.com/drive/folders/1WYzPDBEB6EiIpzT7PotoktDTD1pnTpP0) google drive folder</sub>

## Final Product [![Generic badge](https://img.shields.io/badge/Version-0.9-green.svg)](https://github.com/euthyphro666/spectrum/releases/tag/v0.9.0) 

Live Website* - https://spectrum.joshhess.dev 
Final Source - https://github.com/euthyphro666/spectrum/tree/v0.9.0 <br />
Final Package - https://github.com/euthyphro666/spectrum/releases <br />
Final Presentation** - https://www.youtube.com/watch?v=MHhtouS-pr4 <br />

<sub>*Please note that at the time of writing this (10:00PM 04/22/20) the DNS proliferation of the live website hasn't finished. It can take up to 24 hours before the website is seen everywhere on the internet.<br />
**Also, the quality of the video may be terrible for roughly 24 hours until youtube finishes processing the HD versions.</sub>

## Final Breakdown

| Hours | Task | Description |
| -- | -- | -- |
| 100 | UI Programming | All the actual web programming to make the website appear as it does. This was primarily done using Vue and Typescript. |
| 40 | Frontend Logic | This includes all the functionality that went into the map editor and other tools available in the project. |
| 20 | Backend Logic | Setting up the web server and all the HTTP hooks for allowing communication between server and client. As well as database setup and any other things run on the server end. |
| 10 | Creative Acquisition | This includes time spent planning, designing, and mocking UI. It also includes the time spent finding the actual assets used in the project. |
| 10 | Integration | Time spent setting up the git repo, the hosting server, the build process, and other such tasks. |

| Lines of Code | Project |
| -- | -- |
| 3,870 | Frontend |
| 1,780 | Backend |
| 904 | Showcase Site |
| __6,554__ | __Total__ |

