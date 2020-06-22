Welcome to the hepdf5 wiki!

Holgers random notes

g++ -g -shared  -fPIC -flto -O3  -march=native -mtune=native  -DNDEBUG  -std=c++17 -I/usr/include  -I/home/hschulz/scidac/HighFive/include -I/home/hschulz/src/HepMC3-3.2.1/include -Iinclude -Iinclude/mpi src/Handle.cc -o libhepdf5.so -I/usr/include/mpich-x86_64/ -L/usr/lib64/mpich/lib -lmpi -lhdf5 -Wall

g++ -g -O3  -march=native -mtune=native  -DNDEBUG  -std=c++17 -I/usr/include  -I/home/hschulz/scidac/HighFive/include -I/home/hschulz/src/HepMC3-3.2.1/include -Iinclude   -L. -lhepdf5 -L/home/hschulz/src/HepMC3-3.2.1/build/local/lib64 -lHepMC3  testHandle.cc  -o testHandle  -I/usr/include/mpich-x86_64/ -L/usr/lib64/mpich/lib -lmpi -lhdf5 -Iinclude/mpi