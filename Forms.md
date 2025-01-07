# What is a form
unfinished
### How forms work
There are two parts of survivors that keep track of their forms. There's the SuperSonicComponent which keeps track of attempts to transform into forms. There's also the SonicForms EntityStateMachine which handles the form you're currently in. There is also another GameObject separate from the survivors called the FormHandler. It handles what happens when you transform as well as keeping track of any information shared between survivors, such as the number of times transformed per stage.
### FormDef
                // Name token of the form. This is an internal name and won't be seen by players
                // The actual name that players will see will be assigned in the Language.cs file
                name,

                // The buff that will be applied when transformed. This should be a unique buff used only for this form
                buff,

                // Duration of the form in seconds. If 0 or less, the form will not have a timer
                duration,

                // Whether the form requires having certain items to transform. These items will be defined later
                requiresItems,

                // Whether the items needed for this form can be shared between players
                // This allows players to transform if all items are collected but split up amongst players
                shareItems,

                // Whether all the items needed to transform will be consumed on use
                consumeItems,

                // The number of times a player is allowed to transform into this form per stage. If 0 or less, there is no limit
                maxTransforms,

                // Whether players are invincible while transformed
                invincible,

                // Whether players can fly while transformed
                flight,

                // Whether Sonic will have his Super Sonic animations while in this form
                // This includes "flying" in his idles and movement, as well as other animations made under the assumption that his quills are pointing up
                superAnimations,

                // The entity state that handles the Form itself. Used on the SonicForms state machine
                formState,

                // The entity state for the transforming animation. Used on the Body state machine
                transformState,

                // A dictionary containing the material and mesh swaps for characters who have a unique change in appearance when transforming
                renderDictionary

                // The type of FormHandler used to keep track of this form.
                // Put FormHandler here unless you need to custom make a formhandler, usually for extra specific transforming requirements that aren't covered normally
                handlerComponent,

                // What is allowed to transform into this form? Body names refer to the internal name of the survivor/enemy
                // Be sure to check the names because they often aren't the same as the real name of the character
                AllowedBodyList,

                // The default key bind for transforming into this form
                defaultKeyBind
### SuperSonicComponent
unfinished
### SonicForms EntityStateMachine
unfinished
### FormHandler
unfinished
# Creating a new Super form
unfinished
# Adding Super form support to a survivor
unfinished