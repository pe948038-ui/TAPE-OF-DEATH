cmake_minimum_required(VERSION 3.22)
project(TapeOfDeath VERSION 1.0.0 LANGUAGES C CXX)
set(CMAKE_CXX_STANDARD 17)
include(FetchContent)
FetchContent_Declare(JUCE GIT_REPOSITORY https://github.com/juce-framework/JUCE.git GIT_TAG 9.0.6)
FetchContent_MakeAvailable(JUCE)
juce_add_plugin(TapeOfDeath PRODUCT_NAME "TAPE OF DEATH" COMPANY_NAME "TapeOfDeath"
  PLUGIN_MANUFACTURER_CODE Tpod PLUGIN_CODE Tape FORMATS VST3 Standalone VST3_CATEGORIES Fx Distortion)
juce_add_binary_data(Assets SOURCES Resources/panel.png)
target_sources(TapeOfDeath PRIVATE Source/Plugin.cpp)
target_compile_definitions(TapeOfDeath PUBLIC JUCE_WEB_BROWSER=0 JUCE_USE_CURL=0 JUCE_VST3_CAN_REPLACE_VST2=0)
target_link_libraries(TapeOfDeath PRIVATE Assets juce::juce_audio_utils juce::juce_dsp
  PUBLIC juce::juce_recommended_config_flags juce::juce_recommended_warning_flags)
