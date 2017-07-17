### Ardom::Ardom();<br>
Initializes the library with no [Serial Debugging](https://github.com/ArnyminerZ/Ardom/wiki/404-Work-in-Progress) and [Status LED](https://github.com/ArnyminerZ/Ardom/wiki/404-Work-in-Progress) neither.

_Sample: Ardom ardom();_
### Ardom::Ardom(int statusLED)
Initializes the library with no [Serial Debugging](https://github.com/ArnyminerZ/Ardom/wiki/404-Work-in-Progress) but with an [Status LED](https://github.com/ArnyminerZ/Ardom/wiki/404-Work-in-Progress).

_Sample: Ardom ardom(13);_
### Ardom::Ardom(Serial serial)
Initializes the library with [Serial Debugging](https://github.com/ArnyminerZ/Ardom/wiki/404-Work-in-Progress) but not with [Status LED](https://github.com/ArnyminerZ/Ardom/wiki/404-Work-in-Progress).

_Sample: Ardom ardom(Serial);_
### Ardom::Ardom(Serial serial, int statusLED)
Initializes the library with [Serial Debugging](https://github.com/ArnyminerZ/Ardom/wiki/404-Work-in-Progress) and [Status LED](https://github.com/ArnyminerZ/Ardom/wiki/404-Work-in-Progress).

_Sample: Ardom ardom(Serial, 13);_