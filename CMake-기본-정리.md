> 참고<br>
> [CMake Build System](https://goodgodgd.github.io/ian-flow/archivers/build-system)<br>
> [CMake 기초부터 활용까지](https://doitnow-man.tistory.com/entry/cmake-cmake-%EA%B8%B0%EC%B4%88-%EB%B6%80%ED%84%B0-%ED%99%9C%EC%9A%A9-%EA%B9%8C%EC%A7%80)<br>
> [C++ Project Structure and Cross-Platform Build With CMake](https://medium.com/swlh/c-project-structure-for-cmake-67d60135f6f5)

<br>

# Background

리눅스에서 사용하는 기본 컴파일러는 `gcc`(c++은 `g++`)이며 빌드 시스템은 `make`와 `cmake`를 사용한다. 이들의 관계는 다음과 같다.

- `gcc`: GNU Compiler Collection의 약자로, C/C++의 컴파일러이다.
- `make`: 여러 단계의 gcc 명령을 `Makefile`이라는 스크립트로 만들어 한번에 실행하게 하고 **Incremental Build를 지원**한다.
- `cmake`: 중간 단계를 일일이 지정해야 하는 복잡한 Makefile을 좀더 편리하게 만들어준다. 이를 위해 `CMakeLists.txt`라는 스크립트를 작성해야 한다.

<br>

# CMake Commands

## Fundamental Commands

### CMake 예약 변수

대부분 `CMAKE_`로 시작하며 `CMakeCache.txt`를 보면 어떤 변수들이 있는지 볼 수 있다.

- `CMAKE_CURRENT_SOURCE_DIR`
	- 소스 파일들을 찾을 디렉토리 경로
	- CMakeLists.txt 파일이 있는 경로가 기본값
- `CMAKE_INSTALL_PREFIX`
	- `make install`할 때 빌드 결과물이 복사될 경로
	- /usr/local이 기본값
- `CMAKE_PREFIX_PATH`
	- `find_package()` 등의 명령에서 외부 프로젝트를 검색할 경로
	- 어떤 프로젝트에서 다른 프로젝트의 라이브러리를 사용하고자 할 때 이 변수의 경로에서 하위 디렉토리까지 전부 검색
- `CMAKE_PROJECT_NAME`
	- 프로젝트의 이름
	- `project()`라는 명령어에서 설정
- `CMAKE_BUILD_TYPE`
	- 빌드 형상을 지정할 수 있는 변수
	- 대표적으로 Debug와 Release가 있음
- `CMAKE_CXX_COMPILER`
	- C++ 컴파일러를 지정
	- g++이 기본값, 다른 버전도 선택 가능
- `CMAKE_CXX_FLAGS`
	- C++ 컴파일 옵션을 지정
- `CMAKE_VERBOSE_MAKEFILE`
	- boolean 값
	- true일 경우, 빌드 과정의 모든 메시지를 출력

<br>

### 최소 버전 확인 /`CMAKE_MINIMUM_REQUIRED()`

외부 라이브러리를 이용하는 경우 해당 라이브러리의 `*.cmake` 파일에서 빌드 설정을 가져오는 경우가 많은데, 이때 서로의 cmake 버전이 어느정도 맞아야 한다. 버전별로 변수명이나 문법이 조금씩 다를 수 있기 때문이다.

통상적으로 CMakeLists.txt의 맨 위에 이 명령어를 사용한다. 현재 시스템에 설치된 cmake가 명시한 버전보다 낮으면 에러가 발생한다.

```cmake
# CMAKE_MINIMUM_REQUIRED(VERSION x.y.z.w)
CMAKE_MINIMUM_REQUIRED(VERSION 3.0)
```

<br>

### 프로젝트 이름 지정 /`PROJECT()`

`CMAKE_PROJECT_NAME` 변수에 이름을 지정한다. 버전도 함께 지정할 수 있다.

```cmake
# PROJECT("프로젝트명")
# PROJECT("CMakeProject")

# PROJECT("프로젝트명" VERSION 버전)
PROJECT("CMakeProject" VERSION 1.0)
```

<br>

### 문자열 출력 /`MESSAGE()`

Unity의 Debug.Log나 shell의 echo, printf 같이 문자열을 출력할 수 있다. 문자열 내에서 변수를 참조할 때는 `${VAR_NAME}` 형식을 사용한다.

```cmake
# MESSAGE("메시지")
MESSAGE("Project name: ${CMAKE_PROJECT_NAME}")
MESSAGE("Install dir: ${CMAKE_INSTALL_PREFIX}")
```

<br>

### 변수 정의 /`SET()`

`SET()` 명령어로 변수를 정의할 수 있다. 값이 여러 개인 경우 띄어쓰기로 구분한다.

```cmake
# SET(변수명 값)
SET(CMAKE_CXX_COMPILER g++)
SET(CMAKE_BUILD_TYPE Release)

# SET(리스트_변수명 원소 원소 원소 ...)
SET(SOURCE_FILES main.cpp foo.cpp bar.cpp)
SET(CMAKE_PREFIX_PATH /usr/lib /usr/local/lib)

MESSAGE("Set vars: ${CMAKE_BUILD_TYPE}, ${SOURCE_FILES}")
# Set vars: Release, main.cpp;foo.cpp;bar.cpp
```

리스트 변수는 내부적으로 `;` 로 구분하여 저장한다. 만일, 단일 값에 공백이 있다면 큰따옴표로 묶어준다. 

<br>

### 실행 파일 Target 추가 /`ADD_EXECUTABLE()`

빌드 결과물로 생성될 실행 파일과 실행 파일을 빌드하는데 필요한 소스 파일을 지정한다. 헤더는 코드를 분석해서 알아서 찾아주기 때문에 추가하지 않아도 된다. 

```cmake
# ADD_EXECUTABLE(실행파일명 소스1 소스2 ...)
# ADD_EXECUTABLE(myapp main.cpp foo.cpp bar.cpp)

SET(SOURCE_FILES main.cpp foo.cpp bar.cpp)
ADD_EXECUTABLE(myapp ${SOURCE_FILES})
```

<br>

## About Libraries

### 컴파일 옵션 설정 /`ADD_COMPILE_OPTIONS()`

`CMAKE_CXX_FLAGS`에 옵션 값을 넣어 컴파일 옵션을 설정할 수도 있지만 `ADD_COMPILE_OPTIONS()`를 사용할 수도 있다.

```cmake
# ADD_COMPILE_OPTIONS(옵션1 옵션2 옵션3 ...)
# SET(CMAKE_CXX_FLAGS "옵션1 옵션2 옵션3 ...")
ADD_COMPILE_OPTIONS(-Wall -std=c++14 -02 -fPIC)
```

예시로 사용된 옵션은 다음과 같다.
- `-Wall`
	- 컴파일 과정에서의 모든 경고를 출력
- `-std=c++14`
	- C++14 사용
- `-02`
	- 2단계 컴파일 최적화 사용
- `-fPIC`
	- **라이브러리를 만들 때 필요한 옵션**

다른 옵션에 대해서는 아래의 링크를 참고
> [GCC 옵션 정리](https://devanix.tistory.com/169)
> [GCC -fPIC option](https://stackoverflow.com/questions/5311515/gcc-fpic-option)

<br>

### 외부 라이브러리 검색 /`FIND_PACKAGE()`

`FIND_PACKAGE()`로 현재 프로젝트에서 사용할 외부 라이브러리를 검색할 수 있다. `<package-name>Config.cmake` 형식의 파일을 찾아 cmake로 실행한다. 필수 패키지의 경우 `REQUIRED` 옵션을 넣을 수 있고 이 옵션이 있는데도 찾지 못하면 에러가 난다. 보통 Makefile을 만들기 전 의존 패키지가 있는지 확인하는 용도로 사용한다.

자동으로 찾지 못했다면 경로를 직접 지정해야 한다. `FIND_PACKAGE(패키지명 PATH 경로)` 형식으로 지정할 수 있고 `CMAKE_PREFIX_PATH`로 지정할 수도 있다.

`FIND_PACKAGE()`를 실행하면 설정 파일(Config.cmake)의 디렉토리 경로를 **패키지명_DIR** 변수에 저장하고 설정 파일의 full path를 **패키지명_CONFIG** 변수에 저장한다.

```cmake
SET(CMAKE_PREFIX_PATH /opt/Qt5.12.3/5.12.3/gcc_64)
FIND_PACKAGE(Qt5Core REQUIRED)

MESSAGE("=== Find package(Qt5Core) generated Qt5Core_DIR=${Qt5Core_DIR}, Qt5Core_CONFIG=${Qt5Core_CONFIG}")
MESSAGE("=== Find package(Qt5Core) loaded Qt5Core_INCLUDE_DIRS=${Qt5Core_INCLUDE_DIRS}")

# === Find package(Qt5Core) generated Qt5Core_DIR=/usr/lib/x86_64-linux-gnu/cmake/Qt5Core, Qt5Core_CONFIG=/usr/lib/x86_64-linux-gnu/cmake/Qt5Core/Qt5CoreConfig.cmake
# === Find package(Qt5Core) loaded Qt5Core_INCLUDE_DIRS=/usr/include/x86_64-linux-gnu/qt5/;/usr/include/x86_64-linux-gnu/qt5/QtCore;/usr/lib/x86_64-linux-gnu/qt5//mkspecs/linux-g++
```

<br>

### 헤더 파일 경로 추가 /`INCLUDE_DIRECTORIES()`

헤더 파일을 검색할 경로를 추가한다. gcc 옵션의 `-I`에 해당한다. 만약 `<QtCore/QtCore>`이라는 헤더 파일이 필요하다면 QtCore라는 디렉토리가 위치한 경로를 `INCLUDE_DIRECTORIES()`로 추가해야 컴파일러가 찾을 수 있다.

> 시스템에 설치된 패키지의 경우 `INCLUDE_DIRECTORIES()` 없이 찾을 수 있다.

```cmake
# INCLUDE_DIRECTORIES("헤더파일경로")
INCLUDE_DIRECTORIES(${Qt5Core_INCLUDE_DIRS})
# INCLUDE_DIRECTORIES("${Qt5Core_DIR}/../../../include")
# INCLUDE_DIRECTORIES("/opt/Qt5.12.3/5.12.3/gcc_64/include")
```

<br>

### 라이브러리 링크 /`LINK_DIRECTORIES(), LINK_LIBRARIES()`

라이브러리 파일(`*.so, *.a`)을 프로젝트에 링크하는 명령어다. 우선, 쓰고자 하는 라이브러리가 위치한 경로를 `LINK_DIRECTORIES()`로 추가해야 라이브러리를 찾을 수 있다. 그 다음 `LINK_LIBRARIES()`로 링크할 라이브러리를 추가할 수 있다.

> 마찬가지로, 시스템에 설치된 패키지의 경우 `LINK_LIBRARIES()`를 하지 않아도 된다.<br>
> 보통 라이브러리 파일명은 `lib패키지명.so`로 되어있다. Qt5Core를 예로 들면 `libQt5Core.so`이다. `LINK_LIBRARIES()`를 할때는 앞뒤 형식을 빼고 이름(Qt5Core)만 쓴다.

```cmake
LINK_DIRECTORIES("${Qt5Core_DIR}/../..")
LINK_LIBRARIES(Qt5Core)
```

<br>

### 라이브러리 타겟 추가 /`ADD_LIBRARY()`

`ADD_EXECUTABLE()`이 실행파일을 만든다면 `ADD_LIBRARY()`는 라이브러리를 만드는 명령어다. 타겟 라이브러리 이름과 소스 파일을 지정하면 된다. 중간에 `SHARED`나 `STATIC` 옵션을 넣을 수 있다. 두 옵션의 역할은 다음과 같다.

- `SHARED`
	- 동적 라이브러리인 `*.so` 파일을 만든다.
	- 라이브러리의 동적 링크는 라이브러리 파일과 실행 파일이 **분리된 상태에서 필요에 따라 링크**된다는 뜻이다.
- `STATIC`
	- 정적 라이브러리인 `*.a` 파일을 만든다.
	- 라이브러리의 정적 링크는 실행 파일에 **라이브러리를 포함**시킨다는 뜻이다.

```cmake
# ADD_LIBRARY(타겟명 [SHARED|STATIC] 소스)

SET(OUTPUT_SHARED_LIB "${CMAKE_PROJECT_NAME}")
SET(OUTPUT_STATIC_LIB "${CMAKE_PROJECT_NAME}_stat")
ADD_LIBRARY(${OUTPUT_SHARED_LIB} SHARED myqt5.cpp)
ADD_LIBRARY(${OUTPUT_STATIC_LIB} STATIC myqt5.cpp)
```

<br>

### 타겟 속성 지정 /`SET_TARGET_PROPERTIES()`

시스템에 설치된 라이브러리를 보면 `lib패키지명.so.<version>` 형식으로 된 파일이 많다. 라이브러리 확장자에 버전을 넣고 `install`할 때 같이 복사되어야 할 헤더 파일을 지정하기 위해 `SET_TARGET_PROPERTIES()` 명령어를 사용한다.

> 지정할 수 있는 속성들에 대해서는 아래 링크 참고<br>
> [cmake-properties-v3.14](https://cmake.org/cmake/help/v3.14/manual/cmake-properties.7.html#properties-on-targets)

```cmake
SET_TARGET_PROPERTIES(${OUTPUT_SHARED_LIB} PROPERTIES VERSION ${PROJECT_VERSION} PUBLIC_HEADER myqt5.h)
SET_TARGET_PROPERTIES(${OUTPUT_STATIC_LIB} PROPERTIES VERSION ${PROJECT_VERSION} PUBLIC_HEADER myqt5.h)
```

<br>

### 특정 타겟에 라이브러리 링크 /`TARGET_LINK_LIBRARIES()`

`LINK_LIBRARIES()`와 기능은 같지만 특정 타겟을 위해서만 라이브러리를 링크할 수 있다. 여러 타겟에서 공통으로 쓰이는 라이브러리는 `LINK_LIBRARIES()`로 링크하고 특정 타겟에서만 쓰는 라이브러리는 `TARGET_LINK_LIBRARIES()`로 링크하는 것이 좋다.

```cmake
# TARGET_LINK_LIBRARIES(타겟명 lib1 lib2 ...)

SET(OUTPUT_EXEC "${CMAKE_PROJECT_NAME}_app")
ADD_EXECUTABLE(${OUTPUT_EXEC} main.cpp)
TARGET_LINK_LIBRARIES(${OUTPUT_EXEC} ${OUTPUT_SHARED_LIB})
```

<br>

### 설치 경로 설정 /`INSTALL()`

보통 라이브러리를 설치하는 과정은 다음과 같다.

1. github에서 라이브러리 소스를 다운로드한다.
2. `make` 명령어로 라이브러리 파일을 만든다.
3. `make install`을 실행하여 라이브러리를 시스템에 설치한다.

이때, 설치란 라이브러리를 다른 곳에서도 쓸 수 있도록 소스 파일을 제외한 바이너리와 헤더 파일들을 다른 곳으로 복사하는 것을 말한다. 설치할 경로는 `CMAKE_INSTALL_PREFIX` 변수로 지정한다.

```cmake
# INSTALL(TARGETS 타겟1 타겟2 ...
		  RUNTIME DESTINATION 실행파일_경로
		  LIBRARY DESTINATION 동적라이브러리_경로
		  ARCHIVE DESTINATION 정적라이브러리_경로
		  PUBLIC_HEADER DESTINATION 헤더파일_경로)
INSTALL(TARGETS ${OUTPUT_SHARED_LIB} ${OUTPUT_STATIC_LIB} ${OUTPUT_EXEC}
		RUNTIME DESTINATION bin
		LIBRARY DESTINATION lib
		ARCHIVE DESTINATION lib
		PUBLIC_HEADER DESTINATION include)
```

`INSTALL()` 명령어의 인자는 다음과 같다.

- `TARGETS`
	- 설치할 타겟들을 공백으로 구분하여 입력
- `RUNTIME DESTINATION`
	- 실행 파일이 복사될 디렉토리 지정
- `LIBRARY DESTINATION`
	- SHARED 라이브러리 파일이 복사될 디렉토리 지정
- `ARCHIVE DESTINATION`
	- STATIC 라이브러리 파일이 복사될 디렉토리 지정
- `PUBLIC_HEADER DESTINATION`
	- `SET_TARGET_PROPERTIES()`에서 지정한 PUBLIC_HEADER 파일을 복사할 디렉토리 지정

`INSTALL()`에서 지정한 경로는 모두 `CMAKE_INSTALL_PREFIX`에 대한 **상대 경로**다. 파일의 종류에 따라 저장될 디렉토리의 이름은 위와 같이 관습적으로 지정되어 있으니 가급적 저대로 쓰는 것이 좋다.