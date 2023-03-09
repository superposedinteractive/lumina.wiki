![ent_condition](https://user-images.githubusercontent.com/49401941/224021671-f4740367-c663-4afc-8afb-8cda223048bf.png)  
Is a **logic** entity which passes the trigger signal only when it's condition is true. Use a ent_flagger to change the condition to true.

### Inputs
1. condition `bool` - The condition.
2. target `lumina_entity` - Target of the entity to trigger if the condition is satisfied.
3. else_target `lumina_entity` - Target of the entity to trigger if the condition isn't satisfied.

### Outputs
None.