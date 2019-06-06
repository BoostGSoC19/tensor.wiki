Integrating uBLAS expression with YAP expression templates was a real challenge. I had to bring many changes to YAP tensor expression templates so that the newly added YAP behaves just like old ublas based tensor expression. At the same time, I had to make sure that the Expression tree is purely YAP so that optimizations can be applied.

After a lot of failures and struggles, I came up with a beautiful solution that is fast and as efficient as the last mix-match evaluation and most importantly gives us the flexibility to optimize the mix-matched expression.

In this post, I will discuss the procedure that I have followed to achieve the goal.

#### YAP is awesome
Before I begin, I would like to let you know that YAP is awesome, It is not type-strict rather concept-strict. It is very allowed to mix two different YAP expressions of different types. YAP overload macros are very flexible and allow to operate on any two operands provided one of them is any YAP expression. If the other operand is not a YAP expression type, the overload wraps this operand into a terminal node of YAP expression.

#### Procedure for mix-match

Due to the above great features of YAP, When we try to mix-match the expression of ublas and YAP, the result is a YAP expression.

Let's have a look at an example:

```cpp
using namespace boost::numeric::ublas;

vector<int> v1{5, 5}; // of size 5 with each element=5
vector<float> v2{5, 5};

matrix<int> m1{5, 1, 1}, m2{5, 1, 1} // of 5x1 with each element=5

tensor<int> s{shape{5, 1}, 5};
tensor<float> a{shape{5, 1}, 5.3};

auto ten_expr = s - a;
auto vec_expr = 4*v1 + v2;
auto mat_expr = m1 + 3*m2;

auto mix_expr = ten_expr + mat_expr - vec_expr;
// mix_expr is a YAP expression.

boost::yap::print(std::cout, mix_expr);

```

The printed YAP expression looks like this:

```
expr<+>
    expr<+>
        expr<-> &
            term<boost::numeric::ublas::detail::tensor_core<int, boost::numeric::ublas::basic_column_major<unsigned long, long>, std::vector<int, std::allocator<int> > >>[=<<unprintable-value>>] &
            term<boost::numeric::ublas::detail::tensor_core<float, boost::numeric::ublas::basic_column_major<unsigned long, long>, std::vector<float, std::allocator<float> > >>[=<<unprintable-value>>] &
        term<boost::numeric::ublas::vector_binary<boost::numeric::ublas::vector_binary_scalar1<int const, boost::numeric::ublas::vector<int, boost::numeric::ublas::unbounded_array<int, std::allocator<int> > >, boost::numeric::ublas::scalar_multiplies<int, int> >, boost::numeric::ublas::vector<float, boost::numeric::ublas::unbounded_array<float, std::allocator<float> > >, boost::numeric::ublas::scalar_plus<int, float> > &>[=<<unprintable-value>>]
    term<boost::numeric::ublas::matrix_binary<boost::numeric::ublas::matrix<int, boost::numeric::ublas::basic_row_major<unsigned long, long>, boost::numeric::ublas::unbounded_array<int, std::allocator<int> > >, boost::numeric::ublas::matrix_binary_scalar1<int const, boost::numeric::ublas::matrix<int, boost::numeric::ublas::basic_row_major<unsigned long, long>, boost::numeric::ublas::unbounded_array<int, std::allocator<int> > >, boost::numeric::ublas::scalar_multiplies<int, int> >, boost::numeric::ublas::scalar_plus<int, int> > &>[=<<unprintable-value>>]
```

From the expression tree, it is evident that non-tensor-type expression such as `matrix_binary<...>`, which is a ublas expression is wrapped as a terminal node. These expressions are a terminal node in the YAP expression tree. We also know that at the time of evaluation of the `mixed_expr` we would evaluate that terminal of ublas expression first.

I, therefore, thought of writing a transform called `evaluate_ublas_expr` that I will execute at the time when `mixed_expr` is needed to be evaluated. The transform itself is trivial, It matches for any nested template parameter and checks if the terminal node is a ublas expression. If the terminal is ublas expression, we evaluate this expression into a tensor and this tensor is then pushed into that terminal node. This transform returns a new expression with all the content moved from last into a new expression `modified_expr` as:

```cpp

auto modified_expr = boost::yap::transform(mix_expr, detail::transform::evaluate_ublas_expr<int>{});
// modified_expr only has tensor terminal nodes, all ublas terminal are evaluated to a tensor
boost::yap::print(std::cout, modified_expr);

```

This prints the expression tree as:

```
expr<->
    expr<+>
        expr<->
            term<boost::numeric::ublas::detail::tensor_core<int, boost::numeric::ublas::basic_column_major<unsigned long, long>, std::vector<int, std::allocator<int> > >>[=<<unprintable-value>>]
            term<boost::numeric::ublas::detail::tensor_core<float, boost::numeric::ublas::basic_column_major<unsigned long, long>, std::vector<float, std::allocator<float> > >>[=<<unprintable-value>>]
        term<boost::numeric::ublas::detail::tensor_core<int, boost::numeric::ublas::basic_column_major<unsigned long, long>, std::vector<int, std::allocator<int> > >>[=<<unprintable-value>>]
    term<boost::numeric::ublas::detail::tensor_core<int, boost::numeric::ublas::basic_column_major<unsigned long, long>, std::vector<int, std::allocator<int> > >>[=<<unprintable-value>>]

```

Now, We can optimize this new expression as it has only tensor terminals. If we evaluate this `modified_expr`, We can get the result, in this case, a tensor of extent `{5,1}` and content filled with `-21` (tested in clang-8.0.0)

> **NOTE:** Due to some issues with GCC-8, the above method to build a `mix_expr` results in a wrong expression building. Please instead build a mix-expression in-one line. Such as:
> ```cpp
>   auto mix_expr = s - a + m1 + 3*m2 - (4*v1 + v2);
> ```