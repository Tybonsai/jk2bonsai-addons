# jk2bonsai add-ons

The list of add-ons that [jk2bonsai](https://github.com/Tybonsai/jk2bonsai) offers in its main menu, under
**ADD-ONS**, **GET ADD-ONS** (0.11.1 and newer). An add-on is a program of its own that makes things for the game.

| Add-on | What it does |
| --- | --- |
| [Crossover Builder](https://github.com/Tybonsai/jk2bonsai-crossover-builder) | Builds extras for jk2bonsai on your PC, from other games you own |

There are no add-ons in this repository, only where to find them.

## What the game does with it

- It reads [`addons.txt`](addons.txt) when you open GET ADD-ONS. If you have an add-on, it also reads it once at
  each start, to tell you when a newer version is out (`cl_motd 0` turns that off).
- It fetches an add-on only when you press GET or UPDATE, keeps the file only if its SHA-256 is the one listed
  here, and unpacks it into `addons` in jk2bonsai's folder. It starts nothing.
- An add-on is a program like any other on your PC: get it only if you trust who made it.

## By hand

Download an add-on's zip from its own page and unpack it into jk2bonsai's folder, the one with `jk2bonsai.exe`.

## The file

`list 1`, then for each add-on `addon "<its folder in addons>"` and, in braces: `title`, `version`, `content` and
`about` as in the add-on's own `addon.txt`; `size` in megabytes; `url`, the zip of a GitHub release; and `sha256`,
that zip's. An entry that is not complete is left out by the game.
