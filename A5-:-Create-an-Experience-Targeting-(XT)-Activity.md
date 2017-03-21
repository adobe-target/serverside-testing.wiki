|Level|Beginner|
|---|---|
|**Time**|**10 mins**|

Experience Targeting (XT) is valuable for defining rules that target a specific experience or content to a particular audience. Several rules can be defined in an activity to deliver different content variations to different audiences.

In this exercise, we are going to create an XT activity to show different experiences to users coming from different countries. For example, if you are coming from the UK, you will see the first image and if you are coming from Australia, you will see the second image. 

UK Experience
![serverside-a5-story-1](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a5-story-1.png)

Australia Experience
![serverside-a5-story-2](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a5-story-2.png)

### Step 1 : Create the Target Location (mbox) in the react app

1a. Open Brackets and navigate to src > routes > xt.js

![serverside-a5-file-nav](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a5-file-nav.png)

1b. In the xb.js file, `a1-serverside-xt` is the name of the target location. Replace a1 with your unique user number.

![serverside-a5-rename-user](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a5-rename-user.png)

1c. Hit Cmd + S to save the file.

### Step 2 : Create your XT Activity in the Target UI - Select your location

2a. Go to the Target UI.

2b. Click the blue 'Create Activity' button and then select Experience Targeting. 

![serverside-a5-create-xt](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l5-create-xt.png)

2c. Select the 'Form' option and click Next. 

![serverside-a5-select-form](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l5-select-form.png)





### Step 3 : Create your XT Activity in the Target UI - Add your audience


### Step 4 : Create your XT Activity in the Target UI - Set up your goal


