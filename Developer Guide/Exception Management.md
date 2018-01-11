# Exception handling #


[TOC]

## Key takeaways ##

###  What to do with exceptions?  ###
* **VF Page Controller**: Present the exception to the user.
* **\@Future / Batch**: Log the error message.
* **Trigger**: Present an error message to the user.


### General considerations ###
* **Avoid \@future**: replace it with concrete actions "Button / VF"
* **Avoid batches**: Try to run batches in DBAmp. Log errors there.



## Main article ##
In general, exception handling can fall in four different categories:


## Unhandled Exceptions ##

Do not handle the exceptions, if you know that the upstream layers handle them. Usually, you would do this in helper methods and methods that are part of the leaf node(s) in the call tree.

`private HttpResponse callout(HttpRequest req) {return new Http().send(req); }`

In the above case, if there is any communication error while making the callout, the method ‘`callout`’ doesn’t handle that. It is the responsibility of the caller to handle, as this is a helper method and the usage will be different for different business requirements.

## Catch, Consume and Recover ##

You would catch the exceptions, consume it (log, email, etc.) and continue to process. Use this when you know the exceptions caught will not affect the flow or you have alternate way of doing it. E.g. you want to make a callout and if the callout fails, then you may want to persist the request in a custom object, where a batch job can make the callout at a later point of time by reading the requests from the custom object.


## Catch, Consume, Re-throw ##

You would catch the exceptions, consume it (log, email, set any attributes, etc.) and re-throw the original exception.


## Catch, Consume, Re-throw New Exception ##

You would catch the exceptions, consume it (log, email, set any attributes, etc.) and re-throw a brand new exception. For e.g. if you expose a web service that generates a PDF document based on a template and if the template is missing, then it is better to throw a custom exception that provides business context (e.g. TemplateMissingException) than throwing technical exception (FileException). 

Among the above four, the most widely used will be the first three. Usually, custom exceptions are recommended when exposing an API or for developing products (e.g. Glovia);

## Exception handling behavior ##

Another important thing is exception handling behavior – this will be different based on what apex context that you use.


* **Triggers**: you would want to report the errors to the users if it is a breaking exception (exception categories 1 and 3 above)
* **Future Methods**: you would want to log the errors in a custom object and email if it is blocker or critical.
* **Batch jobs**: you would want to log the errors in a custom object and email if it is blocker or critical.
* **Custom Controllers**: you would want to report the errors to the users if it is a breaking exception (exception categories 1 and 3 above)

## Best practices to avoid hitting governor limits ##

* Always use Limits class to check before you initiate major actions. For e.g. before making a web service callout use the `Limits.getCallouts()` and check against `Limits.getLimitCallouts()` to make sure the number of callouts is not exceeded
* Before executing the batch, always make sure that system has the capacity to run the batch jobs: E.g.
//check if there are 5 active batch jobs. In some cases, might need to add "`Status='Queued'` " to the criteria


```
#!java

if ([SELECT count() FROM AsyncApexJob WHERE JobType = 'BatchApex'
  AND(Status = 'Processing'
   OR Status = 'Preparing')
 ] < 5) {
 Database.executeBatch(batchClassInstance);
} else {
 //schedule this same schedulable class again in 30 mins
 nameOfYourSchedulableClass sc = new nameOfYourSchedulableClass();
 Datetime dt = Datetime.now().addMinutes(30); // i.e. 30 mins
 String timeForScheduler = dt.format('s m H d M \'?\' yyyy');
 Id schedId = System.Schedule('MatrixRetry' + timeForScheduler, timeForScheduler, sc);
}
```


This topic is worth a blog post and what I wrote above is very short summary – but this should give the developers an idea about handling the exceptions.