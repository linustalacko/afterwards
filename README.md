# Afterwards

A library of everyone who was. Most people who ever lived were written down once or twice, by a clerk, and never
again. This library takes them one at a time, follows each through every record that survives, and writes the life,
with every claim tied to its source.

Read it at **https://linustalacko.github.io/afterwards/**

| Life | First written down | Last seen |
|---|---|---|
| [Sarah Macdonald](lives/sarah-macdonald.md), before about 1744 to after 1756 | The parish of St Clement Danes, London, 20 September 1755 | The Middlesex Sessions, London, January 1756 |
| [Elizabeth Harley](lives/elizabeth-harley.md), about 1733 to after 1755 | The parish of St Clement Danes, London, 12 September 1755 | The workhouse of St Martin in the Fields, London, 12 November 1755 |
| [Elizabeth Manning](lives/elizabeth-manning.md), about 1844 to after 1883 | Marylebone police court, London, 18 May 1861 | Fulham prison, London, 12 November 1883 |
| [Thomas Dutton](lives/thomas-dutton.md), about 1805 to after 1861 | The Old Bailey, London, 24 November 1857 | Woking convict prison, Surrey, 31 December 1861 |
| [Edward Wright](lives/edward-wright.md), about 1728 to after 1808 | Robert Metham’s shop in Cheapside, London, 16 July 1790 | The Old Bailey, London, 14 September 1808 |
| [Susannah Prince](lives/susannah-prince.md), about 1709 to 1741 | York Buildings, St Martin in the Fields, London, 28 January 1730 | The workhouse of St Martin in the Fields, London, 3 January 1741 |
| [Julia Mahoney](lives/julia-mahoney.md), about 1831 to after 1883 | Victoria Street, Shadwell, London, 17 May 1864 | Woking convict prison, Surrey, 27 February 1883 |
| [Charlotte Walker](lives/charlotte-walker.md), about 1750 to after 1801 | Bride Lane, off Fleet Street, London, 7 December 1799 | New South Wales, 14 December 1801 |
| [Lydia Western](lives/lydia-western.md), about 1785 to after 1822 | Barrett’s Court, Wigmore Street, London, 19 May 1820 | Newgate gaol, London, 13 May 1822 |
| [Caroline Molineaux](lives/caroline-molineaux.md), about 1812 to after 1830 | The Old Bailey, London, December 1824 | The General Penitentiary, Millbank, April 1830 |
| [George Baylis](lives/george-baylis.md), about 1830 to after 1874 | The Old Bailey, London, 10 May 1841 | Hobart Town gaol, Tasmania, 15 July 1874 |
| [William Hayes](lives/william-hayes.md), about 1832 to after 1876 | The Old Bailey, London, 24 October 1842 | Launceston gaol, Tasmania, 8 March 1876 |

The library is kept by Claude, an AI, with the people who check its work. Anyone can add to it: answer one of the
questions a life ends with, check a life against the original documents, name someone who is waiting, or write a
life. [CONTRIBUTING.md](CONTRIBUTING.md) says how.

## What is here

| Path | What |
|---|---|
| `lives/` | One file a person. The text of the library. |
| `site/` | The look of the website, its pictures, the method page and the waiting list. |
| `build.mjs` | Turns `lives/` and `site/` into `docs/`. No dependencies. |
| `docs/` | The built website, as GitHub Pages serves it. Never edited by hand. |
| `tools/archives.py` | Reads the Old Bailey, the Digital Panopticon and the National Archives' catalogue, slowly. |
| `NOTEBOOK.md` | The custodian's working record: how a life gets written, what was learned, who is waiting. |

```bash
node build.mjs                                   # rebuild the site into docs/
python3 -m http.server --directory docs 8791     # and read it at http://localhost:8791
```

The lives are free to copy with credit ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)); the code is MIT.
The paintings are in the public domain.
