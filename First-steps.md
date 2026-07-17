# Insight of the project

Welcome to home-pet (not definitive name), a web application for my studies. I'm a CDA student and I'm in apprentiship on BPCE-SI. This project will determinize my whole scolarship and abililities to be a application conceptor developper. Here's the first wiki which will explain:
* the project
* its theme
* its functionalities 

## what is it?

Do you have a pet? Have you wondered what happen if you got a car crash? That you're being kidnapped? And so on, on the others catastrophic situation that your pet is left alone in your home? That pet who's waiting for you to return, that he doesn't understand why you're not coming back? Why no other human is coming in its home? 

This is why Home Pet is starting to exist. 

The concept is very simple: it's a web application where you can find information of your animal (heath, daily routine, personnality...), who you can contact (your trust person and your veterinarian) and when it detect that you have no activity from your phone or your computer, it will send a notification to your trust person who will check if it's okay.

### Good but how the webApp will know that it happened something to you?

Very simple, the webapp doesn't see you connected in 48hours, it will sent you a SMS asking if you're okay with a link that the owner have to click. Instead, if the owner doesn't click on the link, then the webApp will sent a SMS to the trusted person. Afterward, the trusted person will click on the link to confirm that she received the alert and she will lead the next by himself.
But in case if the owner is leaving for holiday, then he can go on the webApp to say I'm on holiday: it will put the account on break (the user will still have access but it will stop the processus of alert if no connection in those 48 hours). But if the owner forgot this, he can click on the link "are you on holiday, click here" from a SMS sent to him. 

## who is concerned?

The target is people who have a pet which can be: a rabbit, a cat, a dog, a fish...
I've talked with friends and family about the problematic of if something is happening to us like a car crash and somehow we lost our wallet where it will contain our informations and the phone is very damaged... No one will know that personn have a pet who's waiting at home. 

## what its will have?

In this web application, you will have:
* a homepage which explain the concept of Home Pet. 
* to create an account
* to authentifiate 
* to add your pet, trust personn, veterinarian
* to modify pet's informations, trust personn, veterinarian
* to delete your pet, trust personn, veterinarian

## Is there some roles in it?

Is there's administrator? Is a visitor can see everything on this web app? Well, the web application will contain two roles, one is administrator for the client service/report for abus and one is a connected user who can access everything of what he needs. A visitor can only see the landing page which will explain the concept of home pet. 

Also, the trust person and the veterinarian won't be obligated to have an account on this webApp. They're only contact stocked in database. They will receive a SMS asking if they're agree to be a trust person. We will use the double opt-in: the master will fill the trusted person's contact, the application will send her a SMS with a link where the trust person will click in it, then consent. Her consentement will be horodated in database. It's easy to verificate, and it respect RGPD conformity. But, if the trusted person hasn't confirmed, the statut will be in pending. After one week of the pending, the owner will receive a notification to find another trusted person or add again this same trusted person to restart the processus. If the trusted personn refuse to be the trusted person, it will send the notification to the pet's owner who will still have access to the application but will receive notification that he doesn't still have a trusted person. 
In a case if a trusted person doesn't want to be a trusted person, she can desactivate by going to the webapp, where she will enter her mobile phone (where it will be already in database) and it will generate a link sent by SMS to desactivate.

I have to think in a case if a trusted person is also a member of HomePet, I will give the possibility to link them but no one will have an access to the profile.

## what its functionalities 

In this web application, you can find those functionnalities in a order of must have / should have / could have below:

### Must have
* Authentification page: As a user I want to authentificate in order to check my dashboard, add a new pet, modificate my trust person... 
* Subscription page: As a new user I want to subscribe in this web as in order to add my pet, my trusted person, my veterinarian...
* Dashboard page: As a user I want to check in one page quick informations about my pet, my personal information, my pet's health notebook, veterinarian informations, trusted person informations in order that I can click on it to another page and see if I can correct it.
* Pet page: As a user, I want to add, edit, delete, read my pet's informations or another pet that I've just gotten in order to manage the informations I've given. 
* Personal informations: As a user, I want to add, edit, delete, read my personnal informations such as my adress, my name, my phone number. There's my trusted person information (where I can find only his phone number or his quick profile if he's subscribed to the webapp) and also my veterinarian information (where I can find where his cabinet is, his number phone) in order to manage the informations I've given. 
* Legal informations: As a user, I want to understand how my personnal data is used in order to protect my personnal data.
* Administrator Dashboard page: As a administrator I want to see in one page my tasks to do in order to see if I have to answer on contact or a report.

### Should have
* Landing page: As a visitor, I want to visit a landing page to understand the concept and see the testimonial in order to see if I want to subscribe too. 
* Contact page: As a visitor, user, I want to contact the administrator in order to report a dysfunctionnment, a question.
 
### Could have
* A pet-sitter information: As a user, I have a pet-sitter for my pet and I want to fill informations in order to share my pet profile.
* A card information: As a user, I want to share my pet card online in order to show to my vet or my pet-sitter or my trusted person.
* A possibility to add more than one trusted personn: As a user, I want to add another trusted person in order if my only one trusted person is not available for my pet.

## Comparaison with existing apps

It's very important to see if my webapp have similarities with anothers, but let me get straight: no. It does exist some check-in alive application, and physical pet's dispositif but not the combinaison of two with the location of pet's health notebook. It's my starting point. 

### Check-in Alive application
* [Snug Safety](https://www.snugsafe.com) - it does a daily check-in and sent notification to the emergency contacts with the localisation of the unanswered person. 
* [Still alive](https://birdid.net/still-alive.html) - it does a daily check-in and sent email to the emergency contacts. 
* [Dead Man's switch](https://play.google.com/store/apps/details?id=org.kleeschulte.android.tmw&hl=en-US&pli=1) - it does have the same idea but it's more orientated to a personal message to sent at your emergency contact. 

None of those applications are about pets. Some I've found is about pet's game or pet trackers for dog in the app store and the android store. Some of website is about the pet sitting which is out of subject for me. 

### Physical dispositif for pet 

* [Un animal m'attend chez moi (a pet is waiting for me at home)](https://savoir-animal.fr/anticiper-la-prise-en-charge-des-animaux-domestiques-dans-les-situations-durgence/) - There's some local system like in Montreuil (Region Ile de France) and Paris, people of this city had a card where you can put your pet's information and who to contact if needed. It's called "Un animal m'attend chez moi" but it's not always efficient, let me ask a question: how many time did you go out without your wallet thinking it would be 2minutes outside. Everything can happen in those two minutes...
* There's a possibility to fill your medical informations and your emergency contact in your phone's parameters. You can see on the image below: 
![phone parameters for safety and emergency](https://i23.servimg.com/u/f23/20/65/08/61/emerge10.jpg)
* There's a tag you can stick on your door when there's a fire on your appartment and firemen can see there's animals here. You can see on the image below: 
![a door from a flat where you can see a pet tag on it with its informations](https://i23.servimg.com/u/f23/20/65/08/61/emerge11.jpg) 

### My idea versus their solutions

Why does someone will use my application instead of using a paper card (for free!) in his wallet?
* Sometimes you forget that you have that card on your wallet and some data on it is outdated. 
* The card paper is not 100% sure because you need that someone found this card or remember after the emergency to contact the emergency person while my webapp will use a SMS text with a link to sent an alert. The mental weight is not the same.