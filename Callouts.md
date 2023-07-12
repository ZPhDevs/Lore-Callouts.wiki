***

## ![lc#1](https://user-images.githubusercontent.com/88987864/211147960-6ba6edc2-3ffd-4741-966f-35be1207cf35.png)

### Requirements
This callout requires the time to be between 08:00 and 15:00 in the game.

### Description
The bank robbery callout spawns around San Andreas at Fleeca Bank offices. The user is tasked with driving there before the timer expires. The scene has been prepared with cops and two bank robbers. One of them is inside the bank and the other one sits in the escape vehicle right outside.

If the timer expires before the user arrives a pursuit will be initiated by law enforcement on scene.
However, should the player get there in time the timer gets disabled and the alarm will trigger within a few seconds. The main bank robber tries to escape the bank to the getaway vehicle. The user is prompted to report the crime and if so a pursuit will be triggered with both bank robbers. From there on, there are no scripted outcomes.

### Conclusion
The callout ends in conclusion status if the player has;

a) arrested both bank robbers

b) killed both bank robbers

### Termination
The player can end the callout in termination status at any given time by holding down
![instruct-delete](https://user-images.githubusercontent.com/88987864/211149255-3f5ddd4d-43c5-4401-a078-1409f7f02260.png)
on their keyboard.

### Callout subsystems
[Timer](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description)

[Termination](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-1)

[Summary](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-3)

[Search](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-2)

[Report crime](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-5)

***

![lc#2](https://user-images.githubusercontent.com/88987864/211149647-0fcba8cc-c3a7-4260-b3e0-7573399dcdae.png)

### Requirements
This callout has no requirements.

### Description
The burglary callout spawns on selected properties in San Andreas. The user is tasked with driving there before the timer expires. The scene has been prepared with a burglar, a duffelbag and evidence items. Using a loud approach (police sirens) can spook the suspect and cause them to flee. If the timer expires before the user arrives on location the search subsystem will be triggered and the user must attempt to locate witnesses and items rather quickly, because the suspect has now been told by the script to run away.

Should the player make it to the location before the timer expires then the suspect most likely will remain on the property. The user can still collect witness statements and items.

Any outstanding suspect will be sent to the Warrant-callout.

### Conclusion
The callout ends in conclusion status if the player has;

a) arrested the burglar

b) killed the burglar

c) collected all items, statements and the callout timeout timer has reached zero

### Optional objectives
a) collect witness statements

b) collect evidence items

### Termination
The player can end the callout in termination status at any given time by holding down
![instruct-delete](https://user-images.githubusercontent.com/88987864/211149255-3f5ddd4d-43c5-4401-a078-1409f7f02260.png)
 on their keyboard.

### Callout subsystems
[Timer](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description)

[Termination](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-1)

[Summary](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-3)

[Search](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-2)

[Investigation](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-4)

[Report crime](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-5)

[Mobile phone](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#-7)

***

![lc#8](https://user-images.githubusercontent.com/88987864/211166430-eb66c81e-e218-4e76-ac87-888258539781.png)

### Requirements
This callout has no requirements.

### Description
The convoy callout spawns near police stations in San Andreas. The user is tasked with providing escort to Bolingbroke Penitentiary in Blaine County.
The callout features a police van, a police officer, a convict and chase vehicle with a shooter. If the police officer is killed, the user must take control of the van. 

### Conclusion
The callout ends in conclusion status if the player has;

a) successfully escorted the transport to Bolingbroke Penitentiary

b) successfully delivered the convict to Bolingbroke Penitentiary

### Optional objectives
a) kill or apprehend the shooter

