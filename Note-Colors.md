Special thanks to [@yuyu0127_](https://twitter.com/yuyu0127_) for creating the note images (including the V5-style ones).

Hardcoded Note Color ID
-----------------------

List of Note Colors by ID (and it's corresponding v5-style).  
Basically it follows yuyu's SIFs note IDs (except in Live Simulator: 2, it starts from 1).

| Note ID | Old Style Image | V5 Style Image | V5 Style Image (Swing) |
|---------|-----------------|----------------|------------------------|
| 1       | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/red.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/pink_v5.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/slide_pink.png]] |
| 2       | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/green.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/green_v5.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/slide_green.png]] |
| 3       | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/cyan.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/cyan_v5.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/slide_cyan.png]] |
| 4       | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/blue.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/blue_v5.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/slide_blue.png]] |
| 5       | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/yellow.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/yellow_v5.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/slide_yellow.png]] |
| 6       | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/orange.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/orange_v5.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/slide_orange.png]] |
| 7       | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/pink.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/red_v5.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/slide_red.png]] |
| 8       | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/purple.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/purple_v5.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/slide_purple.png]] |
| 9       | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/gray.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/gray_v5.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/slide_gray.png]] |
| 10      | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/rainbow.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/rainbow_v5.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/slide_rainbow.png]] |
| 11      | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/black.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/black_v5.png]] | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/slide_black.png]] |
| 15      | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/gray.png]]\* | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/gray_v5.png]]\* | [[https://github.com/MikuAuahDark/livesim2/blob/master/assets/image/tap_circle/slide_gray.png]]\* |

\* - See CBF Note Colors

CBF Note Colors
---------------

Live Simulator: 2 uses Note ID 9 (shown also above as Note ID 15) as base for custom note color in CBF. Stored as unsigned dword and encoded as follows:

    rrrrrrrr rggggggg ggbbbbbb bbb01111

* `r` - Red color component (0-511, normalized to 0..2 range)

* `g` - Green color component (0-511, normalized to 0..2 range)

* `b` - Blue color component (0-511, normalized to 0..2 range)

The `1111` indicates Note ID 15 which is reserved to mark that it's CBF custom color attribute.

If custom note color is not used, then it follows this mapping:

* `smile` - Note ID 1

* `pure` - Note ID 2

* `cool` - Note ID 3
