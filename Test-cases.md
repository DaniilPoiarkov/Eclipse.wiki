# General:
## Validation:
### Time:
Talking about time we assume user follows following validation:
1. Valid time format is 'HH:mm', e.g. '17:45'.
2. Invalid formats like: '24:00', '3:', 'hh:100' and so on must be recognized as invalid.

# Suggestions
TBD

# Todo Items:

## Validation:
Text must be at least 1 char long and less or equal than 125 chars.

## Test cases:

1. Max length violation:
Action: Add item with length more than 125 chars.
Expected result: Localized message that todo item cannot be longer than 125 chars.

2. Limit exceded:
Pre-requesties: User already has 7 todo items.
Action: Add new item with valid data.
Expected result: Localized message that limit reached sent.

3. Finish item:

3.1.
Pre-requesies: User has at least 2 todo items in list.
Action: Click 'My list' button. then click at item to finish it.
Expected result: List without specified item shown.

3.2.
Pre-requesies: User has exactly 1 todo item in list.
Action: Click 'My list' button. then click at item to finish it.
Expected result: Localized message that all items finished sent.

4. Go back:
Pre-requesties: User has at least 1 todo item and opened 'My list'.
Action: Click 'Go back' button.
Expected result: Localized message 'As you wish' sent.

5. My list:

5.1.
Pre-requesties: User has at least 1 todo item.
Action: Go to 'Todo items' menu and click 'My list'.
Expected result: Localized list with user todo items shown with text and creation date.

5.2.
Pre-requesties: User has no todo items.
Action: Go to 'Todo items' menu and click 'My list'.
Expected result: Localized message with suggestion to add plan as now it is empty.


6. Cancel creation:
Pre-requesties: User clicked 'Add todo item' and recieved message with asking for text and suggestion to click '/cancel' to cancel creation.
Action: Click '/cancel'.
Expected result: New item is not created and user returned to todo items menu.

7. Happy path:
Pre-requesties: User has less than 7 todo items and clicked 'Todo items' button.
Action: Click 'Add todo item' and enter valid text.
Expected result: New item added and present in list after clicking 'My list' button.

8. Empty
Action: Click 'Add todo item' and send a sticker/photo/video.
Expected result: Localized message that todo item cannot be empty should be sent.

# Reminders
## Test cases
1. Happy path:
Pre-requesties: User in 'Reminders' menu and clicks 'Remind me' button.
Action: Enter any text and valid time.
Expected result: Success message sent and reminder with specified text recieved at specified time.

2. Invalid time:
Pre-requesties: User in 'Reminders' menu and clicks 'Remind me' button.
Action: Enter any text and invalid time.
Expected result: Localized message that time format is invalid recieved.

# Settings
TBD