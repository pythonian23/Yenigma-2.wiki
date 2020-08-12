# classes

## Yenigma
### `__init__(self)`
 - init method for Yenigma
### `set_base(self, number_of_rings, ring_set="abcdefghijklmnopqrstuvwxyz")`
 - sets the base ring set to `ring_set`, alphabet is default
 - saves the number of rings
 - sets up `rotors`
 - creates `reflector`
 - ties rotors and reflectors together in `full_set`
### `rotor_f(self, char, ring)`
 - checks if `char` is a valid character and returns an empty string if it isn't
 - if `char` is valid, returns the swapped character from the selected `ring`
### `rotor_b(self, char, ring)`
 - checks if `char` is a valid character and returns an empty string if it isn't
 - if `char` is valid, returns the swapped character from the selected `ring`
 - reverse of `rotor_f`