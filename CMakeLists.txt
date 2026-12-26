cmake_minimum_required(VERSION 3.25)

project(oak_mod_manager)

set(UNREALSDK_FLAVOUR OAK)
set(EXPLICIT_PYTHON_ARCH amd64)
set(EXPLICIT_PYTHON_VERSION 3.15.2)
set(EXPLICIT_PYTHON_HASH_BASE SHA256=d6da9c33a32cf111e1d52b91392c83ea6a808545b646e0557f66cb6d9ee76785)
set(EXPLICIT_PYTHON_HASH_TEST SHA256=45be5e50776e17d02af75ceb99dbea42a4feca985a447625cf61ad1ba602061c)
set(EXPLICIT_PYTHON_HASH_EMBEDDABLE SHA256=25d4648d45e5270180015e64ebee166106d3cc980c786a37f8e815e5f44984de)

add_subdirectory(libs/pyunrealsdk)

add_subdirectory(libs/pluginloader EXCLUDE_FROM_ALL)
set_target_properties(pluginloader_dsound PROPERTIES EXCLUDE_FROM_ALL 0)

pyunrealsdk_add_module(dialog_box src/bl3_mod_menu/native/dialog_box.cpp)
pyunrealsdk_add_module(options_getters src/bl3_mod_menu/native/options_getters.cpp)
pyunrealsdk_add_module(options_setup src/bl3_mod_menu/native/options_setup.cpp)
pyunrealsdk_add_module(options_transition src/bl3_mod_menu/native/options_transition.cpp)
pyunrealsdk_add_module(outer_menu src/bl3_mod_menu/native/outer_menu.cpp)

pyunrealsdk_add_module(keybinds src/keybinds/keybinds.cpp)

install(
    TARGETS
        pluginloader_dsound
    RUNTIME DESTINATION
        .exe_folder
)

install(
    TARGETS
        dialog_box
        options_getters
        options_setup
        options_transition
        outer_menu
    DESTINATION ${CMAKE_CURRENT_SOURCE_DIR}/src/bl3_mod_menu/native
)

install(
    TARGETS
        keybinds
    DESTINATION ${CMAKE_CURRENT_SOURCE_DIR}/src/keybinds/
)
