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

1b. In the xt.js file, `a1-serverside-xt` is the name of the target location. Replace a1 with your unique user number.

![serverside-a5-rename-user](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a5-rename-user.png)

1c. Hit Cmd + S to save the file.

### Step 2 : Create your XT Activity in the Target UI - Select your location

2a. Go to the Target UI.

2b. Click the blue 'Create Activity' button and then select Experience Targeting. 

![serverside-a5-create-xt](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l5-create-xt.png)

2c. Select the 'Form' option and click Next. 

![serverside-a5-select-form](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l5-select-form.png)

2d. Rename your activity. Prefix your activity with your user number followed by L4242. (Eg: K7-L4242 XT). 

![serverside-a5-rename-activity](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a5-rename-activity.png)

2e. Select or type your location (eg: k7-serverside-xt) in the box. If your location isn't showing up in the dropdown, that is alright.

![serverside-a5-select-location](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a5-select-locaton.png)


### Step 3 : Create your XT Activity in the Target UI - Add your audience and content

3a.  Click on the three small dots and select 'Change Audience'. This will open the Audience library

![serverside-a5-change-audience](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a5-change-audience.png)

3b.  In the audience library, type 'usa' in the search box. Select the 'L4242-XT-USA' audience and click 'Save'.

![serverside-a5-select-audience](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a5-select-audience.png)

3c. Click the small arrow after 'Default Content' and select 'Change Image Offer'. This will open the Offer Library.

![serverside-a5-change-image](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a5-change-image.png)

3d. Select the offer with the title 'L4242-XT-USA.png'

![serverside-a5-select-image](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a5-select-image.png)

3e. Click on 'Add Experience Targeting', repeat the previous 2 steps and similarly add your UK, France and Australia audiences and image offers. After you complete this step, your screen should look like this

![serverside-a5-review-create](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a5-review-create.png)

3f. Click on 'Next' and you will be taken to the 'Target' step of the workflow. Your screen should look like this.

![serverside-a5-target-review](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a5-target-review.png)

### Step 4 : Create your XT Activity in the Target UI - Set up your goal

4a. Click 'Next' to go to the Goal & Settings screen.  Click 'Next' to go to the Goal & Settings screen. On this screen, select 'Adobe Target' as your reporting source. 

Select Viewed an mbox > conversion > order-complete

![mobile-a1-review-target-reporting](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-a1-review-target-reporting.png)

4b. Click on 'Next', wait a few seconds for the activity to sync. Then click 'Activate'

![serverside-a5-activate](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a5-activate.png)

### Step 4 : Restart the node app and verify your AB Test

4a. Open your terminal and press `Control + C`. The control key is on the bottom left right corner. This will terminate your current app. Your terminal should look like this once you terminate. Look for ^C

![serverside-a1-run-app](https://github.com/adobe-target/serverside-testing/blob/master/wiki-images/serverside-a5-terminate-app.png)

4b. Run the app 

![serverside-a1-run-app](https://github.com/adobe-target/serverside-testing/blob/master/wiki-images/serverside-a1-run-app.png)

4b. Go to http://localhost:5000/xt in your browser or refresh the page if you already have it open. 

4c. You should now be seeing one of the four experiences. The app randomly sets your country!

### Step 5 : Advanced - Set your country in the app

5a. Go to xt.js route and on line 19, change 'chooseCountry()' to a country that you didn't receive. The options are 'usa', 'uk', 'france' and 'australia'. 

For example you can set your country to france by making this change on line 19

`module.exports = (req, res) => {`
  `const payload = {`
    `mbox: "a1-serverside-xt",`
    `profileParameters: {`
      `country: 'france'`
    `}`
  `};`

5b. Hit Ctrl + C and restart the app. You should now be seeing the france experience. Try this for the other countries. 


