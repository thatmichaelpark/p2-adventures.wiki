# Rogloh's p2videodrv

My interest is _not_ in the nitty-gritty details of video generation; I just want to display text and graphics on a screen using a P2 Edge (no extra RAM).

For that, the answer is Roger Loh's p2videodrv, "VGA/DVI/TV graphics and text mode video driver for Propeller2."

## DVI vs HDMI

Wait, "VGA/**DVI**/TV"? What about HDMI?? I mean, when I hear "DVI" I think of this connector:

![DVIHDMF_250x250_View2](https://github.com/thatmichaelpark/p2-adventures/assets/16363045/44986b16-1e36-4379-87d4-40a629079fb5)

And when I hear "HDMI" I think of this connector:

![hdmi-cable-type-ends](https://github.com/thatmichaelpark/p2-adventures/assets/16363045/21293e61-887c-458d-a6a8-fdc4d8504dcf)

Clearly they are completely different. But it turns out that electrically, in terms of digital video, they're the same. So for our purposes, DVI = HDMI.

## Where I started
* Hypno-spiral demo runs but I can't make heads or tails of the code
* P2 Live Forum (June 14, 2023) [video](https://www.youtube.com/watch?v=1Xl2vec-WlQ&t=5373s&pp=ygULcHJvcGVsbGVyIDI%3D): Michael Sommer's impassioned plea (@44:17); Ken Gracey points to Quick Bytes (@45:47)
* Quick Bytes index: "VGA / HDMI" but first result is "DVI/VGA Text Driver Demo" (my confusion between DVI and HDMI (and other video formats))
* also, why do 3 out of 4 video Quick Bytes need 32MB?
* rogloh's driver
