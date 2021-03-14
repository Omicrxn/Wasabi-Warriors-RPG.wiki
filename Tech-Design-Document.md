**Wasabi Warriors**<br>
**Bat Cat Studios**<br>
**03/07/2021**<br>
**TDD v0.1**<br>

# Index

* [Introduction](#Introduction)
* [Technical Goals](#Technical-Goals)
* [Technical Risks and Alternatives](#Technical-Risks-and-Alternatives)
* [External Tools to Develop](#External-Tools-to-Develop)
* [Assets](#Assets)
    * [General Asset Specifications](#General-Asset-Specifications)
        * [Sprites](#Sprites)
        * [Videos](#Videos)
    * [Characters](#Characters)
    * [Non-Player Characters (NPC) & Enemies](#Non-Player-Characters-NPC--Enemies)
    * [Items](#Items)
    * [Skills](#Skills)
    * [Icons](#Icons)
    * [Scenes & Maps](#Scenes--Maps)
* [Code Style Guidelines](#Code-Style-Guidelines)
    * [Just-a-glance Guideline](#Just-a-Glance-Guideline)
    * [1. Naming Conventions](#1-Naming-Conventions)
    * [2. Variables](#2-Variables)
    * [3. Loops](#3-Loops)
    * [4. Conditionals](#4-Conditionals)
    * [5. Classes and structs](#5-Classes-and-structs)
    * [XML](#XML)
* [UML (Code Organization Overview)](#UML-Code-Organization-Overview)
* [Branch Workflow](#Branch-Workflow)
* [Code Reviews](#Code-Reviews)
* [Performance Budgets](#Performance-Budgets)
* [Hardware and Software Requirements](#Hardware-and-Software-Requirements)
* [Data Organization](#Data-Organization)
    * [Data Layout](#Data-Layout)
    * [Data Sharing](#Data-Sharing)
        * [Build Delivery Method](#Build-Delivery-Method)
* [Version List](#Version-List)
    * [Concept Discovery](#Concept-Discovery)
    * [Vertical Slice](#Vertical-Slice)
    * [Alpha](#Alpha)
    * [Gold](#Gold)
* [External libraries](#External-Libraries)

# Introduction

This is the Tech Design Document for Wasabi Warriors, a role-playing videogame developed by Bat Cat Studios in which you'll have to deal with different hazards in the urban Japanese city of Osaka, facing different enemies that hide there in order to solve a threatening mystery.

This document will allow us to easily face the project. It is written in the pre-production phase of the project and its purpose is to state all the technology related items, such as conventions, technical requirements and resources, that should be considered in the project in hand. It goes over all the software used, the coding guidelines, the milestones timeline and technical goals and risks of the game, among other technical aspects. The length of this document may vary. The TDD will be continuously updated throughout the development process.

It is important to create a TDD at the beginning of the development process so that if, in the future, a complication arises the team knows what steps to follow to solve it. Also, when new members join the team, they have a guide of how the project is being developed. Having this set of “rules” for the project also helps all team members to work in a same direction instead of everyone following its own guidelines and conventions.

The game is developed unique and exclusively for PC. The project will be developed using C++ and SDL.

# Technical Goals

An idea on what are the goals of the game. If there are any innovative technical aspect that has never been done before or if there is an experimental mechanic, they will be explained at this section.

- Top down 2D orthogonal view: The game city will be built based on tiles, with some animated and interactive parts of the map.
- Randomly generated battles: While the character walks and explores the city, they may have to face some imminent enemies and threats. Although there will be some already predefined battles to build the storyline, there will also take place other extra fights to gain resources and prepare yourself to fight the actual bosses. They will appear randomly but with some conditioning factors such as distance traveled or time passed. To make sure that it is not a nuisance or entanglement to continue the with game.
- Party members management: There will take place 4 different party members, each one with their own character, abilities and appearance. The player will be allowed to change them at any moment during the gameplay, due to the fact that some actions will only be allowed with an specific party member. The battle will also be based on the party members, attacking and defending themselves, each turn a different one.

# Technical Risks and Alternatives

The technical risks of a game are all the difficulties and complications that the team may encounter while developing it. Most of this risks should be followed by a solution or alternative. This gives a feeling of control to the team, especially if one of the stated risks with solution arises.

- Rendering: In order to optimize to the maximum the graphical part of the game. We will have to take into account the rendering for the different elements on screen, such as the map itself, NPCs, decoration particles, etc. Possible solutions we are thinking about is to render at each moment what is near the player.
- Party members management: Although it's a nice feature, we may encounter some problem to manage the different enemies simultaneously, and being able to change them at any moment, having the information of the specific party member at any time. It's also important to be able to access them at any place in the code because they will not only be used when walking and interacting in the map, but also during the battles. At the moment, we are going to manage them as separated entities, all of them with a common parent, having their own information separately, but with the common variables and stats saved in an XML file.

# External Tools to Develop

- Coding: Visual Studio 2019.
- Art and design: Tiled, Adobe Photoshop 2020, Paint.
- Task management: HacknPlan.
- Project sharing and management: GitHub Desktop.

# Assets
## General asset specifications
### Sprites
- Format: .png
- Size: 32x32 (there can be exceptions which will be specified on the complete asset list below)
### Videos
- Format: .mp4
- Resolution: 1280×720
- Codec: H.265/HVEC
## Characters

| Sprite | Name | Size | Format |
| :---: | :---: | :---: | :---: |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Characters/male_casual_walking.gif) | kenzo | 32x32 | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Characters/female_elder_walking.gif) | erika | 32x32 | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Characters/male_traditional_walking.gif) | kimono_man | 32x32 | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Characters/female_officer_worker_walking.gif) | office_worker | 32x32 | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Characters/female_baker_walking.gif) | baker | 32x32  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Characters/dog_walking.gif) | dog | 32x32  | .png |

### Non-player Characters (NPC) & enemies
| Sprite | Name | Size | Format |
| :---: | :---: | :---: | :---: |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Characters/male_punk_walking.gif) | punk | 32x32  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Characters/female_trending_walking.gif) | transuent | 32x32  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Characters/male_traffic_cop_walking.gif) | cop | 32x32  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Characters/male_business_man_walking.gif) | business_man | 32x32  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Characters/old_businessman_walking.gif) | villain | 32x32  | .png |

### Items
| Sprite | Name | Size | Format |
| :---: | :---: | :---: | :---: |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Items/apple.png) | green apple | 16x16  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Items/gold.png) | gold nugget | 16x16  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Items/big_vial.png) | big_vial | 16x16  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Items/small_vial.png) | small_vial | 16x16  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Items/headband.png) | headband | 16x16  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Items/key.png) | key | 16x16  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Items/revive.png) | revive | 16x16  | .png |
### Skills
| Sprite | Name | Size | Format |
| :---: | :---: | :---: | :---: |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Items/banana.png) | banana | 16x16  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Items/leaf.png) | razor leaf | 16x16  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Items/mushroom.png) | toxic mushroom | 16x16  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Items/bread.png) | bread shield | 16x16  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Items/orange.png) | orange armor| 16x16  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Items/milk.png) | protective milk | 16x16  | .png |
### Icons
| Sprite | Name | Size | Format |
| :---: | :---: | :---: | :---: |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Items/attack.png) | offensive skill | 16x16  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Items/defense.png) |defensive skill| 16x16  | .png |

### Scenes & maps
*All the map images are a preview example from the assets, the final maps will have changes
| Preview | Scene | Size | Format |
| :---: | :---: | :---: | :---: |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Layouts/MAINMENU.png) | Menu | 1280x720px  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Scenarios/logo_scene.png) | LogoScreen | 1280x720px  | .png |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Scenarios/dontombori.png) | Dontonbori| 60x70 tiles  | .xml |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Scenarios/building_1.png) | BossRoom | 11x12 tiles | .xml |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Scenarios/building_2.png) | Office| 15x18 tiles | .xml |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Scenarios/example_restaurant.png) | Bakery | 18x11 tiles | .xml |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Scenarios/example_restaurant_2.gif) | Restaurant | 18x11 tiles | .xml |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Scenarios/suburbs.png) | Suburbs | 24x22 tiles | .xml |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Scenarios/kanagawa.gif) | Kanagawa | 24x18 tiles | .xml |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Scenarios/graveyard.gif) | Graveyard | 20x16 tiles | .xml |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Scenarios/graveyard_dungeon.png) | GraveyardDungeon | 60x70 tiles | .xml |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Scenarios/osaka.gif) | Osaka | 34x18 tiles | .xml |
| ![](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Scenarios/city.png) | StandardCity| 24x22 tiles | .xml |

