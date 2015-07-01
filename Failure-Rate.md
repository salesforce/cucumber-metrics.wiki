At Desk.com, we've found it's sometimes useful to know how often a scenario fails. Since it gets tedious to
figure that out manually, we put the code in our framework so it saves the failure rate to the scenarios
table. We finally got the opportunity to put that code in the cucumber-formatter gem, and we added a few
features that our in-house version doesn't have.

If you don't want to use this feature, you don't need to do anything; the gem will work without it. But if
you want to use it, you need to do two things: first, add a column called failure_rate to the scenarios table.
Second, add a key to your config file called 'failure_rate' with the following sub-keys: 'time_period',
'threshold', and 'machines_regex'.

===
time_period

Desk.com's framework is hard-coded to check test runs from the last week, but the gem can be configured to
almost any amount of time. 'time_period' will take an integer and an interval type. If you don't provide one
or if the format is off, it defaults to 1 week. Interval types are taken from MySQL's [date units](https://dev.mysql.com/doc/refman/5.5/en/date-and-time-functions.html#function_date-add) - we only use some
of them, though - DAY, WEEK, MONTH, QUARTER, and YEAR.

If either the default or the types don't suit you (for instance, if you want to use microseconds or year-months)
you can override the methods in a monkey patch. We didn't test that, though, so you're on your own if you do it.

===
threshold

This is the maximum failure rate you will allow before the framework outputs a message telling you the failure
rate for the scenario. If you only want to hear about scenarios that fail more than fifteen percent of the time,
set this to 0.15. If the threshold in your yaml file isn't less than 1, the gem defaults to 0.05. If you want
to output the failure rate for all scenarios (even those with no failures), use a negative floating point number

===
machines_regex

At Desk.com, we run our regression tests on remote servers - we aren't interested in tests that fail on someone's
local machine, just the ones that fail on the remote machines. So we hard-coded a regex for the machine names in
our framework, and we only calculate failure rates from test runs on the remote servers. The gem allows you to
specify which machines you want to include in the calculation. It's an array, so you can specify more than one
regex. If you provide an empty array or don't specify anything, all test runs will be used in the calculation.