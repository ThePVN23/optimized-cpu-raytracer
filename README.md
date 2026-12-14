## **Project Description** : 

Ray Tracing on CPU/ GPU 

## **Steps Taken (CPU):** 

I followed Peter Shirley's Ray Tracing in One Weekend implementation from scratch. The core workflow included: building a camera model with configurable field of view and defocus blur, ‑ implementing ray sphere intersection using the quadratic formula, and creating material classes (lambertian diffuse, metal with fuzz, dielectric/glass with refraction). I extended the book’s ‑ ‑ original code with a progressive column by column renderer that displays the image in real time using Windows GDI. The scene consists of a large ground sphere, a 22x22 grid of randomly jittered small spheres (diffuse, metal, glass; any that would overlap the metal sphere are skipped), and three larger spheres at positions (-4,1,0), (0,1,0), and (4,1,0). The renderer uses recursive ray bounces, Monte Carlo sampling (10 samples per pixel), and a depth limit of 20. On non-Windows platforms the GUI is unavailable, so the image is written to standard output as a PPM file instead (e.g. `./InOneWeekend > image.ppm`). 

## **Challenges (CPU)** : 

The most difficult part was not the ray tracing math but the environment setup. Compiling the code on Windows with MinGW and CMake required solving path issues, linker errors, and character set mismatches (Unicode vs ANSI). Getting the progressive GUI window to display ‑ correctly involved debugging DIB sections, channel order (BGRA vs RGB), and anti aliasing scaling. I also struggled with balancing render speed versus visual quality while keeping the code clean and modular. The Windows GDI code had to run without hanging the UI, requiring a proper message pump. I also had to learn C++ from scratch to understand this project, but it wasn’t too terrible because I had prior experience in C, so I was able to catch on pretty quickly 

## **Results (CPU)** : 
![alt text](CPU.png)

Requirements: 

- Windows 11 

- mingw (simplest way is installing git on windows: https://git-scm.com/install/windows) 

- another option is to have below extensions on vscode: 

- C/ C++ 

- C/ C++ DevTools 

- C/ C++ Extension Pack 

- CMake Tools 

for using cmdline: 

- go to code/CPU folder and run this command: 

- cmake -B build -G "MinGW Makefiles" -DCMAKE_CXX_STANDARD=17 

- cmake --build build --config Release 

for using vscode prompt: 

- go to code/CPU folder and run this command: 

- cmake -B build -DCMAKE_CXX_STANDARD=17 

- cmake --build build --config Release 

For running the code, go to the /code/CPU/build folder and run the InOneWeekend.exe to get the output 