# Code Style Guidelines

## Just-a-Glance Guideline

This table lists some main coding conventions rules the team will follow when developing the project.<br>
More specific questions and extended explanations will be written below.

Code element | Convention | Example
--- | :---: | ---
Macros | ALL_CAPS | `#define MIN(a,b) (((a)<(b))?(a):(b))`
Defines | ALL_CAPS | `#define PLATFORM_DESKTOP`
Constants | lowerCase | `const int maxValue = 8`
Struct | TitleCase | `struct Texture2D`
Struct members |lowerCase | `texture.id`
Enum | TitleCase | `TextureFormat`
Enum members | ALL_CAPS | `UNCOMPRESSED_R8G8B8`
Functions | TitleCase or prefixTitleCase | `InitWindow()`
Variables | lowerCase | `screenWidth`
Local variables | lowerCase | `playerPosition`
Global variables | lowerCase | `fullscreen`
Operators | value1*value2 | `int product = value*6;`
Operators | value1/value2 | `int division = value/4;`
Operators | value1 + value2 | `int sum = value + 10;`
Operators | value1 - value2 | `int res = value - 5;`
Pointers | MyType* pointer | `Texture2D* array;`
float values | always x.xf | `float value = 10.0f`
Ternary Operator | (condition)? result1 : result2 | `printf("Value is 0: %s", (value == 0)? "yes" : "no");`

