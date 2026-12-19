---
title: 'Human height, cm to in: Double twice, drop last digit, subtract 1'
date: 2026-12-05
tags: 
- against-entropy
---

<span data-o="Dividing by 2.54 is hard"></span>I'm an American living abroad, which means the imperial
system was imprinted on my brain from an early age.
I don't think natively in centimetres, and
"just mentally divide by 2.54" is not something most
people can do in the blink of an eye (2.5, maybe).

Luckily, because human heights cluster around a set 
range of cm. So we can ballpark a much easier 
approximation, that gets you to within half an inch
of just about anyone's height in inches.

1. <span data-o="The trick"></span>Take their height in cm (sy, 170 cm).
2. Double it (340).
3. Double it again (680).
4. Drop the last digit (68).
5. Subtract 1 (67).
6. Your 170 cm man is about 67 inches, or 5 foot 7.

<span data-o="Where it stops working"></span>For children below 80 cm or giants above 230 cm,
this doesn't work as well. But for most of us it's
pretty reliable.

| Height (cm) | Double | Double | Drop | Decrement | Exact (`÷ 2.54`) | Error (`Approx − Exact`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 80 cm | 160 | 320 | 32 | 31 in | 31.50 in | −0.50 in |
| 85 cm | 170 | 340 | 34 | 33 in | 33.46 in | −0.46 in |
| 90 cm | 180 | 360 | 36 | 35 in | 35.43 in | −0.43 in |
| 95 cm | 190 | 380 | 38 | 37 in | 37.40 in | −0.40 in |
| 100 cm | 200 | 400 | 40 | 39 in | 39.37 in | −0.37 in |
| 105 cm | 210 | 420 | 42 | 41 in | 41.34 in | −0.34 in |
| 110 cm | 220 | 440 | 44 | 43 in | 43.31 in | −0.31 in |
| 115 cm | 230 | 460 | 46 | 45 in | 45.28 in | −0.28 in |
| 120 cm | 240 | 480 | 48 | 47 in | 47.24 in | −0.24 in |
| 125 cm | 250 | 500 | 50 | 49 in | 49.21 in | −0.21 in |
| 130 cm | 260 | 520 | 52 | 51 in | 51.18 in | −0.18 in |
| 135 cm | 270 | 540 | 54 | 53 in | 53.15 in | −0.15 in |
| 140 cm | 280 | 560 | 56 | 55 in | 55.12 in | −0.12 in |
| 145 cm | 290 | 580 | 58 | 57 in | 57.09 in | −0.09 in |
| 150 cm | 300 | 600 | 60 | 59 in | 59.06 in | −0.06 in |
| 155 cm | 310 | 620 | 62 | 61 in | 61.02 in | −0.02 in |
| 160 cm | 320 | 640 | 64 | 63 in | 62.99 in | +0.01 in |
| 165 cm | 330 | 660 | 66 | 65 in | 64.96 in | +0.04 in |
| 170 cm | 340 | 680 | 68 | 67 in | 66.93 in | +0.07 in |
| 175 cm | 350 | 700 | 70 | 69 in | 68.90 in | +0.10 in |
| 180 cm | 360 | 720 | 72 | 71 in | 70.87 in | +0.13 in |
| 185 cm | 370 | 740 | 74 | 73 in | 72.83 in | +0.17 in |
| 190 cm | 380 | 760 | 76 | 75 in | 74.80 in | +0.20 in |
| 195 cm | 390 | 780 | 78 | 77 in | 76.77 in | +0.23 in |
| 200 cm | 400 | 800 | 80 | 79 in | 78.74 in | +0.26 in |
| 205 cm | 410 | 820 | 82 | 81 in | 80.71 in | +0.29 in |
| 210 cm | 420 | 840 | 84 | 83 in | 82.68 in | +0.32 in |
| 215 cm | 430 | 860 | 86 | 85 in | 84.65 in | +0.35 in |
| 220 cm | 440 | 880 | 88 | 87 in | 86.61 in | +0.39 in |
| 225 cm | 450 | 900 | 90 | 89 in | 88.58 in | +0.42 in |
| 230 cm | 460 | 920 | 92 | 91 in | 90.55 in | +0.45 in |
| 235 cm | 470 | 940 | 94 | 93 in | 92.52 in | +0.48 in |
| 240 cm | 480 | 960 | 96 | 95 in | 94.49 in | +0.51 in |


