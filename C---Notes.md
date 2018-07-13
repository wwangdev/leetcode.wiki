# Naming:
* int: n***
* member: m***
* pointer: p***
* const: Capitalize

# Basic:
## Precision:
* Float: 6
* double: 15
* long double: 18

## Range:
* float: 10^38
* double: 10^308

## vector/array
* use array instead of vector when the size if fixed!!
* array is stored in stack and vector is stored in heap

## function
* if return ref value, then make it const
* template explicit specialization:
    template<> void Swap<job>(job&, job&)
* template explicit instantiation:
    template void Swap<int>(int&, int&)
* decltype:
    template <typename T1, typename T2>
    void ft(T1 x, T2 y)
    {
      decltype(x+y)xpy = x + y;
      ...
    }
* trailing return type:
    template <typename T1, typename T2>
    auto gt<T1 x, T2 y> - decltype(x+y)                              

# String:
getline(cin, str)

