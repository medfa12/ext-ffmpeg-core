if (NOT DEFINED FFMPEG_CORE_NAME)
	set(FFMPEG_CORE_NAME ffmpeg)
endif()

add_library(${FFMPEG_CORE_NAME} INTERFACE)

target_include_directories(${FFMPEG_CORE_NAME} INTERFACE "${CMAKE_CURRENT_SOURCE_DIR}/include")

# Detect OS
if (WIN32 AND NOT MINGW)
	set(FFMPEG_PREBUILTS_NAME "ffmpeg-windows")
elseif (APPLE)
	set(FFMPEG_PREBUILTS_NAME "ffmpeg-macos")
elseif (UNIX)
	set(FFMPEG_PREBUILTS_NAME "ffmpeg-linux")
elseif (MINGW)
	set(FFMPEG_PREBUILTS_NAME "ffmpeg-mingw")
else ()
	message(FATAL_ERROR "Unsupported OS.")
endif ()

# Detect Architecture
if(NOT DEFINED ARCHITECTURE)
	message(FATAL_ERROR "ARCHITECTURE variable is not set up")
elseif (ARCHITECTURE STREQUAL "x86_64")
	set(FFMPEG_PREBUILTS_NAME "${FFMPEG_PREBUILTS_NAME}-x64.zip")
elseif(ARCHITECTURE STREQUAL "arm64")
	set(FFMPEG_PREBUILTS_NAME "${FFMPEG_PREBUILTS_NAME}-arm64.zip")
elseif(APPLE AND "x86_64" IN_LIST ARCHITECTURE AND "arm64" IN_LIST ARCHITECTURE) # macOS universal
	set(FFMPEG_PREBUILTS_NAME "${FFMPEG_PREBUILTS_NAME}-universal.zip")
else ()
	message(FATAL_ERROR "Unsupported architecture.")
endif()

# The local fork only changes consumer link metadata; its binary payload still
# comes from the upstream source release below. Keep that release identity
# explicit so downstream commits do not silently request a non-existent asset.
set(FFMPEG_PREBUILTS_SHA "94dde08" CACHE STRING
	"ext-ffmpeg-core release tag used for prebuilt archives")
set(FFMPEG_PREBUILTS_REPOSITORY "shadps4-emu/ext-ffmpeg-core" CACHE STRING
	"GitHub repository that publishes ext-ffmpeg-core prebuilt archives")

# Download prebuilt ffmpeg
set(FFMPEG_ZIP_PATH "${CMAKE_BINARY_DIR}/externals/ffmpeg-${FFMPEG_PREBUILTS_SHA}.zip")
if(NOT EXISTS "${FFMPEG_ZIP_PATH}")
	message(STATUS "Downloading FFMPEG prebuilts...")
	file(DOWNLOAD https://github.com/${FFMPEG_PREBUILTS_REPOSITORY}/releases/download/${FFMPEG_PREBUILTS_SHA}/${FFMPEG_PREBUILTS_NAME}
			"${FFMPEG_ZIP_PATH}" SHOW_PROGRESS
			STATUS FILE_STATUS)
	list(GET FILE_STATUS 0 STATUS_CODE)
	if (NOT STATUS_CODE EQUAL 0)
		file(REMOVE "${FFMPEG_ZIP_PATH}") # CMake create 0 byte file even if URL is invalid. So need to delete it.
		message(FATAL_ERROR
			"No FFMPEG prebuilt found for release ${FFMPEG_PREBUILTS_SHA} in ${FFMPEG_PREBUILTS_REPOSITORY}")
	endif()
endif()

set(FFMPEG_LIB_PATH "${CMAKE_BINARY_DIR}/externals/ffmpeg-${FFMPEG_PREBUILTS_SHA}/lib")
if(NOT EXISTS "${FFMPEG_LIB_PATH}")
	file(MAKE_DIRECTORY "${FFMPEG_LIB_PATH}")
	execute_process(COMMAND ${CMAKE_COMMAND} -E tar xzf "${FFMPEG_ZIP_PATH}"
		WORKING_DIRECTORY "${FFMPEG_LIB_PATH}")
endif()

set(LIB_PREFIX "lib")
set(LIB_EXT "a")
if (WIN32 AND NOT MINGW)
	set(LIB_PREFIX "")
	set(LIB_EXT "lib")
	target_link_libraries(${FFMPEG_CORE_NAME} INTERFACE
		"psapi;strmiids;uuid;oleaut32;shlwapi;ws2_32;ole32;user32;bcrypt")
elseif (APPLE)
	target_link_libraries(${FFMPEG_CORE_NAME} INTERFACE
		"-framework CoreServices" "-framework CoreFoundation" "-framework AudioUnit"
		"-framework AudioToolbox" "-framework CoreAudio" "-framework CoreMedia"
		"-framework VideoToolbox" "-framework CoreVideo" "-framework Security")
endif ()

target_link_libraries(${FFMPEG_CORE_NAME} INTERFACE
	"${FFMPEG_LIB_PATH}/${LIB_PREFIX}avformat.${LIB_EXT}"
	"${FFMPEG_LIB_PATH}/${LIB_PREFIX}avcodec.${LIB_EXT}"
	"${FFMPEG_LIB_PATH}/${LIB_PREFIX}swscale.${LIB_EXT}"
	"${FFMPEG_LIB_PATH}/${LIB_PREFIX}avutil.${LIB_EXT}"
	"${FFMPEG_LIB_PATH}/${LIB_PREFIX}avfilter.${LIB_EXT}"
	"${FFMPEG_LIB_PATH}/${LIB_PREFIX}swresample.${LIB_EXT}")

# The Windows prebuilts take their entropy from BCryptGenRandom (libavutil/random_seed.c), so
# libavutil needs bcrypt. Declaring it on this interface target keeps it after the ffmpeg archives
# on the link line, which GNU ld requires; naming it on the consumer instead leaves bcrypt already
# discarded by the time libavutil is scanned.
if (WIN32)
	target_link_libraries(${FFMPEG_CORE_NAME} INTERFACE bcrypt)
endif ()
