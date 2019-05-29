# Introduction
My goal for this GSoC period is to change the existing extent to a static and dynamic engine which decides how 
to store the extents according to size for example if size of size is greater than 500 it will choose the dynamic engine or user can choose the engine if he wants.

The current implementation of tensor doesn't support the Sparse and Band tensor which I will be implementing with
customisation points which help the user to choose his data structure for storing tensor and at the end I will be creating the device api for tensor so that anyone can provide the kernel or select the execution policy for the tensor operation.

# Tasks
1. basic_shape
2. extents_impl
3. extents ( static and dynamic )
4. Sparse and Band Utility
5. Implementing sparse_map
6. Dense Utility
7. Integrating extents to tensor
8. Integrating storage types to tensor
9. Designing Device
10. Implementing Device