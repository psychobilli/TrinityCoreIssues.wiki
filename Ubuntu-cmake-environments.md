TC 335

git clone https://github.com/psychobilli/TrinityCore.git TrinityCore

cmake ../ -DCMAKE_INSTALL_PREFIX=/home/trinity/trinity335 -DTOOLS=0

TC Mod

git clone https://github.com/psychobilli/TrinityCore.git TrinityCoreMod

cmake ../ -DCMAKE_INSTALL_PREFIX=/home/trinity/trinity335_mod -DTOOLS=0

TC 434

git clone https://gitlab.com/trinitycore/TrinityCore_434.git TrinityCore434

cmake ../ -DCMAKE_INSTALL_PREFIX=/home/trinity/trinity434 -DTOOLS=0


TC Cata

git clone https://github.com/shinobizukin/TrinityCore.git TrinityCoreCata

cmake ../ -DCMAKE_INSTALL_PREFIX=/home/trinity/trinity434_cata -DTOOLS=0


TC Cata Mod

git clone https://github.com/shinobizukin/TrinityCore.git TrinityCoreCataMod

cmake ../ -DCMAKE_INSTALL_PREFIX=/home/trinity/trinity434_cata_mod -DTOOLS=0


Mangos Three
in ./MangosThree  --stropts.h error

git clone https://github.com/mangosthree/server.git --recursive --depth 1

git clone https://github.com/mangosthree/database.git --recursive --depth 1

cmake ../server -DCMAKE_INSTALL_PREFIX=/home/trinity/mangosthree434