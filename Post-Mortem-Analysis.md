I found the postmortems of two of my favourite games ever: [Ratchet & Clank](http://www.gamasutra.com/view/feature/131251/postmortem_insomniac_games_.php) and [Resident Evil 4](http://www.gamasutra.com/view/feature/195143/postmortem_resident_evil_4.php). 
I read the articles and found some really interesting points that I have listed below.

## Ratchet & Clank

### 1. Prototyping

* This process saved us a massive amount of time, since we only built final models and did final coding once we were sure that the enemies would work. 
* Conversely, on the Spyro series we were always ripping things out and starting over during production, since we rarely prototyped gameplay.

### 2. Setting reasonable design goals

* Even though the concept behind Ratchet & Clank was ambitious for us (integrating RPG elements into an action-platformer), we were careful not to cram too much stuff into the initial design.
* We also made sure that nothing went into the design unless we were very sure that it was going to work. Early prototyping was key here, but so was an attitude of general restraint.

### 3. Focus testing

* Most games go through focus testing at some point. Publishers and developers alike want to see how people react to the game and whether it's too difficult or too easy. Because it's the best way to tune the gameplay, we've focus-tested our games since the first Spyro. But with Ratchet & Clank we went overboard. 
* If we had waited until the end of the project to burn playable discs, the bug list would have been overwhelming and we would have missed our ship date by months. 

### 4. Collaborative design

* During Ratchet & Clank, a large percentage of the team contributed ideas outside of their particular areas of expertise, making the game one of the deepest and most varied titles we've developed. 

### 5. Immense level designs

* Our level design ambitions pushed the limits of time and resources we had allotted.
* Out of this stress came a more team-oriented approach to level design, where we now involve a large number of people -- artists, programmers, sound engineers, and others -- earlier in the design process.

## Resident Evil 4

### 6. Improved Workflow

* As opposed to the old flow, which put the heft of the workload on the programmers, the new system actually resulted in the designers being able to contribute more frequently and more directly, thus minimizing the amount of time lost.

### 7. Cutscene Integration

* By incorporating an action button into the cutscenes, we made it possible for players to interact with the in-game movies.
* The player might not pay close attention or might even put the controller down, and either way, that's not what we want.

### 8. Believable Images, Appealing Characters

* Creating believable images doesn't necessarily mean that the images need to be factual and realistic. Rather, they should engross players and be believable within the game's universe.
* In regard to creating more appealing characters, there's a wide range of opinions on the topic. In our meetings with Shinji Mikami, the game's director, he stressed that the most important factor in making a character appealing is to create believable facial expressions and gestures. Characters should exhibit appropriate feelings and expressions for a given situation, while also expressing their individual personalities.

### 9. Reinvented Gameplay

* Early in development, through trial and error, we found that the game was scary, but had a low fun factor -- we needed to rethink both the gameplay system and the fear component. 
* We restarted the project four times in order to ensure that this title would be interesting and fun for the consumer; there had to be more to the game than just fear.

### 10. Data Constraints

* We often needed to display a very large number of characters at once. As a result, we needed to carefully apply model textures for these types of scenes. Normally, an enemy character in the game has about 3,000 polygons and is about 400K of data space. There are some scenes in the game, though, that had up to 25 characters on screen simultaneously. We weren't able to adjust all the memory and image storage to the level that would be required for us to keep those 3,000 polygon models intact.
* In order to address this issue, we decided to adjust the amount of data per model in each scene, and even in cuts within the scene.
* Therefore, we created two additional variations of the model: mid-resolution, which are approximately 2,000 polygons, and a lowresolution model with about 1,000 polygons. These three models would switch depending on the situation. 