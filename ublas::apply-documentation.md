## `ublas::for_each` for Expressions

The new expression templates are flexible from the ground up. It was designed with simplicity at mind and giving you the most control over your big expressions. Out of many features of new expression templates, `ublas::for_each` is one of the best. While old expression template did provide you utilities like `ublas::real`, `ublas::imag` and  `ublas::conj` which lazily applies the respective operations.  Surely `standard` provide much more functions than this, it is also not viable for us to write all those functions such as `ublas::sqrt`, `ublas::abs` . We hence decided to provide an interface where end-user could themselves achieve their goals without losing the performance from the lazy evaluation. In this documentation we will discuss how you can use this simple function to achieve great things, We will also share the implementation and limitations of the functions.

---

### Expansion of `ublas::for_each`

`ublas::for_each` is a lazy equivalent of `std::for_each` with the difference being that instead of iterators, it takes the expression and returns the new expression. Rest all is same you pass a generic lambda or a normal callable which is applied to the expression when it is evaluated. 

Consider this simple example:

```cpp
auto a = ublas::tensor<int>{shape{5,5,5}, 45};
auto b = ublas::tensor<int>{shape{5,5,5}, 55};

auto expr = ublas::for_each(a+b, [](auto const &e){return std::sqrt(e);}) + 5;
```

The Expression `expr` during evaluation expands to following in-line when optimization is turned on:

```cpp
auto zero_index = std::sqrt( a[0] + b[0] ) + 5
```

You can for sure have nested the `ublas::for_each` suiting your needs, all such expressions will eventually expand into a simple expression during evaluation.

Consider this example:

```cpp
auto exp_int(int const &z){
    return std::exp(z);
}
auto sq_root()(double const &z){
    return sqrt(z);
}

auto x = ublas::tensor<int>( {5, 6}, 3);
auto y = ublas::tensor<int>( {5, 6}, 2);


auto expr = ublas::for_each(ublas::for_each(x+y, exp_int), sq_root);
```

The `expr` during evaluation expands to following:

```cpp
auto zero_index = sq_root( exp_int( x[0] + y[0] ) );
```

> Note: We did not use `std::sqrt` and `std::exp` but a wrapper because those are overloaded functions. 

There are so many things you could do with the new `ublas::for_each` as long as your callable obeys some rules mentioned in the next section.

---

### Notes on Callable for `ublas::for_each`

The callable passed to `ublas::for_each` must adhere to the following rules. Upon failure of any one of the below causes an assertion error with the reason. However, there is some scope of `runtime_errors` as well. So make sure your callable is:

- returns a non-void type.
- takes only one argument with constant reference.
- can be template function provided templates are deduced when passing.
- can be a generic lambda.
- In case you pass a non-generic lambda or other callables make sure that argument is convertible to function's formal parameter.

### Limitation of `ublas::for_each`

After a lot of discussion with the mentor, we agreed to provide the user with the ability to allow passing generic lambdas at the cost of deduction. Since YAP expressions were designed to mimic normal expression with full support for type and value promotion. We didn't actually have a way to store a generic lambda inside of a yap expression. As a result, all the generic lambdas that are passed by the user are first deduced and then that lambda is converted back into a deduced normal lambda, which is then stored in the YAP expression.

The only way to deduce the type of a YAP expression is to evaluate it and then `decltype` on it, we hence use it to deduce the type. This as pointed out by the mentor is performance bottleneck because, in Contraction Operations, we may evaluate the complete contraction just to find the type. 

Currently, contraction support is not complete, and we have/will mitigate this issue by writing a transform that creates a dummy expression with the same values and skipping contraction evaluations. This will be fully ready once we have full support for the contraptions.

Another minor limitation of the `ublas::for_each` is that only the value-based work can be done using `for_each`. We cannot, however, write a `for_each` that doubles every odd element in the linear representation of a tensor. 

### Future Scopes

Once either YAP offers a way to store a generic lambda or We add full contraptions support in the tensor, we will remove the deduction overhead. We also plan to add another function called `ublas::for_each_index(Expr&& e, Callable c)` where `Callable c` can have a signature as `c(value_type const & z, std::size_t index);` Allowing us to apply for each based on the value of the `index` in the linear representation of the tensor.