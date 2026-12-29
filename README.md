# Tamil song names

Tamil names of films, their songs, and people of music and film, in one small file: `tamil-names.gz`. Music players can use it to show names in Tamil letters without asking a server for each song.

- 8,348 films, 3,287 of them with a list of songs
- 6,641 people
- made from the Tamil Wikipedia dump of 1 December 2026

## Format
Text in UTF-8, packed with gzip. Fields are separated by tabs.

    tamil-names  1  date  films  people
    F  Tamil page title  English page title  year (0: unknown)  line|line|...
    P  Tamil page title  English page title

The lines of a film come from the song part of its page. They hold song titles, but also singers and other words.

## Source and licence
All names come from [Tamil Wikipedia](https://ta.wikipedia.org), written by its contributors. The page titles are in the file, so every page and its list of authors can be found there. The text was changed: only names were taken out, and shortened.

Licence: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), as Wikipedia. There are no lyrics in the file.
