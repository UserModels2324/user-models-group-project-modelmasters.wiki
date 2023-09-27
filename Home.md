# ModelMasters 

## Members:
Bernard Renardi,
Thies Hoffmann,
Grace Hon,
Yara Bikowski



## Explain system basics

Overall, we want to see the influence of competitive elements on students' motivation to perform well on the fact learning task. We found some interesting papers to support our project:

### Competition is good for memory (e-learning platform):
https://doi.org/10.1371/journal.pone.0085434

### Competition is bad for memory (working memory and recall):
https://doi.org/10.1002/hbm.23396 

If possible, our user system can enable users to challenge friends or other learners on the platform (in real time?), with each person answering the same questions to inject a competitive but collaborative element. We also want to incorporate a rewards system (for example, Leaderboard/ Progress Bars/ Achievement Unlocks) to keep users motivated, however we are still deciding what would be the exact motivator (the reward? rate of completion?).

In terms of teaching content, we plan to teach a new language (Japanese). The reason we chose this is because according to [according to a study conducted in 2022](https://www.virtual-college.co.uk/resources/what-skills-do-people-around-the-world-want-to-learn-the-most#:~:text=According%20to%20the%20data%2C%20the,%2C%20Vietnam%2C%20Greece%20and%20Peru.), the most searched-for skill people want to learn worldwide is learning a new language. 

In terms of study setup, if possible, we would like to translate the system into the native language of the participants. 

## Algorithm

In a nutshell, the general SlimStampen algorithm would stay the same, but we would also include data from the competition to influence the algorithm, given that we have found literature that supports this. In other words, we would like to add a competition algorithm (either with: real-time competitors **_or_** to put users into a "fake" competition with computer-generated "users"). (Update: We have decided to go with the latter option) which will not change the order of facts. However, we will add an easier fact if the user is falling behind in the competition. 

## Interface ideas

In terms of presentation methods, we plan to use pictures, words, and competitive/cooperative elements. At the moment, we are still figuring out whether to add the competitive results (through a dashboard) during or at the end of the study. We have to keep in mind that the effect of competition is very likely highly individual, and we are currently working on how to make use of this knowledge. Thus, at the beginning of the study, we would also like to ask the users if they would or would not like to learn in a competitive environment as a way to understand how competitive our user group. In addition, we can also divide our user groups based on their competitiveness level, as a way to provide them with an appropriate setting for the study (competition mode VS no competition mode).

# Feedback from the presentation:
- How will user model change the application?
- Try to only need 1 experiment session
- Maybe look at how competition affects performance and then withhold?


Make a website with Python backend that has SlimStampen.
The experiment data is saved in a Database.
Send participants reminders but have them do at least one session.
We'll use a fake competition (easier to implement/change)
Change ranking in competition or change how to show competition.


# Ways to handle cold users:
- Start the study with a placement test of the language that they are about to learn
- Literature review to identify important user information (keyword: recommendation algorithm)
-> A questionnaire to learn about each participant (e.g., competitiveness, level of fatigue, interests, etc.)


# To do list:
- find literature to develop questionnaire
- determine how to adjust the competitive elements based on a theoretic framework