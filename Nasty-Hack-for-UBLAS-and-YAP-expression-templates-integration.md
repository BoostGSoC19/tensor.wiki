Boost.YAP provides a convenient and more general approach to designing and managing expression templates. It provides many utilities for expression templates such as `boost::yap::transform` and can easily be integrated with other YAP based expression templates. My proposal presented the idea of adding Boost.YAP expression templates, which takes away all the boilerplate code that we currently have in the tensor extension and makes managing ETs (Expression templates) a breeze. Not only this, but we also get the ability to optimize the expression tree at runtime or compile time using yap utilities which can come in handy when we are working with some very large sized tensors. All these were the driving force for making YAP the new expression template for tensor expression.

But there was a problem that troubled me while adding YAP to tensor. The current tensor module integrates well with the old ublas expression templates and provides a user the ability to mix and match a tensor-expression to vector or matrix expression. So I had to find some way to make YAP work with current ublas expression. I couldn't modify or change anything outside tensor as it is outside my domain of work, I decided to ask the author of the YAP library, Zach Laine. He replied and said there was no such way to integrate YAP with ublas expression directly nor was YAP designed for anything like that. Soon I realized too that even if a succeed with some hack to add two expression templates together, It will be of no use because then I will have to work hard figuring out how to optimize the hybrid (tensor+vector+matrix) expression efficiently. The whole idea of having expression templates was on stake.

I then made a nasty trick, how about I evaluate a matrix or vector expression into a tensor and then use that tensor into tensor expression. This Hack is currently being used, This, however, has many issues related to performance like, what if we do something like this :

```cpp

auto big_matrix_expr = get_big_matrix_expr(....);
auto result = big_matrix_expr + tensor_variable;

```

In order to successfully make a `result`, I have to evaluate big_matrix_expr to a tensor. It is due to this reason that almost all the expression is quickly evaluated. Since it is Big expression evaluating it is costly and should only be lazily performed.

Please provide some valuable feedbacks or solutions on how to make them integrate together so that I can optimize the expression tree efficiently and evaluate a hybrid expression lazily.

