# Overview
This page explains how to get started with CoreSkills. Here you can find information about how your CoreSkills account is configured and also how you can configure and send out interview assignments to your candidates.

# Prerequisites
The only requirement is an [active subscription with CoreSkills](https://coreskills.dev/signup.html).

# Github Org
When you sign up with [CoreSkills](https://coreskills.dev), you get access to a dedicated Github Organization that becomes the home of your tech interview process.

# Challenge Catalog
From the start, you can find the challenge library under the challenge-library repository. That is where you can find all available CoreSkills interview projects. Each of the projects gets through a continuous process of user testing to improve the quality of tech assessment.

Feel free to browse around to see what's available. If you have questions about any assignments, don't hesitate to create an issue describing your question.

Additionally, to achieve even better results, each of your open roles gets an interview assignment configured according to your target criteria. Such personalized experience is what distinguishes CoreSkills from other interviewing platforms.

## Coding Interview Pipeline

As a CoreSkills interview is a multi-step process it comes handy to have a way of tracking where each of your candidates stands with their assignment. For that purpose, we'll set up an initial interview pipeline that you can use as a reference and you and find it under the `Projects` tab in your Github organization. Take a look at [this example](https://github.com/orgs/coreskills/projects/1) that conveys the idea.

## Challenge Template Repository
With CoreSkills, you get a repository with a customized assignment for every position you're hiring. This way it's easy to collect feedback and evolve the challenge itself in one place only. The way you'd do it is by creating an issue on this repository.

## Adding a new candidate
### Step 1. Generate an assignment repo for the candidate
It starts with using the corresponding challenge template repository to generate a new repository for the candidate. You can do it by navigating to the template repository and pressing the "Use this template" button.
<insert_image>

### Step 2. Create an issue with the challenge description
Using the issue template provided in the repository, create a new issue that will describe what the candidate will need to do.

### Step 3. Grant access to the candidate
This you can do under repository "Settings" -> "Manage access" -> "Invite teams or people". You'll either need to specify their email or Github account name in the popup.
<insert_image>
After you've done this, your candidate will receive a notification over email saying that they've been granted access to the assignment repository and they can start working on it right away.

### Step 4. Add the candidate to the Interview Pipeline view.
You'll need this to keep track of the candidate's progress with their assignment. Use either their name or email as the issue title to easily grasp the current state of the pipeline. 
Also, this is the place where the communication around the candidate should happen between the people participating in the interview (except the candidate themselves).