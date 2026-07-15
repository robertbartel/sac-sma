cmake_minimum_required(VERSION 3.12)
project(sac-sma VERSION 1.0.1 DESCRIPTION "OWP NextGen Sac-SMA Implementation")
enable_language( Fortran )

# A numeric verbosity level can be set for debug/info output printed during execution, controlling the
# SAC_DEBUG preprocessor macro used to gate print statements in the source (with '>=' logic).
# 0: Nothing (only errors/warnings still print)
# 1: Model info (from source code)
# 2: BMI/driver info (e.g. run orchestration)
# Use 1 by default when build type is "Debug"
if (NOT DEFINED DEBUG_VERBOSITY AND "${CMAKE_BUILD_TYPE}" STREQUAL "Debug")
    set(DEBUG_VERBOSITY 1)
    # Use 0 by default for any build types other than "Debug"
elseif (NOT DEFINED DEBUG_VERBOSITY)
    set(DEBUG_VERBOSITY 0)
    # Catch any "ON" or equivalent, excluding all integers other than "1" (which we want to handle separately)
elseif (${DEBUG_VERBOSITY} AND NOT ${DEBUG_VERBOSITY} GREATER "1" AND NOT ${DEBUG_VERBOSITY} LESS_EQUAL "0")
    set(DEBUG_VERBOSITY 1)
    # Should catch any other values except an integer greater than 1 (which we want to use directly)
elseif (NOT ${DEBUG_VERBOSITY} GREATER "1")
    set(DEBUG_VERBOSITY 0)
endif ()
# While not an explicit condition, DEBUG_VERBOSITY is left alone if set to some integer greater than 1

add_compile_definitions(SAC_DEBUG=${DEBUG_VERBOSITY})

if (DEFINED ISO_C_FORTRAN_BMI_PATH)
   if (NOT IS_DIRECTORY ${ISO_C_FORTRAN_BMI_PATH})
         message(FATAL_ERROR "Provided CMake option 'ISO_C_FORTRAN_BMI_PATH' is not a valid directory!")
    endif ()
else ()
   # Do this so we can default to ../iso_c_fortran_bmi for bindings if that directory exists
   set(ISO_C_FORTRAN_BMI_PATH "${CMAKE_CURRENT_LIST_DIR}/../iso_c_fortran_bmi")
endif ()

# TODO: (later) need to figure out the proper analogous compiler settings for -Wall in Intel and nv compilers
if ("${CMAKE_Fortran_COMPILER_ID}" MATCHES "Intel|IntelLLVM")
    add_compile_options(-cpp -fp-model=strict)
elseif ("${CMAKE_Fortran_COMPILER_ID}" MATCHES "GNU")
    add_compile_options(-cpp -Wall -fcheck=bounds -ffree-line-length-none -frounding-math -fno-fast-math)
elseif ("${CMAKE_Fortran_COMPILER_ID}" MATCHES "NVIDIA" OR "${CMAKE_Fortran_COMPILER_ID}" MATCHES "NVHPC")
        add_compile_options(${SAC_LIB_NAME_CMAKE} -Kieee -Mbackslash -Mpreprocess)
endif ()

#### Add variables for individual libraries that are used withing the *.pc.in files
# sac-sma
set(SAC_LIB_NAME_CMAKE sacbmi)
set(SAC_STANDALONE_EXE_NAME sac)
set(SAC_LIB_DESC_CMAKE "External Sac-SMA Shared Library")
set(PARENT_SOURCE_DIR ${CMAKE_CURRENT_LIST_DIR}/src/)
set(BMI_SOURCES_DIR ${PARENT_SOURCE_DIR}/bmi/)
set(DRIVER_SOURCE_DIR ${PARENT_SOURCE_DIR}/driver/)
set(MODEL_SOURCE_DIR ${PARENT_SOURCE_DIR}/sac/)
set(SHARE_SOURCE_DIR ${PARENT_SOURCE_DIR}/share/)

# Create variables with the source files needed in different contexts
set(BMI_SOURCES "src/bmi/bmi.f90" "src/bmi/bmi_sac.f90")
set(MODEL_SOURCES "src/sac/ex_sac1.f90" "src/sac/sac1.f90" "src/sac/sac_data_mod.f90")
set(DRIVER_SOURCES "src/driver/driver_bmi.f90")
set(SHARE_SOURCES "src/share/constants.f90" "src/share/dateTimeUtilsModule.f90" "src/share/derivedType.f90"
        "src/share/forcingType.f90" "src/share/ioModule.f90" "src/share/modelVarType.f90"
        "src/share/namelistModule.f90" "src/share/nrtype.f90" "src/share/parametersType.f90"
        "src/share/runInfoType.f90" "src/share/runSac.f90"
)

add_executable(${SAC_STANDALONE_EXE_NAME} ${MODEL_SOURCES} ${BMI_SOURCES} ${DRIVER_SOURCES} ${SHARE_SOURCES})
if (IS_DIRECTORY ${ISO_C_FORTRAN_BMI_PATH})
   if (WIN32)
      message(WARNING "Currently shared library target is not supported on Windows platforms.")
   else ()
      add_subdirectory(${ISO_C_FORTRAN_BMI_PATH} ${CMAKE_BINARY_DIR}/iso_c_bmi)
      add_library(${SAC_LIB_NAME_CMAKE} SHARED ${BMI_SOURCES} ${MODEL_SOURCES} ${DRIVER_SOURCES} ${SHARE_SOURCES})
      target_compile_definitions(${SAC_LIB_NAME_CMAKE} PUBLIC BMI_ACTIVE NGEN_FORCING_ACTIVE NGEN_OUTPUT_ACTIVE NGEN_ACTIVE)
      target_compile_options(${SAC_LIB_NAME_CMAKE} PUBLIC -fPIC)
      target_link_libraries(${SAC_LIB_NAME_CMAKE} PUBLIC iso_c_bmi)
      set_target_properties(${SAC_LIB_NAME_CMAKE} PROPERTIES VERSION ${PROJECT_VERSION})
   endif ()
endif ()
