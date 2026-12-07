# Starbie
This is one of my submissions to <a href=https://fallen.hackclub.com/>Fallen</a> by Hack Club, it was originally built for <a href=https://halflife.hackclub.com/>Half-life</a> but was transferred over.

It is a small handheld digital pet, like a Tamagotchi or Starboy, with a temperature and moisture sensor, two key switches acting as buttons, a motion sensor, and a screen to display the pet. I also cadded a case for it, which consists of a lid and body that will clip into eachother and keep the pcb in place. 

I made this as I wanted to use this to learn how to use Kicad and Fusion 360 for my later projects, and it was a nice break from the confusion that has been making my keyboard, plus I think it's pretty cute!

## 3d model: 

<img width="420" height="407" alt="image" src="https://github.com/user-attachments/assets/53320b02-d45d-4732-96fc-15b5d215268b" />
<img width="539" height="323" alt="image" src="https://github.com/user-attachments/assets/3edfdfea-3d6a-44b7-8dee-39cad2020722" />
<img width="572" height="521" alt="image" src="https://github.com/user-attachments/assets/4833a969-cb6a-454e-af72-a332bcc36044" />

# Electronics:

## Schematic: 

<img width="617" height="380" alt="image" src="https://github.com/user-attachments/assets/600765c1-07a0-4264-bb6f-b08b0e864301" /> 

## PCB:

<img width="677" height="590" alt="image" src="https://github.com/user-attachments/assets/2c8108e5-cecf-4629-8f9c-df3f166459f1" />

## PCB preview:

<img width="757" height="224" alt="image" src="https://github.com/user-attachments/assets/ddf19084-822f-4e80-ae78-232cdea9154e" />
#

# Cad Work

## Case:

<img width="586" height="494" alt="image" src="https://github.com/user-attachments/assets/d8253cd6-7a76-493f-a185-4ccda65afbde" />
<img width="685" height="440" alt="image" src="https://github.com/user-attachments/assets/6599d31a-0d72-43a3-99c5-f82fbd936851" />

## Lid

<img width="496" height="449" alt="image" src="https://github.com/user-attachments/assets/74604a8a-5263-42d1-8867-3a79073f0bbe" />
<img width="677" height="279" alt="image" src="https://github.com/user-attachments/assets/5e6352d5-7079-426e-b001-91452c63bc04" />
<img width="539" height="517" alt="image" src="https://github.com/user-attachments/assets/c08caee4-968a-4634-9cdc-9fb2d54d2ce1" />

# The most important part

<img width="32" height="32" alt="chudStar" src="https://github.com/user-attachments/assets/bb91624d-a09b-4f8e-91e5-dfbc7ca33cd7" /> \
This is my chud star that will be the pet for this project

# How I will put this all together:

To assemble this I am going to solder the parts I get delivered to me together myself, then I'll flash the esp32. To do that, I will be following a guide from Seeed studio here: https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/ and it will just use the arduino code + ide I used towards the end of my project. To make the case, I will 3d print it and then clip it onto the pcb.

# BOM:


