## Error report tools
We use Bugzilla for our bug reports
http://138.68.103.94/bugzilla/
if you have any issues that can't be resolved through the use of this, contact the bugzilla admin using the follwing mail "cph-kf96@cphbusiness.dk"

## before submitting a bug
before you report a bug please take a short moment to reflect on the issue as it's possible it's on your end.
1. are you able to reproduce the bug
2. check if all systems are operational
a. ping each individual ip to see if the servers are running.
138.68.103.94 is the bugzilla server
46.101.103.163 is the sql database
138.197.186.82 is the rabbitmq server
165.227.151.217 is the Hackernews main server
3. test html functions by using [Postman](https://www.getpostman.com/)
a. try all documented function calls
4. check if someone else have submitted similar bug## before submitting a bug
before you report a bug please take a short moment to reflect on the issue as it's possible it's on your end.
1. are you able to reproduce the bug
2. check if all systems are operational
a. ping each individual ip to see if the servers are running.
138.68.103.94 is the bugzilla server
46.101.103.163 is the sql database
138.197.186.82 is the rabbitmq server
165.227.151.217 is the Hackernews main server
3. test html functions by using [Postman](https://www.getpostman.com/)
a. try all documented function calls
4. check if someone else have submitted similar bug
a. if so please add further documentation to that bug report to increase it's chances of being squashed
5. if all else fail, submit the bug and try to describe it the best you can
a. if so please add further documentation to that bug report to increase it's chances of being squashed
5. if all else fail, submit the bug and try to describe it the best you can

## Create User
to create a user navigate to the main page and select new account

![](https://i.gyazo.com/d1c26f800e3c79d64f18fbf99372b8bd.png)

simply fill in any standard email "preferably your school mail" that follows the standard [RFC 2822](https://tools.ietf.org/html/rfc2822#section-3.4.1) specification.

the site should change at say the following

![](https://i.gyazo.com/7b74d566636bbe0119052b7c1fe86299.png)

following the emails instructions and you will find yourself on this page

![I hate my old email](https://i.gyazo.com/6d82b5773d3aba233f692b96f61f636b.png)

once you filled out the form and clicked create you now have access to submit bugs in the system

## navigation
once your logged into the system you can navigate the site with either the browse button or the less reliable search bar.

![](https://i.gyazo.com/5ecf2674fddae74846b97229df623c0c.png)

or you can navigate all bugs using the reliable search function that you access by going to the homepage and selecting the search button there

![](https://i.gyazo.com/c6cef306acefc5611b851f74cdc04118.png)

you will be presented with the following page

![](https://i.gyazo.com/0a476c5ca19eb571336a5840b2d50063.png)

fill out any search criteria to find any bugs you wish to find in the system, and please do search before you submit a bug, we don't need duplicates, and if it looks like it's a duplicate bug and you judge this to be false, add a comment that proclaims this though so we are able to handle it correctly.

## Bug Reporting
When you find any bugs, navigate to the main page and select "file a bug" there

![](https://i.gyazo.com/c6cef306acefc5611b851f74cdc04118.png)

you will be greated by the following page

![](https://i.gyazo.com/0581bb86d34701c01f593549f5aefb8e.png)

take note in specifying what component the bug relates, each component has a description that will help you in this, currently version is unspecified but do note if there's a specific version in play at the time of you experiencing the bug.
set the severity and your operating system to help us understand how big and where the bug comes from, and be mindful about putting a short constructive description in the summary, then proceed to fill out the comment section with a description of the bug, a step by step reproduction of said bug and a closing commentary of what you believe is the cause of this bug.