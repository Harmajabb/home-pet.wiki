# Insight of the project

Welcome to home-pet (not a definitive name), a web application for my studies. I'm a CDA student and I'm doing an apprenticeship at BPCE-SI. This project will determine my whole schooling and ability to become an application designer/developer. Here's the first wiki which will explain:
* the project
* its theme
* its functionalities 

## What is it?

Do you have a pet? Have you ever wondered what would happen if you got into a car crash? That you were being kidnapped? And so on, for all the other catastrophic situations where your pet is left alone at home? That pet who's waiting for you to return, who doesn't understand why you're not coming back? Why no other human is coming into its home?

This is why Home Pet is starting to exist.

The concept is very simple: it's a web application where you can find information about your animal (health, daily routine, personality...), who you can contact (your trusted person and your veterinarian) and when it detects that you have had no activity from your phone or your computer, it will send a notification to your trusted person, who will check if you're okay.

### Good but how the webApp will know that it happened something to you?

Very simple: if the webapp doesn't see you connect within 48 hours, it will send you an SMS asking if you're okay, with a link that the owner has to click. If the owner doesn't click the link, then the webapp will send an SMS to the trusted person. Afterward, the trusted person will click the link to confirm that she received the alert and she will handle the next steps herself.

But in case the owner is going on holiday, he can go on the webapp and say 'I'm on holiday': it will put the account on break (the user will still have access, but it will stop the alert process if there's no connection within those 48 hours). But if the owner forgets to do this, he can click the link "Are you on holiday? Click here" from an SMS sent to him. 

## Who is concerned?

The target is people who have a pet, which can be a rabbit, a cat, a dog, a fish...
I've talked with friends and family about the issue of what happens if something happens to us, like a car crash and somehow we lose our wallet, which contains our information and the phone is badly damaged... No one will know that this person has a pet waiting at home.

## What its will have?

In this web application, you will have:
* a homepage which explains the concept of Home Pet. 
* to create an account
* to authentifiate 
* to add your pet, trusted person, veterinarian
* to modify your pet's information, trusted person, veterinarian
* to delete your pet, trusted person, veterinarian

## Is there some roles in it?

Is there an administrator? Can a visitor see everything on this web app? Well, the web application will contain two roles: one is administrator, for customer service/reporting abuse and one is a connected user who can access everything he needs. A visitor can only see the landing page, which will explain the concept of Home Pet.

Also, the trusted person and the veterinarian won't be required to have an account on this webapp. They're only contacts stored in the database. They will receive an SMS asking if they agree to be a trusted person. We will use double opt-in: the owner will fill in the trusted person's contact details, the application will send her an SMS with a link, she will click it, then consent. Her consent will be timestamped in the database. It's easy to verify and it respects GDPR compliance. But if the trusted person hasn't confirmed, the status will remain pending. After one week of pending status, the owner will receive a notification to find another trusted person, or to add the same trusted person again to restart the process. If the trusted person refuses to be the trusted person, a notification will be sent to the pet's owner, who will still have access to the application but will receive a notification that he still doesn't have a trusted person.

In case a trusted person no longer wants to be a trusted person, she can deactivate by going to the webapp, where she will enter her mobile phone number (which will already be in the database) and it will generate a link sent by SMS to deactivate.

I still have to think about the case where a trusted person is also a member of Home Pet: I will give the possibility to link them but no one will have access to the profile.

## What its functionalities 

In this web application, you can find these functionalities in order of must have / should have / could have below:

