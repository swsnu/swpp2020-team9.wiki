Models
View
https://wireframe.cc/pro/pp/d7021e9bc388174
1.Sign in page(/login)
-Let a user to sign in with his/her account
-If sign up button is clicked, navigate to sign up page
2.Sign up page(/sign up)
-Let a user to create a new account
-If confirm button is clicked, navigate to main page
3.Main page(/main)
-Provide other’s plan on the main page
-If other’s plan is clicked, navigate to view page2
-If explore button is clicked, navigate to explore page
-If ‘create a new plan’ is clicked, navigate to create page
4.Create page1(/create/set_destination)
-User can select image he/she likes among few images
-If image is clicked navigate to create page2
5.Create page2(/create/confirm_destination)
-Few candidate plans are recommended
-If image is clicked navigate to create page3
-If ‘try again’ is clicked navigate to create page1
6.Create page3(/create/set_date)
-User can give information about how long he/she plans to stay in the place
-If user set input, navigate to create page4
7.Create page4(/create/set_theme)
-User can choose themes about his/her trip among list of themes
-iIf theme is chosen and confirm button is clicked, navigate to view page
8.View page(/view)
-User’s trip plan is displayed with map and specific informations
-User can delete the plan
9.View page2(/view/others)
-Other’s trip plan is displayed with map and specific informations
10.Explore page(/explore)
-List of trips I have made before is displayed
Front-end Design
1.signin
- goSignUpHandler : When signup-button is clicked, redirect to signup page
- signInhandler : When signIn-button is clicked, call Signin api. If signIn is accepted, redirect to Main
page. Else aleted it to User.
2.signUp
- signUpHandler : When signup-button is clicked, if all inputs are valiable then create new account and
redirect to signIn page. Else alert it to Main page with auto sign in.
3.main
- goViewDetailhandler : When main-card-container is clicked, redirect to view page.
- goCreatePlanHandler : When create-plan-button is clicked, redirect to create page
- goExploreHandler : When navbar-explore-button at top menu is clicked, redirect to explore page
- signOutHandler : when signout-button is clicked, sign out current user and redirect to signin page
4.create
- goMainHandler : When navbar-main-button at top menu is clicked, redirect to main page
- goExploreHandler : When navbar-explore-button at top menu is clicked, redirect to explore page
- signOutHandler : When signout-button is clicked, sign out current user and redirect to signin page
- showImgHandler : Show image for recommendation to user to choose by Get images from backend.
- retryRecoHandler : When create-retry-reco-button is clicked, make new recommendation to user
- confimPlanHandler : When create-final-confirm-button is clicked, post the result of recommendation
to backend. And then redirect to view page.
- imgSelectHandle : When one of recommended image is selected, post it to result list.
- noRecoSearchHandler : When value of create-noreco-search-input is change, update destination of
plan.
- noRecoConfirmHandler : When create-noreco-confirm-button is clicked, search the place that user
select from map api.
- dateSelectHandler : When user put date in create-date-input, update the dates of plan
- doneSelectHandler : When all selction for plan is finished, post it to backend plan. And redirect to
view page
- coverImgSelectHandler : When user clicked one of image for thumbnail, post it to backend plan.
5.view
- viewLikeToggleHandler : When view-like-toggle-button is clicked, click like-button at card.
- confirmItemHandler : When item at destination is selected, post it to backend plan.
- goMainHandler : When navbar-main-button at top menu is clicked, redirect to main page
- goExploreHandler : When navbar-explore-button at top menu is clicked, redirect to explore page
- signOutHandler : When signout-button is clicked, sign out current user and redirect to signin page
6.explore
- selectCardHandler : When explore-card-container is clicked, redirect to view page
- goMainHandler : When navbar-main-button at top menu is clicked, redirect to main page
- signOutHandler : When signout-button is clicked, sign out current user and redirect to signin page
7. card
- deleteCardHandler : When delete-card-button is clicked, delete this card
- likeHandler : When like-button is clicked, add 1 to like field.
- scrollDownGalleryHandler : When scrolldown-gallery-button is clicked, scrolldown gallery and show
other images for this plan.
Backend Design
Model API GET POST PUT DELETE
User /sign-in Log in X X X
/sign-out X X Log out X
/sign-up X Create id X X
/user Get user
info
X Edit user info X
/user/pw X X Change pw X
Create /create/getimg Get random
image
X X X
/create/newplan X Create plan X X
Plan /plan/planlist Get existing
plan
X X X
/plan/:userid Get plan
info for
view
Increment
‘like’ to plan
Add new
image to
gallery
Delete plan
Implementation Plan
Sprint2: Implement frontend feature
Sprint3: Implement backend feature
Sprint4: Integrate frontend & backend
Sprint5: Machine learning appliance & debugging
Sprint6: Test
Testing Plan
Unit & Functional Testing
We will conduct unit test by following frameworks. We plan to get coverage over 80%.
About functional testing, we plan to test ever APIs we have implemented while integrating frontend &
backend features
React: Jest & Enzyme
Django: Python unit test
Acceptance & Integration Testing
We will use Cucumber to map user stories that we have wrote in sprint1 and Travis CI for integration
testing.