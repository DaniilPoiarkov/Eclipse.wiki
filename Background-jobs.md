# Regular - Pipelines

## Morning job

9 AM

Sends "Wish you good day" message.


## Evening job

6 PM

Sends "Prepare to rest and mark items as finished" message.


## Collect mood records job

7 PM

Sends questionnaire "Rate you mood in scale from 1 to 5".


## --Send mood report-- NEED REVIEW

7:30 PM on sundays

Should send a mood report for previous 7 days.


# One offs - Pipelines

One off jobs exist for background processing if some heavy operation needed.


## Export jobs
[WIP]


## Mood report
[WIP]


# Regular - Application

## Archive mood records

On the first day of each month at midnight.

Archives the mood records older than 7 days.


## Outbox to inbox messages converting.

[WIP]


## Delete processed inbox and outbox messages

Daily. Deletes all successfully processed messages.


## Process Inbox messages

[WIP]


# Use-case specific jobs

## Send reminder job

Scheduled as a side effect of create reminder flow.

## Reschedule reminders background job

On application start reschedules all reminders. Implemented as a background job to enhance application startup.