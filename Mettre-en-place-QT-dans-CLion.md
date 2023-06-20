# Mise en place de QT dans CLion
## Options CMake
La toolchain CMake à besoin de savoir ou trouver les fichier nécessaire pour la compilation.

Pour ceci il faut aller dans les paramètres de CLion sous "Build, Execution, Deployement" > "CMake"
![image](https://github.com/divtec-cejef/2023-JCO-Airtime/assets/75910757/e8554578-aca1-4269-907f-f8a4a3241f02)

Dans le champs d'option additionnel CMake, ajoutez le paramètre suivant :
-DCMAKE_PREFIX_PATH=C:/Qt/6.4.3/mingw_64/lib/cmake
![image](https://github.com/divtec-cejef/2023-JCO-Airtime/assets/75910757/df326bc8-4728-4a2b-93e7-ec5dbcc3eb3b)

Vérifiez que la version de QT du chemin correspond à la version installé.

## CMakeList.txt
A la racine du projet, CLion devrais avoir créé automatiquement un fichier appelé CMakeList.txt. Si ceci n'est pas le cas, créez le manuellement.

Dans ce fichier doivent se trouver les informations suivantes:
<code>cmake_minimum_required(VERSION 3.24)

set(UIS src/mainfrm.ui)

# Find Qt6
file(GLOB QT_INSTALL_PATH C:/Qt/6.*)

# Set the CMake module path
set(CMAKE_PREFIX_PATH ${QT_INSTALL_PATH}/mingw_64/lib/cmake)

# Iclude the current directory
set(CMAKE_INCLUDE_CURRENT_DIR ON)

# Set mingw path
set(ENV{Path} "${QT_INSTALL_PATH}/mingw_64/bin;$ENV{Path}")

# Set the C++ standard
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

# Set the project name
project(2023-JCO-Airtime LANGUAGES CXX)

# Plugins
find_package(Qt6 COMPONENTS
        Core
        Gui
        Widgets
        Network
        Multimedia
        REQUIRED)

# Folder of the source files
include_directories(src)

# List of the source files
add_executable(2023-JCO-Airtime
        src/2023-JCO-Airtime.pro
        src/gamecanvas.cpp src/gamecanvas.h
        src/gamecore.cpp src/gamecore.h
        src/gamescene.cpp src/gamescene.h
        src/gameview.cpp src/gameview.h
        src/main.cpp
        src/mainfrm.cpp src/mainfrm.h src/mainfrm.ui
        src/resources.cpp src/resources.h
        src/sprite.cpp src/sprite.h
        src/spritetickhandler.cpp src/spritetickhandler.h
        src/utilities.cpp src/utilities.h
        src/Player.cpp src/Player.h
        src/PhysicsEntity.cpp src/PhysicsEntity.h
        src/AdvancedCollisionSprite.cpp src/AdvancedCollisionSprite.h
        src/DirectionalEntityCollider.cpp src/DirectionalEntityCollider.h
        src/LevelLoader.cpp src/LevelLoader.h
        src/AnimatedSprite.cpp src/AnimatedSprite.h
        src/LevelTrigger.cpp src/LevelTrigger.h
        src/Collectible.cpp src/Collectible.h
        src/DashRefill.cpp src/DashRefill.h
        src/Particle.cpp src/Particle.h
        src/MovingPlatform.cpp src/MovingPlatform.h src/Menu.cpp src/Menu.h)

# Link the libraries
target_link_libraries(2023-JCO-Airtime
        Qt::Core
        Qt::Gui
        Qt6::Widgets
        Qt6::Network
        Qt6::Multimedia
        )

# Import the plugins
qt_import_plugins(${PROJECT_NAME} INCLUDE Qt6::QSvgPlugin)

if (WIN32)
    set(DEBUG_SUFFIX)
    if (MSVC AND CMAKE_BUILD_TYPE MATCHES "Debug")
        set(DEBUG_SUFFIX "d")
    endif ()
    set(QT_INSTALL_PATH "${CMAKE_PREFIX_PATH}")
    if (NOT EXISTS "${QT_INSTALL_PATH}/bin")
        set(QT_INSTALL_PATH "${QT_INSTALL_PATH}/..")
        if (NOT EXISTS "${QT_INSTALL_PATH}/bin")
            set(QT_INSTALL_PATH "${QT_INSTALL_PATH}/..")
        endif ()
    endif ()
    if (EXISTS "${QT_INSTALL_PATH}/plugins/platforms/qwindows${DEBUG_SUFFIX}.dll")
        add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
                COMMAND ${CMAKE_COMMAND} -E make_directory
                "$<TARGET_FILE_DIR:${PROJECT_NAME}>/plugins/platforms/")
        add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
                COMMAND ${CMAKE_COMMAND} -E copy
                "${QT_INSTALL_PATH}/plugins/platforms/qwindows${DEBUG_SUFFIX}.dll"
                "$<TARGET_FILE_DIR:${PROJECT_NAME}>/plugins/platforms/")
    endif ()
    foreach (QT_LIB Core Gui Widgets Network Multimedia) # Copy the required Qt libraries
        add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
                COMMAND ${CMAKE_COMMAND} -E copy
                "${QT_INSTALL_PATH}/bin/Qt6${QT_LIB}${DEBUG_SUFFIX}.dll"
                "$<TARGET_FILE_DIR:${PROJECT_NAME}>")
    endforeach (QT_LIB)
endif ()
</code>