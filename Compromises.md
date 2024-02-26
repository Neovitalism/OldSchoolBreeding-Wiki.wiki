# Overview
Compromises are minor changes to the old breeding system done due to not being able to modify code on the client. All compromises can all be viewed below.

***
## Displaying the Environment Size
Back on 1.12, the players needed to look at the ranch block and white squares would appear on top of blocks that the environment covered. This display was created on the client, and has since been removed. 

In OldSchoolBreeding, we had to compromise by using particles. These particles, dubbed smart boundaries, surround the daycare's environment with coloured particles, conforming to blocks on the edge of the boundary. The particle colour by default matches the colour of the daycare. The particle colour is configurable by hex code. Having the owner click on the daycare will display the smart boundary to them for 5 seconds. The smart boundary is permanently visible during the environment upgrade process until it ends, explained [here](#Upgrade-Process).

**Pixelmon 1.12:**  
<img src='https://github.com/Neovitalism/OldSchoolBreeding-Wiki/assets/70066544/d8ae0dbc-4b08-4ad3-9978-6bf680e762db.png' height='300'>

**OldSchoolBreeding:**  
<img src='https://github.com/Neovitalism/OldSchoolBreeding-Wiki/assets/70066544/49ab852d-6506-4591-90bb-d9b1db9ba562.png' height='300'> 
<img src='https://github.com/Neovitalism/OldSchoolBreeding-Wiki/assets/70066544/56297740-2773-48a3-b49d-42f1766b69ae.png' height='300'>

***
## The UIs
On 1.12, clicking the ranch block would result in a small UI popping up, displaying the pokémon in the ranch, a "Manage Pokémon" button, and an egg with a button to take it, if applicable. Hitting "Manage Pokémon" would bring up the player's PC UI, but instead of the party at the bottom, there would be two slots to place pokémon into the ranch. Clicking an unlocked pokémon in the PC would place it inside of the ranch, locking it in the PC. Clicking the same pokémon again would unlock it in the PC and remove it from the ranch. Clicking on an egg in the PC would do nothing. No data on the pokémon was given in this UI, forcing you to double check the pokémon in your PC.

In OldSchoolBreeding, we could not manipulate the PC UI to replicate this behaviour, so we instead created our own UI with a chest UI and some magic. This UI is completely configurable, but we supply an amazing default config. When the owner clicks on their daycare, they are greeted with a UI displaying their PC with slots on the side: 2 for the parents, an egg slot, and a question mark. Eggs in the PC are grayed out by default, and not interactable. Hovering on any non-egg pokémon displays a configurable amount of data on the pokémon itself. Clicking a pokémon adds it to the daycare, and takes it from the player's PC. While the lock from 1.12 does still exist, it's handled on the client, making it unusable/unsafe for us to use. Clicking on the parent again returns the pokémon to the player. The egg slot will populate once the parents create an egg, and clicking on it will give the egg to the player. Hovering the question mark at the bottom shows the player the environment points that their daycare has.

**Pixelmon 1.12:**  
<img src='https://github.com/Neovitalism/OldSchoolBreeding-Wiki/assets/70066544/dab364c7-503b-4b60-9e2b-ecd48cbe0773.png' height='300'> 
<img src='https://github.com/Neovitalism/OldSchoolBreeding-Wiki/assets/70066544/aa3a5e12-2063-4952-a48c-038b47c13cfd.png' height='300'> 
<img src='https://github.com/Neovitalism/OldSchoolBreeding-Wiki/assets/70066544/c3fd3269-49da-455c-91b5-e0139537fffa.png' height='300'> 

**OldSchoolBreeding:**  
<img src='https://github.com/Neovitalism/OldSchoolBreeding-Wiki/assets/70066544/d6084c78-204f-4e54-9d26-bebc39c56ac7.png' height='300'> 
<img src='https://github.com/Neovitalism/OldSchoolBreeding-Wiki/assets/70066544/226fb225-63e0-473e-b975-d68439d0a10c.png' height='300'> 
<img src='https://github.com/Neovitalism/OldSchoolBreeding-Wiki/assets/70066544/36095b06-afa1-4657-92c1-10606a8245c1.png' height='300'>

***
## Environment Upgrades





 