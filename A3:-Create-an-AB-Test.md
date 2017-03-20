|Level|Beginner|
|---|---|
|**Time**|**15 mins**|

We are going to create a A/B test where we will show 3 different banners on the homepage.  

![serverside-a3-story](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a3-story.png)

### Step 1 : Your unique user number

Make sure you know your unique user number. Your unique user number is on the paper on your work station. If you don't have one, please inform the instructor or one of the teaching assistants. 

### Step 2 : Create the Target Location (mbox) in the react app

2a. Open Brackets and navigate to src > routes > ab.js

![serverside-a3-file-nav](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a3-file-nav.png)

2b. In the ab.js file, `a1-serverside-ab` is the name of the target location. Replace a1 with your unique user number.

![serverside-a3-rename-user](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a3-rename-user.png)

### hero.jsx file??

2c. Hit Cmd + S to save the file.

### Step 3 : Create your A/B test in the Target UI

3a. Go to the Target UI. 

3b. Click the blue 'Create Activity' button and then select A/B Test

![serverside-l3-create-ab](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-create-ab.png)

3c. Select the 'Form' option and click Next

![serverside-l3-select-form](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-select-form.png)

3d. Rename your activity. Prefix your activity with your user number followed by L4242. (Eg: K7-L4242 AB Test).


****
![](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/icon-warning.png) Since all the participants are sharing the same account, it is very important to add the prefix (Eg: K7-L4206) to all your activities
****

![mobile-l3-rename-activity](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-rename-activity.png)