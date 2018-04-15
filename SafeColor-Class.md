The SafeColor class is a safer form of `ALLEGRO_COLOR`

Because `al_map_rgb` needs to be called after `al_init()` to work, which doesn't always happen, a new `SafeColor` class was necessary.

`SafeColor()` takes in the `r`, `g`, and `b` values for the color

To get the true allegro color from it, call `al_c()` to use it with allegro funcitons