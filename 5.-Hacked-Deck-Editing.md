# Requirements
For this recipe, you will need:

* [UABEA](https://github.com/nesrak1/UABEA)

* [Card ID Reference](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/wiki/6.-Card-ID-References)

* [Recipe_decks_32](https://cdn.discordapp.com/attachments/1091760184403165296/1252286979404595210/Decks.7z?ex=6671aaa2&is=66705922&hm=13bbca42b5fa67fb300cf2024d5ef627391c1f33323a838832403b7c00c741dc&), found under Android>data>pvzh>files>cache>bundles>files>deck_recipes

* [Data_assets_360](https://cdn.discordapp.com/attachments/1091760184403165296/1252286979404595210/Decks.7z?ex=6671aaa2&is=66705922&hm=13bbca42b5fa67fb300cf2024d5ef627391c1f33323a838832403b7c00c741dc&), found under Android>data>pvzh>files>cache>bundles>files

# Tutorial
to start:
select your hero you'd like to make your modded deck for

modifying the recipe_decks file modifies existing strategy decks

so ideally (so we dont have to search the card ID reference), find a strategy deck that already contains the cards you want to have more than 4x of

just for simplicity, i will choose super brains' plundering pirates deck, so remember: this is his 2 star deck.

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/8bef5b62-037d-492a-84d4-3c7675b3215f)

the card we ideally want 40x of is buried treasure

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/9fcc8517-b983-4189-ad6c-6a9fbaa037d9)

with that in mind now,

let's open uabea

open your recipe_decks file in uabea

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/c25dad2d-cb22-4c2f-8cdc-3987c2af882d)

click info  (im not the best at drawing circles, deal with it)

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/a83ed41a-106d-4dd7-91b6-9b23787dceaf)

click here to sort by name

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/b8742252-0bb7-4e11-8373-e60beb6c1d4b)

and then go find Deck_SuperBrainz_R2

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/78178681-5871-4cf9-93ff-69f3031f81bc)

we know it's this one, because we're looking for his 2 star deck

his galactic gardens deck is _G1 and his dinosaur deck is _RDinosaur

this is for every hero btw

except Huge Giganticus and Beta Carrotina idk why they're not here


now that you've found the strategy deck you want to edit, click edit data

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/645836ba-9797-4175-a11c-2f04f981db2e)

find buried treasure's list entry

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/4cc9da6d-fe0a-4ad0-98a0-b83d8d6e168d)

sometimes (most times actually) the name won't appear hre and you'll get some random string, so you'll have to find your card's ID in the id 

reference and then match it to the id here. but luckily buried treasure actually has a name there

an example of this is admiral navy bean, who's name you'll find will be one of these random garbled nonsense, so you'll have to find the entry with ID 76

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/594aef67-5f96-4d5a-882a-49444c62963e)

anyway

delete every entry that isn't buried treasure

make sure that buried treasure is entry 0

it should look like this

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/de703e3a-2085-4272-9288-7d11b2826680)

now you can modify the num of copies to 40, and make sure to modify the array size from 15 to 1

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/f4439169-f64f-4d52-9cf9-b028503af1df)

the final script should be (copy and paste if u want):
```json
0 MonoBehaviour Base
 0 PPtr<GameObject> m_GameObject
  0 int m_FileID = 0
  0 SInt64 m_PathID = 0
 1 UInt8 m_Enabled = 1
 0 PPtr<MonoScript> m_Script
  0 int m_FileID = 0
  0 SInt64 m_PathID = 7190961916729645371
 1 string m_Name = "Deck_SuperBrainz_R2"
 0 int Faction = 1
 0 CardEntryGroup Cards
  0 CardEntry CardEntries
   0 Array Array (1 items)
    0 int size = 1
    [0]
     0 CardEntry data
      0 int Faction = 1
      0 int CardGuid = 684
      1 string Guid = "Buried Treasure"
      0 int NumCopies = 40
      1 string Filter = ""
 0 CardEntryGroup SuperpowerOverrides
  0 CardEntry CardEntries
   0 Array Array (0 items)
    0 int size = 0
```
you can now safely hit x

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/8edd300d-fb0e-4a13-938c-79c7c4879aef)

now you're back here, press [ctrl] + [s] to save and then close this

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/59ca56e5-a10b-4c92-9f92-be71afb1b185)

now back here

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/a7aa9bac-fa08-459a-887c-1f1b1cba2ea2)

file > save

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/e0819699-7fb6-41de-8bca-c6b30ece48eb)

this will overwrite your original recipe_decks file that you opened with uabea

and then throw that back into your game

now we're halfway done

open data_assets_360 with uabea

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/02f337ca-1810-4a64-8dbd-cba42279643b)

press info

press [ctrl] + [f] on your keyboard

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/005c34e9-7d86-41e9-9c8c-0f3d194a75c5)

search for ```DeckRecipesConfig```

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/b83f8da2-ac09-41e4-ade9-b9f8b413b832)

hit ```Edit Data``` again

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/89f5f702-4ed1-437a-805f-dc33fea89336)

change the number values here to very large numbers (but not too large)

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/d2747b9f-3257-4e84-9812-239b6cc64630)

close the data editor

back in asset info press [ctrl] + [s] to save

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/a7c15997-eecd-4f68-96fc-b3b2c5df361c)

and then file > save again to overwrite your original Data_Assets file

![image](https://github.com/10buttonmushrooms/PVZH-Modding-Wiki/assets/173281101/245d2d1b-fd4c-473e-9d01-e6b9d29353ed)

now drag both deck_recipes and data_assets back to where you found them, and launch the game!

now if you look in your collection

under decks

you can unlock your deck for 10 gems

now some final notes:

* You can add more than 40 of a card to a deck  

  * Adding 2000 of a legendary card and then recycling the extras will let you craft every card in the game

* Dont add zombie cards to a plant deck and dont add plant cards to a zombie deck, the game will be very buggy

* If you followed this method, you can take these modded decks into multiplayer!


* If you take cards from classes that the hero cannot use, the deck will not work in multiplayer! (e.g. using beastly cards on super brainz)

* Do not put superpowers in your decks like normal cards, they will break the deck. also do not put them in the overrides section, that will break the whole recipe_decks file and crash uabea






