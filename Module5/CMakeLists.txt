cmake_minimum_required(VERSION 3.20)
project(PinjamLabM5 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(sqlite3 STATIC third_party/sqlite/sqlite3.c)
target_include_directories(sqlite3 PUBLIC third_party/sqlite)

include_directories(cpp/include)

add_executable(pinjamlab_app cpp/app/main.cpp)
target_link_libraries(pinjamlab_app PRIVATE sqlite3)

add_executable(exploit_demo tools/cpp/exploit_demo.cpp)
target_link_libraries(exploit_demo PRIVATE sqlite3)

add_executable(test_dao cpp/tests/test_dao.cpp)
target_link_libraries(test_dao PRIVATE sqlite3)

add_executable(test_injection cpp/tests/test_injection.cpp)
target_link_libraries(test_injection PRIVATE sqlite3)

add_executable(test_service_rules cpp/tests/test_service_rules.cpp)
target_link_libraries(test_service_rules PRIVATE sqlite3)