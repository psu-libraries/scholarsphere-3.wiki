# Activity stream

The activity stream in ScholarSphere is a running log of events that are triggered by user actions in the app.  These events are logged in Redis via Resque job(s), using a fan-out-on-write strategy.

## Events

* FollowEvent: User follows another user
    * Fan out to: following user, followed user
* UnfollowEvent: User unfollows another user
    * Fan out to: unfollowing user, unfollowed user
* ContentDepositEvent: User creates a GenericFile
    * Fan out to: depositor, deposited file, depositor's followers (if follower can? :read the file)
* ContentUpdateEvent: User updates a GenericFile
    * Fan out to: depositor, deposited file, depositor's followers (if follower can? :read the file)
* ContentDeleteEvent: User deletes a GenericFile
    * Fan out to: depositor, deposited file, depositor's followers (if follower can? :read the file)
