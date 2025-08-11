# BDR/SDR Follow-Up n8n Workflows
This repository consists of two distinct workflows designed to help Business Development and Sales Development professionals stay aware and on top of their follow-up tasks. 

## Required Tech Stack
The BDR/SDR Follow-Up Workflows run on a simple tech stack, perfect for most startups and small companies, but that doesn't prevent larger companies from using it either! The following tech is necessary to run the workflow:
- Slack: You will need to create a dedicated channel in Slack to be able to implement this automation. However, it should be noted that you do not need to be using a paid version of Slack for this automation to work!
- An AI Model: An AI model is necessary to create the booking, but it's up to you as to which model you choose. I personally went with GPT because it's the best at following instructions in my opion (with caveats, see below for details). 
- Google Calendar: Similar to Slack, this can be your personal Google Calendar or a corporate Google Calendar. No restrictions.

## Workflow 1:
To begin using these workflows, I would first recommend creating a dedicated follow-up channel (#sdr-follow-ups, for the sake of this automation). The first of the two workflows is activated whenever a rep messages #sdr-follow-ups. 

*Rep: Danny
Contact Name: John Johnson
Contact Position: Talent Acquisition Leader
Company: Total Canadian, Inc
Contact Email: john.johnson@gmail.com
Contact Number: +1 110-110-1100
Note: Requested a call back because he's hopping into a call, he just needs to circle back on his calendar to confirm his availability. Best bet is to call him tomorrow, July 29th 2025 at 10AM.*

### A Few Notes on Message Formatting:
- The original message **must** include a rep name for the automation to work effectively. If no rep name is included, the automation will fail.
- If you wish to assign the follow-up task to a different rep (or someone who is not you), simply use their name as the rep in your message.
- Within the note, you must include a specific follow-up date (or range of follow-up dates) for the automation to work correctly. If there is no specific follow-up date and the verbiage used is similar to "next Friday", then there is a chance that the LLM will hallunicate and misschedule your follow-up reminder.
- All follow-up dates must include the month, date, and year. If no time is provided, the LLM will suggest one for you.

If the LLM variability causes you issues, I am confident that the LLM nodes could be replaced with JS functions instead. Try it out and let me know how it goes!

## Workflow 2:
The second workflow activates on a 24-hour trigger, ensuring that reps get reminded of their follow-ups on a daily basis. At a time of your choice (for the sake of my template, it's 6AM EST), the workflow parses your Google Calendar to grab all the scheduled events for the day. From there, the workflow filters based on the assigned representative and whether the follow-up is an email or a phone call, then sends a reminder message directly to that rep in Slack. The workflow will filter through all events and messages until there are no more calendar events for the day.
