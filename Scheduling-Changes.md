Background

The initial change that needs to be made is switching the code in the Scheduling module to make use of the standard Data Layer classes.

Currently, the Scheduling code is using a separate group of classes to access the database. Maintaining these two groups of classes for database access is unnecessary, inefficient, and will create problems for us in the long run.

In switching to the standard Data Layer, we will need to make the following changes:

    Make the necessary changes to the schema.
    Rewrite the refreshEvents script that reads the recurrence rules and populates future instances of scheduled events in the ScheduledInstances table.
    Modify the front-end Calendar page. 

The Schema

The schema will remain largely the same conceptually, but will receive a few benefits from using the standard Data Layer.

First, all Events will be merged into a single table, and a hierarchy will be established. A discriminator column will keep track of the type of each record (Announcement, Alert, Show, etc.). All Events have an Id, a Title, and an Active flag. These three attributes will be pushed up into a shared superclass to reduce redundancy in the database as well as in the code. Using a single table will also make it simple to find all of the Events in a certain time window without having to join or query multiple tables.

Second, the RecurringEvent tables will be replaced with a single ScheduledEvent table. Each record in the ScheduledEvent table will specify the time that a certain event occurs, containing both a reference to an Event and a reference to a TimeInfo. The TimeInfo table and its corresponding class hierarchy encapsulate all information regarding time and repetition. Again, this will make queries simpler by enabling the system to just query the one ScheduledEvent table instead of having to union the results from each of the RecurringEvent tables. To find ScheduledEvents at a certain time, a JOIN may be performed with the TimeInfo table.

That's it for the schema changes! Now, onto the refreshEvents script...
The refreshEvents Script
Two Options

It seems to me that we have two options when dealing with the refreshEvents script. The first is to switch out the references to the old data access classes for references to the standard Data Layer. The second is to remove the script entirely, and replace it with a real-time solution.

I believe that we should go with the second option because to me the notion of a script that rebuilds all of the events in the near future is inherently flawed.

The data currently created in the ScheduledInstances table is duplicated information. If the script can generate that instance data in the background, it can surely do the same in real-time. The calculations aren't anywhere near complex or time-intense enough to need a background job.

By duplicating this information, it creates the potential for out-of-sync errors, where the data in the RecurringEvent tables doesn't match the data in the ScheduledInstances table.

By eliminating this refreshEvents script that runs in the background, we can remove the duplicated data, and eliminate the possibility of out-of-sync errors. It's always better to keep it simple, and a real-time solution is the simplest one in this case.
The Scheduled Event Manager

In the case where we replace the refreshEvents script with a real-time solution, the ScheduledEventManager singleton class will provide the functionality needed for the Scheduling module. It will offer the ability to find all of the scheduled events inside of a specified time window. To do so, it will look at the ScheduledEvents table joined with the TimeInfo table. It will also provide methods for scheduling, rescheduling, and unscheduling Events.

This will also require a few changes to the schema, but nothing too drastic. I'll outline the schema changes soon.
The Front-End Calendar Page

The last changes are the changes that must be made to the front-end Calendar page. Currently, this page relies on the extra data access classes that the rest of the Scheduling module uses. If we decide to go with the real-time replacement for the refreshEvents script, we may need to create a new interface between the front-end (Javascript) and the ScheduledEventManager (PHP). 