add_executable(mlcppx_tests
    test_vector.cpp
)

target_link_libraries(mlcppx_tests
    PRIVATE
        mlcppx
        GTest::gtest_main
)

include(GoogleTest)

gtest_discover_tests(mlcppx_tests)
