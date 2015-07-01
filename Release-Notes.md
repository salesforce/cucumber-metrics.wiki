**26 June 2015**
* Released v1.2.0 - now you can save the failure rate of your tests. This is defined as the number of failures divided by the number of total test runs for a given period. See [this page](https://github.com/SalesforceEng/cucumber-metrics/wiki/Failure-Rate) for more details.

**15 May 2015**
* Released v1.1.1, which prevents scenarios from failing if there is a failure in the metrics code. For example, if the connection to MySQL goes away, your scenario will no longer fail, it just wont save to the database.

**27 March 2015**
* Released v1.1.0 which fixed a bug in #get_step_name; was not able to get the step name when using Cucumber 1.3.19
* this causes the gem to not work with Cucumber 1.2.5, so if you can't upgrade to 1.3.19, then use Cucumber-Formatter v1.0.0.

**5 March 2015**
* Initial Release