Nguồn tham khảo: 

 - [Shell Script Tutorial](https://www.shellscript.sh/)

 - [UNIX/LINUX - Shell](https://www.tutorialspoint.com/unix/unix-basic-operators.htm)

[Source code](https://github.com/btt46/Tech-Wiki/tree/main/shell-script)

Việc sử dụng shell scripts giúp chúng ta tiết kiệm rất nhiều thời gian khi không phải viết đi viết lại từng command. Bên cạnh đó nó có thể tổng hợp và chạy các commands chỉ trong 1 lần. Ở đây tôi sẽ tổng hợp những câu lệnh và kiến thức cơ bản về shell script.

# Variables

Cách khai báo biến của shell script cũng khá đặc biệt: ```VAR=value``` (không có spaces giữa biến và giá trị).

Để gọi giá trị của biến chúng ta thêm ```$``` trước biến.

Ví dụ như ở dưới:

var.sh
```shell
#!/bin/sh
# Assign variable
MY_NAME="Thanh"
echo "Welcome ${MY_NAME}"
```

```
$ bash var.sh 
Welcome Thanh
```

Trong shell, biến có thể lưu trữ nhiều loại dữ liệu như string, integer hay real number. Ví dụ:

```shell
MY_MESSAGE="Hello World"
MY_SHORT_MESSAGE=hi
MY_NUMBER=1
MY_PI=3.142
MY_OTHER_PI="3.142"
MY_MIXED=123abc
```

Chúng ta cũng có thể lấy giá trị bằng cách sử dụng ```read```:

var2.sh
```shell
#!/bin/sh
echo What is your name?
read MY_NAME

read -p "What is your name?: " MY_NAME_2

echo "Hello $MY_NAME - hope you're well."
echo "Hello $MY_NAME_2 - hope you're well."
```

kết quả,

```
$ bash var2.sh 
What is your name?
Thanh
What is your name?: Thanh
Hello Thanh - hope you're well.
Hello Thanh - hope you're well.
```

Trong Shell, để khỏi nhầm lẫn, chúng ta nên cho chương trình biết tên biến sẽ kết thúc ở đâu khi gọi ra bằng cách cho tên biến vào trong dấu _curly brackets_:


var2.sh
```shell
#!/bin/sh
read -p "What is your name?" USER_NAME
echo "Hello ${USER_NAME}"
echo "I will create you a file called ${USER_NAME}_file"
```

```
$ bash var3.sh 
What is your name?
Thanh
Hello Thanh
I will create you a file called Thanh_file
```

# Loops

## For Loops

```for``` loops sẽ lặp tất cả các giá trị trong list cho đến khi hết:

for.sh

```shell
#!/bin/sh
for i in 1 2 3 4 5
do
  echo "Looping ... number $i"
done
```

kết quả:

```
$ bash for.sh 
Looping ... number 1
Looping ... number 2
Looping ... number 3
Looping ... number 4
Looping ... number 5
```
## While Loops:

Ví dụ về ```while``` loops: 

while.sh

```shell
#!/bin/sh
i=1
while [ $i -le 5 ]
do
  echo "Looping ... number ${i}"  
  i=$(($i + 1))
done
```

kết quả: 

```
$ bash while.sh 
Looping ... number 1
Looping ... number 2
Looping ... number 3
Looping ... number 4
Looping ... number 5
```

Chúng ta có thể dùng ```while``` để đọc file như dưới đây:

while_read_file.sh
```shell
#!/bin/sh
file=$1
while read text
do 
    echo $text
done < $file
```
kết quả: 

```
$ bash while_read_file.sh ../data/awk/inventory-shipped 
Jan 13 25 15 115
Feb 15 32 24 226
Mar 15 24 34 228
Apr 31 52 63 420
May 16 34 29 208
Jun 31 42 75 492
Jul 24 34 67 436
Aug 15 34 47 316
Sep 13 55 37 277
Oct 29 54 68 525
Nov 20 87 82 577
Dec 17 35 61 401

Jan 21 36 64 620
Feb 26 58 80 652
Mar 24 75 70 495
Apr 21 70 74 514
```

# Operators

## Arithmetic Operators

|Operator|Description|Example|
|---|---|---|
|+| addition | ``` `expr $a + $b` ```|
|-| subtraction | ``` `expr $a - $b` ``` |
|*| multiplication | ``` `expr $a \* $b` ```|
|/| division | ``` `expr $a / $b` ``` |
|%| modulus | ``` `expr $a % $b` ``` |
|=| assignment | ``` a=$b ```|
|==| equality | ``` [ $a == $b ] ``` |
|!=| not equality | ``` [ $a != $b] ```|

## Relational Operators

Bourne Shell supports the following relational operators that are specific to numeric values. These operators do not work for string values unless their value is numeric.

For example, following operators will work to check a relation between 10 and 20 as well as in between "10" and "20" but not in between "ten" and "twenty".

|Operator|Description|Example|
|---|---|---|
|-eq| >= | ``` [ $a -eq $b ] ``` |
|-ne| != | ``` [ $a -ne $b] ```|
|-gt| > | ``` [ $a -gt $b ] ``` |
|-lt| < | ``` [ $a -lt $b ] ``` |
|-ge| >= | ``` [ $a -ge $b ] ``` |
|-le| <= | ``` [ $a -le $b ] ``` |

## Boolean Operators

|Operator|Description|Example|
|---|---|---|
|!| logical negation| ``` [ ! false ] ``` |
|-o| OR | ``` [ $a -lt 20 -o $b -gt 100 ] ``` |
|-s| AND | ``` [ $a -lt 20 -a $b -gt 100 ] ``` |

## String Operators

|Operator|Description|Example|
|---|---|---|
|=| == | ``` [ $str_a = $str_b ] ``` |
|!=| != | ``` [ $str_a != $str_b ] ```  |
|-z| len(str_a) == 0 | ``` [ -z $a ] ``` |
|-n| len(str_a) != 0 | ``` [ -n $a ] ``` |
|str| str_a != "" | ``` [ $a ] ``` |

## File Test Operators 

|Operator|Description|Example|
|---|---|---|
|-b| check if file is a block special file | ``` [ -b $file ] ``` |
|-c| check if file is a character special file | ``` [ -c $file ] ```  |
|-d| check if file is a directory | ``` [ -d $file ] ``` |
|-f| check if file is an ordinary file | ``` [ -f $file ] ``` |
|-s| Checks if file has size greater than 0 | ``` [ -s $file ] ``` |
|-e| Checks if file exists | ``` [ -e $file ] ``` |

# Functions

## Simple scripts

Các hàm trong method có thể được viết bằng script như dưới đây:

func.sh
```shell
add_num(){
    x1=$1 # Get the first argument
    x2=$2 # Get the second argument
    x3=$3 # Get the third argument
    echo $(($x1 + $x2 + $x3))
}

# function argument_1 argument_2 argument_3
add_num 1 2 3
```

kết quả: 

```
$ bash func.sh 
6
```

Như trên, chúng ta thấy các hàm sẽ lấy input từ các arguments được nhập vào hàm. Tuy nhiên một điều cần chú ý là hàm trong shell không có ```return```, để lưu giá trị của hàm tôi đã sửa lại file bằng cách khai báo một biến ```res``` ở bên ngoài hàm rồi lưu kết quả vào ```res``` như dưới đây:

func.sh
```shell
res=0

add_num(){
    x1=$1 # Get the first argument
    x2=$2 # Get the second argument
    x3=$3 # Get the third argument
    res=$(($x1 + $x2 + $x3))
    echo ${res}
}

# function argument_1 argument_2 argument_3
add_num 1 2 3

echo ${res}
```

kết quả:

```
$ bash func.sh 
6
6
```

Từ kết quả naỳ, chúng ta hiểu được kết quả tính toán trong ```add_num``` đã được lưu vào  ```res```.

## Recursion

Tôi sẽ lấy hàm factorial function làm ví dụ cho recursion:

factorial.sh
```shell
factorial(){
    inputValue=$1
    if [ "$inputValue" -gt "1" ]; then
        i=`expr $inputValue - 1`
        prev=`factorial $i`
        res=`expr $1 \* $prev`
        echo $res
    else
        echo 1
    fi
}

read -p "Enter a number: " x
factorial $x
```

kết quả:

```
$ bash factorial.sh 
Enter a number: 10
3628800
```

