# Activity stream

The activity stream in ScholarSphere is a running log of events that are triggered by user actions in the app.  These events are logged in Redis via Resque job(s), using a fan-out-on-write strategy.

## Events

* User follows another user
    * Fan out to: following user, followed user
* User unfollows another user
    * Fan out to: unfollowing user, unfollowed user
* User creates a GenericFile
    * Fan out to: depositor, deposited file, depositor's followers (if follower can? :read the file)
* User updates a GenericFile
    * Fan out to: depositor, deposited file, depositor's followers (if follower can? :read the file)
* User deletes a GenericFile
    * Fan out to: depositor, deposited file, depositor's followers (if follower can? :read the file)
