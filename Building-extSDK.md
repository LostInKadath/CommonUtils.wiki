# googletest
Clone the repo:
`git clone --recursive https://github.com/google/googletest.git`

Put the script below to `googletest` folder:
```
@echo off
set CMAKE_GENERATOR=Visual Studio 17 2022
set CMAKE_GENERATOR_PLATFORM=x64
call :build
set CMAKE_GENERATOR_PLATFORM=Win32
call :build
goto :eof

:build
set BUILD_DIR=%~dp0.build-%CMAKE_GENERATOR_PLATFORM%
set INSTALL_DIR=%~dp0%CMAKE_GENERATOR_PLATFORM%
cmake -S %~dp0 -B "%BUILD_DIR%" -Dgtest_force_shared_crt=ON -DCMAKE_INSTALL_PREFIX="%INSTALL_DIR%"
cmake --build "%BUILD_DIR%" --config Debug --target install
cmake --build "%BUILD_DIR%" --config Release --target install
rmdir /S /Q "%INSTALL_DIR%\lib\pkgconfig"
powershell -Command "(Get-Content '%INSTALL_DIR%/lib/cmake/GTest/GTestTargets.cmake').replace('IMPORTED)', 'IMPORTED GLOBAL)') | Set-Content '%INSTALL_DIR%/lib/cmake/GTest/GTestTargets.cmake'"
goto :eof
```

Run the script. You will get four new folders:
* `.build-Win32` and `.build-x64` -- temporary folders,
* `Win32` and `x64` -- target folders.

Now you can link with `googletest` in your _CMakeLists.txt_ like that:
```
math(EXPR TARGET_X64 "(${CMAKE_SIZEOF_VOID_P} * 8) / 64")
#set(TARGET_ARCH $<IF:${TARGET_X64},x64,Win32>)				# WTF? Why isn't this working?
if(TARGET_X64)
	set(TARGET_ARCH x64)
else()
	set(TARGET_ARCH Win32)
endif(TARGET_X64)

list(APPEND CMAKE_PREFIX_PATH
	../extSDK/googletest/${TARGET_ARCH}
)

find_package(GTest REQUIRED CONFIG)
message(STATUS "Using GTest ${GTest_VERSION}")
...
target_link_libraries(... GTest::gmock_main)
```

# boost
Clone the repo:
`git clone --recursive https://github.com/boostorg/boost.git`

Run two scripts from `boost` directory:
```
.\bootstrap.bat
.\b2
```

Now you can use `boost` folder as _Additional include directory_ and `boost\stage\lib` as _Additional library directory_.

Also you can link with `boost` in _CMakeLists.txt_:
```
target_include_directories(... ${Boost_INCLUDE_DIRS})
target_link_libraries(... ${Boost_LIBRARIES})
```