### Must have
* Authentication page: As a user, I want to authenticate in order to check my dashboard, add a new pet, modify my trusted person...
* Subscription page: As a new user, I want to subscribe to this webapp in order to add my pet, my trusted person, my veterinarian...
* Dashboard page: As a user, I want to check, in one page, quick information about my pet, my personal information, the location of my pet's health notebook, veterinarian information and trusted person information, so that I can click through to another page and see if I can correct it.
* Pet page: As a user, I want to add, edit, delete and read my pet's information, or another pet that I've just gotten, in order to manage the information I've given.
* Personal information: As a user, I want to add, edit, delete and read my personal information, such as my address, my name, my phone number. There's my trusted person's information (where I can find only his phone number, or his quick profile if he's subscribed to the webapp) and also my veterinarian's information (where I can find where his practice is, his phone number) in order to manage the information I've given.
* Legal information: As a user, I want to understand how my personal data is used in order to protect my personal data.
* Administrator Dashboard page: As an administrator, I want to see, in one page, my tasks to do, in order to see if I have to reply to a contact message or a report.

### Should have
* Landing page: As a visitor, I want to visit a landing page to understand the concept and see the testimonials, in order to see if I want to subscribe too.
* Contact page: As a visitor or user, I want to contact the administrator in order to report a malfunction or ask a question.
 
### Could have
* Pet-sitter information: As a user, I have a pet-sitter for my pet and I want to fill in information in order to share my pet's profile.
* Card information: As a user, I want to share my pet's card online in order to show it to my vet, my pet-sitter, or my trusted person. By the way, I haven't specifically thought yet about how the link shouldn't be easy for everyone to access, given the sensitive information on it.
* A possibility to add more than one trusted person: As a user, I want to add another trusted person in case my only trusted person is not available for my pet.
* A possibility to have a checklist for the trusted person: As a trusted person, I want to have a checklist which will tell me what to do in that stressful situation, in order to take care of the pet.

## Comparaison with existing apps

It's very important to see if my webapp has similarities with others, but let me be clear: no. There are some check-in-alive applications and physical devices for pets, but not the combination of the two together with a physical location of the pet health notebook. That's my starting point.

### Check-in Alive application
* [Snug Safety](https://www.snugsafe.com) -  it does a daily check-in and sends a notification to the emergency contacts with the location of the unresponsive person. 
* [Still alive](https://birdid.net/still-alive.html) - it does a daily check-in and sends an email to the emergency contacts. 
* [Dead Man's switch](https://play.google.com/store/apps/details?id=org.kleeschulte.android.tmw&hl=en-US&pli=1) - it has the same idea, but it's more oriented toward a personal message sent to your emergency contact.

None of those applications are about pets. Some that I've found are about pet games, or pet trackers for dogs, in the App Store and the Play Store. Some websites are about pet-sitting, which is off-topic for me.

### Physical dispositif for pet 

* [Un animal m'attend chez moi (a pet is waiting for me at home)](https://savoir-animal.fr/anticiper-la-prise-en-charge-des-animaux-domestiques-dans-les-situations-durgence/) - There are some local systems, like in Montreuil (Île-de-France region) and Paris, where people in these cities have a card on which you can put your pet's information and who to contact if needed. It's called "Un animal m'attend chez moi," but it's not always efficient. Let me ask a question: how many times have you gone out without your wallet, thinking it would only be 2 minutes outside? Everything can happen in those two minutes...
* There's a possibility to fill in your medical information and your emergency contact in your phone's settings. You can see this in the image below: 

<img src="https://i23.servimg.com/u/f23/20/65/08/61/emerge10.jpg" alt="phone parameters for safety and emergency" width="400">

* There's a tag you can stick on your door for when there's a fire in your apartment, so firemen can see there are animals inside. You can see this in the image below: 

<img src="https://i23.servimg.com/u/f23/20/65/08/61/emerge11.jpg" alt="a door from a flat where you can see a pet tag on it with its informations" width="400">

### My idea versus their solutions

Why would someone use my application instead of using a paper card (for free!) in his wallet?

* Sometimes you forget that you have that card in your wallet and some of the data on it becomes outdated.
* The paper card is not 100% reliable, because you need someone to find this card, or to remember after the emergency to contact the emergency person, while my webapp will use an SMS text with a link to send an alert. The mental weight is not the same.

| Criteria  | Home Pet | Snug Safety | Still Alive | Dead man switch | Un animal m'attend chez moi | Phone medical informations | Tag on the door | 
|-----------------|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:|
| Is it published online?| Yes | Yes | Yes | Yes | No | No, but it's on the phone | No |
| Is the pet concerned? | Yes| No | No | No| Yes | No | Yes |
| How the alert works? | By watching the last time the user was connected and sending an SMS confirmation after 48 hours of no news. | You have to tap a button to check that you're okay | Daily check-ins, automatic emergency alerts | If you're not moving your phone, it will sent a text to your relatives. | By reading the physical card, the person will contact the emergency contact | The firemen/rescue people will have access to the details in case of an emergency | It puts pet information on your door for the firemen, if there's a fire or something happened to the owner |
| Is it for free? |Yes for the moment, because it's a project, but to finance the data storage, hosting and other services, there will be a payment option | Yes, but there's a payment option for a better and more complete service | Yes | Yes | Yes | Yes | No, because you have to pay for the tag |
| Is the data privacy is mentionned? | Yes, and it's protected as required by GDPR law | Yes, it's mentioned how they handle our data | Yes, there's a little card about it | Yes, it's mentionned on the android store | No | No | No |


## SWOT (Strength, Weakness, Opportunities, Threats)

| | Positive | Negative |
|---|---|---|
| **Internal** | **Strengths**<br>• How its respect the RGPD's laws<br>• It's the pet the first concerned<br>• it's the first online project centered about the well-being of the pet | **Weaknesses**<br>• It's a student project with only one person in it, there may be no real production. This is a risk.<br>• It depend of only one external service (for sending SMS), so if it's down, I won't have another solution.<br>• Only one trusted person, if this trusted person isn't available, then the chain of help will be broken.<br>• it can be expensive if I got further than the free trial for the SMS, the deployment, the price of the HTTP address. |
| **External** | **Opportunities**<br>• No direct competitor (there's no web app or something very close of those ideas)<br>• Much people care about their pet and they're able to put some money for them because they're considering them as a family member ([source](https://www.ladepeche.fr/2026/05/15/les-depenses-senvolent-les-francais-prets-a-se-priver-pour-leurs-chiens-et-chats-13370183.php))<br>• People are caring a lot about their personal data and likes website who are really transparent with it.<br>• Veterinarian, associations, mayor's house will be very interrested about this webApp and can relay it. | **Threats**<br>• the update of RGPD.<br>• the big name like Amazon can make this same idea of the webapp then will easily have clients for it. |

## Personas 

### Julie

Julie is a young person, 30 years old, and quite comfortable with the internet. She's often away from home and is someone who realizes that danger is everywhere around her, that an accident can happen quickly. She's eco-anxious and single, her cat is everything to her, and she thinks about its well-being as a priority, to the point that she adapted the purchase of a vacuum cleaner for a robot vacuum so that it wouldn't be aggressive on the ears... She's frustrated because she doesn't want to put her personal information on her front door in case something happened to her and no one in the neighborhood saw her. She gave spare keys to her family, but still. She would use HomePet to ease her mind, and what could hold her back is having to report that she's still alive every 48 hours, and she's far from imagining that HomePet has already taken this friction into account and simply sends her a check-in with an SMS and a login link to make sure everything's okay.

**Purpose of this persona:** UX clarification

### Elise

Elise is an elderly person, owner of a small, quite cute dog. Her children live too far away geographically and don't come visit her often. She regularly walks Patty, her dog, and she's an elderly person, so vulnerable to many things. She struggles with the internet, so she wouldn't go on HomePet, being one of the victims of the digital divide. (This is an intentional anti-persona, to show that it doesn't reach every target, yes. I fully accept that this is out of scope.)

**Purpose of this persona:** target delimitation

### Félix 

Félix is an isolated person, also disabled, and he doesn't have a trusted person to leave his pet with outside of the association he adopted it from. So he would have used HomePet, which he discovered through a person from an association (who is generally the trusted person designated by default), to make sure the association could step in if something happened to him, so that his rabbit wouldn't lack anything even when he's no longer there for him. Félix wouldn't dare ask that person to be his trusted person because of his crippling shyness, on top of having to create an account; he doesn't know if the application is accessible for him as a person with a disability.

**Purpose of this persona:** accessibility thought through from the conception stage