When dealing with braces or curly brackets, open-close them in aligned mode:
```c
void SomeFunction()
{
   // TODO: Do something here!
}
```
When proposing new functions, please try to use a clear naming for function-name and functions-parameters, in case of doubt, open an issue for discussion.

## 1. Naming Conventions

- All names should be written in English.
- Use Get/Set to get or set variables, do not use synonyms.
- Names must never have dual meaning, to ensure all concepts are represented uniquely.
- Indentation:
```

if (isOpen)
	Close();
```
```
for (int i = 0; i < points; ++i)
{
	// Do things
}
```


**Variables**: must be in camel case, starting with lower case.

- Single name: 
```
speed
```
- Compound name:
```
cameraShake
```
- Temporal variables (only used in a few lines of code) should have short names, whilst long-term variables (used multiple times along the code) can have long names.
- Temporal variable:
```
m
```
- Long-term variable:
```
cameraShake
```
- Generic variables: should have the same name as their type.
```
void SetState(PlayerState* playerState)
```

**Enums**: Must be all uppercase using underscore to separate words and in singular.
```
PLAYER_STATE_MACHINE
```
- Enums items: must start with the name of the enum, followed by the name of the item. The name of the item must be in uppercase.
```
STATE_IDLE
```
```
STATE_TURN_RIGHT
```
- If the name of the enum is long and composed, the elements can start with a shortening of the enum, followed by the name of the item. The name of the item must be in uppercase.
```
PSM_IDLE
```
```
PSM_TURN_RIGHT
```

- When creating a variable of the type enum, call it as the enum.
```
PLAYER_STATE playerState;
```

