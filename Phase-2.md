# Phase II: Refining interaction and designing wireframes

## Introduction
Cross Playlist is an app that seeks to allow the creation of centralized playlists of music from varying different platforms. In doing so, the app aims to solve the problem of users having to switch between applications to play the music they desire. During this phase, we refined our designs based on feedback we received from outside evaluators. We received informal feedback from fellow undergraduate Software Engineering students during our Software Engineering team's demo. We also gathered insight through cognitive walkthroughs conducted by four external Usability Engineering evaluators from peer UX teams.

## Methods
For our second phase, we used two research methods: informal feedback gathering and cognitive walkthroughs.

We gathered informal feedback during the Software Engineering team's demo, where undergraduate Software Engineering students answered two questions after viewing the project:
* What apps do you use to listen to music? (What do you like about them? What do you dislike?)
* Are there any issues you see in our project?/What would you like to see added?

We also conducted cognitive walkthroughs using medium-fidelity wireframes we created to represent our app. We designed these wireframes to align with the scenarios from Phase I, creating enough frames to not only display our app's layout, but also to evaluate how well our personas could complete their given scenarios. We asked four external Usability Engineering evaluators from peer UX teams to walk through the app, acting as one of our personas, Jacob, to complete Scenario 1 (Jacob can’t find a song). For each step of their walkthrough, they answered two questions:
* Will the user know what to do at this step?
* If the user does the right thing, will the user know that they did the right thing and are making progress toward the goal?

Each evaluator submitted a brief write-up of their successes and difficulties during the walkthrough, and whether or not they could complete each goal as the persona.

## Findings
Informal feedback from the Software Engineering team's demo revealed several useful insights about user preferences and expectations. When asked what apps they use to listen to music, two participants reported using Spotify, and one reported using Apple Music. Participants appreciated features like Spotify's radio and DJ-curated playlists based on similar artists, as well as Apple Music's play similar songs and genre-based radio features, suggesting that music recommendation and radio-style functionality is something users value highly. A commonly shared dislike across platforms was the inability to scrub or scroll to a specific point in a song. When asked about the project specifically, participants noted that the UI felt too large, expressed a desire to import existing playlists from other services, requested a more prominent search button at the top of the screen, and asked for a dark theme option.

Our cognitive walkthrough results showed that our four evaluators had relative success completing their given scenarios, but encountered several issues related to clarity and missing features. Mainly, evaluators had trouble discovering how to change the song platform they're searching on. Other issues included finding the song queue or figuring out how to edit and delete their playlists. Our research showed that these gaps in clarity and functionality could present significant usability challenges for many users of our app.

## Conclusions
Based on the results of our research, we gained valuable insight into how outside users perceive our app, as opposed to our potentially biased view of it. After our research, we opted to readjust our wireframes to more closely adhere to the needs of our potential users. Specifically, we made the following design updates and recommendations based on our findings:

* **Navigation and clarity** — We added back buttons to screens where they were missing on our wireframes and made other additions to make actions more apparent to users
* **Search accessibility** — We noted that the search button being included at the top of the screen better matches user expectations
* **Playlist importing** — We identified playlist importing as a high-priority addition based on feedback from the SE demo
* **Song radio/recommendations** — Given that multiple participants cited radio and similar-song features as their favorite aspect of existing apps, we flagged this as a desirable feature for future development
* **UI scaling and theming** — We noted feedback about the SE demo UI feeling too large and the desire for a dark theme as refinements to address in the next phase
* **Song scrubbing** — We identified the ability to scroll to a specific point in a song as a feature that should be supported in our player

During our second phase, we made significant progress in solidifying our app's UI concept, and we will finalize our complete vision in the next phase.

## Caveats
The main caveat with our research is that our feedback groups consisted entirely of our peers in UX and students in the Software Engineering course. Ideally, we would perform research in a professional, unbiased environment, since these groups are more likely to share similar opinions on our app than a broader sample of real-world users would. Secondly, some members of our group had limited experience creating wireframes, which led to missing or unclear frames that prevented some evaluators from completing their scenarios entirely.