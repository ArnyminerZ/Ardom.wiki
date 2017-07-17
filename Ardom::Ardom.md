### Ardom::Ardom();<br>
Initializes the library with no [Serial Debugging](https://github.com/ArnyminerZ/Ardom/wiki/Serial-Debugging) and [Status LED](https://github.com/ArnyminerZ/Ardom/wiki/Status-LED) neither.

_Sample: Ardom ardom();_
### Ardom::Ardom(int statusLED)
Initializes the library with no [Serial Debugging](https://github.com/ArnyminerZ/Ardom/wiki/Serial-Debugging) but with an [Status LED](https://github.com/ArnyminerZ/Ardom/wiki/Status-LED).

_Sample: Ardom ardom(13);_
### Ardom::Ardom(Serial serial)
Initializes the library with [Serial Debugging](https://github.com/ArnyminerZ/Ardom/wiki/Serial-Debugging) but not with [Status LED](https://github.com/ArnyminerZ/Ardom/wiki/Status-LED).

_Sample: Ardom ardom(Serial);_
### Ardom::Ardom(unsigned short int port)
Initializes the library with no [Serial Debugging](https://github.com/ArnyminerZ/Ardom/wiki/Serial-Debugging) and [Status LED](https://github.com/ArnyminerZ/Ardom/wiki/Status-LED) neither.<br>
The server will be created on the specified port.

_Sample: Ardom ardom(80);_
### Ardom::Ardom(Serial serial, int statusLED)
Initializes the library with [Serial Debugging](https://github.com/ArnyminerZ/Ardom/wiki/Serial-Debugging) and [Status LED](https://github.com/ArnyminerZ/Ardom/wiki/Status-LED).

_Sample: Ardom ardom(Serial, 13);_
### Ardom::Ardom(Serial serial, unsigned short int port)
Initializes the library with [Serial Debugging](https://github.com/ArnyminerZ/Ardom/wiki/Serial-Debugging) but not with [Status LED](https://github.com/ArnyminerZ/Ardom/wiki/Status-LED).<br>
The server will be created on the specified port.

_Sample: Ardom ardom(Serial, 80);_
### Ardom::Ardom(int statusLED, unsigned short int port)
Initializes the library with no [Serial Debugging](https://github.com/ArnyminerZ/Ardom/wiki/Serial-Debugging) but with an [Status LED](https://github.com/ArnyminerZ/Ardom/wiki/Status-LED).<br>
The server will be created on the specified port.

_Sample: Ardom ardom(13, 80);_
### Ardom::Ardom(Serial serial, int statusLED, unsigned short int port)
Initializes the library with [Serial Debugging](https://github.com/ArnyminerZ/Ardom/wiki/Serial-Debugging) and [Status LED](https://github.com/ArnyminerZ/Ardom/wiki/Status-LED).<br>
The server will be created on the specified port.

_Sample: Ardom ardom(Serial, 13, 80);_