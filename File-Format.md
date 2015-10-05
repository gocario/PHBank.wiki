Welcome to the mh3u-se file format wiki!

### [Save] Savedata ORAS

| Offset (hex) | Size (byte) | Description  |
| ------------ | ----------- | ------------ |
| ...          | ...         | ...          |
| 0x15000      | ...         | Pokédex      |
| 0x15400      | ...         | Pokédex lang |
| 0x33000      | 0x34ad0     | PC           |
| ...          | ...         | ...          |


### [Save] Savedata XY

| Offset (hex) | Size (byte) | Description  |
| ------------ | ----------- | ------------ |
| ...          | ...         | ...          |
| 0x15000      | ...         | Pokédex      |
| 0x153c8      | ...         | Pokédex lang |
| 0x22600      | 0x34ad0     | PC           |
| ...          | ...         | ...          |


### [Bank] Bankdata

| Offset (hex) | Size (byte) | Description |
| ------------ | ----------- | ----------- |
| 0x0          | 0x4         | Version     |
| 0x4          | 0xfc        | *Unknow*    |
| 0x100        | 0xa9ec0     | Bank        |
| 0xa9fc0      | 0x40        | *Unknow*    |


## [Bank] Bank

| Offset (hex) | Size (byte) | Description |
| ------------ | ----------- | ----------- |
| 0x0          | 0xe8        | Pokemon 1   |
| 0xe8         | 0xe8        | Pokemon 2   |
| ...          | ...         | ...         |
| 0xa9ed8      | 0xe8        | Pokemon 3k  |


## [Save] PC

| Offset (hex) | Size (byte) | Description |
| ------------ | ----------- | ----------- |
| 0x0          | 0xe8        | Pokemon 1   |
| 0xe8         | 0xe8        | Pokemon 2   |
| ...          | ...         | ...         |
| 0x679e8      | 0xe8        | Pokemon 930 |


## [Save] Pokédex

| Offset (hex & bit) | Size (bit) | Description |
| ------------------ | ---------- | ----------- |
| ...                | ...        | ...         |
| 0x008 & 0b00000001 | 0b1        | Owned (1) for Pokémon 001 |
| 0x008 & 0b00000010 | 0b1        | Owned (1) for Pokémon 002 |
| 0x008 & 0b00000100 | 0b1        | Owned (1) for Pokémon 003 |
| 0x008 & 0b00001000 | 0b1        | Owned (1) for Pokémon 004 |
| ...                | ...        | ...                       |
| 0x067 & 0b00010000 | 0b1        | Owned (1) for Pokémon 765 |
| 0x067 & 0b00100000 | 0b1        | Owned (1) for Pokémon 766 |
| 0x067 & 0b01000000 | 0b1        | Owned (1) for Pokémon 767 |
| 0x067 & 0b10000000 | 0b1        | Owned (1) for Pokémon 768 |
| 0x068 & 0b00000001 | 0b1        | Owned Male (2) for Pokémon 001   |
| ...                | ...        | ...                              |
| 0x0c7 & 0b10000000 | 0b1        | Owned Male (2) for Pokémon 768   |
| 0x0c8 & 0b00000001 | 0b1        | Owned Female (3) for Pokémon 001 |
| ...                | ...        | ...                              |
| 0x127 & 0b10000000 | 0b1        | Owned Female (3) for Pokémon 768 |
| 0x128 & 0b00000001 | 0b1        | Owned Shiny Male (4) for Pokémon 001   |
| ...                | ...        | ...                                    |
| 0x187 & 0b10000000 | 0b1        | Owned Shiny Male (4) for Pokémon 768   |
| 0x188 & 0b00000001 | 0b1        | Owned Shiny Female (5) for Pokémon 001 |
| ...                | ...        | ...                                    |
| 0x247 & 0b10000000 | 0b1        | Owned Shiny Female (5) for Pokémon 768 |
| 0x248 & 0b00000001 | 0b1        | Encountered Male (6) for Pokémon 001   |
| ...                | ...        | ...                                    |
| 0x2a7 & 0b10000000 | 0b1        | Encountered Male (6) for Pokémon 768   |
| 0x2a8 & 0b00000001 | 0b1        | Encountered Female (7) for Pokémon 001 |
| ...                | ...        | ...                                    |
| 0x307 & 0b10000000 | 0b1        | Encountered Female (7) for Pokémon 768 |
| 0x308 & 0b00000001 | 0b1        | Encountered Shiny Male (8) for Pokémon 001   |
| ...                | ...        | ...                                          |
| 0x367 & 0b10000000 | 0b1        | Encountered Shiny Male (8) for Pokémon 768   |
| 0x368 & 0b00000001 | 0b1        | Encountered Shiny Female (8) for Pokémon 001 |
| ...                | ...        | ...                                          |
| 0x3c7 & 0b10000000 | 0b1        | Encountered Shiny Female (8) for Pokémon 768 |
| ...                | ...        | ...                                          |



## [Save] Pokédex lang

| Offset (hex & bit) | Size (bit) | Description |
| ------------------ | ---------- | ----------- |
| 0x000 & 0b00000001 | 0b1        | Japanese (1) for Pokémon 001 |
| 0x000 & 0b00000010 | 0b1        | English (2) for Pokémon 001  |
| 0x000 & 0b00000100 | 0b1        | French (3) for Pokémon 001   |
| 0x000 & 0b00001000 | 0b1        | Italian (4) for Pokémon 001  |
| 0x000 & 0b00010000 | 0b1        | German (5) for Pokémon 001   |
| 0x000 & 0b00100000 | 0b1        | Spanish (6) for Pokémon 001  |
| 0x000 & 0b01000000 | 0b1        | Korean (7) for Pokémon 001   |
| 0x000 & 0b10000000 | 0b1        | Japanese (1) for Pokémon 002 |
| 0x001 & 0b00000001 | 0b1        | English (2) for Pokémon 002  |
| 0x001 & 0b00000010 | 0b1        | French (3) for Pokémon 002   |
| 0x001 & 0b00000100 | 0b1        | Italian (4) for Pokémon 002  |
| 0x001 & 0b00001000 | 0b1        | German (5) for Pokémon 002   |
| 0x001 & 0b00010000 | 0b1        | Spanish (6) for Pokémon 002  |
| 0x001 & 0b00100000 | 0b1        | Korean (7) for Pokémon 002   |
| ...                | ...        | ...                          |
