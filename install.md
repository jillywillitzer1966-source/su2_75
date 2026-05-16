step 1
./meson.py setup build -Denable-pywrapper=true -Denable-mpp=true --prefix=/home/jmy/detonationFoam/SU2_deto/install
step 2
./ninja -C build install