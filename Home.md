Welcome to the pitch-Estimation-t21016 wiki!
# Introduction
We, humans, are quite skilled at interpreting a person's sentiment when they talk, whether they are furious, pleased, or sad, based on how we hear the sound. But, if we're tasked with understanding the mood of hundreds of speech samples per minute, I'm sure you're worried we'll get dissatisfied or bored. But we're fortunate enough to have a high-performance computing machine waiting for us in our pockets. Let's put them to use and create an algorithm for ourselves.  
But wait this is quite a complex problem and how do you mathematically relate the perception of sound. Well, one thing we know is that a high pitch signal has a high frequency and a low pitch signal has a low frequency i.e pitch is although not a physical quantity but is closely related to the fundamental frequency of a voiced signal. So let's take the first step into our problem let's determine what is the fundamental frequency of a voiced signal which is the aim of this project.
# Basic Concept
 Now that we are aware of the problem let's focus on the solution I am using from the author.
The method we are using comes under the time-domain approach as the auto-correlation which is a naive approach it still has some issues which are discussed below but for now, we focus on how can we get the pitch by using the auto-correlation function.
Now the question comes what exactly is Auto-correlation?
Well, the answer is pretty simple that auto-correlation is the special case of cross-correlation that measures the similarity between two signals.

## Assumption
For the proper working of this PDA (Pitch Detection Algorithm ), we have taken those Frame as the voiced frame where the energy of frame is greater than or equal to the average energy of the whole frame else we consider it as an unvoiced frame. Although it is not a good way to segment the frame as many time the unvoiced frame also get considered as a voiced frame.

## Working of Algorithm
 Working of the Pitch Detection Algorithm can be understood from the following:
* read the sound wave from the user.
* Now divide the whole sound wave into small overlapping or non-overlapping frames using winSize and hoplen
* Now perform the segmentation of speech signal into the voiced and unvoiced frame
* for voiced frame perform auto-correlation and return the estimated pitch
* for unvoiced frame return zero