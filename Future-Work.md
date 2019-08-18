# Introduction
During my GSoC period, I encountered and overcame many difficulties even some required some out of the box thinking. But during this development, I also encountered many new ideas that could help tensor to improve usability and interface but I could not implement due to time constraints or they required further research on that field. After talking to my mentor [@bassoy](https://github.com/bassoy) I have decided to implement it after GSoC.

# Project Ideas

## 1. Devices ( CPUs and GPUs )
This was one of the project that [@coder3101](https://github.com/coder3101) and I had to implement but due to time constraint were not able to implement so we decided to implement it after GSoC.

## 2. Slices using strings
During my development of `subtensor`, I came across slices which was very hectic to write again and again so I go the idea to python like slices which make it easier to write and user-friendly. for ex: 
```cpp
auto t = tensor{dynamic_extents<>{10,10},1.f};
auto s = subtensor{t," :5; : : 4 "};
```
## 3. Better storage APIs
During my implementation of storage, I came across the limitation of the current implementation of the tensor which was a hindrance to my progress towards a better storage system for the tensor library.

## 4. Adding Macros for uniform and consistent coding style