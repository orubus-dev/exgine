cmake_minimum_required(VERSION 3.20)
project(exgine VERSION 0.1.0 LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
option(EXGINE_BUILD_DEMO "Build the EXGINE desktop demo" ON)
option(EXGINE_BUILD_TESTS "Build the EXGINE test suite" ON)
option(EXGINE_BUILD_TOOLS "Build EXGINE content/package tools" ON)
option(EXGINE_BUILD_ART_RESOURCES "Build EXGINE test 3D art resources" ON)
add_library(exgine_core
    src/diagnostic.cpp src/ir.cpp src/world.cpp src/open_world.cpp src/world_render.cpp src/performance.cpp src/mobile.cpp src/asset.cpp src/import.cpp src/gltf.cpp src/asset_runtime.cpp src/gpu_residency.cpp
    src/token.cpp src/lexer.cpp src/parser.cpp src/semantic.cpp src/compiler.cpp src/runtime_clean.cpp src/engine.cpp src/editor.cpp
    src/geometry.cpp src/character.cpp src/material.cpp src/texture.cpp src/material_pipeline.cpp src/resources.cpp src/scene.cpp src/lighting.cpp src/render.cpp src/shaders.cpp src/gpu.cpp
    src/building.cpp src/vehicle.cpp src/vehicle_dynamics.cpp src/physics.cpp src/gameplay.cpp src/animation.cpp src/exanimation.cpp src/exsound.cpp src/runtime_exaudio.cpp src/android.cpp src/environment.cpp src/game.cpp src/production_runtime_fixed.cpp src/production_runtime_tail.cpp src/high_fidelity.cpp src/frontier.cpp src/asset_pipeline.cpp src/advanced_physics.cpp src/world_high_fidelity.cpp src/aaa.cpp src/playable.cpp src/nextgen.cpp src/showcase_game.cpp src/android_audio.cpp src/scale_runtime.cpp)
target_include_directories(exgine_core PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)
target_compile_features(exgine_core PUBLIC cxx_std_20)
target_compile_options(exgine_core PRIVATE $<$<CXX_COMPILER_ID:GNU,Clang>:-Wall;-Wextra;-Wpedantic> $<$<CXX_COMPILER_ID:MSVC>:/W4>)
if(ANDROID)
  target_compile_definitions(exgine_core PUBLIC __ANDROID__=1)
  target_link_libraries(exgine_core PUBLIC EGL GLESv3 android aaudio)
endif()
if(EXGINE_BUILD_TOOLS AND NOT ANDROID)
  add_executable(exgpack tools/exgpack.cpp)
  target_link_libraries(exgpack PRIVATE exgine_core)

  add_executable(exgart tools/exgart.cpp)
  target_link_libraries(exgart PRIVATE exgine_core)

  if(EXGINE_BUILD_ART_RESOURCES)
    set(EXGINE_ART_OUTPUT_DIR "${CMAKE_CURRENT_BINARY_DIR}/generated_art")
    set(EXGINE_TEST_CAR_OBJ "${EXGINE_ART_OUTPUT_DIR}/exworld_test_car.obj")
    set(EXGINE_TEST_CAR_MTL "${EXGINE_ART_OUTPUT_DIR}/exworld_test_car.mtl")

    add_custom_command(
      OUTPUT
        "${EXGINE_TEST_CAR_OBJ}"
        "${EXGINE_TEST_CAR_MTL}"
      COMMAND ${CMAKE_COMMAND} -E make_directory "${EXGINE_ART_OUTPUT_DIR}"
      COMMAND $<TARGET_FILE:exgart>
        "${CMAKE_CURRENT_SOURCE_DIR}/tests/art_resource/exworld_test_car.exart"
        "${EXGINE_TEST_CAR_OBJ}"
        "${EXGINE_TEST_CAR_MTL}"
      DEPENDS
        exgart
        "${CMAKE_CURRENT_SOURCE_DIR}/tests/art_resource/exworld_test_car.exart"
      VERBATIM
    )

    add_custom_target(exgine_art_resources ALL
      DEPENDS
        "${EXGINE_TEST_CAR_OBJ}"
        "${EXGINE_TEST_CAR_MTL}"
    )
  endif()
endif()
if(EXGINE_BUILD_DEMO)
  add_executable(exgine_demo examples/hello_world.cpp)
  target_link_libraries(exgine_demo PRIVATE exgine_core)
endif()
if(EXGINE_BUILD_TESTS)
  enable_testing()
  function(exgine_add_test target source)
    add_executable(${target} ${source})
    target_link_libraries(${target} PRIVATE exgine_core)
    target_compile_options(${target} PRIVATE $<$<CXX_COMPILER_ID:GNU,Clang>:-UNDEBUG> $<$<CXX_COMPILER_ID:MSVC>:/UNDEBUG>)
    add_test(NAME ${target} COMMAND ${target})
  endfunction()
  exgine_add_test(exgine_core_tests tests/core_tests.cpp)
  exgine_add_test(exgine_physics_tests tests/physics_tests.cpp)
  exgine_add_test(exgine_physics_phase10_tests tests/physics_phase10_tests.cpp)
  exgine_add_test(exgine_gameplay_phase11_tests tests/gameplay_phase11_tests.cpp)
  exgine_add_test(exgine_open_world_phase12_tests tests/open_world_phase12_tests.cpp)
  exgine_add_test(exgine_performance_phase13_tests tests/performance_phase13_tests.cpp)
  exgine_add_test(exgine_editor_phase14_tests tests/editor_phase14_tests.cpp)
  exgine_add_test(exgine_gpu_phase15_tests tests/gpu_phase15_tests.cpp)
  exgine_add_test(exgine_animation_phase16_tests tests/animation_phase16_tests.cpp)
  exgine_add_test(exgine_animation_phase16_runtime_tests tests/animation_phase16_runtime_tests.cpp)
  exgine_add_test(exgine_gpu_animation_phase17_tests tests/gpu_animation_phase17_tests.cpp)
  exgine_add_test(exgine_android_phase18_tests tests/android_phase18_tests.cpp)
  exgine_add_test(exgine_mobile_phase19_tests tests/mobile_phase19_tests.cpp)
  exgine_add_test(exgine_asset_phase20_tests tests/asset_phase20_tests.cpp)
  exgine_add_test(exgine_import_phase21_tests tests/import_phase21_tests.cpp)
  exgine_add_test(exgine_asset_runtime_phase22_tests tests/asset_runtime_phase22_tests.cpp)
  exgine_add_test(exgine_import_phase23_tests tests/import_phase23_tests.cpp)
  exgine_add_test(exgine_gpu_residency_phase24_tests tests/gpu_residency_phase24_tests.cpp)
  exgine_add_test(exgine_world_render_bridge_tests tests/world_render_bridge_tests.cpp)
  exgine_add_test(exgine_environment_phase26_tests tests/environment_phase26_tests.cpp)
  exgine_add_test(exgine_game_phase25_tests tests/game_phase25_tests.cpp)
  exgine_add_test(exgine_production_phase27_36_tests tests/production_phase27_36_tests.cpp)
  exgine_add_test(exgine_vehicle_dynamics_phase27_tests tests/vehicle_dynamics_phase27_tests.cpp)
  exgine_add_test(exgine_high_fidelity_phase37_53_tests tests/high_fidelity_phase37_53_tests.cpp)
  exgine_add_test(exgine_frontier_phase54_60_tests tests/frontier_phase54_60_tests.cpp)
  exgine_add_test(exgine_asset_pipeline_phase27_tests tests/asset_pipeline_phase27_tests.cpp)
  exgine_add_test(exgine_advanced_physics_phase2_tests tests/advanced_physics_phase2_tests.cpp)
  exgine_add_test(exgine_world_high_fidelity_tests tests/world_high_fidelity_tests.cpp)
  exgine_add_test(exgine_material_pipeline_phase4_tests tests/material_pipeline_phase4_tests.cpp)
  exgine_add_test(exgine_aaa_phase61_70_tests tests/aaa_phase61_70_tests.cpp)
  exgine_add_test(exgine_playable_phase71_80_tests tests/playable_phase71_80_tests.cpp)
  exgine_add_test(exgine_nextgen_phase81_94_tests tests/nextgen_phase81_94_tests.cpp)
  exgine_add_test(exgine_excontent_phase95_tests tests/excontent_phase95_tests.cpp)
  exgine_add_test(exgine_scale_runtime_tests tests/scale_runtime_tests.cpp)
  add_executable(exgine_showcase examples/showcase/main.cpp)
  target_link_libraries(exgine_showcase PRIVATE exgine_core)
  add_executable(exgine_showcase_integration_tests tests/showcase_integration_tests.cpp)
  target_link_libraries(exgine_showcase_integration_tests PRIVATE exgine_core)
  add_test(NAME exgine_showcase_integration_tests COMMAND exgine_showcase_integration_tests)
endif()
