The new expression templates work just like the old uBLAS expression templates. However, the new expression templates are much easier and give a lot of freedom to end-user (you) and to us (developers). It is therefore important to point out all the capabilities and new interfaces that the new expression templates have to offer. It is highly recommended to read [What's new in new expression templates](https://github.com/BoostGSoC19/tensor/wiki/What's-new-in-New-Expression-Templates) before reading this wiki. This wiki will focus more on how to exploit the new features rather than talking about the new features.

### `tensor_expression`

 `tensor_expression` is the structure in namespace `boost::numeric::ublas::detail` that is returned from all the operations that are performed on the tensor types or any operation that involves any tensor-type.

You can capture your expression like this:

```cpp
auto expr = 3*tensor1 + 5*tensor2;
```

In the following sections, we discuss some Freedoms of the new Expression template.

#### Freedom to move and copy expressions

All the tensor expressions follow [Boost.YAP](https://www.boost.org/doc/libs/1_70_0/doc/html/boost_yap/manual.html#boost_yap.manual.expressions) Expression concept. Unlike the previous expression template, the new expression templates can be copied or moved. Allowing you to treat an expression as a regular object.

```cpp
auto expr1 = tensor1 + tensor2;
auto expr2 = expr1;

tensor<int> val(expr1);
tensor<int> val2(expr2);

```

The tensor variables are captured by references and hence a new reference is made and not the internal variable are copied. However, if the operand is an r-value reference the copy of that operand is made into the new expression.

> Because rvalue operands of an expression are copied. You should not create copies of expression involving rvalue operands where copying can be performance overhead. 



#### Freedom of Scalars

When it comes to scalars, you can perform all four fundamental operations with tensors. However, we have absolutely no limit or what so ever on the scalar type that you can use with tensors as long as there is an operator overload for the operation.

```cpp
struct Zero_Like{};
auto operator*(int, Zero_Like&);

auto t = tensor<int>{shape{5,5}, 0};

auto expr = t * Zero_Like{};
decltype(t) t2 = expr;
```

In other words, you can take anything as scalar as long as you provide an operator overload for the operation. Like you can even take a lambda or equivalent as a scalar type.

#### Freedom of Data-types and Casting

Following the trend of Freedom for Scalar, We provide freedom for internal data-types of `tensor` or `matrix` or `vectors`. The last expression template did not allow the user to mix-match the data-types. This is no longer true with the new expression templates: You can mix an match things as long as the operations are well defined. So,

```cpp 
auto td = tensor<int>{shape{5,5},0};
auto tf = tensor<float>{shape{5,5}, 1.2f};

auto expr = td + tf;

tensor<int> a = expr; // Fills a with 1
tensor<float> b = expr; // Fills b with 1.2 
```

All such expressions follow the exact same standard C++ behaviour for type promotion and implicit casting. We also provide 3 casting operator for tensors. They are eager casting operators and eagerly cast tensor elements and return a new tensor. They are :

- `boost::numeric::ublas::static_tensor_cast<>`
- `boost::numeric::ublas::dynamic_tensor_cast<>`
- `boost::numeric::ublas::reinterpret_tensor_cast<>`

```cpp
auto td = tensor<int>{shape{5,5}, 5};

auto tf = static_tensor_cast<float>(td);
static_assert(std::is_same_v<typename tf::value_type, float>);

try{
   auto res = dynamic_tensor_cast<float>(td);
}catch(std::bad_cast& e){
    // Indeed a bad cast
}

auto tptrs = reinterpret_tensor_cast<char*>(td); // danger here :)
```

They behave the same as standard C++ casting operators as it is just a wrapper for tensor typecasting.

> The tensor resulted from the cast will have `tensor::array_type` as `std::vector` always.

> Do not pass an expression to for casting. It is a compile-time error. A tensor expression casting operator is in the way.

### Operator Overloads

A Complete set of operator overloads are as follow:

| SYB  |             LHS             |             RHS             |     Return type     | Arity  |
| :--: | :-------------------------: | :-------------------------: | :-----------------: | :----: |
| `-`  | tensor or tensor_expression |             N/A             | `tensor_expression` | Unary  |
| `+`  | tensor or tensor_expression |             N/A             | `tensor_expression` | Unary  |
| `+`  | tensor or tensor_expression |          Anything           | `tensor_expression` | Binary |
| `+`  |          Anything           | tensor or tensor_expression | `tensor_expression` | Binary |
| `-`  | tensor or tensor_expression |          Anything           | `tensor_expression` | Binary |
| `-`  |          Anything           | tensor or tensor_expression | `tensor_expression` | Binary |
| `*`  | tensor or tensor_expression |          Anything           | `tensor_expression` | Binary |
| `*`  |          Anything           | tensor or tensor_expression | `tensor_expression` | Binary |
| `/`  | tensor or tensor_expression |          Anything           | `tensor_expression` | Binary |
| `/`  |          Anything           | tensor or tensor_expression | `tensor_expression` | Binary |
| `>`  | tensor or tensor_expression |          Anything           | `tensor_expression` | Binary |
| `>`  |          Anything           | tensor or tensor_expression | `tensor_expression` | Binary |
| `<`  | tensor or tensor_expression |          Anything           | `tensor_expression` | Binary |
| `<`  |          Anything           | tensor or tensor_expression | `tensor_expression` | Binary |
| `!=` | tensor or tensor_expression |          Anything           | `tensor_expression` | Binary |
| `!=` |          Anything           | tensor or tensor_expression | `tensor_expression` | Binary |
| `==` | tensor or tensor_expression |          Anything           | `tensor_expression` | Binary |
| `==` |          Anything           | tensor or tensor_expression | `tensor_expression` | Binary |
| `>=` | tensor or tensor_expression |          Anything           | `tensor_expression` | Binary |
| `>=` |          Anything           | tensor or tensor_expression | `tensor_expression` | Binary |
| `<=` | tensor or tensor_expression |          Anything           | `tensor_expression` | Binary |
| `<=` |          Anything           | tensor or tensor_expression | `tensor_expression` | Binary |
| `+=` |           tensor            | tensor or tensor_expression |       tensor        | Binary |
| `-=` |           tensor            | tensor or tensor_expression |       tensor        | Binary |
| `*=` |           tensor            | tensor or tensor_expression |       tensor        | Binary |
| `/=` |           tensor            | tensor or tensor_expression |       tensor        | Binary |

> Assignment of expression to any tensor type or conversion of expression to boolean (in case it involves relational operators) causes the lazy evaluation of the expression. **All operators including relational operators are lazy**
>
> *Anything* in the above table means anything that has an overload of that operator for tensor. It could include matrix expression, vector expression or scalars. 



*To be continued...*