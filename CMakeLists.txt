cmake_minimum_required(VERSION 3.22)

project(k4SimDelphes LANGUAGES CXX)

#--- Declare options -----------------------------------------------------------

option(BUILD_PYTHIA_READER "Build the EDM4hep plugin for Gaudi" ON)
option(BUILD_EVTGEN_READER "Build the DELPHES plugin for Gaudi" ON)
option(BUILD_HEPMC_READER "Build the DELPHES plugin for Gaudi" ON)
option(BUILD_FRAMEWORK "Build the DELPHES plugin for Gaudi" ON)
option(K4SIMDELPHES_DOCUMENTATION "Whether or not to create doxygen doc target." OFF)
option(USE_EXTERNAL_CATCH2 "If off, build the catch2 unittest framework locally" ON)

#--- Declare project version --------------------------------------------------
SET( ${PROJECT_NAME}_VERSION_MAJOR 0 )
SET( ${PROJECT_NAME}_VERSION_MINOR 10 )
SET( ${PROJECT_NAME}_VERSION_PATCH 0 )

SET( ${PROJECT_NAME}_VERSION
  "${${PROJECT_NAME}_VERSION_MAJOR}.${${PROJECT_NAME}_VERSION_MINOR}.${${PROJECT_NAME}_VERSION_PATCH}" )

#-- Use GNU-style hierarchy for installing build products ----------------------
include(GNUInstallDirs)

include(cmake/Key4hepConfig.cmake)

#--- add version files ---------------------------------------------------------
configure_file(${PROJECT_SOURCE_DIR}/k4SimDelphesVersion.h
               ${PROJECT_BINARY_DIR}/k4SimDelphesVersion.h )
install(FILES ${PROJECT_BINARY_DIR}/k4SimDelphesVersion.h
  DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/k4SimDelphes )


#--- add CMake infrastructure --------------------------------------------------
set(CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR}/cmake)
include(cmake/k4SimDelphesCreateConfig.cmake)

#--- add license files ---------------------------------------------------------
install(FILES ${CMAKE_CURRENT_SOURCE_DIR}/LICENSE
              DESTINATION ${CMAKE_INSTALL_DOCDIR})

#--- enable unit testing capabilities ------------------------------------------
include(CTest)

#--- target for Doxygen documentation ------------------------------------------
if(K4SIMDELPHES_DOCUMENTATION)
  include(cmake/k4SimDelphesDoxygen.cmake)
endif()


#--- Non-optional Dependencies ------------------------------------------------
find_package(Delphes REQUIRED)
find_package(podio 1.10 REQUIRED)
find_package(EDM4HEP REQUIRED)
find_package(ROOT REQUIRED)

# Detect whether Delphes uses ReadEvent (new) or ReadBlock (old)
# ReadEvent was introduced in Delphes 3.5.2pre01.
# Delphes doesn't export a version so checking for the existence of ReadEvent is the only way to detect this.
file(STRINGS "${DELPHES_INCLUDE_DIR}/classes/DelphesHepMC2Reader.h"
     _delphes_hepmcreader_content REGEX "ReadEvent")
if(_delphes_hepmcreader_content)
  message(STATUS "Delphes: using ReadEvent API (new)")
  add_compile_definitions(DELPHES_HAS_READ_EVENT)
else()
  message(STATUS "Delphes: using ReadBlock API (old)")
endif()

#--- optional dependencies
if(BUILD_PYTHIA_READER OR BUILD_EVTGEN_READER)
  find_package(Pythia8 REQUIRED)

  if(BUILD_EVTGEN_READER)
    if(PYTHIA8_VERSION VERSION_LESS 300)
      message("ERROR: Cannot build EVTGEN Reader. PYTHIA8300 or newer required. ")
    endif()

    find_package(EvtGen REQUIRED)
  endif()
endif()

#--- Code Sub-directories -----------------------------------------------------
add_subdirectory(converter)
add_subdirectory(standalone)
add_subdirectory(examples)


if(BUILD_FRAMEWORK)
  find_package(Gaudi REQUIRED) # Do not depend on implicit find via k4FWCore
  find_package(k4FWCore 1.3 REQUIRED)
  if (BUILD_TESTING)
    find_package(k4Gen REQUIRED) # Finds Gaudi, etc. again
  endif()

  add_subdirectory(framework)
endif()

if(BUILD_TESTING)
  option(BUILD_UNITTESTS "Build the unittest for k4SimDelphes" ON)
  if(BUILD_UNITTESTS)
    if(USE_EXTERNAL_CATCH2)
      find_package(Catch2 3.5.0 REQUIRED)
    endif()
  endif()

  add_subdirectory(tests)
endif()


#--- create uninstall target ---------------------------------------------------
include(cmake/k4SimDelphesUninstall.cmake)
