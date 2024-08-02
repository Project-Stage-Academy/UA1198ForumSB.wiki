## What is a notification manager

The notification manager it's a layer between the sender and receiver. The manager is responsible for determining for whom notification is intended.

For instance:
1. `Investor` subscribed for a project.
2. `Startup` updated its profile, so we need to notify all the subscribed `investors` about changes.
3. We use `NotificationManager` sub-classes (in our case it's `StartupNotificationManager` and its own sub-classes) to determine which `investors` are subscribed for this `startup` and send it to receivers.

## Who is in charge of creating ws messages
Classes inherited from `BaseWSMessageBuilder` can be used to build `ws message` and send it to the receiver.
> `BaseWSMessageBuilder` it's an abstract class so we need to override `build` method to create `ws message`.

`NotificationManager` uses sub-classes of `BaseWSMessageBuilder` to build a message and send it to receivers.

## How we can determine if users want to receive such notification types
In our case, both `investors` and `startups` can initiate notification. Each namespace has its own notification types which can be initiated. So, to check if it's allowed to send this notification, we perform necessary checks in `_create_receivers_namespaces` method.
```Python
class ProfileUpdateNotificationManager(StartupNotificationManager):
    NOTIFICATION_TYPE = "profile_update"
```

Inside the `_create_receivers_namespaces` method, all needed checks will be performed using `NOTIFICATION_TYPE` field, if the user wants to receive notifications of `profile_update` type he will be added as a receiver.

In conclusion, to send different types of notifications you can create a new notification manager inherited from `StartupNotificationManager` or `InvestorNotificationManager` specifying `NOTIFICATION_TYPE` field. Sub-classes of `BaseWSMessageBuilder` are used for building and sending to groups. Notification managers are aimed to identify which group should be sent such ws message.



```mermaid
graph TD;
    NotificationManager-->StartupNotificationManager;
    NotificationManager-->InvestorNotificationManager;
    StartupNotificationManager-->ProfileUpdateNotificationManager;
    StartupNotificationManager-->Test1NotificationManager;
    InvestorNotificationManager-->Test2NotificationManager;
```
Here is a schema of notification manager class hierarchy.