### Termination
The player can end the callout in termination status at any given time by holding down
![instruct-delete](https://user-images.githubusercontent.com/88987864/211149255-3f5ddd4d-43c5-4401-a078-1409f7f02260.png)
 on their keyboard.

### Callout subsystems

[Termination](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-1)

[Summary](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-3)

***

![lc#9](https://user-images.githubusercontent.com/88987864/224537376-e8f337b9-03ec-49d9-afa8-1dba94551c75.png)

### Requirements
This callout requires a Police Transport (or a Police Predator if the callout is amphibious)

### Description
The criminal activity callout spawns on locations used by Special Cargo missions in GTA Online and is the police equivalent. The scene is prepared with the suspicious vehicle, an item, a protagonist and sometimes gang members. There are two scenarios available. In the first one, the user is tasked with locating a suspicious vehicle and seize any goods inside. In the second one, the user must prevent a sale from going through.

### Conclusion
The callout ends in conclusion status if the player has;

a) apprehended the protagonist

b) killed the protagonist

c) delivered the contraband to a police station

### Optional objectives
a) kill or apprehend gang members

### Termination
The player can end the callout in termination status at any given time by holding down
![instruct-delete](https://user-images.githubusercontent.com/88987864/211149255-3f5ddd4d-43c5-4401-a078-1409f7f02260.png)
 on their keyboard.

### Callout subsystems

[Termination](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-1)

[Summary](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-3)

***

## ![lc#11](https://user-images.githubusercontent.com/88987864/213707802-bc26d4a1-54bc-47a7-875f-403e0b23afae.png)


### Requirements
This callout has no requirements.

### Description
The civilian down callout spawns on set locations throughout San Andreas. The user is tasked with solving the crime. The scene has been prepared with a victim, a random amount of items and witnesses and a suspect. Witnesses has a chance to reveal the suspect to the user. If all evidence items are collected the user can decide for themselves if they want to continiue look for a suspect or end the callout. Any outstanding suspect will be sent to the Warrant-callout.

### Conclusion
The callout ends in conclusion status if the player has;

a) arrested the suspect

b) killed the suspect

c) spent too much time looking for items, witnesses and the suspect

### Optional objectives
a) collect witness statements

b) collect evidence items

### Termination
The player can end the callout in termination status at any given time by holding down
![instruct-delete](https://user-images.githubusercontent.com/88987864/211149255-3f5ddd4d-43c5-4401-a078-1409f7f02260.png)
on their keyboard.

### Callout subsystems

[Termination](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-1)

[Summary](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-3)

[Search](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-2)

[Investigation](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-4)

[Report crime](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-5)

[Mobile phone](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#-7)

***

## ![lc#12](https://user-images.githubusercontent.com/88987864/213713219-04c684da-a28b-429b-8ddf-c61a1b5368ef.png)


### Requirements
This callout has no requirements.

### Description
The disturbance callout spawns on random locations in San Andreas. It is split into scenarios. There are Domestic disturbance calls with loud vocal arguments, public intoxication, fist-fights and weapon brandishing calls. The scene is prepared with a suspect and a victim (except for public intoxication). The user is tasked with solving the situation as they please. There are no scripted outcomes, starting from the moment when the player arrives on scene. 

### Conclusion
The callout ends in conclusion status if the player has;

a) arrested the suspect

b) killed the suspect

### Termination
The player can end the callout in termination status at any given time by holding down
![instruct-delete](https://user-images.githubusercontent.com/88987864/211149255-3f5ddd4d-43c5-4401-a078-1409f7f02260.png)
on their keyboard.

### Callout subsystems

[Termination](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-1)

[Summary](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-3)

[Report crime](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-5)

***

## ![lc#13](https://user-images.githubusercontent.com/88987864/213715949-bad7f1f9-601b-4f25-81ed-37f1653aadfc.png)


### Requirements
This callout has no requirements

### Description
The drug deal callout spawns on a few shady locations around Los Santos. The user is tasked with going there and solve the crime. The scene has been prepared with a buyer, a dealer, contraband or narcotics and a vehicle. Using a loud approach (police sirens) can spook the suspects and cause them to flee. There are no scritped outcomes.

### Conclusion
The callout ends in conclusion status if the player has;

a) arrested both suspects

b) killed both robbers

