# Build on linux

## Dependencies

* openal
* glew
* glfw
* libsndfile
* mpg123

# Building

```sh
git clone --recursive https://github.com/HalanoSiblee/re3.git
cd re3
./premake5Linux --with-librw gmake2
cd build
make help
make config=release_linux-amd64-librw_gl3_glfw-oal -j2 
```
