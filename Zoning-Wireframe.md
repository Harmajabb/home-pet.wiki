# Zoning and Wireframe

This is a section where we can find the very first zoning and wireframe. 

## Pages of zoning and wireframe

### Connexion page
<img src="https://i77.servimg.com/u/f77/19/56/54/71/whatsa17.jpg" width="38%" alt="zoning connexion/inscription"> <img src="https://i77.servimg.com/u/f77/19/56/54/71/whatsa14.jpg" width="45%" alt="wireframe connexion/inscription">

### Dashboard page

<img src="https://i77.servimg.com/u/f77/19/56/54/71/whatsa18.jpg" width="38%" alt="zoning dashboard"> <img src="https://i77.servimg.com/u/f77/19/56/54/71/whatsa16.jpg" width="45%" alt="wireframe dashboard">

### Pet page

<img src="https://i77.servimg.com/u/f77/19/56/54/71/whatsa15.jpg" width="38%" alt="zoning pet informations"> <img src="https://i77.servimg.com/u/f77/19/56/54/71/whatsa19.jpg" width="45%" alt="wireframe pet informations">

### Trusted person & Veterinarian

<img src="https://i77.servimg.com/u/f77/19/56/54/71/whatsa13.jpg" width="38%" alt="zoning trusted person/veto informations"> <img src="https://i77.servimg.com/u/f77/19/56/54/71/whatsa12.jpg" width="45%" alt="wireframe trusted person/veto informations">

### Add a trusted person

<img src="https://i77.servimg.com/u/f77/19/56/54/71/whatsa11.jpg" width="38%" alt="zoning add a trusted person"> <img src="https://i77.servimg.com/u/f77/19/56/54/71/whatsa10.jpg" width="45%" alt="wireframe add a trusted person">

## How did I manage this? 
I did not explain from the start, I said that "imagine that you discover Pet Home for the very first time". I've noted how they did react. Sometimes it was hard because it was in remote with mostly people. I asked question after the test.

### I mostly asked those questions:
* If you can explain with your words what this app does, what will be?
* What would you firstly do while arriving in this page? (I asked this question in everypage)
* Is there a word or a button that you don't understand?
* What it misses for you? What did you except to find but it wasn't here in this page?

### Target questions:
* **For the connexion/inscription page:** How would you do to create an account this this page?
* **For the dashboard page:** Where will you go if you want to see veterinarian informations? Do you understand each button in those blocks?
* **For the pet page:** Do you see where is the location of the health notebook? 
* **For the trusted person/veterinarian page:** If you can to modificate the trusted person number, where will you click? 
* **For the add trusted person page:** What will happen, once you have clicked on the bottom button?
* **General question for the end of the test:** Why would you use this application instead of a physical card in your wallet?

## Where I have to correct after the feedback from my family and friends: 
* **The location of the pet's health notebook more visible** All the users (10 on 10) couldn't find the health notebook because it wasn't explicit on the wireframe for them. It's too generalistic for them and I really had to put the content on the wireframe. 
* **Add explicite text on the button!!** When I asked if they does understand each button on the block, they were lost and couldn't answer me well. 3 people told me that the buttons were maybe button to add, delete, modify pet/trusted person/veterinarian. 5 told me that they doesn't know and 2 couldn't answer. Because the wireframe used the generic word 'Bouton' instead of explicit action labels (edit, delete...), testers couldn't guess the function
* **Missing link add trusted person on dashboard** it should be good to know how to get on the add trusted person page, and 6 people asked me how to get there from the dashboard and I explained that it will have a link to add the trusted person if they're a new user or an user that still doesn't have a trusted person. I will add two conditional states, like one showing the existing trusted person's infos with an "_voir_" button and an empty state showing '_pas de personne de confiance_' with an add button.
* **the "personne de confiance" on the navbar that I have to change.** Why ? Because the word is too long and there's not only a trusted person on this page, but a veterinarian. So I have to find a neutral word for this: I thought about "_aidants / mes aidants_" or "_soutien/mes soutiens_" and I immediatly ran a follow-up mini-test with 3 available people (on 10 while the 7 weren't available), they prefers "soutien/mes soutiens" because "aidants/mes aidants" can be confusing, because it associated with help person with disabled/sick person. 10 people knew how to go to the trusted person page by the dashboard and not on the navbar because "_personne de confiance_" were to long to read for them.
* **More page of the wireframe** Testers (7 people on 10) wanted to see more UX detail/intermediate screens (example: confirmation steps like _"the SMS has been sent!"_), not additional functional pages.

## Corrected wireframes
**note:** the purple paper on the dashboard is a sticker for when the user is a new member of home pet
**On all the page:** I corrected the "soutien" which replaced the "personne de confiance". I added more explicit word on the buttons.

## Connexion and Dashboard page. 
<img src="https://i77.servimg.com/u/f77/19/56/54/71/whatsa20.jpg" width="45%" alt="wireframe connexion page"> <img src="https://i77.servimg.com/u/f77/19/56/54/71/whatsa23.jpg" width="45%" alt="wireframe dashboard">

**changes made:** explicites title and words on connexion page and we can easily see the subscription page. On the dashboard page, I added the purple sticker, and explicites buttons.

## Pet and trusted/veterinarian page
<img src="https://i77.servimg.com/u/f77/19/56/54/71/whatsa25.jpg" width="45%" alt="wireframe my pet page"> <img src="https://i77.servimg.com/u/f77/19/56/54/71/whatsa21.jpg" width="45%" alt="wireframe trusted person and veterinarian">

**changes made:** I added the health notebook, moved the edit/delete button left on the H1 title on the my pet page. On the trusted person and veterinarian page I added explicits buttons, and explicit titles. 

## Add a trusted person page.
<img src="https://i77.servimg.com/u/f77/19/56/54/71/whatsa24.jpg" width="45%" alt="wireframe add a trusted person page">
 
**changes made:** explicits fields and button. I decided to not put the UX button which said that _"the SMS has been sent"_


### Mini-test with 3 persons (from initial testers, 2 were available on those 10 people few days later, one was my classmate who hasn't tested at all and made an interresting suggestion). 
* They can see the button "voir" on the dashboard and quickly they understand that it helps to see the detailled informations in another page. 3 on 3 knows that it's for check, update and delete the details. 
* They know that if they're a new user, they can add a trusted person, a veterinarian, their pets... 
* 3 on 3 have easily found the pet's health notebook.
* My classmate has suggested on the dashboard page that I should add h2 title, like "_mon animal_" "_soutien_" like it will be easy to connect with the words on the navbar. I identified that it could be an UX improvment.