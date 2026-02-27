cmake_minimum_required(VERSION 3.16.3...3.19.7 FATAL_ERROR)

project(Guidelet)

set(CMAKE_CXX_STANDARD "17")

find_package(Slicer REQUIRED)
include(${Slicer_USE_FILE})

if(NOT Slicer_QTSCRIPTEDMODULES_LIB_DIR)
  set(Slicer_QTSCRIPTEDMODULES_LIB_DIR
    "lib/Slicer-${Slicer_VERSION}/qt-scripted-modules")
endif()
if(NOT Slicer_INSTALL_QTSCRIPTEDMODULES_LIB_DIR)
  set(Slicer_INSTALL_QTSCRIPTEDMODULES_LIB_DIR
    "lib/Slicer-${Slicer_VERSION}/qt-scripted-modules")
endif()

#-----------------------------------------------------------------------------
set(MODULE_NAME Guidelet)

#-----------------------------------------------------------------------------
set(MODULE_PYTHON_SCRIPTS
  GuideletLoadable.py
  __init__.py
  ${MODULE_NAME}Lib/__init__.py
  ${MODULE_NAME}Lib/UltraSound.py
  ${MODULE_NAME}Lib/Guidelet.py
  )

set(MODULE_PYTHON_RESOURCES
  ${MODULE_NAME}Lib/Resources/Icons/${MODULE_NAME}.png
  ${MODULE_NAME}Lib/Resources/Icons/icon_Record.png
  ${MODULE_NAME}Lib/Resources/Icons/icon_Stop.png
  ${MODULE_NAME}Lib/Resources/StyleSheets/DefaultStyle.qss
  )

#-----------------------------------------------------------------------------
slicerMacroBuildScriptedModule(
  NAME ${MODULE_NAME}
  SCRIPTS ${MODULE_PYTHON_SCRIPTS}
  RESOURCES ${MODULE_PYTHON_RESOURCES}
  #WITH_GENERIC_TESTS # TODO: enable this when module directories are properly added in the slicerMacroBuildScriptedModule macro
  WITH_SUBDIR
  )

#-----------------------------------------------------------------------------
if(BUILD_TESTING)

  # Register the unittest subclass in the main script as a ctest.
  # Note that the test will also be available at runtime.
  slicer_add_python_unittest(SCRIPT ${MODULE_NAME}.py)

  # Additional build-time testing
  add_subdirectory(Testing)
endif()
