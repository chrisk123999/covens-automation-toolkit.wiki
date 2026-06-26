An `event` is part of the CAT framework that determines when a macro will run. Events have `passes` that further define when a macro will be called. Events are categorized by things that happen in foundry, such as moving a token or rolling an item. All CAT events have different passes and scope data.

## Aura

*Passes:* Auras have one pass, other macro configuration data lets the API determine when to call the macro. <br>
*Trigger Data:* Standard data is included. Note: `targetToken` is the token document providing the aura, `token` is the token document receiving the aura. <br>
*Return Data:* An Aura `update` macro is expected to return Effect Data or `undefined`. Effect Data will be used to create an effect on the target token. Your macro can include its own logic to determine if the aura should not apply an effect by returning `undefined` instead. <br>
*Macro Configuration:* Data must include `distance` (hardcoded Number) or `configDistance` (configuration key) <br>
*Example:* **Aura of Protection** <br>

## Called

*Passes:* Called macros (callee) are only ever executed by other macros (caller). These are basically custom events for specific automations. The pass determines how broad the caller macro will check for the callee macro. `actorCalled` will look for macros from the actor, `sceneCalled` will look for macros from all actors on the scene, etc. <br>
*Trigger Data:* Standard data is included. Arbitrary additional data may be provided by the caller macro. <br>
*Return Data:* Caller macro may expect returned data. <br>
*Macro Configuration:* Data must include `passIdentifier` for the pseudo-event that will be called. <br>
*Example:* **Sneak Attack** with **Cunning Strike** <br>

## Check

*Passes:* Check is called when a skill check is made. `actor`, `scene`, `nearby` etc. is how broad a macro will look for actors to apply to.
- `Situational` is called before a roll is made. 
- `Context` is called before the roll is made and after `situational`. 
- `Bonus` is called after the roll is made but before the result.
- `Post` is called after result is determined. <br>

*Trigger Data:* Standard data is included. All passes include raw hook data such as `config, dialog, message, options, checkId`. `Bonus` and `Post` also contain the roll. <br>
*Return Data:* `Context` expects specifically formatted return data to generate a dialog for contextual advantage/disadvantage when it cannot be determined programmatically. All other passes do not take return data. <br>
*Macro Configuration:* No specific requirements. <br>
*Example:* `sceneBonus` - **Emboldening Bond**. `actorContext` - **Keen Senses**