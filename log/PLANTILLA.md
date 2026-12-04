# YYYY-MM-DD · Week X, day Y

**Task of the day:** ()
**Time:** 30 min / 1 h / 2 h

## What I did
- Karpathy Intro LLMs Youtube video analysis, finished video from minute 20 to end of the video.

## What I learned (in my own words)
- 

## Questions or things I didn't understand
- Stage 3: Finetuning (optional)
Using comparison labels, comparing assistant candidates answers.
- How does labelling work exactly?
- Difference between open models and closed? 
- LLMs scaling laws:
-- N: number of parameters in the network
-- D: amount of text we train on.
  "Scaling is a guaranteed path to success" (me ha gustado mucho)
- ScaleAI use case (making the most of tool usage, bringing it all together)
- Thinking System 1 vs System 2 (Thinking fast and slow book by Daniel Kahneman)
System 1: Instinctive, quick, automatic, emotional.
--Generates the proposals
System 2: Slower, rational, conscious, complex decisions.
--Keeps track of the tree
LLMs only have a system 1 setting (at least by year 2023, now we are 2026, almost 2027)
How would an LLM work with a system 2? are we there yet (assume we are).
- Selfimprovement (Alphago by Deepmind): games played by humans, getting to imitate great players. How does this apply to LLMs? What does step 2 look like in the open domain of language? Main challenge is there is a lack of reward criterion, meaning it is very complex as there are many inputs.

## Custom LLMs:
not sure I understood this.

## LLM OS
As an operating system, why? not a chatbot or word generator, more as the coroner process of an emerging operating system, process coordinating many resources for problem solving. He even provides a diagram to prove his point, compared to other current OS.

## LLM Security
- Jailbreak: security breaks, which overcome the secutiry measures placed. e.g asking for roleplay to get a desired outcome
- Prompt injection: hijacking the Large language model by introducing what looks like new instructions therefore taking over the initial prompt.
- Data poisoning/Backdoor attacks (sleeper agent attack)
1. Attacker hides carefully crafted text with a custom trigger phrase e.g James Bond. 
2. When this trigger word is encountered at taest time, the model outputs become random, or changed in a specific way.

## Application idea (optional)
Where would I use this in a company or in my day-to-day?

---
Copy this file as `log/YYYY-MM-DD.md` every day. Five minutes is enough.
On Sundays, add a `log/YYYY-MM-DD-review.md` entry with: what I did this week, what I learned and what I'll adjust.
