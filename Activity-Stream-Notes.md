# Activity stream

The activity stream in ScholarSphere is a running log of events that are triggered by user actions in the app.  These events are logged in Redis via Resque job(s), using a fan-out-on-write strategy.

## Events

* UserFollowEvent: User follows another user
    * Fan out to: following user, followed user, users that follow following user
* UserUnfollowEvent: User unfollows another user
    * Fan out to: unfollowing user, unfollowed user, users that follow following user
* UserEditProfileEvent: User edits his or her profile
    * Fan out to: user, following users
* BatchEditEvent: User applies metadata and permissions to a batch of files
    * Fan out to: depositor, deposited files, depositor's followers (if follower can? :read the file)
* ContentDepositEvent: User creates a GenericFile
    * Fan out to: depositor, deposited file, depositor's followers (if follower can? :read the file)
* ContentUnzipEvent: User creates a GenericFile
    * Fan out to: depositor, deposited file, depositor's followers (if follower can? :read the file)
* ContentCharacterizeEvent: User creates a GenericFile
    * Fan out to: depositor, deposited file, depositor's followers (if follower can? :read the file)
* ContentAuditEvent: User creates a GenericFile
    * Fan out to: depositor, deposited file, depositor's followers (if follower can? :read the file)
* ContentUpdateEvent: User updates a GenericFile (metadata or permissions?)
    * Fan out to: depositor, deposited file, depositor's followers (if follower can? :read the file)
* ContentNewVersionEvent: User adds a new version of a GenericFile
    * Fan out to: depositor, deposited file, depositor's followers (if follower can? :read the file)
* ContentRestoredVersionEvent: User adds a new version of a GenericFile
    * Fan out to: depositor, deposited file, depositor's followers (if follower can? :read the file)
* ContentDeleteEvent: User deletes a GenericFile
    * Fan out to: depositor, deposited file, depositor's followers (if follower can? :read the file)