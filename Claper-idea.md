# Northeastern Study Helper
* People can post questions and offer incentives 
* People can write reviews about the one that they ask, and rate them
* Share their questions on Facebook/email/ with Facebook API/Google API

## Potential user roles
### Asker (the one who has questions or problems that need to consult with a TA)
* Ask people about questions with class
* Review helper’s performance/helpfulness
* Chat and coordinate with the one that will help them with homework and pay them
### Helper (the one that offers to help other people)
* Offer to help people in the class that they’re already took
* Receive money from help
* Apply as a TA for school’s recruitment
### School officials
* Recruit TA for next semester
* Review the TA’s performance by reviewing other students reviews
* Receive payment through the app

## Admin roles
Modify the database
Review user’s report
Review the content
Ban user from posting/asking
CRUD: create/read/update/delete user, create/read/update/delete postings

## Anonymous user 
* Anonymous user can view postings without being able to reply to the post (sending helping request)
* Register as a user (asker/helper/school officials)

## User Relations:
* Asker -> ask questions so the helper can offer to help
	          -> register to be helper for other classes they already took
                     -> review the helper
* Helper -> answer questions of asker
               -> apply for TA’s position with the school officials
               -> Also become an asker to ask in the classes that they are not taking
* School officials -> Reviewing helper (as a TA) performance
                              -> Recruiting TA
                              -> Helping students out with questions that are asked a lot
                    

## Domain Objects:
* Question from users who wants to ask question from people who already has experienced with the class
* Offers from people who took their classes and got high grade
* Application to be a TA
* Reviews from askers.

## Relation of users with domain objects
* Asker -> ask QUESTION, offer HELP (with classes they already took)
* Helper -> post OFFER, post APPLICATION
* School officials -> review APPLICATION of TA, post OFFER to recruit TA

## Relation between domain objects
* Question <--> offer: all of them should have the author’s profile id and content. The basic difference is that question can contains images, etc, while an offer just a TA’s qualification (plain text)

* Question <--> Application: The application by the TA should contains all the questions that the TA’s help other people with

* Offer  < == > Application: application by the Ta should contain all the offers that the TA’s received.

* Review ⇐> application: application to be a TA should contains reviews from other askers

* Offer ⇐> review: each offer has its own thread for reviewing: all the askers contact the helper for a service can review through that offer.
