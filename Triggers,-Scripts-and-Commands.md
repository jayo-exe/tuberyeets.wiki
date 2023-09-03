The things that TuberYeets does (called _Actions_) to respond to Events are organized into Triggers, Scripts, and Commands.  This lets you write sequences of actions that should occur based on different trigger conditions.

## Triggers

![Trigger Listing in TuberYeets](https://github.com/jayo-exe/tuberyeets/assets/112520757/88cd21ac-1275-4e49-a5c9-dc8a70493f18)

The center of the TuberYeets Event Model is the _Trigger_.  a Trigger contains an _Event Type_ to respond to, as well as some _Trigger Settings_, based on the Event Type.  A Trigger also includes one or more _Scripts_, in turn containing _Commands_

![Trigger Edit modal in TuberYeets](https://github.com/jayo-exe/tuberyeets/assets/112520757/1b5471d7-bf51-4b19-8ef7-3c364e1ee942)

## Scripts

a _Script_ is a list of _Commands_ to be executed as part of an activated Trigger.  a Trigger might contain multiple Scripts if the same trigger could be activated under different conditions.  to take **Crowd Control In-Game Effects** as an example, these come with 5 Scripts:
- completed: this script runs when the designated instant/non-timed effect (i.e. Give Rupees) happens in-game
- begin: this script runs when a timed effect (i.e. Infinite Magic for 30s) begins
- pause: this script runs when a timed effect is paused
- resume: this script runs when a timed effect is resumed
- end: this script runs when a timed effect ends

![The Scripts for a TuberYeets Trigger](https://github.com/jayo-exe/tuberyeets/assets/112520757/b6a833a5-6a03-4011-96eb-67f0aca1b46e)

when a script is triggered, it queues up every listed action at once, setting the delay for each action to match what has been provided in each Command so that they activate in the desired sequence.

## Commands

![Command Edit modal in TuberYeets](https://github.com/jayo-exe/tuberyeets/assets/112520757/d6d77a67-0bf3-4995-b6fd-f576ee170743)

A _Command_ is the recipe for an _Action_.  It couples an _Action Type_ to some _Action Settings_ that describe how the action should work, and a delay value to describe when the Action should happen.  Commands are the most elemental building block of TuberYeets Behaviour, used together to create more complicated responses to Events.