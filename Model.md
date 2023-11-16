# Model
Our model was an extension of the provided SlimStampen model.

The website where participants did their experiment sessions, contains a toggle that participants can click to see a leaderboard.
Our model keeps track of how often each participant has clicked this toggle during a single session.

## The competition
The competition that is shown on the leaderboard is a fake competition.
The scores of the different teams are only influenced by the accuracy of the participant's answers.
The participant team's score will increase with a random number between 0 and 3 whenever they have answered a question correctly. 
However, their team's score will decrease with a random number between 0 and 3 whenever they answer wrongly.
The other teams score will randomly increase between -3 and 3 whenever the participant answers incorrectly and between -3 and 2 when the participants answers correctly.
This difference was done to make it slightly easier for the participant to increase their team's score during the difficult questions in the session.

Our aim wasn't to stress participants, but rather we wanted to emphasize focus and memorization.
This informed our design of the leaderboard by having participants be part of a team and scoring these teams based on accuracy percentage rather than a point system that increases with each correctly answered question.