| Part | What it's for | Qty | Unit | Total | Vendor |
| --- | --- | --- | --- | --- | --- |
| [XIAO ESP32 C3](https://www.aliexpress.com/item/1005008791664713.html?spm=a2g0o.cart.0.0.4aa338daOut1Kk&mp=1&pdp_npi=6%40dis%21GBP%21GBP+8.93%21GBP+5.51%21%21GBP+5.51%21%21%21%402103956a17917658002171668e0fb0%2112000046678458240%21ct%21UK%21-1%21%211%210%21&pdp_ext_f=%7B%22cart2PdpParams%22%3A%7B%22pdpBusinessMode%22%3A%22retail%22%7D%7D) | Has all of the code in it | 1 | $7.30 | $7.30 | [aliexpress](https://www.aliexpress.com/item/1005008791664713.html?spm=a2g0o.cart.0.0.4aa338daOut1Kk&mp=1&pdp_npi=6%40dis%21GBP%21GBP+8.93%21GBP+5.51%21%21GBP+5.51%21%21%21%402103956a17917658002171668e0fb0%2112000046678458240%21ct%21UK%21-1%21%211%210%21&pdp_ext_f=%7B%22cart2PdpParams%22%3A%7B%22pdpBusinessMode%22%3A%22retail%22%7D%7D) |
| [0.96 OLED](https://www.aliexpress.com/item/1005005462085489.html?spm=a2g0o.cart.0.0.642a38daemhb93&mp=1&pdp_npi=6%40dis%21GBP%21GBP+2.15%21GBP+2.15%21%21GBP+2.15%21%21%21%402103956a17917653368926100e0fb0%2112000049496537372%21ct%21UK%21-1%21%211%210%21) | Screen for my chud star (i have to buy this in a bunch of 4) | 1 | $2.85 | $2.85 | [aliexpress](https://www.aliexpress.com/item/1005005462085489.html?spm=a2g0o.cart.0.0.642a38daemhb93&mp=1&pdp_npi=6%40dis%21GBP%21GBP+2.15%21GBP+2.15%21%21GBP+2.15%21%21%21%402103956a17917653368926100e0fb0%2112000049496537372%21ct%21UK%21-1%21%211%210%21) |
| [MPU6050](https://www.aliexpress.com/item/1005010057794277.html?spm=a2g0o.cart.0.0.603538darDm0ze&mp=1&pdp_npi=6%40dis%21GBP%21GBP+5.05%21GBP+4.80%21%21GBP+4.80%21%21%21%402103956a17917654480246860e0fb0%2112000050979433011%21ct%21UK%21-1%21%211%210%21) | allows starbie to sense itself being moved around | 1 | $6.42 | $6.42 | [aliexpress](https://www.aliexpress.com/item/1005010057794277.html?spm=a2g0o.cart.0.0.603538darDm0ze&mp=1&pdp_npi=6%40dis%21GBP%21GBP+5.05%21GBP+4.80%21%21GBP+4.80%21%21%21%402103956a17917654480246860e0fb0%2112000050979433011%21ct%21UK%21-1%21%211%210%21) |
| [DHT11](https://www.aliexpress.com/item/1005006296553760.html?spm=a2g0o.cart.0.0.4aad38daeHaqi1&mp=1&pdp_npi=6%40dis%21GBP%21GBP+3.06%21GBP+3.06%21%21GBP+3.06%21%21%21%402103956a17917655290597367e0fb0%2112000036654804037%21ct%21UK%21-1%21%211%210%21) | moisture and temp sensor | 1 | $4.05 | $4.05 | [aliexpress](https://www.aliexpress.com/item/1005006296553760.html?spm=a2g0o.cart.0.0.4aad38daeHaqi1&mp=1&pdp_npi=6%40dis%21GBP%21GBP+3.06%21GBP+3.06%21%21GBP+3.06%21%21%21%402103956a17917655290597367e0fb0%2112000036654804037%21ct%21UK%21-1%21%211%210%21) |
| [MX Switches](https://www.aliexpress.com/item/1005013018072298.html?spm=a2g0o.cart.0.0.4aad38daeHaqi1&mp=1&pdp_npi=6%40dis%21GBP%21GBP+3.48%21GBP+1.71%21%21GBP+1.71%21%21%21%402103956a17917655290597367e0fb0%2112000060011087503%21ct%21UK%21-1%21%211%210%21) | the buttons switches | 1 | $2.27 | $2.27 | [aliexpress](https://www.aliexpress.com/item/1005013018072298.html?spm=a2g0o.cart.0.0.4aad38daeHaqi1&mp=1&pdp_npi=6%40dis%21GBP%21GBP+3.48%21GBP+1.71%21%21GBP+1.71%21%21%21%402103956a17917655290597367e0fb0%2112000060011087503%21ct%21UK%21-1%21%211%210%21) |
| [Keycaps](https://www.aliexpress.com/item/1005009031620916.html?spm=a2g0o.cart.0.0.4aad38daeHaqi1&mp=1&pdp_npi=6%40dis%21GBP%21GBP+3.23%21GBP+3.23%21%21GBP+3.23%21%21%21%402103956a17917655290597367e0fb0%2112000047649050620%21ct%21UK%21-1%21%211%210%21) | keycaps for the buttons | 1 | $4.28 | $4.28 | [aliexpress](https://www.aliexpress.com/item/1005009031620916.html?spm=a2g0o.cart.0.0.4aad38daeHaqi1&mp=1&pdp_npi=6%40dis%21GBP%21GBP+3.23%21GBP+3.23%21%21GBP+3.23%21%21%21%402103956a17917655290597367e0fb0%2112000047649050620%21ct%21UK%21-1%21%211%210%21) |
| PCB | Starbie PCB!! | 1 | $17.76 | $17.76 |  <img width="1017" height="277" alt="Screenshot 2026-10-21 120622" src="https://github.com/user-attachments/assets/0ccae88a-bbe0-4026-8f8f-611e43c9dc86" /> |
| Case | Case for my PCB, free thanks to my uni! | 1 | $0 | $0 | — |
| **Parts subtotal** | — | — | — | **$27.17** | — |
| **Tax & shipping** | — | — | — | **$3.72** | — |
| **Total ** | — | — | — | **$48.65** | — |

# Reflections

This is what I would call my first full hardware project, and I'm super happy with the work I've done so far for it! But after looking back on this, there are definitely things I wish I did differently. A huge thing would be the PCB! I've already ordered it, and I wont have time to reorder it and it be delivered in time for Fallen, but if I had more time, I would have added mounting holes to it, so that I could screw the PCB in place in the case. Another thing would be to add a battery + side supports to the inside of the case so that if I walked around with it on as a keychain, it wouldn't rattle around and I would be able to use it without connecting a cable to it. 

I'd probably add some sort of silkscreen to the PCB, as I really like doing so for my previous project, the blinky board, and change the screen to one of those round waveshare ones, since my current screen is pretty small. 

I realised after I ordered the PCB that my usb port is kind of far away from the edge of the board, and I know getting that plugged in with the case will be a bit of a pain, but I have tested it and my cables will be able to fit, however in future, I will add any usb ports right to the edge of the pcb.
