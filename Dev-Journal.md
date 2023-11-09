# Use this to make some notes about your progress
### Here is the template for your: 

``` shell
DATE: dd.mm.yy
NAME:
NOTE:
```
---
``` shell
DATE: 09.11.23
NAME: Artem
NOTE: Finished doing tests for Scrapy! Couldn't figure out why scrapy-tests module didn't want 
to work in my project. I decided to choose python unittest since it does the job and runs well. 
Also it's convenient for other team members too because everyone in my team has python installed 
on their machines and python unittest already comes with Python. So, they don't have to download
any additional modules to run tests. 
``` 
---
``` shell
DATE: 31.10.23
NAME: Artem
NOTE: Tests planning for DAILY is completed and available with brief description on WIKI page now!
``` 
---
``` shell
DATE: 30.10.23
NAME: Artem
NOTE: Helped Greg to fix some of the merge conflicts
``` 
---
``` shell
DATE: 27.10.23
NAME: Artem
NOTE: Fully completed issues related to `ad-daily` library. It's up and runs smooth! Merged both of my PR and approved Greg's one.
``` 
---
``` shell
DATE: 26.10.23
NAME: Artem
NOTE: Fixed all bugs related to exports in my latest PR. Thanks to Aardhyn for helping me to troubleshoot stuff. I am new to ts and it's hard for me to take everything new at once. Had to do my research as well to fix stuff, and it worked! Glad it's working properly now. Here there are:
1) https://stackoverflow.com/questions/60029058/project-must-list-all-files-or-use-an-include-pattern
2) https://github.com/microsoft/TypeScript/issues/33399
3) https://pauloe-me.medium.com/typescript-npm-package-publishing-a-beginners-guide-40b95908e69c
```

---
``` shell
DATE: 23.10.23
NAME: Artem
NOTE: Finally finished doing this issue. That was a bit tedious to write documentation and usage example for everything. On the other hand side, it's deployed and documentation looks neat! 
```
---
``` shell
DATE: 23.10.23
NAME: Artem
NOTE: Working on deploying /shared folder as npm package. Never done this, but found some good resources that helped me to understand how that works:
1) https://youtu.be/J4b_T-qH3BY?si=4fhv2QB78NOkDbq6
2) https://zellwk.com/blog/publish-to-npm/
3) https://www.section.io/engineering-education/npm-packages/
```
---

``` shell
DATE: 21.10.23
NAME: Artem
NOTE: Had to fix some issues after requested changes from PR. Took me some time to figure out what's going on wrong
```
---

``` shell
DATE: 15.10.23
NAME: Artem
NOTE: Working on my documentation for Test Plan using IEEE 829
```
---

``` shell
DATE: 10.10.23
NAME: Artem
NOTE: Resolved all the issues related to inserting Tokens in db. Thanks to Aardhyn for helping with
fixing middleware for routes and debugging other stuff. 
```
---

``` shell
DATE: 08.10.23
NAME: Artem
NOTE: My shell script almost made me cry, honestly. Could not understand why it would not save token 
for reWriter module even though I used the same command but with a different variable. 
Took me a while to figure out
```
---

``` shell
DATE: 06.10.23
NAME: Artem
NOTE: My genToken.ts file doesn't work with a shell script. Can't figure out how to fix these errors.
Spend a few hours trying to fix, but no success at all. Converting genToken.ts to .js file helped,
and I can finally generate tokens now.
```
---

``` shell
DATE: 03.10.23
NAME: Artem
NOTE: Asked Greg for help. Console errors output were useless. It was a syntax error in db.sql file.
Would never figure out.
```
---

``` shell
DATE: 28.09.23
NAME: Artem
NOTE: Tried to figure out why my api is not working after changes. I do not understand why it doesn't work.
Going to ask for help if I can't figure out
```
---

``` shell
DATE: 20.09.23
NAME: Artem
NOTE: Getting familiar with api module. Trying to figure out how everything works before I can start working. 
Also doing a research on how to implement tokens in our case. Seems quite tricky
```
---

``` shell
DATE: 08.06.23
NAME: Artem
NOTE: Fixed the bugs related to BBC & CNN spiders where they were not getting some of the text. Glad it's working properly now.
I decided to scrape every single element from the article's body except the ones I do not need. It seems like it fits all the
layouts and I do not have any troubles extracting body anymore. Also got rid of the fake categories from API because we finally 
have real categories that have articles related to them
```
---
``` shell
DATE: 25.05.23
NAME: Artem
NOTE: Pretty close to finishing doing categories. Didn't expect it to be a big thing
hopefully will finish it asap
```
---
``` shell
DATE: 24.05.23
NAME: Artem
NOTE: Still working on the previous issues
```
---
``` shell
DATE: 22.05.23
NAME: Artem
NOTE: Thought I am done with categories, NOPE! Turned out some other 
problems showed up randomly that I had to fix today. It's gonna take 
me some time to make sure that everything runs smooth. Hopefully this
scrapy nightmare will finish soon...
``` 
---
``` shell
DATE: 17.05.23
NAME: Artem
NOTE: Finished doing the categories for all the spiders in the project. 
Glad that it is over. That was a terrible experience to debug 
any error or google how to fix that. Can't wait to start paraphrasing
``` 
---
``` shell
DATE: 13.05.23
NAME: Artem
NOTE: Got every field extracted for BBC spider. Found a way to extract data from the meta tags.
Fixed some of the issues. Now it spits a lot of errors that I can't really understand. 
I wish it could be a bit more specific so it would be able to
debug that easier. The list of the errors do not help at all. 
I love to use scrapy :)
``` 
---
``` shell
DATE: 07.05.23
NAME: Artem
NOTE: Finished polishing New York Times spider and finished doing Fox News spider
Took me some time to figure out why some of the conditions were not triggered 
in my if statement. Was a bit painful to run spider after every change so
I could check if it functions as intended.
Need to sort out categories for BBC and CNN spiders 
```
---
``` shell
DATE: 04.05.23
NAME: Artem
NOTE: Aardhyn helped me to fix it. It was easier than I thought.... 
just a syntax error
Made a decent progress for the newYorkTimes spider. Reduced the amount of null fields
from 37 to 20. The rest of the layouts were irrelevant to our website, so we decided
to leave them as it is.
```
---
``` shell
DATE: 03.05.23
NAME: Artem
NOTE: Could not scrape the data for some of the fields in newYorkTimes spider
Tried to use if statements so they would check for different layouts 
and scrape the data for those fields. Didn't work even though the xpath command 
extracted whatever I wanted to get. Will ask for help tomorrow in class.
Another thing that was literally was driving me crazy was extracting images
for one layout. I could see the element img in the inspect element but I couldn't 
get it with xpath and it was returning svg that I couldn't find on the page. Some 
magic outside of Hogwarts, idk.
``` 