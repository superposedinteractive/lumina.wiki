![weapon_pickup](https://user-images.githubusercontent.com/49401941/223201018-a05ed600-df0e-49cc-a80d-9ec43b8998d0.png)  
Is a **logic** entity that spawns a pickup entity of the provided weapon. Once picked up, gives the weapon to the player and calls the base `kill()` method.
### Inputs
1. weapon `string` - internal name of the weapon to spawn. (default: `weapon_pipe`)
2. ammo `int` - ammo count to give on pickup. (default: `0`)
### Outputs
None.