c) identified the buyer and arrested the dealer OR identified the dealer and arrested the buyer.

### Termination
The player can end the callout in termination status at any given time by holding down
![instruct-delete](https://user-images.githubusercontent.com/88987864/211149255-3f5ddd4d-43c5-4401-a078-1409f7f02260.png)
on their keyboard.

### Callout subsystems

[Termination](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-1)

[Summary](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-3)

[Report crime](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-5)

***

## ![lc#14](https://user-images.githubusercontent.com/88987864/213719692-96e650b2-94c3-44bb-92c3-ff955af02026.png)


### Requirements
This callout has no requirements.

### Description
The motor vehicle accident callout spawns on random street locations in San Andreas. The user is prompted to deal with the situation by identifying witnesses and the involved. The scene is prepared with two vehicles and two drivers. There is a chance one vehicle have left the scene as well. Damage on vehicles can range from cracked windows and deformation to fires and explosions. Paramedics are dispatched as well and will check on all involved people on arrival. Any witness has the chance to reveal a fleeing suspect and trigger a search.  Any outstanding suspect is sent to the Warrant-callout.

### Conclusion
The callout ends in conclusion status if the player has;

a) arrested either of the drivers

b) killed either of the drivers

c) spent too much time looking for witnesses or drivers

### Termination
The player can end the callout in termination status at any given time by holding down
![instruct-delete](https://user-images.githubusercontent.com/88987864/211149255-3f5ddd4d-43c5-4401-a078-1409f7f02260.png)
on their keyboard.

### Callout subsystems

[Termination](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-1)

[Summary](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-3)

[Search](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-2)

[Investigation](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-4)

[Report crime](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-5)

***

## ![lc#15](https://user-images.githubusercontent.com/88987864/213728220-52408091-24e3-474f-9cdb-c125aeee4ee5.png)


### Requirements
This callout has no requirements.

### Description
The mugging callout spawns on sidewalks and plazas in San Andreas. The user is tasked with going to the location against a timer. The scene is prepared with a suspect holding a victim at gunpoint. If the timer expires before the user arrives, a search will be triggered through the search subsystem. Should the user make it to the scene within the time limit, the user is prompted to report the crime and intervene.

### Conclusion
The callout ends in conclusion status if the player has;

a) arrested the suspect

b) killed the suspect

c) spent too much time looking for a fleeing suspect

### Termination
The player can end the callout in termination status at any given time by holding down
![instruct-delete](https://user-images.githubusercontent.com/88987864/211149255-3f5ddd4d-43c5-4401-a078-1409f7f02260.png)
on their keyboard.

### Callout subsystems

[Termination](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-1)

[Summary](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-3)

[Search](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-2)

[Timer](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description)

[Report crime](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-5)

***

## ![lc#16](https://user-images.githubusercontent.com/88987864/213729644-1814c78e-e524-4cc2-a806-8f3d58d91408.png)


### Requirements
This callout has no requirements.

### Description
The pedestrian struck by a vehicle callout spawns on roads with sidewalks in San Andreas. Much like in the motor vehicle accident callout, the user is tasked with going to the location and deal with the situation by identifying people involved and hearing witnesses. The scene is prepared with a vehicle and a victim. There is a chance the vehicle have left the scene. The victim could also be either fatally or minorly injured. Paramedics are dispatched as well and will check on anyone involved in the accident. Any witness has the chance to reveal a fleeing suspect and trigger a search. Any outstanding suspect is sent to the Warrant-callout.

### Conclusion
The callout ends in conclusion status if the player has;

a) arrested the suspect

b) killed the suspect

c) spent too much time looking for witnesses or a fleeing suspect

