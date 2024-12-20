## 异类词典
> 具名参数的本质是建立一个键到数值的映射。对于确定的函数，所需要的键(参数)也就确定了。因此，键的相关操作完全可以放到编译器来处理，而参数值的相关操作则可以等到运行期。
### 正确使用
**如果少赋值会编译期报错**
```cpp {.line-numbers}
namespace{
    struct A; struct B; struct Weight; struct XX;

    struct FParams : public VarTypeDict<struct A,
                                        struct B,
                                        struct Weight> {};
    template <typename TIn>
    float fun(const TIn& in) {
        auto a = in.template Get<A>();
        auto b = in.template Get<B>();
        auto weight = in.template Get<Weight>();

        return a * weight + b * (1 - weight);
    }
}

#include <catch2/catch_test_macros.hpp>
TEST_CASE("test type dict","[type dict]") {
    float a = 1.3f;

    auto res = fun(FParams::Create()
                             .Set<A>(a)
                             .Set<B>(2.4f)
                             .Set<Weight>(0.1f));

    REQUIRE(fabs(res-0.1*1.3-0.9*2.4)<0.0001);
    using pp = int;
}
```
### 错误尝试
规避掉C++下面不能这样写代码
```cpp {.line-numbers}
fun(weight=0.1f,a=1.3f,b=2.4f)
```

### map的性能问题
```cpp {.line-numbers}
float fun(const std::map<std::string,float>& marams){
  auto a_it = params.find("a");
  auto b_it = params.find("b");
  auto weight_it = params.find("weight");
  return (a_it->second) * (weight_it->second)+
          (b_it->second) * (1-(weight_it->second));
}
``` 
如果 fun 被多次调用，会有性能问题。

### 类图

![](img/1734698515849.jpg)

1. `VarTypeDict` 这个结构体通过模板参数保存键的名字，然后通过 `Create` 函数来返回内部结构体.
2. 内部结构体 `Values` 通过智能指针构成的 `tuple` 来保存实际的数据类型。
3. `Values` 刚被 create 创建出来的时候的类型的模板参数是 `<...NullNullParameter>` 后续通过调用 `Set` 来进行新类型的构造，再通过移动构造来替换掉旧的对象。
4. `NullParameter` 仅仅是空类用来占位置
5. 其中 `Pos2Type` 和 `Tag2ID` 是两个辅助的元函数

## policy 模板
C++ 不支持下面的写法,即显式的模板类型赋值
```cpp {.line-numbers}
Accumulator<ResType=double>
```
**模板参数往往象征着一种赋予该类的一种能力，影响类的行为，通过指定不同的模板参数来改变类的策略**

### 例子
```cpp {.line-numbers}
    // 一个 Policy 组；需要被继承，改写其中的 minor class
    struct AccPolicy{
        using MajorClass = AccPolicy;

        struct AccuTypeCate   // minor class
        {
            struct Add;
            struct Mul;
        };
        using Accu = AccuTypeCate::Add;

        struct IsAveValueCate; // minor class
        static constexpr bool IsAve = false;

        struct ValueTypeCate; // minor class
        using Value = float;
    };

    // 使用 policy 对象的提供的信息来决定它的行为
    template <typename...TPolicies>
    struct Accumulator
    {
        using TPoliCont = PolicyContainer<TPolicies...>;
        using TPolicyRes = PolicySelect<AccPolicy, TPoliCont>;

        using ValueType = typename TPolicyRes::Value;
        static constexpr bool is_ave = TPolicyRes::IsAve;
        using AccuType = typename TPolicyRes::Accu;

    public:
        template <typename TIn>
        static auto Eval(const TIn& in)
        {
            if constexpr(std::is_same<AccuType, AccPolicy::AccuTypeCate::Add>::value)
            {
                ...

                if constexpr (is_ave)
                    return res / count;
                else
                    return res;
            }
            else if constexpr (std::is_same<AccuType, AccPolicy::AccuTypeCate::Mul>::value)
            {
                  ...
                  return res;
            }
            else
            {
                static_assert(DependencyFalse<AccuType>);
            }
        }
    };

```
1. 上面的 `AccPolicy` 是一个 policy 组，其中的 `AccuTypeCate` `IsAveValueCate` `ValueTypeCate` 以 `Cate` 结尾的是 `minor class`.
2. 通过派生可以生成具体的 `policy 对象`


