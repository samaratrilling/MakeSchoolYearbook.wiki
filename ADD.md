Make School Yearbook
Purpose: let everyone see download links for everyone else's apps, post memories about the summer

**Login view controller:** enter some unique identifying information for students and instructors. We'd have to preapprove all users and give them login info to start (whitelist users). Maybe we could whitelist certain facebook accounts so they could login with Facebook? Or give everyone a unique code to login? Codes would be less secure.

**People view controller:** table view with all the students' profile pictures, names and app download links

**Profile view controller:** single non-scrollable view with student profile picture, name, app download link, age (optional), school (optional), etc. [Profile is editable; students will enter their app download link after Demo Day -- assuming the apps will be shipped but not necessarily "published"/approved upon Demo Day.]

**Posts view controller:** collection view with all same-size (square) posts. todo: get a good cocoapod for dealing with collection views.

**Add new post view controller:** Two large screen-width buttons: Add photo or draw picture. If you click add photo, it opens a photo uploader, you choose a photo, and it puts it in a UIImageView with space for a caption beneath it. you can add a caption and click post, and it'll post it. If you click draw a picture, it gives you a blank snapchat-like screen with a done button that you can draw on with different colors. when you click done, it converts it to an image and posts it.


FLOW:
In AppDelegate, check if user is logged in. If not, give them "App View Controller" with a login button option button. If so, give them "People View Controller"
