# QuestML Language Reference

QuestML is the language which is used to create StoryQuest stories. The author has to provide the story's text in QuestML format. QuestML is based on Markdown, which is a lightweight format for adding markup to plain text. QuestML adds some simple commands in a common format to Markdown to enable authors to interact with StoryQuest's internal services.

## Links

Links provide a way to link from one station to another station. They represent one of the basic building blocks for branching text. To add a link to the text, add the following statement:

`{link(targetStationId, flagName, isVisible, isEnabled):choiceText}`

with the following parameters:

* `targetStationId`: the id of the station node to be linked to.
* `flagName` (optional): if this is set, the model flag named "flagName" is set to true when the player touches the button (in addition to switching to the new station node). 
* `isVisible` (optional): this can be "true", "false" or a flag name. If the value is "true" or a given flag name is evaluated to "true" (either the flag being set or a value with the same name is set to something not empty), the link is shown. Otherwise the link is not shown.
* `isEnabled` (optional): this can be "true", "false" or a flag name. If the value is "true" or a given flag name is evaluated to "true" (either the flag being set or a value with the same name is set to something not empty), the link is active. Otherwise the link is visible but disabled.

### Examples

`{link(002, someKey, <sichtbar>, <enabled>):Go to 002}
{link(003):Go to 003}
{ilink(002, someKey, true, true):consectetuer}
`

Images
{image(center):image-square.jpg}

{box(left):
### Donec pede justo, fringilla vel, aliquet nec, vulputate eget, arcu.
In enim justo, rhoncus ut, imperdiet a, venenatis vitae, justo. Nullam dictum felis eu pede mollis pretium. Integer tincidunt. Cras dapibus. Vivamus elementum semper nisi.
}
{someKey}

{set(42):someKey} {set:someOtherKey}

{when(<"true" or flag>):someKey ist true}





Whishlist
Choices optional nur einmal benutzbar.
"Stille" choices, Content wird einfach angefügt (fließend, auf gleicher Seite), ggf mit Bedingung -> kontinuierlicher Text wie bei einem Conditional Include
Listen mit leeren Elementen
Listen mit nested Lists