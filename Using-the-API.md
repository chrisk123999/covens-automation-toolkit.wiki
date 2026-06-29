CAT is primarily an API module, meaning it's functions are meant to be used by other modules to create automations. There are two main parts to the API, utility functions and running automations. The reason to use the CAT API to run automations is that it takes overlapping spell rules and priority considerations into account automatically, making automations smoother and more compatible than directly using DAE or Midi. This guide will not be about how to write automations or macros, it is only how to use CAT's API specifically. 

There are a few different ways to utilize CAT's API for utility functions and to run automations which vary in complexity. Select your skill level below to learn about Embedded Macros, registering macros from a compendium, and registering macros from a module.

[For Macro Writers](https://github.com/chrisk123999/covens-automation-toolkit/wiki/Using-the-API#embedded-macros) <br>
[For Advanced Macro Writers](https://github.com/chrisk123999/covens-automation-toolkit/wiki/Using-the-API#registered-macros) <br>
[For Module Creators](https://github.com/chrisk123999/covens-automation-toolkit/wiki/Using-the-API#module-registration) <br>

***

# Embedded Macros

Embedded Macros are similar to item macros, in that the macro data is kept in flags on the document itself. Embedded Macros are accessed by opening the [Cat Kit](https://github.com/chrisk123999/covens-automation-toolkit/wiki#the-cat-kit) on any supported document, navigating to the "Embedded Macros" tab, and clicking the `Add Macro` button.

<img width="820" height="620" alt="Embedded Macros" src="https://github.com/user-attachments/assets/0ae629b5-1699-47cb-bbe7-19a082102ea1" />

# Registered Macros

# Module Registration