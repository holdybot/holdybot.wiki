In Settings, there is currently a single action and a lot of parameters that customize your app.

![](https://github.com/holdybot/holdybot/raw/master/img/settings1.png)

Logout All Users: By clicking on this, all the currently logged in users of your app would need to relogin again. This cancels their sessions.

Save: any option configured below needs to be saved to be persisted on the server.

![](https://github.com/holdybot/holdybot/raw/master/img/settings2.png)

App admin: The user that created an app has an app admin privilege and the can't be revoked. An app admin can access settings which is forbidden for normal user. However here in this field you can set other user's email and they will also became app admins. (The might need to log out and log in again to see the effect though).

Bang hour: Every day the app computes the assignment of space to people (reservation requests) this happens exactly at Bang hour which can be configured.

Timezone: Time zone for Bang Hour.

![](https://github.com/holdybot/holdybot/raw/master/img/settings3.png)

Allow visitors: When this this checked, then any user not allowed bellow can log in. They can't see any other page that calendar with their reservation request. This can be handy if you have some external people arriving so they have access to the app and can check what space they were assigned. They also can make a reservation request, but those needs to be specially approved by area admin in advance.

Allowed user email suffixes/emails: By default, anyone can log into your app. You can constraints the users by listing there their email or even whole domains.

![](https://github.com/holdybot/holdybot/raw/master/img/settings4.png)

Area definition

Area: e.g. Berlin office
Name: e.g. level -2 main building, level -3 other building

MS Teams/Slack webhook: url to send notifications to

Disabled day: If a day is disabled, it is not shown in calendar

![](https://github.com/holdybot/holdybot/raw/master/img/settings5.png)

A spaces or slots needs to be defined of every zone. 

It must have a name which is the assigned to users (reservation requests).

Optionally they can have defined owner. If an owner is set (common in desk mode) the space is not going to be assigned to anyone unless the owner user does not explicitly sets out of office for the day (the user does it by clicking on date header in calendar).

Tags: Words that describe the place. When a user makes an reservation request, they then see the combobox with choices of the preferred tag (type). The system then tries to fulfil their wish and assign them the space with such tag.

