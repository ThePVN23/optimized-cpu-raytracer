## **Project Description**

CPU ray tracer based on the final program in [Ray Tracing in One Weekend](https://raytracing.github.io/books/RayTracingInOneWeekend.html) (Peter Shirley, Trevor David Black, and Steve Hollasch, v4). The shading code is the book's. This version changes the render settings so a 1200-pixel-wide frame finishes quickly, and it draws the image in a window while it renders.

## **How this builds on Ray Tracing in One Weekend**

`main.cc` is the book's cover scene, with the same objects and the same camera:

- One large ground sphere, a 22×22 grid of small spheres (diffuse, metal, or glass; any that would overlap the big metal sphere are skipped), and three large spheres at `(-4, 1, 0)`, `(0, 1, 0)`, and `(4, 1, 0)`.
- A `hittable_list` walks every sphere for every ray and keeps the closest hit in front of the camera.
- Materials are Lambertian diffuse, metal with fuzz, and dielectric glass (index of refraction 1.5) with refraction and Schlick reflectance.
- The camera uses a 20° vertical field of view, looks from `(13, 2, 3)` toward the origin, and has a defocus disk (`defocus_angle` 0.6, `focus_dist` 10) for depth of field.
- `ray_color` is recursive path tracing. A hit scatters a new ray and multiplies by the surface color. A miss becomes the blue-white sky gradient. Pixels are gamma-corrected on output.

The book's final listing calls `camera::render`, which writes a PPM to standard output one row at a time, with 500 samples per pixel and 50 bounces. That function is still here. `main` calls `render_progressive` instead:

- On Windows it fills a Win32 GDI bitmap column by column and blits it after each column, so the window shows the frame as it is computed.
- On other platforms, or when the GUI flag is false, the same column loop fills a buffer and then writes a row-major PPM (`./InOneWeekend > image.ppm`).

The build is CMake. On Windows the executable links `gdi32` and `user32` for that window.

## **Where the optimizations are**

The inner loop still traces one ray at a time on one core. Bounding volume hierarchies are the subject of *Ray Tracing: The Next Week*, and the sampling improvements beyond the two below are the subject of *Ray Tracing: The Rest of Your Life*. What makes this frame faster than the book's cover render is the settings in `main.cc`, plus the cheaper math the book already derives and this code keeps.

**Render settings (most of the speed).** A pixel's cost scales with `samples_per_pixel` and with how many times each ray bounces. This program uses 10 samples per pixel and a bounce limit of 20. The book prints its cover image at 500 samples and 50 bounces, and its own source note says 10 samples is the setting to use while developing because 500 takes a long time. Ten samples is about 50 times less shading work. The lower bounce cap shortens paths that keep hitting the diffuse ground. The cost is the grain visible in `CPU.png`. Set `samples_per_pixel` to 500 and `max_depth` to 50 to match the book's quality and runtime.

**Ray-sphere intersection (`sphere::hit`).** The book section "Simplifying the Ray-Sphere Intersection Code" rewrites the quadratic so the factors of 2 and 4 cancel. This file uses that form: `h = dot(direction, oc)` and `discriminant = h*h - a*c`, and it returns before the square root when the ray misses. The nearer root is tested first.

**Closest-hit culling (`hittable_list::hit`).** After a hit at distance `t`, every later sphere is tested only on the interval `(tmin, t)`. A sphere past that hit fails the interval check and does not build a hit record.

**Diffuse sampling (`lambertian::scatter`).** The bounce direction is the surface normal plus a random unit vector. More rays leave toward the normal, which is where a diffuse surface sends more light, so the same sample count is less noisy than scattering uniformly over the hemisphere. The book introduces this as the Lambertian distribution.

**Dielectric reflectance (`dielectric::reflectance`).** Schlick's approximation picks reflection or refraction with a short polynomial in the angle, which is the book's stand-in for the full Fresnel equations.

**The window.** Blitting after each column is how the picture shows up before the last pixel is done. Copying the bitmap and stretching it is extra work on top of tracing. The rays are unchanged.

## **Challenges (CPU)**

The most difficult part was not the ray tracing math but the environment setup. Compiling the code on Windows with MinGW and CMake required solving path issues, linker errors, and character set mismatches (Unicode vs ANSI). Getting the progressive GUI window to display correctly involved debugging DIB sections, channel order (BGRA vs RGB), and anti-aliasing scaling. I also struggled with balancing render speed versus visual quality while keeping the code clean and modular. The Windows GDI code had to run without hanging the UI, requiring a proper message pump. I also had to learn C++ from scratch to understand this project, but it wasn't too terrible because I had prior experience in C, so I was able to catch on pretty quickly.

## **Results (CPU)**

![Final scene, 10 samples per pixel](CPU.png)

## **Build**

Requirements:

- Windows 11 for the live window. On Linux and macOS the same program writes a PPM to standard output.
- MinGW (the simplest way is installing Git for Windows: https://git-scm.com/install/windows), or these VS Code extensions: C/C++, C/C++ DevTools, C/C++ Extension Pack, CMake Tools.

From the repository root:

```
cmake -B build -G "MinGW Makefiles"
cmake --build build --config Release
```

Run `build/InOneWeekend.exe` (or `build/InOneWeekend` on Linux). To save a PPM from the console path, call `render_progressive(world, false)` in `main.cc`, then run `./InOneWeekend > image.ppm`.
