# Simple Explanation of a Race Condition

A race condition occurs when an event triggers at the same time as another event.  This condition typically modifies the sequence order of the actions in a script or application and it can lead to security vulnerabilities.  A race condition can also occur when specific steps or directions are processed out of order.  Race conditions are rare and considerably challenging to detect, although they can have an immense impact if one is detected and left unpatched. 

# Example

Take a look at this java race condition example from Crunchify.  You will notice that `CrunchifyTransaction` is being used in two separate threads to both deposit and withdraw money into the `CrunchifyBankAccount`at the same time.

![ja1](https://user-images.githubusercontent.com/26641710/154369697-c18e88e5-8969-41b5-b0df-315c3f17fad1.PNG)

For information on how to avoid Race Conditions in your java applications, visit the link from `Source` in this write-up.

# Impact
An attacker can utilize race conditions to access sensitive parts of an application and obtain secret data.  In the example above, an attacker could make multiple requests to the banking servers to deposit or withdraw money regardless if the requests are valid or not.  Race conditions are not only found in web applications, they can be found in network environments and specific file systems as well.

# Note
There are numerous SAST (static application security testing) tools that can help you to detect race conditions and other vulnerabilities.  These tools are developed to query and search for specific functions or bugs within your code and then alert you about any possible security flaws.

# Source
https://crunchify.com/have-you-noticed-race-condition-in-java-multithreading-concurrency-example-how-to-deal-with-it/