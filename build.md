### openblas
`gnuc+win64`
```
cmake .. -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=RELEASE -DCMAKE_INSTALL_PREFIX=build -DUSE_THREAD=0 -DCMAKE_DEBUG_POSTFIX=d -DBUILD_SHARED_LIBS=ON
cmake --build . --config Release
cmake --build . --target install
```
`msvc+win64`
```
cmake .. -G "Visual Studio 15 2017 Win64" -DCMAKE_BUILD_TYPE=RELEASE -DCMAKE_INSTALL_PREFIX=build -DUSE_THREAD=0 -DCMAKE_DEBUG_POSTFIX=d -DBUILD_SHARED_LIBS=ON
cmake --build . --config Release --target ALL_BUILD
cmake --build . --config Release --target INSTALL
cmake --build . --config Debug --target ZERO_CHECK
cmake --build . --config Debug --target driver_level2
cmake --build . --config Debug --target driver_level3
cmake --build . --config Debug --target driver_others
cmake --build . --config Debug --target interface
cmake --build . --config Debug --target kernel
cmake --build . --config Debug --target openblas
```