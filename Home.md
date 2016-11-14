Welcome to the opencv wiki!

python numpy common matrix operations:

A	Return self as an ndarray object.

A1	Return self as a flattened ndarray.

H	Returns the (complex) conjugate transpose of self.

I	Returns the (multiplicative) inverse of invertible self.

T	Returns the transpose of the matrix.

base	Base object if memory is from some other object.

ctypes	An object to simplify the interaction of the array with the ctypes module.

data	Python buffer object pointing to the start of the array’s data.

dtype	Data-type of the array’s elements.

flags	Information about the memory layout of the array.

flat	A 1-D iterator over the array.

imag	The imaginary part of the array.

itemsize	Length of one array element in bytes.

nbytes	Total bytes consumed by the elements of the array.

ndim	Number of array dimensions.

real	The real part of the array.

shape	Tuple of array dimensions.

size	Number of elements in the array.

strides	Tuple of bytes to step in each dimension when traversing an array.

Example1:

> a = np.matrix('1 2; 3 4')
>> print(a)
>>[[1 2]
>>[3 4]]

> np.matrix([[1, 2], [3, 4]])
>>matrix([[1, 2],
>>        [3, 4]])
