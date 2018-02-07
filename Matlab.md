# Shortcuts
### Commenting
- cmd + R [comment out]
- cmd + T [uncomment]
# Strings

### Split
- [strsplit](https://www.mathworks.com/help/matlab/ref/strsplit.html?requestedDomain=true)
Based on the delimiter it returns a cell array.
```c#
data = '1.21, 1.985, 1.955, 2.015, 1.885';
C = strsplit(data,', ');
// C = 1x6 cell array
// {'1.21'}    {'1.985'}    {'1.955'}    {'2.015'}    {'1.885'}    {0x0 char}
```

### Include
- [contains](https://www.mathworks.com/help/matlab/ref/contains.html) method
It returns 1 if the pattern is matched and 0 if it is not.
```c#
chr = 'peppers, onions, and mushrooms';
TF = contains(chr,'onion')
// TF = logical
// 1
```

### Display variables
- [disp](https://www.mathworks.com/help/matlab/ref/disp.html)
To chain variables and text together

#UDP
### Asynchronous UDP
- Matlab article on [asynchronous read and write over UDP](https://www.mathworks.com/help/instrument/asynchronous-read-and-write-operations-over-udp.html#btfzsm3)   
- execute [callback](https://www.mathworks.com/help/instrument/bytesavailablefcn.html#f18-94212) when new data is available 

#Scopes
- [Accessing global variables](https://stackoverflow.com/questions/13373537/how-can-i-declare-a-global-variable-in-matlab-for-a-few-functions)
