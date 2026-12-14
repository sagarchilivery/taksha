# taksha

a database client that's actually fast. built in rust.

> heads up: this is super early. like, still-figuring-out-the-architecture early. nothing works yet, don't try to use it lol

## the vibe

i just wanted a db client that opens instantly, doesn't eat all my ram, and doesn't lag when i open a table with a million rows. couldn't find one that felt right, so here we are.

so taksha is gonna be:

- **fast.** open it, connect, done. scrolling huge tables should feel smooth af
- **native.** a real desktop app, not a website pretending to be one
- **light.** small download, low memory
- **open source.** free forever, poke around the code all you want
- **cross-platform.** mac + linux first, windows later

## what it'll do (eventually)

- connect to postgres, mysql and sqlite
- browse your schemas, tables, all that
- write and run queries
- view + edit data in a table that doesn't choke
- save your connections (securely, obviously)

## tech

rust + [gpui](https://www.gpui.rs/). that's the plan for now.

## wanna help?

way too early for PRs, but if you've got ideas or opinions, open an issue. i read everything.

## why "taksha"?

it's from the sanskrit root *takṣ*, which means "to craft". felt right.

## license

[apache 2.0](LICENSE)
