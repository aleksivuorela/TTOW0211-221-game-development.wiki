## Contents
* [Introduction](#introduction)
* [Pre-course Assignments](#pre-course-assignments)
    * [PCA4](#pca4)
* [Lectures](#lectures)
    * [3.4 - Mobile Game Development](#mobile-game-development)
    * [27.3 - Game Graphics](#game-graphics2)
    * [21.3 - Game Graphics](#game-graphics)
    * [20.3 - Commercial Game Production](#commercial-game-production)
    * [13.3 - Game Design & Post-mortem Analysis](#game-design-and-post-mortem-analysis)
    * [7.3 - Manuscripting, synopsis](#manuscripting-synopsis)
    * [6.3 - Game project experiences](#game-project-experiences)
* [Project work](#project-work)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)
    * [Self evaluation](#self-evaluation)

## Introduction

Greetings, I'm Aleksi and I'm doing my 3rd year studies in software engineering at JAMK.
I like to develop games as a hobby and you can find some of them under my [Github repositories](https://github.com/aleksivuorela?tab=repositories).

I have experience programming games with various technologies: from real-time multiplayer browser game made with NodeJS & Websockets to 3D hospital game made with Unity during Challenge Factory 2016. In the game development project I would like to get the role of a game programmer. I've been looking forward to this course the most in my studies!

## Pre-course Assignments
### PCA4

I would like to make a 2D platformer game for Android and release it to Google Play. I haven't made a platformer nor mobile game yet and I think it would be fun. 2D platformer game should be simple enough to finish during the course. 

The controls are often annoying for mobile games, I really hate the on-screen controls that try to emulate a gamepad. I find the simple ones where you just tap the screen to jump in a endless runner to be the must fun. I would like to create a game like that with some unique and cool setting like:

1\. bouncing off huge mushrooms in a trippy forest

![](https://github.com/aleksivuorela/TTOW0211-221-game-development/blob/master/img/shroom_sprint.png)

2\. jumping around in space with weird gravity and a jetpack

![](https://github.com/aleksivuorela/TTOW0211-221-game-development/blob/master/img/space_goblins.png)

3\. swimming and dashing under water in the ocean

4\. driving a mine cart on rails in a spooky mine

5\. swinging through the jungle on vines as a monkey

## Lectures 

Notes from the lectures whenever I wrote them down.

<a name="mobile-game-development"></a>

### 3.4 - Mobile Game Development

The lecture was about mobile game development by Mikko Tyni.

**Publisher**

* Publisher is not needed, but provides marketing muscle
    * They have good connections and can get your game featured

**Why F2P?**

* Leading business model in gaming (both mobile and PC)
    * Over 90% of all mobile games revenue in 2016
* Minimal barrier of entry for the user
* Theoretically unlimited revenue opportunity
* F2P vs Premium:
    * "Premium game is a store that sells only one item!"

**Development of F2P game**

* MVP (Minimum Viable Product) philosophy prevails
* Game should be released to market as fast as actual "offline" production is just a portion of its life span - think the game as a service that will be "on" forever

**Soft Launch**

* Game is released for test market(s) that resembles intended main market
* Purpose of the Soft Launch is to gather data on its market performance and user behavior

**Global Launch**

* Release of the game to all markets
    * Localized versions for all market-relevant languages
    * Not just language but complete "culturalization"!
* Most of the UA budget is spent right around Global Launch
    * Digital marketplace featuring
    * Advertising campaigns
    * Youtubers
    * Press coverage
    * Paid downloads
* Active community

**Servicing / Live**

* Most modern mobile game life span can be divided to Production & Live phases
* During Live phase the game is regularly updated and new content released
* Games are usually live for at least 2-3 years, no actual limit exists

**Development teams**

* Modern mobile game development has its roots in Agile/Lean driven thinking
* Ideal of small, highly autonomous expert teams without rigid hierarchy
    * "6 guys, 6 months" mentality

**Marketing & User Acquisition**

* Mobile game marketing is centered on User Acquisition (UA)
* Both paid and viral UA exists
    * Viral hits such as Flappy Bird are very rare
    * Paid installs help provide initial chart boost
* UA costs are going through the roof: in Q4/2016 ~$4 per loyal user (opens app 3+ times)

#### _Mobile game Art_

**Challenges**

* Variety of devies
    * Layouts: landscape / portrait
* Optimazation! App size should not grow too much
* Localization friendly design

**UI/UX design**

* In short: UI = looks, UX = functionality
* Design ground up for touchscreen, "porting" of keyboard & mouse bound games rarely works well
* Conform with conventions!

**2D Art**

* Usually high-res raster images based on vector art
    * Pure vector art performs sub-par on many mobile processors

**3D Art**

* Performance issues are still there
    * Multi-channel texturing is costy
    * Texture memory optimization is the key
    * Alphas should be avoided
* Polygon resolution practically has no hard limits
    * Hero assets usually ca. 5000-10 000 tris

#### _F2P 101_

* Game is provided as a service, not as standalone, one-time edition
    * Players expect game to provide fresh content and genuine progression
* "Bartle types" - 4 core gamer types:
![](https://repignite.com/wp-content/uploads/2014/07/richard-bartle-player-types.jpg)

**Core Loop**

* Should always be free

![](http://3.bp.blogspot.com/-6Cd4qafAjf8/UFG0-DX8hwI/AAAAAAAAAgU/jdUJo9PRNCA/s640/Presentation2-1.jpg)
![](http://i.imgur.com/vNX98ap.jpg)

**Retention**

* Retention = User returning to the game after 1st/Nth playing session
* Only by high retention monetization can happen!


<a name="game-graphics2"></a>

### 27.3 - Game Graphics 2

Today's lecture was by Mikko Tyni once again and it was mostly stuff about Art Director's role. It was not very interesting because it doesn't concern me at all as I'm strictly a programmer. Mikko showed us some pitch material from real games which was nice to see, but we were not allowed to take photographs of it.

<a name="game-graphics"></a>

### 21.3 - Game Graphics

Today's lecture was about game graphics by Mikko Tyni. The lecture started with a bit of history of game graphics, which was really interesting.

#### _3D Game Art_

* In 3D space, 3D objects consist of polygons/faces that in turn are divided into triangles, edges and vertices. A collection of polygons is known as mesh.
* These objects can have different surface materials that are either procedural or bitmaps, which are called textures.
* Bitmap textures are projected on 3D geometry by assigning 2D texture coordinates known as UVs.
* Creation of texture coordinates is called UV unwrapping: polygons are flattened.
* Textures can be repeated multiple times on 3D surfaces. This is called tiling.
* A 3D model always has a pivot. It is the point around which the movement and rotation of the model takes place.
* Polygon count is the number of triangles on the object.
* LOD = Level-of-Detail, more low-detail versions of the object can be used when it's seen further away.

**Modeling techniques**

* Polygonal modeling is the classic and most used modeling style in games. In polygonal or box modeling, the mesh is built "outwards" by extruding and subdiving.

**Bones, rigs, skinning**

* 3D objects can be animated using bones which are attached to certain vertices of the mesh, this is called **skinning**. Usually multiple bones influence the same vertices with different intensity - a process known as **weighting**. The skeleton configuration and setting up animation controllers is called **rigging**.
* Mixamo AutoRigger allow for "one-click" easy automatized rigging and skinning of a character.

**3D animation**

* 3D animation takes place by moving and rotating bones over the timeline and manipulating their movement curves.
* Kinematics systems are used to simulate movement chains (FK & IK), e.g. shoulder to hand.

**Texturing**

* Texturing is creation of texture maps. 
* Different texture types include e.g. Diffuse, Normal, Alpha and Specular maps.

**Rendering**

* Rendering is the computation of the final picture where the entire 3D scene's geometry, texture and shading information are combined.

#### _2D Game Art_

**Categories**

* Digital painting
* Photo-sourced
* Vector art
* Pixel art

By usage:
* Concept art
* In-game art
* Animation
* UI art
* Marketing art
* Motion graphics


<a name="commercial-game-production"></a>

### 20.3 - Commercial Game Production

Today's lecture was about commercial game production by Mikko Tyni.

Structure:
 * Project life cycle
 * Milestones
 * Team structure
 * Production methodology
 
 Ballparks to begin with:

 * Tony Hawk's Underground 2: **Optimized extreme** - 65 people in 1 year
 * Starcraft 2: **Incumbent high-end case** - 350 people in 7 years

Presentation is built around 18-months / 20 people / 1M EUR model (standard model). Most Finnish game studios work with this.

**Life cycle of a game project**

1. Concept phase: Idea -> Concept
2. Greenlightning (approve concept, fund development)
3. Pre-production
4. Production
5. (Post-production)
6. Release
7. DLC? Live? Sequel?

-> New project pitch & sales (core team splits around the beta)

**Ideas**

* Game idea can spark from a dream/picture/mechanic/theme
* Brainstorming process to generate and iterate ideas
* Idea can also come from outside the team (e.g. publisher, client)
* This phase is extremely challenging -> set some high level constraints early on
* Vision is formed out of an idea -> snowball effect

**Vision**

* Core vision should be summed up to a one-liner:
    * "Fresh take on citybuilder with politics and history" (Urban Empire)
    * "Firefighter RTS with management gamepla" (Rescue)
    * "Imagine Transport Tycoon within SimCity" (Cities in Motion)
* Supplement with charts, pictures or video montage from existing games etc.

**Concept Phase**

* In concept phase, a game vision is internally greenlit and refined into a game concept
* Solid game concept should have at least the following information:
    * Working title (preferably with logo & tagline)
    * Platform, Genre, Target Audience, Market/Competition, Play modes
    * Business model (premium / F2P)
    * Game Pillars (sentences that define, what the game will be)
    * Core Loop(s) (repetitive parts of gameplay)
    * Session & Play-through time
    * Key Selling Points (derive from Game Pillars, but from marketing point-of-view)
* 1-3 mid-game mockup screenshots to illustrate the intended look & feel
* Preferably an early proof-of-concept prototype
* Concept Phase ends with pitching of the Game Concept

**Pre-Production Phase**

* Usually only after the project is greenlit (= deal signed)
* Core team is assembled, all disciplines work on prerequisities for production
    * Research, inspiration, benchmark, analysis
    * Documentation!
    * Pipelines, architecture
    * Standards, conventions, asset tests
* "To minimize experimentation and unknowns"
* "To identify what the game needs" (Roadmap for the rest of the project)
* Usually 2-6 months

**Production Phase**

* Production is divided to milestones:
    * Milestones provide leverage and allow progress tracking
    * Milestones are greenlighted and upon approval, developer receives MS payment
* Vertical Slice (= 10-15 minutes demo of "final game"):
    * Pros: Enables early marketing and press coverage as game appears "complete"
    * Cons: To achieve VS target, in many cases throw-away code and assets need to be made and it easily sidetracks priorities on project level
* Production ends in Beta, which is traditionally "content freeze"

**Release, Updates, DLCs**

* Community operation is very important nowadays!

**Development Team**

* _Traditional setup_ has lead programmer, lead artist etc. _Self-reliant mini team_ doesn't have any leaders, so individual responsibility increases but it allows for more freedom.

* Game producer is responsible of succesful completion of the project and delivery of the game
    * In time, in budget, in agreeed quality and content
    * Producer/Designer combination is in innate conflict!


<a name="game-design-and-post-mortem-analysis"></a>

### 13.3 - Game Design & Post-mortem Analysis

Today's guest speaker was Klaus Kääriäinen. He mostly talked about two games that his company SIEDI had released and how they failed. Key points that I gathered from the lecture:

**How Not to Release a Game**

1. Say **_no to publisher_**! If you really need one, read the contract well.
2. Don't release a game before people even know you're making it. Get a fanbase before release.
3. A lot of features doesn't always mean it's a good game. Find the niche niche!

**How to Make a Good Game**

* Proper "core loop"
* Couple of polished features
* A lot of testing
* Answer the **_WHY_**
* Why do people play this game, why we differantiate from others, why are we making this game in the first place?

**Post-mortem**

* Was the game a hit? Why or why not?
* What made the game especially good?
* What's especially bad in this game?
* How does it differentiate from other games?
* What should they have done differently? (design or development vice)
* Can you make same kind of game, why or why not?

**Sales**

_Gunnheim_
* Costs: 124200e
* Sales: 12000e
* Result: <span style="color:red">-112200e</span>

_Hypersensitive Bob_
* Costs: 55200e
* Sales: 2800e
* Result: <span style="color:red">-52400e</span>

<a name="manuscripting-synopsis"></a>

### 7.3 - Manuscripting, synopsis

Today's lecture was about narrative in games by Ilari Miikkulainen. He was comparing game narrative to TV series (rather than movies), where every episode has some conflict and the suspense rises from episode to episode. This all boils down to the following arc that he introduced:

![](http://4.bp.blogspot.com/_3myC4xuC1-g/ScHSSt2uOVI/AAAAAAAAAHw/PSdHCHhfDLk/s400/narrative_arc.jpg)

He also talked about creating characters for games, and the key point that I learned was: _"Interesting characters make an interesting plot, not the other way around"_.

<a name="game-project-experiences"></a>

### 6.3 - Game project experiences

Today we had a lecture by Dmytro Zhovtobryukh, the CEO of Snowhound Games. He was talking about how to start an indie game company. Key points that I learned from the lecture:

* Get your team together and make a game ready for releasing **before** establishing your company
* _"Fail fast, learn faster"_

## Project work

Weekly recap of what I've done in the game project.

### Week 1
_13.3 - 19.3_

We officially started the game project on 13.3. First thing that I did was start tracking my time spent on the project with [Toggl](https://toggl.com/) that Paavo suggested. It turned out to be very simple and useful tool. On the first day I dabbled with the _First Person Character Controller_ from _Unity Standard Assets_. Also I made the character be able to pick up items.

On the second day (14.3) I created the Unity project and Github repository for our game project. There was a little hassle with the _.gitignore_ file, because I didn't want to throw every file to Github. Turned out you only need the _Assets_ and _ProjectSettings_ folders, the rest Unity can generate itself. After I got the project + version control up and rolling, I started working on picking up and equipping **a crowbar** that our awesome artist Valtteri had created.

### Week 2
_20.3 - 26.3_

On the second week I created the **inventory system** for our game and the **flashlight**. Also I fixed a lot of stuff like the equipped item clipping through objects. I solved it by adding a second camera which renders only the equipped item using a different culling mask.

### Week 3
_27.3 - 2.4_

I created the **interact system** for our game where the player can interact with items and objects in the game by pressing E. I continued to work on the inventory and finished it. Also I added lots of new objects to the game that our artist had created.

### Week 4
_3.4 - 9.4_

I created a new custom **FPSController** for our game as the one in Standard Assets wasn't quite enough for our needs. I mixed together the one found in Standard Assets, FPSWalkerEnhanced (made by the Unity community) and some of my own stuff. I created the **combat system** for our game and made melee attack (+ animation) for crowbar.

### Week 5
_10.4 - 16.4_

I created the **door system** for our game, where the doors can be opened with a key or broken with crowbar + animations for doors. Also I did lots of updates to the interact system and started to work on the win condition of the game, the **Boat quest**.

### Week 6
_17.4 - 24.4_

This was the final week before the demo and I had to do a huge crunch to finish it. I started by finishing the win condition: Boat quest. In the quest, the player must first find the boat's motor and then carry it to the boat (created **CarryObject** system for this). After carrying the motor to the boat, you can attach it to the boat. After that, the player must find gasoline because the fuel tank is empty. After finding it, the player can fill up the fuel tank and sail away from the island to victory!

Next, I created the **shooting system**, which added a second win condition to the game by killing the monster. I also created animations for shooting/reloading and the particle effect for the muzzle flash.

Finally, I added stamina for the player, player death effects, victory/defeat screens, drinking alcohol to improve stamina + reduce fear level, cheat console for Paavo (:D) and lots of sounds to the game, such as footsteps depending on the surface. After adding the sounds, the game actually turned out pretty scary surprisingly! I'm very happy how the game turned out, but more time to finish it would've been great!

### => Total hours spent on project (Toggl): ~150-200h

### Self evaluation

My main roles in the project were:

* Programming all the functionality in the game, except Monster AI (made by Janne) and graphical effects in the scene (skybox, underwater, etc. made by Jani). I had experience with Unity before so I was familiar with many things already. I have not created a 3D game before though and I learned lots of new stuff on the scripting side of 3D games.

* Unity project coordination: I had most experience with Unity in the team so I managed integrating stuff that people had created on their own: adding graphical assets to the game, merging code/scenes etc. I knew from past experience about the painful merge conflicts of scenes. I tried out the **UnityYAMLMerge** tool in this project ([Good tutorial](http://werc.iridia.fr/Blog/2016/02/11/0/)) to fix them and it worked quite well, but manual conflict solving was needed often too.

### => Grade suggestion: 5