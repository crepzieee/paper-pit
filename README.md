# The Paper Pit

A glowing 3D trading pit in one HTML file (three.js, no build step). Five little traders on the floor each copy a famous trading blunder, shout their trades, and throw paper slips across the pit:

- **FAT, Fat Finger**: Tokyo 2005, sold 610,000 shares at 1 yen instead of 1 share at 610,000 yen.
- **88, The Doubler**: Barings 1995, hid losses in account 88888 and kept doubling.
- **TUL, Top Chaser**: tulip mania, 1637. Buys what went up, dumps what went down.
- **SQZ, Naked Short**: the 2021 short squeeze. Big short, no stop.
- **LEV, The Leverager**: Archegos 2021. Borrowed to the eyeballs, then margin called.

You get $100,000 of paper money and one made-up stock. The bots' blunders actually move the price, so their flash crashes, squeezes and margin calls are your chances. When the closing bell rings, the floor replays your day and tags every losing trade with the mistake you made (chased, doubled down, panicked out, got squeezed...) and which bot you traded like.

**Controls:** `B` buy, `S` sell, `F` flatten, `1`-`4` size, `Space` pause. On a phone, the buttons sit at the bottom.

Every day number is a seeded market (`?day=417`), so friends can play the same day and compare.

No server, no API keys, no real market data. Play it on GitHub Pages, or serve the folder locally (three.js loads from jsDelivr).
