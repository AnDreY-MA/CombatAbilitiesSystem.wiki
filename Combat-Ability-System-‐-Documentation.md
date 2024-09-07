# Quick Start

## Game Feature Action
Adding Input Context Mapping

![image](https://github.com/user-attachments/assets/ef4e442f-fab7-4ce1-85eb-421dcb692674)

Adding Ability to neccessary Actor, if this actor does not have a UCombatSystemComponent and UPlayerControlsComponent (if InputAction is set), it is added to these components

![image](https://github.com/user-attachments/assets/26a57b1c-9a76-43db-aa9e-4c54d483e0dd)

Add and initialize AttributeSet

![image](https://github.com/user-attachments/assets/3798b6af-f08e-4fc8-81f9-284344fddd8e)

Load GameFeature in Level Blueprint

![image](https://github.com/user-attachments/assets/08dfbda9-16c9-4690-9513-599be2a226fe)

## CombatSystemComponent
This component is used to store a table of animation data from the FCombatActionData structure, and manages the combo system. It can also automatically add and initialize UAttributeSet, UGameplayAbility.

Properties UCombatSystemComponent:

![image](https://github.com/user-attachments/assets/93113a22-e1cb-4e34-8683-4dd8fbddda84)

## Combo Ability

Create a DataTable from the CombatActionData structure, add a row with the name of the tag with which the Ability will be activated (Ability Tag), in this row in the Animations array add the desired animations.

![image](https://github.com/user-attachments/assets/8e5b8a8d-7fc9-4cb7-ba57-0464a365a712)


Add the created table to the Combat Action Table of the UCombatSystemComponent component.
![image](https://github.com/user-attachments/assets/0913fb41-2474-41f2-bb0f-156b4ac9d61b)

In the animations that you put in the table, add the following notifiers:
* ComboWindowAnimNotifyState - opens and closes a window in between which you can reactivate the ability for the next Ability animation.
* TriggerComboAnimNotify - activates the next animation if Ability was activated in the combo window

![image](https://github.com/user-attachments/assets/94094360-d5af-4eb5-acb3-95a8055cb238)

