# Types of events

## `Suggestion sent`
Should send notification to configured chat.

**Trigger:** click `suggestions` button, write any suggestion and send it.

## `Todo item finished`
Should increase statistics for finished todos.

**Pre-requesties:** Having at least 1 planned todo item.

**Trigger:** Open `My To dos` list and select any item as finished.

## `Reminder added`
Should schedule reminder notification.

**Trigger:** Go to `actions/reminders` menu and create new reminder.

## `Reminder received`
Should increase statistics for received reminders.

**Pre-requesties:** Having scheduled reminder.

**Trigger:** When reminder send.

## `/test`
Should send two test messages.

**Trigger:** simply sending command.
