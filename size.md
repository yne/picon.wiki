| Name                                             | Avg. SVGs sizes |
|:----------                                       |             ---:|
| [Picon](https://yne.fr/picon)                    |  144 Bytes |
| [OpenIconic](https://useiconic.com/open)         |  269 Bytes |
| [Feather](https://feathericons.com/)             |  378 Bytes |
| [Material](https://material.io/resources/icons/) |  479 Bytes |
| [Jam](https://jam-icons.com/)                    |  535 Bytes |
| [Fontawesome](https://fontawesome.com)           |  754 Bytes |
| [Clarity](https://clarity.design/icons)          |  916 Bytes |
| [Entypo](http://www.entypo.com/)                 | 1070 Bytes |

Computed using the raw SVGs size of every iconset:

```sh
find -name '*.svg' -printf '%s\n' | awk '{s+=$0} END {printf s/NR}'
```
