Introduction

Add your content here.
AbstractCatalogConnector, AbstractConnector, AbstractEventsConnector

Parent classes which control connection to the various databases. These should not be used directly. Instead extend them (typically with the InterfaceModule interface).
UserIterator

Iterates through users of the system returning user objects. The below example prints a list of usernames…

$iter = new UserIterator();
while ($iter->hasNext()) echo $iter->getNext()->getUsername() . “\n”;

UriBuilder

Abstraction of $_GET and $_POST arrays. This class pulls information from the method that was used to access the page (either GET or POST).
ScheduledInstanceIterator

Iterates through all of the individual instances of shows in the events catalog (see ScheduledInstances table).
RolePermissionsIterator

Iterates through all of the permissions given a role. Since roles can have one or more permissions, this class is used to navigate through them. The getNext() method returns a Permissions object used to get and set view, create, modify, and remove flags for the permission in question (see the Permission class).
RecurringEventDaily, RecurringEventWeekly, RecurringEventMonthly, RecurringEventYearly, RecurringEventException

These classes are used to manipulate information in their respective tables in the events database.
RecurringEventIterator

This class iterates through daily, weekly, monthly, or yearly recurrence rules given a specific type in its constructor.
InterfaceModule

This interface is implemented by many classes providing consistent and modular functionality. See code comments for details of the basic populate(), unpopulated(), update(), and remove() functions.
Initialize

This is the first class initialized in every page. It houses global functionality and common functions. Note the log() and lockDown() functions.
HeadTemplateSection, BodyTemplateSection, CloseTemplateSection

These classes control the interface seen on all pages. For instance, the BodyTemplateSection contains the HTML that renders the bar topmost of each page.
ExpandRecurringIterator

This class expands a given recurrence rule (given a rule object). The getNext() function returns a standard unix epoch of a datetime belonging to the set defined by the rule. 