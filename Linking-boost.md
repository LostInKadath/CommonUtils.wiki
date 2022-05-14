# Visual Studio property sheet
Add `boost` folder as _Additional include directory_.
Add `boost\stage\lib` folder as _Additional library directory_.

# CMakeLists.txt
It depends on what components you'd like to link with.

## Through FindBoost.cmake
Set `CMAKE_PREFIX_PATH` so that `FindBoost.cmake` could find your `boost`:
```
list(APPEND CMAKE_PREFIX_PATH
	../extSDK/boost
)
```
Then you can use `FindBoost.cmake` to find `boost` paths and then link with it:
```
find_package(Boost REQUIRED)
message(STATUS "Using boost ${Boost_VERSION}")

target_include_directories(... ${Boost_INCLUDE_DIRS})
target_link_directories(... ${Boost_LIBRARY_DIRS})

target_link_libraries(... Boost)
```
But you can face some problems linking certain components.

[For instance](https://stackoverflow.com/a/42124857/3528675), _cmake_ cannot detect the dependencies between the different _Boost_ libraries. They have explicitly implemented in `FindBoost.cmake`. For every _Boost_ release this information is added by the _cmake_ maintainers and it gets part of the next _cmake_ release. So you have to make sure, that your _cmake_ version was released after the _Boost_ version you try to find.

## Through boost-config.cmake
Set `CMAKE_PREFIX_PATH` to give _cmake_ a hint where to search for:
```
list(APPEND CMAKE_PREFIX_PATH
	../extSDK/boost/stage/lib/cmake
)
```
Then find a package using a keyword `CONFIG`:
```
find_package(Boost CONFIG REQUIRED thread)
message(STATUS "Using boost ${Boost_VERSION}")
```
Now you can link certain components:
```
target_link_libraries(... Boost::thread)
```
