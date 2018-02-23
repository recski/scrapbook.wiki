# Learning Python

* [BME AUT's course material](http://github.com/bmeaut/python_nlp_2017_fall)
* [More introductory material by AUT faculty, for a much longer course, python 2.x](http://sandbox.hlt.bme.hu/~recski/stuff/python_academy_weeks_1_2.zip) 
_NOTE: we'll move this to a public github repository very soon (damned if I don't)_
* [Material for non-engineers (SOTE EKK course, 2016, in Hungarian)](https://github.com/bmeaut/bit2_programozas)
* [Official Python documentation](https://docs.python.org/3/)
* [Official Python tutorial](https://docs.python.org/3/tutorial/)
* [Python/Numpy tutorial](http://cs231n.github.io/python-numpy-tutorial/)

# Python környezet

## virtualenv, virtualenvwrapper

A központ Python install helyett mindenkinek saját virtualenvben kell dolgoznia. A `virtualenv` egy olyan elkülönített Python környezet, amibe a rendszertől függetlenül, sudo jog nélkül lehet csomagokat telepíteni. A különböző virtualenvek egymást nem befolyásolják. A virtualenv dokumentációja itt található: https://virtualenv.pypa.io/en/stable/

Létezik egy `virtualenvwrapper` nevű scriptgyűjtemény, ami megkönnyíti a virtualenvek használatát (de nélküle se nehéz boldogulni), ennek dokumentációja itt található: https://virtualenvwrapper.readthedocs.io/en/latest/

Arra érdemes figyelni, hogy az `virtualenv`, illetve az `mkvirtualenv` (ezt a virtualenvwrapper szolgáltatja) alapértelmezetten Python2-es envet hoz létre. A `-p` kapcsolóval lehet megadni, hogy melyik python interpretert használja:

    mkvirtualenv azenpicienvem -p /usr/bin/python3

## pip

A Python alapértelmezett csomagkezelőjével sudo jog nélkül tudtok telepíteni csomagokat

    pip install tensorflow-gpu

## Jupyter

Jupytert (`pip install jupyter`) lehet a szerveren futtatni és port forwarddal lokális böngészőben használni.

Jupyter indítása a szerveren a 8088-as porton (ha foglalt a port, akkor a következőn indítja):

    jupyter notebook --port=8088 --ip=0.0.0.0 --no-browser

Port forward a lokális 8088-as portra (nem kötelező ugyanazt a portot használni, mint a szerveren, csak akkor a tokenes url-ben is át kell írni):

    ssh -L 8088:localhost:8088 <szerver elérhetőség> -N

Windows alatt nem tudom hogyan kell port forwardolni, ha valaki tudja, ne tartsa magában.

A jupyter új verziója betesz egy tokent az url-be, és kiírja a tokennel ellátott url-t indítás után. Ezt kell használni a lokál gépen a kedvenc böngészőnkben:

    http://0.0.0.0:8088/?token=<hosszú token>

A Jupyter hajlamos szépen lassan elfogyasztani a memóriát, főleg, ha GPU-t is használunk, ezért ha nem használod, kérlek állítsd le.

Jupyter témák: https://github.com/dunovank/jupyter-themes

Jupyter VIM plugin: https://github.com/lambdalisue/jupyter-vim-binding