- When referring to an enum item, simply write its name.
```
playerState = PLAYER_STATE_IDLE`
```

**Constants**: Must be all uppercase using underscore to separate words.
- Also applies to define variables

```
MOVEMENT_SPEED
```

**Functions and methods**: 
- Must be a short explanation of what the function or method does and must be written in mixed cade starting with uppercase
```
LoadMap()
```
- Keep in mind the object the function or method is referred to is implicit and should be avoided in the function or method.
```
player.GetState();
```

- Names representing a collection of numbers must be in plural
```
int values[];
```

- Bool variables should use the is prefix
```
bool isSet, isVisible, isOpen;
```

File content must be kept within 160 columns. If you need more columns split the code onto 2 or more lines. Keep in easy to read.
- You can break:
  - After a comma
  - After an operator
Align the new line with the beginning of the expression on the previous line.

```
for (int table = 0; table < nTables;
     table += tableStep) {
```
```
if ((c1.type == COLLIDER_ARROW && c2.type == COLLIDER_IMP) ||
    (c1.type == COLLIDER_ARROW && c2.type == COLLIDER_IMP))
```



**Includes**:
- Should be grouped by their hierarchical position in the system with low levels files first. Leave an empty line between groups of include statements.
```
#include <iostream>

#include "SDL\include\SDL_rect.h"

#include “map.h”
#include “player.h”
```


**Iterator variables**:
- If the variable is a number, use i, (and j, k for nested loops):

```
for (int i = 0; i < points; ++i)
```
```
for (int j = 0; j < points; ++j)
```


- Else, use the standard naming convention:
```
for (pugi::node animationsNode = node.child(“animation”); animationsNode;
     animationsNode.next_sibling(“animation”))
```
**Number variables**:
- If iterators, increase/decrease them using ++variable/--variable.
```
++i
```

- Else, increase/decrease them using variable++/variable--.
```  
speed++
```

**Whitespace**:
- Use space to improve readability. Add space between operators and operands, commas, and semicolons, and colons. Add space on the outside of parentheses and brackets .
```
a = (b + c) * d
```
```
while (true)
```
```
doSomething(a, b, c, d)
```
```
for (i = 0; i < 10; i++)
```

- Same applies to functions/methods and initialization of variables
```
App->render->DrawQuad({ 1000, 10, 3, 13 }, 255, 255, 255, 255);
```
```
SDL_Rect rect{ 1, 1, 1, 1 }
```
```
GetProperty("Draw", false)
```

**Parentheses**:
- In compound arithmetic expressions add parentheses, even if they don’t change order of operations.
```
a = (b * c) + (d / e) - (f % g)
```
- In Boolean expressions you should add parentheses around sub-expressions.
```
if ((x + (2 * y) > z) || (p < q))
```

**Between Lines**:
- Add one blank line between each logical block of code.
```
Matrix4x4 matrix = new Matrix4x4();

double cosAngle = Math.cos(angle);
double sinAngle = Math.sin(angle);

matrix.setElement(1, 1, cosAngle);
matrix.setElement(1, 2, sinAngle);
matrix.setElement(2, 1, -sinAngle);
matrix.setElement(2, 2, cosAngle);

multiply(matrix);
```

**Comments**:

- Put a descriptive comment before a logical block of code. Use // comments rather than	/* ... */ comments.
```
// do X
...
```

- In variables comments use // in the same line.
```
int player //Player x coordinate
```

## 2. Variables

- Never use magic numbers!
```
speed = MAX_SPEED
```
```
speed = maxSpeed
```
- If there is more than one variable of the same type, declarate them in the same line.
```
int i, j, k, l
```

- After its declaration, always initialize them.
	- Pointers must be initialized with default nullptr (over NULL).
```
char* name = nullptr
```
- Floating numbers must be initialized with default 0.0f.
```
float speed = 0.0f
```
- Integer and unsigned integer numbers must be initialized with default 0.
```
int childs = 0
```

- Booleans must be initialized with true or false.

```
bool isChild= true
```

- Minimize the use of global variables.

**Pointers and references**:
- should have their reference symbol next to the type rather than to the name.
```
char* name = nullptr`
```
**Classes**:
- It is preferred to use private (or protected) variables and access functions instead of public variables, which violate the encapsulation concept (hiding information).

**Structs**:
- It is preferred to use global variables.

## 3. Loops

- do-while loops can be avoided.
- Only use break and continue if they give higher readability.

**Infinite loops**: 
- Use the while(true) form

```
while (true)
```

## 4. Conditionals

- If: when using ifs avoid the use of operators whenever possible.
```
if (isOpen) {}
```
```
if (!isOpen) {}
```

- The conditional should be put on a separate line.
```
if (isOpen)
	Close()
```

- When working with booleans, put their true form in the if-part and leave the negative one for the else-part.
```
if (isOpen)
	Close()
else
	Open()
```

- If there is only one sentence after the if-else statement, don’t use brackets.
```
if (isOpen)
	Close()
else
	Open()
```
```
if (isHit)
{
	speed--;
	ApplySpeed();
}

if (isHit) {}
else if (!isHit) {}
```

## 5. Classes and structs
Use a struct when the class is essentially a data structure.

- Class elements must be written in this order
```
Class SomeClass
{
public:
	constructors and destructors

	public functions and methods

private:
	private functions and methods

public:
	public variables

private: 
        private variables
};
```

## XML

- Booleans: must be 0 or 1.

<fullscreen value=“0”/>
<fullscreen value=“false”/>

- XML data structure

Animations:
```
<animations>
	<idle speed=“10” loop=“1”>
		<frame x=“1” y=“454” w=“48” h=“48”/>
		<frame x=“50” y=“454” w=“48” h=“48”/>
	</idle>
</animations>
```

Map types:
```
<map type="0">
	<rooms>
		<room type="0" y="0" x="0">
			<doors>
				<door direction="0"/>
				<door direction="1"/>
				<door direction="2"/>
			</doors>
		</room>

		<room type="1" y="0" x="0">
			<doors>
				<door direction="0"/>
			</doors>
		</room>

		<room type="0" y="0" x="0">
			<doors>
				<door direction="0"/>
				<door direction="1"/>
				<door direction="2"/>
				<door direction="3"/>
			</doors>
		</room>
	</rooms>
</map>

```

# UML (Code Organization Overview)

The following UML provides an overview of the structure of the code. However, the UML, such as the rest of this document, is expected to evolve. Later in the development.<br><br>
![UML](https://user-images.githubusercontent.com/46872250/111029666-29bb3a80-83fe-11eb-955d-103326db4570.png)
<I>Simple UML for the Game</I>

# Branch Workflow

As we are a small team with few members, we are going to work all in the same branch ('main'), this way we avoid unnecessary and overwhelming structures because in the end the conflicts we will have will be minimal.

# Code Reviews
The main goal of code reviews is that the quality of the code is improving over time. When reviewing a code, while it assures that everything is correct, it also helps to understand the code better. In this section, the conventions (or programs) that the team uses to review code are described.

As we are a small team, we do not plan to use any external tool to make code reviews, because we will comment on any problem or issue directly among each other. Although that, in case we don't have time to meet each other to comment on anything, we will use **Review Assistant**, a code review tool for Visual Studio. This code review tool allows you to create review requests and respond to them without leaving Visual Studio.

# Performance Budgets
As with money, a game also has performance limitations. These can go from hardware limitation to software. This performance budget is not perfect, since it can change as the game progresses. Its purpose is to give the developers a general idea of how the game may look/be like at the end of the production. It also helps to get a realistic expectation of the final result.

- Game resolution: 1280x720px@60fps, support for windowed mode and fullscreen<br>
- Maximum memory usage must be under 256 MB (RAM)<br>
- Game SAVE/LOAD state to/from external file<br>
- Keyboard/Gamepad inputs supported<br>
- VSync enabled<br>
- Game installer with custom game icon, executable properties (metadata)<br>
- The game must free all the memory when performing the game loop. **NO MEMORY LEAKS!**<br>

The game is expected to work in any computer with the minimum requirements defined down below. There is no needed external software to run the game, just the operative system.

# Hardware and Software Requirements

**UPC CITM Computers**<br>

| Hardware | Recommended requirements | Minimum requirements |
|:--|:--|:--|
| CPU | Intel Core i7-2720QM @ 2.2GHz ( 8 CPUs) | Intel Core i3 |
| GPU | nVidia 4200M | Integred |
| Free RAM | 100 MB | 100 MB |
| Free disk space | 200 MB | 200 MB |
| SO | Windows 10 | Windows 10 |

# Data Organization

## Data Layout

Here you can find the folder layout that we will be using on our project. However, minimal changes could be made.

![Folder Layout](https://github.com/Omicrxn/Wasabi-Warriors-RPG/blob/master/docs/Wiki/Folder%20Structure.png)

## Data Sharing

The data will be shared using mainly GitHub for everything project-related and Google drive for team internal management.

### Build delivery method.

We will use Circle CI as our Continuous Integration and Continuous Delivery platform. All our buiilds will appear on the release section on github as well as on our GitHub Pages.

# Version List

### Concept Discovery

>**DOCUMENTATION**<br>
>Welcome page<br>
>GDD (Game Design Document)<br>
>TDD (Tech Design Document)<br>
>Production Plan<br>
>GUI Design Document<br>
>Art Bible<br>
>Audio Bible<br>
>QA Workflow<br>
>Pitch<br>

### Vertical Slice

>**GENERAL**<br>
>Game resolution: 1280x720px@60fps, support for windowed mode and fullscreen<br>
>Maximum memory usage must be under 256 MB (RAM)<br>
>GOD mode (F10): no-damage, fly-around mode, show bounds, visual debug info…<br>
>Turn-based battle system (`Research: RPG Turn-based Combat`)<br><br>
>**SCREEN: LOGO**<br>
>Team logo: custom art, avoid plain text<br>
>AUDIO: Sound FX characteristic for the logo<br><br>
>**SCREEN: TITLE**<br>
>Game title, custom art, avoid plain text<br>
>Game SAVE/LOAD state to/from external file<br>
>AUDIO: Sound FX characteristic for the title appearing<br>
>AUDIO: Music track specific for the screen<br>
>UI: Main game menu (custom font): START - CONTINUE - OPTIONS - EXIT<br>
>UI: AUDIO: Buttons/controls fx feedback sounds<br><br>
>**SCREEN: GAMEPLAY**<br>
>Implement a TOWN map with at least 3 locations to visit (i.e. House, Tavern, Graveyard...)<br>
>Implement at least **2 Playable Characters**, available as the base Team Party<br>
>Implement at least **3 NPC Characters** (town people, wizard, tavern…)<br>
>Implement at least **4 Dialogs** with branching with NPC characters (`Research: Dialog System`)<br>
>INPUTS: Keyboard/Gamepad inputs supported<br>
>UI: PAUSE menu available on pause<br>
>AUDIO: Music track specific for the screen<br>
>AUDIO: Music effects fade-in/fade-out, lower volume on PAUSE<br><br>
>**SCREEN: BATTLE**<br>
>Implement at least **3 Types of Enemies** (or Boss) with different stats (`Research: RPG Enemies AI`)<br>
>Implement turn-based combat system, players and enemies should alternate attacks (`Research: RPG Turn-based Combat`)<br>
>UI: Implement a minimal menu to choose next player actions. (`Research: RPG UI Menus`)<br>

### Alpha

>**GENERAL**<br>
>Screens and battle transitions (`Research: Camera Battle Transitions`)<br>
>UI: All controls must support multiple states: NORMAL, HOVER/SELECTED, PRESSED, DISABLED<br><br>
>**BUILD**<br>
>GitHub Actions automated builds (`Research: Automated builds CI + CD`)<br>
>Assets/Resources loaded from one or multiple ZIP files (`Research: Assets ZIP Management`)<br><br>
>**SCREEN: LOGO**<br>
>ANIM: Animated logo in/out (`Research: Easing for UI Animations`)<br><br>
>**SCREEN: TITLE**<br>
>ANIM: Title animation with easings (`Research: Easing for UI Animations`)<br><br>
>**SCREEN: OPTIONS**<br>
>UI: Basic game config options implemented with custom font<br>
>UI: OPTION: GRAPHICS: Full Screen mode selection<br>
>UI: OPTION: GRAPHICS: VSync enabled<br>
>UI: OPTION: AUDIO: Music volume slider<br>
>UI: OPTION: AUDIO: Fx sounds volume slider<br>
>AUDIO: Sound feedback for buttons and sliders<br>
>AUDIO: Music track specific for the screen<br><br>
>**SCREEN: GAMEPLAY**<br>
>Implement a DUNGEON map with at least 3 map-puzzles to solve (i.e. Activate level, Move rock, Push button…)<br>
>Implement at least **6 Types of Items** to collect (i.e. Keys, Fruits, Mana, Magic Orb...)<br>
>Implement at least **3 Quests** (i.e. speak with some NPC, kill some enemy, find some Item) (`Research: Quests and Missions`)<br>
>AUDIO: Minimum of 10 fx game sounds implemented<br><br>
>**SCREEN: STATS MENU**<br>
>UI: Implement a minimal menu system: **Characters Stats**, **Inventory Items** (`Research: RPG UI Menus, RPG Progression`)<br><br>
>**SCREEN: BATTLE**<br>
>AUDIO: Sound feedback for menus controls<br>
>AUDIO: Minimum of 10 fx player/enemies sounds implemented<br>
>AUDIO: Music track specific for the screen<br><br>
>**SCREEN: BATTLE**<br>
>Custom background with victory/lose messages (custom font)<br>
>AUDIO: Music track specific for the screen<br>

### Gold

>**GENERAL**<br>
>UI: All controls and menus must be animated (`Research: Easing and Splines for UI Animations`)<br>
>Game Webpage: Use GitHub Pages with some customization for the game<br>
>Game trailer: A short trailer (under 2 minutes) to sell the game and show its key features. Trailer must include actual gameplay.<br><br>
>**BUILD**<br>
>Game installer with custom game icon, executable properties (metadata) (`Research: Installer Creation`)<br><br>
>**SCREEN: TITLE**<br>
>UI: ANIM: Animated menu, responsive, visual feedback… (`Research: Easing and Splines for UI Animations`)<br><br>
>**SCREEN: OPTIONS**<br>
>UI: OPTION: CONTROLS: Gamepad configuration<br>
>ANIM: Animated options menu, responsive, visual feedback...<br><br>
>**SCREEN: GAMEPLAY**<br>
>UI: PAUSE menu animated with feedback (custom font)<br>
>AUDIO: PAUSE menu in/out animation with audio feedback<br>
>UI: ANIM: Interface elements should be animated with visual feedback<br>
>UI: AUDIO: Sound feedback for the interface elements (when required)<br><br>
>**SCREEN: STATS MENU**<br>
>UI: Allow basic Items selection and USE (HP/MP items)<br>
>ANIM: Animated stats menu, responsive, visual feedback...<br>
>AUDIO: Sound feedback for buttons and other controls<br><br>
>**SCREEN: BATTLE**<br>
>FX: Implement at least **5 Particle Systems** (`Research: Particle System`)<br>
>ANIM: Animated battle menu, responsive, visual feedback...<br><br>
>**SCREEN: ENDING**<br>
>UI: Minimal menu to CONTINUE or RETURN to TITLE<br>
>ANIM: In/out animations (easings) for ending messages<br>
>AUDIO: Sounds for messages and animations<br>

# External Libraries 

We will be using STL and SDL libraries, and also Optick for profiling. If during the development process we need add any other external library, it will be added here.

<p align="left"><a a href="https://github.com/DevCrumbs/Warcraft-II/wiki/6.-Art-Bible">< Previous</a><span align="right"><a a href=""> </a><span align="right"><a a href="">|</a><span align="right"><a a href=""> </a><span align="right"><a a href="https://github.com/DevCrumbs/Warcraft-II/wiki/8.-QA-Plan">Next ></a></span></p>