The unit tests for GrocerEase have been written in Google Test (GTest). Our goal here was to isolate the components for our program and test them individually through test cases. The decision of using GTest among the variety of options available in the industry (e.g., Boost testing Framework, MSTest, etc.) was based on the accessibility and simplicity that GTest is known for in C++ Software Development Projects. 

## Dependencies
Our code is primarily built and developed for the [`Raspberry Pi OS`](https://www.raspberrypi.com/software/). Though, GTest libraries are needed to be installed (from the source).

## Installation
The libraries for GTest are installed with our main project Cmake file(`CMakeLists.txt`), though it can also be installed by running this command:
```bash
sudo apt-get install libgtest-dev
```
## Testing
1. Now to start the testing in the repository root folder navigate to the path as shown below:
```bash
cd test/build
```

2. The appropriate `CMakeLists.txt` file has already been added to the `test` folder, so you can directly start with
```bash
cmake ..
```

3. After the successful build of cmake, we can start testing by performing:
```bash
make && ./test
```

## Output
The output should show you a successful pass of test for `ComputeAngle.cpp` file, an example of which is shown below in the screenshot.

![Screenshot from 2022-04-19 15-53-46](https://user-images.githubusercontent.com/31875086/164113822-b06b3ae7-ba59-4a4f-81e2-f77890c8a700.png)

