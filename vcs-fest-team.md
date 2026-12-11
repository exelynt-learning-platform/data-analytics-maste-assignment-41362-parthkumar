# Version Control for Our College Fest Website

## 1. What is Version Control?

Version control is a system that records every change made to our project files. It remembers who changed what and when, and lets us go back to an older version if something breaks.

Think of a gym workout log. You write down every session, so you can see your progress and check what you did last month. Version control is that log, but for code.

Our team has 4 members building one fest website together. Without version control, everyone's changes would get mixed up. With it, all work stays organised in one place.

## 2. Three Problems Git Would Solve

### Problem 1: Lost Code
*Example:* Parth builds the "Fitness Challenge" registration page on his laptop. A week before the fest, his laptop crashes and the page is gone. It is like losing your whole workout log right before a competition.

*Git solution:* If Parth pushes his code to GitHub, a safe copy stays online. He can download it again on any computer.


### Problem 2: Overwritten Edits
*Example:* Jay and Dev both edit events.html. Jay adds the gym event timings and Dev adds the sports schedule. Dev sends his file on WhatsApp, and Jay's timings disappear. It is like two trainers editing the same workout chart and one erasing the other's changes.

*Git solution:* Git combines both people's changes. If both edit the same line, Git shows a conflict so we decide what to keep. Nothing is deleted silently.

### Problem 3: No History
*Example:* The day before the fest, the gym event shows the wrong date. Nobody knows who changed it or what the correct date was. It is like finding that your diet plan was changed, but you have no record of the old one.

*Git solution:* The commit history shows who changed it, when, and with what message. We can also go back to the correct version in seconds.

## 3. Git vs GitHub

Git is a tool on our own computer. It tracks changes and saves versions, even without internet. It is like your personal workout notebook.

Github is a website where we store our Git projects online so the team can share them. It is like a shared notice board in the gym where every trainer can see the plan.

*In our fest team:*
1. Jay works on the contact page on her laptop and saves her work using Git.
2. He pushes her work to GitHub.
3. The other three members download it and see her changes.

So Git is the tool for tracking, and GitHub is the place for sharing.


## 4. Centralized vs Distributed Version Control

| Point | Centralized | Distributed |
|---|---|---|
| Where is the full history? | Only on one main server | On every member's computer |
| Working without internet | Very limited | Possible, we can commit offline |
| If the server fails | Project history may be lost | Anyone's copy can restore it |
| Working on new features | Harder and slower | Easy with branches |
| Example | SVN | Git |


Our Choice : Our team should use a *distributed* system like Git. Members work from home, hostel and college with unstable internet. With Git everyone can work offline, every laptop holds a full backup, and branches let us build separate pages without disturbing each other.