### Termination
The player can end the callout in termination status at any given time by holding down
![instruct-delete](https://user-images.githubusercontent.com/88987864/211149255-3f5ddd4d-43c5-4401-a078-1409f7f02260.png)
on their keyboard.

### Callout subsystems

[Termination](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-1)

[Summary](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-3)

[Search](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-2)

[Investigation](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-4)

[Report crime](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-5)

***

## ![lc#17](https://user-images.githubusercontent.com/88987864/213731023-aaf613ba-1d61-4070-8d42-724c4652a4bb.png)


### Requirements
This callout has no requirements.

### Description
The suspect resisting arrest spawns randomly in San Andreas. A basic and straight forward call prompting the user to assist a fellow officer in apprehending a fleeing suspect. The scene is prepared with a police vehicle, a police officer (LSSD or LSPD based on what zone they are in) and a suspect. 

### Conclusion
The callout ends in conclusion status if the player has;

a) arrested the suspect

b) killed the suspect

### Termination
The player can end the callout in termination status at any given time by holding down
![instruct-delete](https://user-images.githubusercontent.com/88987864/211149255-3f5ddd4d-43c5-4401-a078-1409f7f02260.png)
on their keyboard.

### Callout subsystems

[Termination](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-1)

[Summary](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-3)

***

## ![lc#18](https://user-images.githubusercontent.com/88987864/213731590-b91fd512-3779-47ef-998c-6ff0c7525ffd.png)


### Requirements
This callout has no requirements.

### Description
The street race callout spawns on main roads in San Andreas. The user is tasked with going to the location against a timer. The scene has been prepared with two vehicles and two drivers. If the timer expires, a search will be triggered through the search subsystem and the user must find either of the drivers. Should the user arrive before the time runs out they may either pull over involved vehicles or report the crime if the drivers are resisting.

### Conclusion
The callout ends in conclusion status if the player has;

a) arrested either of the suspects

b) killed either of the suspectst

c) spent too much time looking for fleeing suspects

### Termination
The player can end the callout in termination status at any given time by holding down
![instruct-delete](https://user-images.githubusercontent.com/88987864/211149255-3f5ddd4d-43c5-4401-a078-1409f7f02260.png)
on their keyboard.

### Callout subsystems
[Timer](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description)

[Termination](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-1)

[Summary](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-3)

[Search](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-2)

[Report crime](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-5)

***

## ![lc#19](https://user-images.githubusercontent.com/88987864/213732753-10a82c11-c11b-4110-8c6e-b4c35814e925.png)


### Requirements
This callout has no requirements.

### Description
The trespassing callout spawns on private or government restricted locations in San Andreas. The user is tasked with going there and locating the offender. The scene is prepared with a suspect and a witness if available. There is a chance the offender may resist action from the player.

### Conclusion
The callout ends in conclusion status if the player has;

a) arrested the suspect

b) killed the suspect

d) spent too much time looking for the suspect

### Termination
The player can end the callout in termination status at any given time by holding down
![instruct-delete](https://user-images.githubusercontent.com/88987864/211149255-3f5ddd4d-43c5-4401-a078-1409f7f02260.png)
on their keyboard.

### Callout subsystems

[Termination](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-1)

[Summary](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-3)

[Search](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-2)

[Investigation](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-4)

[Report crime](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-5)

***

## ![lc#20](https://user-images.githubusercontent.com/88987864/213733673-5927b764-675b-43d6-a0e1-d07ac143fe0d.png)


### Requirements
This callout requires an outstanding suspect from other callouts.

### Description
The trespassing callout spawns on properties in San Andreas. The user is tasked with going to the location to serve an arrest warrant or fetch a suspect for a court summon. The scene has been prepared with an outstanding suspect from the current or any previous session. The person will wander freely and may slip away if too much time is spent looking.

### Conclusion
The callout ends in conclusion status if the player has;

a) arrested the suspect (and trasported them to a nearby court building for the court scenario)

b) killed the suspect

d) spent too much time looking for the suspect

