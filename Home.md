### Primjer strukture datoteka:
- v [**Cards**](#cards)
    - Card.cs
    - v **Colored**
        - Color.cs
        - ColoredCard.cs
        - NumberedCard.cs
        - v **Ability**
            - AbilityCard.cs
            - AbilityType.cs
    - v **Wildcard**
        - WildcardCard.cs
        - WildcardType.cs
- v [**Player**](#player)
    - PlayerManager.cs
    - Player.cs
    - v **Events**
        - PlayerJoinEvent.cs
        - PlayerQuitEvent.cs
- v [**Queue**](#queue)
    - Queue.cs
    - v **Events**
        - QueueReversedEvent.cs
        - QueueNextSkippedEvent.cs
- v **Deck** - nije potrebno za sada
    - Deck.cs
    - TableDeck.cs
    - DrawDeck.cs
    - v **Events** ...

---

* **MVP** (Minimum Viable Product) označava ako je nešto potrebno za minimalni gameplay.

### Cards:
* Konstruktori trebaju biti korišteni tijekom pravljenja objekta karata.
* Za identifikaciju vrste `Card` objekta treba se koristiti provjera `card.GetType()` (primjer: `card.GetType() == typeof(NumberedCard)`).

### Player:
| Metode | MVP | Opis |
| ------ | --- | ---- |
| `List<Card> GetDeck()` | | Nakon implementacije Deck objekata, neka ova metoda vraća Deck objekt. |
| `String GetColor()` | Ne | Hex boja. |
| `void SetColor(String)` | Ne | |
| `String GetName()` | Ne | |
| `void SetName(String)` | Ne | |

#### PlayerManager:
* Klasa treba koristiti [Singleton pattern](https://en.wikipedia.org/wiki/Singleton_pattern).
* Klasa uglavnom nije potrebna za MVP. Potrebno će biti samo jedan ili dva igrača za MVP. Moguće je da se napravi samo minimalna implementacija.
* Treba podržavati AI igrače.

| Metode | Opis |
| ------ | ---- |
| `List<Player> GetPlayers()` | |
| `void Add(Player)` | Treba biti **pozvano** na `PlayerJoinEvent`. Event se treba pozvati u Unity kada igrač uđe. |
| `void Remove(Player)` | Treba biti **pozvano** na `PlayerQuitEvent`. Event se treba pozvati u Unity kada igrač idađe ili izgubi. |

### Queue:
* Klasa treba koristiti [Singleton pattern](https://en.wikipedia.org/wiki/Singleton_pattern).

| Metode | MVP | Opis |
| ------ | --- | ---- |
| `bool IsClockWise()` | | |
| `void Reverse()` | Ne | Treba pozvati `QueueReversedEvent` radi animacije. |
| `void Skip()` | Ne | Treba pozvati `QueueNextSkippedEvent` radi animacije. |
| `Player GetNext()` | | Klasa u sebi treba pratiti redni broj igrača, ograničeno sa maksimalnim brojem igrača trenutno u igri (`PlayerManager.Instance.GetPlayers().Size()`). Mora paziti na smijer (`IsClockWise`). |
