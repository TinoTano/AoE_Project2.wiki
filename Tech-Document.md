## **UML**

[UML Page](https://www.gliffy.com/go/publish/11850913)

## **Code Style**

### **Files**

File names with 1 word. Starting with capital letter:

`Entity.cpp`

File names with more than 1 word. Each word starting with capital letter and no space between them:

`EntityManager.cpp` 

Modules, entities and scenes are separed in 2 files (`.cpp` and `.h`).

Classes with their variables and functions declarations are placed inside `.h` files and their definitions inside `.ccp` files:
```c++
//Entity.h:

class Entity
{
public:
	Entity();
	~Entity();
	int GetEntityID() const;

public:
int entityID;
};
```
```c++
//Entity.cpp:

#include "Entity.h"

Entity::Entity()
{

}

Entity::~Entity()
{
}

int Entity::GetEntityID() const
{
	return entityID;
}
```

### **#define Guard**

All header files should have `#define` guards to prevent multiple inclusion.
```c++
#ifndef Entity_H_
#define Entity_H_

...

#endif Entity_H_
````

### **Important naming rule**

The name of variables, classes, types, etc. have to be consice and clear.

```c++
int f = 0; // Bad
int food = 0; // Good
```

### **Variable names**

Variable names can be lowercase with underscores between words or lowercase with capital letter at the start of the new word:

```c++
int unit_food;
int unitFood;
```

### **Function & Class names**

All the words in name start with capital letter and don't have space between them:

```c++
class EntityManager
void AttackEnemy()
```

### **Enumerator & Macro names**

All capital letters with underscore between words:
```c++
//Enumerator:

enum characterState{
IDLE_STATE
}

//Macro:

#define SPRITE_OFFSET
```

### **Inline functions**

If function is short (like 10 lines or less), define it Inline.


## **Target Hardware**

* **Platform:** PC

* **OS:** Windows 7, 8, 10

* **Processor:** i3 or high CPU

* **Memory:** 2 GB RAM

* **Graphics:** OpenGL

* **Hard Drive:** 2 GB HD space

## **Performance Budgets**

### **Tools to test game performance:**

[Brofiler](http://www.brofiler.com/)
Performance timing.

[Dr. Memory](http://www.drmemory.org/)
Solve memory leaks.

### **Budget acceptance:**

**Game start (Modules initialization):** < 5000ms.

*Game runs at a capped 60 fps. 16ms for each frame*

**Map drawing:** <= 8ms.

**Entities drawing and their logic:** <= 3ms.

**Particles drawing and their logic:** <= 1ms.

**Audio:** <= 1ms.

**UI:** <= 3ms.


## **Branching Policy**

* The branches will only be allowed if we are making many tasks at the same time and these are potentially conflicting.
* While QA tests, a branch will be created to perform the corresponging tests.
* Imform before creating and synching the branch to avoid problems.

## **Version List**

### **Version 0.1:**

* Basic map.
* Unit selection.
* Unit moving with pathfinding.
* Unit idle/walk/attack/die animations.

### **Version 0.2:**

* Camera moving with cursor.
* Added enemy unit and bulding.
* Multiple units selection.

### **Version 0.3:**

* Scene HUD (not functional).
* Prototype of a real game map.
* Resources (visual).
* Basic group movement and positioning.

### **Version 0.4:**

* Resources gathering.
* Units creation with resources.
* Camera culling.
* Basic combat between fiendly units and enemies.
* Group movement and positioning improvement.

### **Version 0.5 (Prototype):**

* Player base and enemy base with basic buildings/units to recreate real game level.
* Basic enemy IA (resources gathering and units creation).
* Display units/buildings images and stats in HUD.
* Game win/lose condition (Base destroyed).
* Different scenes with transitions (menu -> level -> level ended -> menu).
* Full screen mode.

### **Version 0.6:**

* Different modes implemented (campaing and battle).
* Area selection in campaign.
* Fog of war.

### **Version 0.7:**

* Advanced enemy IA.
* Heroes implemented.
* Area conquist.

### **Version 0.8:**

* Sounds.
* Particles.
* Settings.

### **Version 0.9 (Alpha):**

* Full working game HUD.
* Save/Load.

### **Version 1.0 (GOLD):**

* Game completed.
* Bugs fixed.

## **Build Delivery Method**
When the version goals are reached and game is tested properly to ensure there are no errors. The new version will be uploaded to the [Release page](https://github.com/TinoTano/AoE_Project2/releases) with the next format: **Game Name: Version number**. 