### Termination
The player can end the callout in termination status at any given time by holding down
![instruct-delete](https://user-images.githubusercontent.com/88987864/211149255-3f5ddd4d-43c5-4401-a078-1409f7f02260.png)
on their keyboard.

### Callout subsystems

[Termination](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-1)

[Summary](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-3)


***

## ![lc#21](https://user-images.githubusercontent.com/88987864/219487575-f1514ff4-4681-43b0-b670-2fcfae82c465.png)


### Requirements
This callout requires the player to be inside a police helicopter.

### Description
The helicopter support callout spawns on random locations in San Andreas. The user is tasked with catching up to the suspect in order to assist ground units with directions. The scene has been prepared with a suspect and a police officer, both inside their respective vehicles. 

### Conclusion
The callout ends in conclusion status if the player has;

a) arrested the suspect

b) killed the suspect

d) spent too much time looking for the suspect

### Termination
The player can end the callout in termination status at any given time by holding down
![instruct-delete](https://user-images.githubusercontent.com/88987864/211149255-3f5ddd4d-43c5-4401-a078-1409f7f02260.png)
on their keyboard.

### Callout subsystems

[Termination](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-1)

[Summary](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-3)

[Helicopter camera](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#-7)


***

## ![lc#27](https://github.com/ZPhDevs/Lore-Callouts/assets/88987864/c735f7a3-3db6-4ef7-8fef-d0cd148ff83f)

### Requirements
This callout has no requirements.

### Description
The shoplifting callout spawns on store locations in San Andreas. The user is tasked with apprehending a fleeing thief and collecting witness statements. The scene is prepared with a suspect and a shopkeeper. There may be witnesses if there are any pedestrians within the callout search area.

### Conclusion
The callout ends in conclusion status if the player has;

a) arrested the thief

b) collected all evidence items and the callout timer has expired

### Termination
The player can end the callout in termination status at any given time by holding down
![instruct-delete](https://user-images.githubusercontent.com/88987864/211149255-3f5ddd4d-43c5-4401-a078-1409f7f02260.png)
on their keyboard.

### Callout subsystems

[Termination](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-1)

[Summary](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-3)

[Report crime](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-5)

***

## ![lc#28](https://github.com/ZPhDevs/Lore-Callouts/assets/88987864/e1312a86-302d-44b9-8036-1d3c9f4d8504)

### Requirements
This callout has no requirements.

### Description
The traffic stop callout spawns on road locations in San Andreas. The user is tasked with assisting in a traffic stop. There are three variations to this callout. The suspect may comply and no input is required. They may also resist and a pursuit will trigger. In the final scenario the user must stand at the backup position on the right hand side of the vehicle and is given the option to investigate further. The scene is prepared with a cop and a suspect, both with vehicles.

### Conclusion
The callout ends in conclusion status if the player has;

a) stood and allowed the traffic stop to conclude

b) arrested or killed the fleeing suspect in a pursuit

c) entered their cruiser after the investigation was handed over to the player

d) arrested the suspect after the investigation was handed over to the player

### Termination
The player can end the callout in termination status at any given time by holding down
![instruct-delete](https://user-images.githubusercontent.com/88987864/211149255-3f5ddd4d-43c5-4401-a078-1409f7f02260.png)
on their keyboard.

### Callout subsystems

[Termination](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-1)

[Summary](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-3)

[Report crime](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-5)

***

## ![lc#29](https://github.com/ZPhDevs/Lore-Callouts/assets/88987864/051ae5a3-a786-4780-8bd3-242c894b05a7)

### Requirements
This callout has no requirements.

### Description
The vicious animal callout spawns on state wilderness locations in San Andreas. The user is tasked with killing a vicious animal within the callout search area. The scene is prepared with an animal.

### Conclusion
The callout ends in conclusion status if the player has;

a) killed the animal

b) spent too much time looking for the animal

### Termination
The player can end the callout in termination status at any given time by holding down
![instruct-delete](https://user-images.githubusercontent.com/88987864/211149255-3f5ddd4d-43c5-4401-a078-1409f7f02260.png)
on their keyboard.

### Callout subsystems

[Termination](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-1)

[Summary](https://github.com/ZPhDevs/Lore-Callouts/wiki/Subsystems#description-3)

***








