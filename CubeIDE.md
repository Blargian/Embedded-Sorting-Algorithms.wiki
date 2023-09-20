# Converting project to C++ 

1. Right click the project and click 'convert to c++'
2. Rename 'main.c' to 'main.cpp'

If you get an error when building something like 'fatal error: ..\..\Core\Src\main.c: No such file or directory' then the project is still looking for 'main.c' and not 'main.cpp'. This can be fixed by searching the project for '.project' and change mentions of `main.c` to `main.cpp` in `.project` which is located under the directory of STM32F746G_DISCO.  

```
<link>
    <name>Application/User/Core/main.cpp</name>
    <type>1</type>
    <locationURI>$%7BPARENT-1-PROJECT_LOC%7D/Core/Src/main.cpp</locationURI>
</link>
```

# Issues encountered

1. `undefined reference to vApplicationIdleHook` I solved this by disabling the idle hook in CubeMX under Freertos config parameters: 

<img width="650" alt="image" src="https://github.com/Blargian/Embedded-Sorting-Algorithms/assets/41984034/a675f5d1-75c4-43db-a93f-00431d68a4c3">

However this caused the GUI to just completely hang up when flashing to the board. I enabled this again and changed `main.cpp` back to `main.c`

2. Deleting image in TouchGFXDesigner resulted in a compilation failing trying to find 'image_bg.cpp'. Solved this by manually deleting the debug folders in the project and then generating the code from TouchGFXDesigner again. 
