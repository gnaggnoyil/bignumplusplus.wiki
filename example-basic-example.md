```cpp
#include <stdexcept>
#include <iostream>

#include "BigNum.hpp"

using namespace bignum;

int main(){
	bigint_t x = 114514_bigint;
	bigint_t y = x << 334;
	std::cout << std::hex << y << std::endl;
	
	return 0;
}
```