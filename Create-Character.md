### The Create Character Nav Bar
Contains a reference to the total weight of equipment.<br>
The print icon opens print dialog for a basic game reference sheet when clicked

### Initial Stats and Details

#### Name Card
For people wishing to name the character/soldier type.<br>
Clicking the blank area under the `Name` heading on the card will open a text input box.<br>
Pressing `Enter` will close the box and update the characters name.<br>

#### Attribute Values Card
The required attributes are listed on this card and start with a default of ten.<br>
Click the attribute to be updated. A text box will open, enter the new value and press `Enter`.<br>
The application will update changes to action counts, speed, ect as required and display the new value.<br>
Invalid values will be ignored and the application will revert to the previous valid entry.<br>

_Invalid Values_
* values less than three
* values greater than 19

#### Skill Levels Card
Combat skill levels are listed on this card and start with a default of zero.<br>
The behaviour of this card is similar to that of the attribute values card mentioned above.<br>

_Invalid Values_
* values less than zero
* values greater than 20

#### Actions Card
The character's combat actions are displayed here and divided into impulses.<br>
The base speed, max speed and hand to hand damage bonus is also displayed.<br>

#### Uniform Card
The selected uniform type and weight is displayed here.<br>
It starts with the default uniform type of `normal`.<br>
Clicking the uniform type allows for selecting different uniform types.<br>

#### Body Armour Card
The selected helmet/vest body armour and weight is displayed here.<br>
Both start with the default of no body armour.<br>
Armour can be added/updated by clicking the appropriate armour type.<br>
When clicked a list of available armour to select from.<br>
To select click the desired armour, the list will close and the card will update.<br>

### Equipment Card
Contains information on the selected equipment. The total weight for all equipment is displayed in the header.<br>
Individual equipment is displayed one per row. Details shown are name, weight in pounds per item, quantity and total weight.<br>
The equipment row also includes an `X` button to remove the equipment from the list as well as arrow buttons to increment quantity up and down.<br>
There can never be less than quantity one of an item.<br>

#### Add Equipment
The `Add Equipment` button opens a modal containing a list of equipment to select from. Equipment is listed by name and weight.<br>
The list can be filtered using the `Filter List` button. Clicking the button opens a list of tags which can be selected. The `Apply Filter` button applies the filter tags and returns the user to the equipment list.<br>
Equipment which has any of the selected tags will be the only equipment shown in the list.<br>
At this stage the filters remain in effect during the session until manually changed in the filter modal.<br>

#### Add Custom Equipment
The `Add Custom` button opens a modal that has input for equipment name and weight. This can be used to add equipment not on the list.<br>
Enter the name/description and weight and click `submit` to add to the character's equipment list.

_Invalid Values_
* nothing entered in the `name` or `weight` field.
* values of zero or less entered in the `weight` field.
* non-number values entered in the `weight` field.