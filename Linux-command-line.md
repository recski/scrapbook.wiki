# Linux

Rengeteg bevezető található az interneten, ez pl. nagyjából lefedi a minimumot: https://learncodethehardway.org/unix/bash_cheat_sheet.pdf

# További eszközök

## Tmux

Érdemes mindent valamilyen terminál multiplexerben futtatni, hogy a processzek életciklusa nem kötődjön az SSH kapcsolathoz. Mi a tmuxot ajánljuk: https://tmux.github.io/

## Szövegszerkesztő

Ha jót akarsz magadnak, akkor nem használsz IDE-t minden minimális módosításhoz, mert jóval lassabban fogsz tudni fejleszteni. Érdemes megismerkedni valamelyik karakteres szövegszerkesztővel. Mi VIM-et használunk, itt egy online bevezető: http://www.openvim.com/

## Monitorozás

A futó processzeidet mindig érdemes monitorozni. Kézzel a `htop` segítségével tudod nézni, hogy CPU és memóriahasználatban hogy állsz, a GPU használatát pedeg az `nvidia-smi` jeleníti meg.

Hosszabb feldolgozások (sok millió soros fájlok) esetén mindig logold a haladást, különben nehéz megmondani, hogy mennyi van még hátra. Ennek legegyszerűbb módja egymillió soronként egy debug üzenet írása az STDERR-re (sosem az STDOUT-ra, tehát nem `print("{}".format(line_counter)` ). A Python `logging` modul biztosít további lehetőségeket.
