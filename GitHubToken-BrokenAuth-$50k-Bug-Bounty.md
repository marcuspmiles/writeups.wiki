# Write-up Summary of the publicly disclosed "Github Access Token Exposure" bug report posted on HackerOne
### Report
https://hackerone.com/reports/1087489
### Hacker
augustozanellato

## What Happened?
A security researcher under the username "augustozanellato" on HackerOne was able to discover a Shopify employee's GitHub personal access token.  This token was discovered after extracting an application file and finding an additional ".env" file (text config file to control applications) that contained a "GH_TOKEN" variable.  This researcher was able to call the "GH_TOKEN" variable into an authentication request against the GitHub application interface and the employee's GitHub account using the command line tool "cURL".  

The researcher was then able to view and access the "/users/orgs/Shopify/repos" path and ultimately obtain a list of public and private Shopify GitHub repositories.  The list contained admin permissions for both push/pull requests to those repositories.  This would essentially allow an attacker to read and write to the repositories and place additional exploits or malware within the environment.

## What is Curl?

## What is Broken Authentication?


## Thoughts & Comments

