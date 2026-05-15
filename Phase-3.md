# Phase III: Usability Evaluation

## Introduction

Cross Playlist is an app that seeks to allow the creation of centralized playlists 
of music from various platforms. In doing so, the app aims to solve the 
problem of users having to switch between applications to play the music they desire. 
During this phase, our team prepared to conduct user tests by completing the CITI 
training for *Social and Behavioral Responsible Conduct of Research*, completed a 
pilot test with one of the team members, and submitted the required *IRB application* 
to conduct our research practice tests. Our team also improved and refined our 
wireframe into an interactive prototype to make the UI and features more user-friendly.

## Methods

Our study was formative, using a think-aloud protocol where participants narrated 
their thought process while interacting with the prototype. This helped us understand 
not just whether tasks were completed, but why participants made the choices they did. 
Each participant completed five structured tasks and provided ease-of-use and 
satisfaction ratings on a 1 to 5 scale after each one. Qualitative data were also 
collected through open-ended debrief questions at the end of each session.

For our study, we had n=6 student participants from the same UX class, all interacting 
with the same [Figma Prototype](https://www.figma.com/design/RJpFfhDEXZBB9vYHgKveCM/Prototype?node-id=0-1&t=VePJiWbeKSwUMvd0-1) 
individually and following the moderator [Protocol](https://docs.google.com/document/d/1GahqyysG0Tj8vuhI4nqtSrhS3rmn8XADW3VWriF9-Ag/edit?usp=sharing). Sessions were conducted 
In library study rooms with a moderator and participant present, observations were made 
recorded through written notes, which were then transferred to the data spreadsheet.

### Tasks and Their UX Rationale

* **Task 1 – Search and Playback**
  *Scenario:* You're feeling nostalgic and want to listen to music from the early 
  2000s. Try to find a song and start playing it.
  *UX Component:* Learnability and discoverability. This task reveals whether users 
  can find the search function and start playing a song on their first try, showing 
  how intuitive the core navigation is.

* **Task 2 – Cross-Platform Search**
  *Scenario:* You're curious to see what's available on a different music platform. 
  Try to find and play a song from a different source.
  *UX Component:* Feature discoverability and icon clarity. Since switching platforms 
  is the app's main feature, this task reveals whether users can actually find and 
  understand how to do it.

* **Task 3 – Playlist Creation and Song Addition**
  *Scenario:* You want to organize songs you enjoy into a playlist. Create a playlist 
  and add a song to it.
  *UX Component:* Task flow and efficiency. This task involves multiple steps, so it 
  reveals whether users can move through the workflow without getting lost and whether 
  the app is organized the way they expect.

* **Task 4 – Queue Management**
  *Scenario:* You're going on a road trip with friends and want to queue up songs to 
  play. Add a few songs to the queue.
  *UX Component:* Discoverability and feedback. This task reveals whether the queue 
  feature is easy to find and whether users feel confident that their actions 
  actually worked.

* **Task 5 – Returning User Playlist Interaction**
  *Scenario:* You return to the app a few days later and want to continue building 
  your playlist. Find your playlist, add another song to it, and then play a song 
  in the playlist.
  *UX Component:* Consistency and memorability. This task reveals whether users can 
  pick up where they left off and whether skills from earlier tasks carry over 
  naturally.

## Findings

Our findings across all five tasks had average scores around 4 out of 5 for both 
ease of use and satisfaction. Overall, the app performed well, with approximately 96% 
task completion, but two tasks pulled the scores down significantly. Tasks 1, 4, and 
5 (search, queue, and returning playback) averaged around 4.5 out of 5 for being 
straightforward to complete. Tasks 2 and 3 (cross-platform switching and playlist 
creation) averaged closer to 3 out of 5. Three things accounted for the lower scores 
on these tasks:

1. **Platform switch icon confusion.** Five of six participants tapped the platform 
logo first expecting it to switch platforms, rather than the dedicated toggle button 
beside it.
2. **No "add song" button inside the playlist view.** Participants who navigated into 
a created playlist couldn't find a way to add songs from within that view and had to 
go back to search to do so.
3. **No "create new playlist" option in the "add to playlist" menu.** Multiple 
participants went there first, expecting to find it, but the option wasn't there.

It is also worth noting that while most participants understood the three-dots context 
menu, one participant found it unclear for accessing song and playlist options, 
suggesting it may not work for everyone.

Debrief responses also brought up some recurring feature requests across multiple 
sessions, including a "play next" option from the search screen, genre filters, 
tooltips on icons, a help menu, and crossfade or song quality settings. These weren't 
blocking issues, but came up often enough to be worth considering.

All six participants said overall navigation was easy and responded positively to the 
cross-platform concept and dark UI.

[Data Collection](https://docs.google.com/spreadsheets/d/1PVV430exYuN2FbZzYzfRQGz0zyOegYIxmlqOnbhHprk/edit?usp=sharing)

## Conclusions

Cross Playlist has a strong foundation, with an approximately 96% task completion 
rate, average scores of 4 out of 5, and positive feedback on the clean dark UI and 
app concept. The main recommended changes focus on the areas that caused the most 
confusion during testing.

**Recommended changes to improve the user experience:**
* **Redesign or relabel the platform switch button** so it is clearly distinct from 
the platform logo. A tooltip or label would help since five of six participants 
tapped the wrong thing first.
* **Add a dedicated "Add Song" button within the playlist view** so users don't have 
to leave the playlist to add songs to it.
* **Add a "Create New Playlist" option within the "Add to Playlist" menu** since 
most participants expected to find it there.
* **Consider adding a "Play Next" option from the search screen**, as it came up 
across multiple debrief sessions unprompted.
* **Revisit the three-dots menu** to make it clearer for users who may not recognize 
the convention, while keeping it for those who do, since it worked well for most.

**Aspects of the design affirmed to remain as-is:**
* The **search bar** was found immediately and used successfully by all participants 
in Task 1.
* The **dark theme and overall visual layout** got consistent positive feedback and 
didn't cause any usability issues.
* The **home screen layout and bottom navigation** were easy to orient within and 
well received across participants.

## Caveats

The study is limited in a few ways. With only six student participants, the sample 
lacks variety, so findings should be treated as directional rather than definitive. 
All participants were already familiar with platforms like Spotify, YouTube, and 
Apple Music, which likely made familiar tasks like search feel easier than they might 
for a less experienced user. Since participants were all from the same UX course, they 
may also share biases that don't reflect the broader target audience. Finally, 
because the prototype was built in Figma with simplified interactions, some of the 
confusion or ease participants experienced may reflect the prototype itself rather 
than the actual app concept.