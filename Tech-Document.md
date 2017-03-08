## **UML**

[UML Page](https://www.gliffy.com/go/share/sv3vi7dn795ad0bps27j)

##**Code Style**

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


##**Target Hardware**

* **Platform:** PC

* **OS:** Windows 7, 8, 10

* **Processor:** i3 or high CPU

* **Memory:** 2 GB RAM

* **Graphics:** OpenGL

* **Hard Drive:** 2 GB HD space

##**Performance Budgets**

##**Branching Policy**

* The branches will only be allowed if we are making many tasks at the same time and these are potentially conflicting.
* While QA tests, a branch will be created to perform the corresponging tests.
* Imform before creating and synching the branch to avoid problems.

##**Version List**

### **Version 0.1:**

### **Version 0.2:**

### **Version 0.3:**

### **Version 0.4:**

### **Version 0.5 (Vertical Slice):**

### **Version 0.6:**

### **Version 0.7:**

### **Version 0.8:**

### **Version 0.9 (Alpha):**

### **Version 1.0 (GOLD):**

## **Build Delivery Method**
When the version goals are reached and game is tested properly to ensure there are no errors. The new version will be uploaded to the [Release page](https://github.com/TinoTano/AoE_Project2/releases) with the next format: **Game Name: Version number**. 