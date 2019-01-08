Along with all commands in Laravel, JB Online provides some extra custom commands.

# Forum

## ``forum::updatefeeds``
This command will cache all users' blog feeds. It runs at an interval of 30 minutes as scheduled.

## ``forum::checkassignments``
Checks assignments that will due today and tomorrow (before 00:00 of the third day), and send a warning email to users if there is. By schedule, this command runs at 22:30 CST every day.