The main work with the app happens in Calendar. A calendar is a timetable for your unique place with parking or desk spaces. On this page, users are supposed to click on the big blue headers with dates where a click has always the expected meaning, i.e.

1) First click -> Make a (yellow) reservation request for a space on that day
2) Click again -> Cancel the request

![](https://github.com/holdybot/holdybot/raw/master/img/calendar.png)

Once a day, at time specified in Settings, a computation for next day is triggered. If the app decides to assign a space to a reservation request it changes the colour to green and prints the name of the assigned space.
If there were no free spaces it changes colour to brown.

In any case a notification by email (and optionally to Slack and MS Teams) is generated.

By assigning a space (we call it winning) the app gives the user -5 points for that day. Then the next day when assigning a space to reservation requests, it check a history (last 30days) and assigns spaces to the people that have the least amount of negative points (or randomly if there is an tie).

In desk mode, clicking on header with date has slightly different meaning.
