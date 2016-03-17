<source lang="C++">
	#include <stdexcept>
	#include <iostream>
	
	#include "BigNum.hpp"
	
	using namespace std;
	
	int main(){
		bigint_t x = 334_bigint;
		bigint_t y = x << 114514;
		std::cout << std::hex << y << std::endl;
		
		return 0;
	}
</source>