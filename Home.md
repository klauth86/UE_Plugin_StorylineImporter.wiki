# Welcome to Storyline Importer plugin wiki

Here you can find all basic information about plugin functionality and go through all steps to configure and use it in your own project:

1. Import **Storyline Editor** data to **Unreal Engine** Data Tables
2. Mappings between **Storyline Editor** data and **Unreal Engine** Data Tables
3. Customization
4. Abstraction
5. Example project

Feel free to contact us:
* Support via Discord - https://discord.gg/TjxHxkwzRb
* Donate to project - paypal.me/ArturKhairullin

## 1. Import **Storyline Editor** data to **Unreal Engine** Data Tables

* **Storyline Editor** data comes as XML file

* Install plugin to your project and restart **Unreal Engine** editor

* Click _Window => Import Storyline_
![Import01](https://github.com/klauth86/UE_Plugin_StorylineImporter/assets/19683396/f19c0c6a-c0d8-4eb1-8ff9-75d4e3c89614)

* Choose XML data that was created with **Storyline Editor**
![Import02](https://github.com/klauth86/UE_Plugin_StorylineImporter/assets/19683396/b2a85e9c-69af-4f96-a184-3183cf53a6e5)

* Under Content browser root will be created folder _Storyline_* 
![Import03](https://github.com/klauth86/UE_Plugin_StorylineImporter/assets/19683396/969611b8-aaf8-4573-9b6e-6fe290a3339a)

* Basic import is complete! All dialogs, quests, character and item data is stored in Unreal Engine Data Tables
![Import04](https://github.com/klauth86/UE_Plugin_StorylineImporter/assets/19683396/c72cea57-0cdd-4c41-855b-f72eef693c23)

## 2. Mappings between **Storyline Editor** data and **Unreal Engine** Data Tables

Here are mappings from **Storyline Editor** tabs to **Unreal Engine** Data Tables:

* Characters => _DT_CharacterM_
* Items => _DT_ItemM_
* Quests => _DT_QuestM_
* Dialogs => _DT_DialogM_
* Replicas => _DT_ReplicaM_
* Nodes (from Quests, Dialogs, Replcias) => _DT_NodeM_
* GameEvents (from all Nodes) => _DT_GameEventM_
* _DT_GameEventMImpl_ accumulates unique types of Game Events used
* Predicates (from all Nodes) => _DT_PredicateM_
* _DT_PredicateMImpl_ accumulates unique types of Predicates used
* _DT_RichTextM_ accumulates different decorations in **Storyline Editor** Rich Text Boxes

## 3. Customization

Some of Data Tables above contain basic data and some are used to allow customization. Here are base points for customization:

* _DT_CharacterM_ has `ActorClass` field to link abstract character from **Storyline Editor** with Actor class that is used in Unreal Engine for that character
* _DT_ItemM_ has `ActorClass` field to link abstract item from **Storyline Editor** with Actor class that is used in Unreal Engine for that item
* _DT_GameEventMImpl_ has `GameEventClass` field to link abstract Game Event type from **Storyline Editor** with GE_Base subclass that executes logic for that Game Event type in Unreal Engine
* _DT_PredicateMImpl_ has `PredicateClass` field to link abstract Predicate type from **Storyline Editor** with P_Base subclass that executes logic for that Predicate type in Unreal Engine
* _DT_RichTextM_ can be used to apply decorations in Unreal Engine Rich Text Boxes according to decorations in **Storyline Editor** Rich Text Boxes

## 4. Abstraction

All logic is built around three main parts, they allow to build customizable Dialog System and Quest System. These three parts are:

* `IStorylineSource` is interface for getting Data Tables (i.e. connecting to source)
* `IStorylineContext` is interface for getting/setting current context and progress along storyline - it should provide data for Predicates check, apply changes from Game Events, store historical data for Dialogs, Quests, etc...
* `UStorylineServiceBFL` is Bluepring Function Library for main operations with imported data

## 5. Example Project

Example project is based on very simple **Storyline Editor** data. It was created with several steps

* Import very simple **Storyline Editor** data
* Create Actor class implementing `IStorylineSource` interface, set up Data Tables
* Create Actor class implementing `IStorylineContext` interface
* Create GameMode subclass that will hold both and will be used as routing point
* Create linked Actor classes for all Data Tables and their rows where needed (see Customization block above)
* Create GE_Base subclasses for all rows of _DT_GameEventMImpl_ (see Customization block above)
* Create P_Base subclasses for all rows of _DT_PredicateMImpl_ (see Customization block above)
* Create DemoWidget that consists of all parts - Quest area, Dialog area, Actions area, Inventory area
* Selecting actions you can go through one simple Quest and help to CharacterA...
