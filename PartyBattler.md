This page covers every new function added to partybattler.lua.

# Getters

* ``getBoltCount()``: Loops through the battler's equips, adding the values of the item's ``bolt_count``. If that value is nil, it's set to 1 for weapons, and left alone for armors.
* ``getBoltSpeed()``: Loops through the battler's equips, adding the values of the item's ``bolt_speed``. If that value is nil, it's set to AttackBox.BOLTSPEED, or 8, for weapons, and left alone for armors.
* ``getBoltOffset()``: Loops through the battler's equips, adding the values of the item's ``bolt_offset``. If that value is nil, it's set to 0.