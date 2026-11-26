# Calendar

The **Calendar** (Tools & Utilities) shows the date, in game time or in [[Seasons#real-time|real time]].

![The calendar hanging on a wall: front, sides and back](images/calendar-block-3d.png)

*The hanging calendar from the front, the sides and the back.*

Recipe (shaped):

| | | |
|:---:|:---:|:---:|
| Iron Nugget | | Iron Nugget |
| Stick | Stick | Stick |
| Paper | Leather | Paper |

## Using it

- **On the side of a wall**: it hangs there, a small wooden board with iron rings, a page and a leather backing. Its
  season strip shows the season's colour and 14 dots stand for the month: past days red, today in the season's
  colour, later days grey. Right click it to open the pages. It drops if the wall is broken.
- **Anywhere else**: right click opens the pages.
- **Held** (either hand): a box shows the month, season and year, and the day below. It sits at the top left by
  default; the client setting `hud_position` moves it (see [[Configuration]]).
- The item's sprite shows the season's colour.

## Pages

![The month page](images/calendar-page-v13.png)

*The month page (design preview; the built page also has a back arrow at the bottom left and the footer described
below).*

**Month page**: the season bar with the month and the year, the days by week (real time: Monday to Sunday, with the
weekday names), today framed in red, past days crossed with a hand-drawn X, the first day of each new and full moon,
and a band of the new season's colour on the equinoxes and solstices.

Click a day to choose it (today at first). The footer is about the chosen day:

- its moon: click it for the moon page;
- the next equinox or solstice: click it for the events page;
- its day length (sunrise-sunset);
- and the days left to the next season.

The arrows at the bottom turn back and forward through the months.

**Moon page**: the 8 phases with the days each covers that month (a phase can come twice). The back arrow returns.

**Events page**: the year's equinoxes and solstices, January to December, each with its date, day length and how far
it is from today; the next one is shaded.

The pages are in English and Portuguese.
