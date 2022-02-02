# Write-up Summary of the publicly disclosed "Github Access Token Exposure" bug report posted on HackerOne
### Report
https://hackerone.com/reports/1087489
### Researcher / Ethical Hacker
augustozanellato

## What Happened?
A security researcher under the username "augustozanellato" on HackerOne was able to exploit a Shopify employee's GitHub personal access token.  This token was discovered after extracting an application file and finding an additional ".env" file (text config file to control applications) that contained a "GH_TOKEN" variable.  This researcher was able to call the "GH_TOKEN" variable into an authentication request against the GitHub application interface and the employee's GitHub account using the command line tool "cURL".  

The researcher was then able to view and access the "/users/orgs/Shopify/repos" path and ultimately obtain a list of public and private Shopify GitHub repositories.  The list contained admin permissions for both push/pull requests to those repositories.  This would essentially allow an attacker to read and write to the repositories and place additional exploits or malware within the environment.

The Shopify security team decided to triage the vulnerability as "Critical" and award the researcher with a $50,000 bounty reward.

## What is cURL?
cURL "curl" is a command that lets you interact with a server by providing a URL in the command along with data that you want to send over to the server.  The cURL command is typically used to send requests, test servers, and debug endpoints.  The security researcher who discovered this vulnerability utilized the cURL command to authenticate to the endpoint using an API request.

An example would look something like this:

curl -v "https://google.com/"

This command will show all SSL communications between your machine and "google.com".

## What is Broken Authentication?
Broken Authentication is #1 on the OWASP foundations Top 10 CVE's (common vulnerabilities and exposures).  This is a vulnerability that is widely prevalent within environments that have a poorly implemented authentication function.  This vulnerability allows hackers to breach the authentication of a privileged user such as an admin and falsely authenticate to a server, endpoint, repository, etc.

In this bug report, the security researcher believed that the Shopify employee had left the access token in the API file on accident while making an update or a change to the application.  This would be categorized as "poor design" and it is a mistake that is very easy to do but can have a HUGE impact on a company, organization, or user.

## Thoughts & Comments
Overall, this was a very fun and interesting bug report to read.  In my opinion, a lot of critical issues that lead to large bounties such as this one stem from an accident or vulnerability that isn't too complicated to understand.

As a remediation recommendation to prevent issues like this one from occurring, always make sure that you are designing and implementing everything with a "security first" mindset.

### Thank you for reading!
