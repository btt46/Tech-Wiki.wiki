Nguồn tham khảo: 

- [AWK User's Guide](https://www.gnu.org/software/gawk/manual/gawk.html#Getting-Started)

- [AWK Tutorial]
(https://www.tutorialspoint.com/awk/index.htm)

[Data](https://github.com/btt46/Tech-Wiki/tree/main/data/awk) sử dụng:

- alice_in_wonderland.txt

- inventory-shipped

- mail-list

# AWK Language

AWK là một ngôn ngữ lập trình chuyên dùng để tìm kiếm dữ liệu text. Tuy đây là một ngôn ngữ cũ nhưng so với ngôn ngữ khác nó giúp người dùng tìm kiếm dữ liệu trên file text một cách dễ dàng hơn. Đặc biệt các câu lệnh của AWK có thể thực hiện ngay trên command line.

Một chương trình được viết bằng AWK sẽ có workflow như sau:

![](https://github.com/btt46/Tech-Wiki/blob/main/data/awk/imgs/workflow.png)

Chương trình sẽ gồm 3 phần:

- BEGIN Block (optional): Block này sẽ được thực thi 1 lần duy nhất khi chương trình bắt đầu chạy. Vì lý do này, chúng ta sẽ thường khai báo biến ở block này.

- Body Block: Block này là block chính của chương trình, bao gồm các câu lệnh.

- END Block (optional): Block này sẽ được thực hiện ở cuối chương trình. Thường tôi không hay sử dụng block này.

Về cấu trúc, một câu lệnh của AWK được sẽ gồm có 2 thành phần là pattern và action, các câu lệnh sẽ được viết trên từng dòng như dưới đây:

```
pattern { action }
pattern { action }
...
```

## Run AWK's file

Một chương trình AWK có thể được chạy bằng nhiều cách khác nhau. Với những chương trình có ít câu lệnh thì thường được chạy ngay trên command line cùng các câu lệnh khác. Khi chạy trên command line, chúng ta sẽ sử dụng cấu trúc như dưới đây, trong đó chương trình (program) được viết giữa 2 dấu quote :

```
awk 'program' input_file_1 input_file_2 ...
```

Ví dụ, tôi muốn tìm dòng đâu tiên trong file alice_in_wonderland.txt có chứa từ "Alice":

```
$ awk '/Alice/ {print}' alice_in_wonderland.txt | head -1
Alice's Adventures in Wonderland
```

Cách thứ hai khi chúng ta có một file AWK sẽ được thực hiện như sau:

```
awk -f program-file input_file_1 input_file_2 ...
```

Ví dụ:

```
$ cat example.awk 
/Alice/ {print}
$ awk -f example.awk alice_in_wonderland.txt | head -1
Alice's Adventures in Wonderland
```

Cá nhân tôi thường sử dụng cách thứ nhất và viết trong shell script. Ngoài ra có một số cách khác để chạy chương trình AWK, có thể tham khảo ở trang AWK User's Guide

## Vấn đề về Quoting
Dưới đây có 2 cách để chạy lệnh AWK trên command line:

```
$ awk 'BEGIN { print "Don\47t Panic!"}'
```

và,

```
$ awk "BEGIN { print \"Don't Panic!`\"}"
```

Ở ví dụ thứ nhất, trong luật về dấu quote của shell, do chúng ta sử dụng ```''``` để viết câu lệnh nên dấu ```'``` của từ ```Don't``` sẽ được thay bằng ```\47```.

Với ví dụ thứ hai, chúng ta dùng double quote ```""``` để viết câu lệnh, nên cần thêm backslash ```\``` trước dấu double quote của string → ```\"...\"```

Việc sử dụng dấu single-quote và double-quote trong AWK khá dễ nhầm, nên chú ý khi sử dụng.

# Basics

Phần này sẽ trình bày một số câu lệnh cơ bản của AWK, đi kèm cùng các ví dụ. Tôi sẽ sử dụng 3 file (alice_in_wonderland.txt, inventory-shipped, mail-list) từ data trong các ví dụ.

## Printing Lines and Columns

### All Lines

Để in tất cả các dòng trong file, chúng ta sử dụng ```$0``` để chỉ tất cả dòng.

Ví dụ: 

```
$ cat inventory-shipped | awk '{print $0}'
Jan  13  25  15 115
Feb  15  32  24 226
Mar  15  24  34 228
Apr  31  52  63 420
May  16  34  29 208
Jun  31  42  75 492
Jul  24  34  67 436
Aug  15  34  47 316
Sep  13  55  37 277
Oct  29  54  68 525
Nov  20  87  82 577
Dec  17  35  61 401

Jan  21  36  64 620
Feb  26  58  80 652
Mar  24  75  70 495
Apr  21  70  74 514
```

Nếu chúng ta muốn in tất cả các dòng có chứa 1 pattern, ví dụ ```Jan```,  chúng ta có thể làm như sau:

```
$ cat inventory-shipped | awk '/Jan/ {print $0}'
Jan  13  25  15 115
Jan  21  36  64 620
```



### Column

Trong AWK, ```$n``` sẽ chỉ cho column (field) thứ n. Ví dụ như với file mail-list, khi in giá trị Họ tên (cột thứ 1), địa chỉ Email (cột thứ 3), chúng ta sẽ thực hiện như sau:

```
$ cat mail-list | awk '{print $1 "\t" $3}'
Amelia	amelia.zodiacusque@gmail.com
Anthony	anthony.asserturo@hotmail.com
Becky	becky.algebrarum@gmail.com
Bill	bill.drowning@hotmail.com
Broderick	broderick.aliquotiens@yahoo.com
Camilla	camilla.infusarum@skynet.be
Fabius	fabius.undevicesimus@ucb.edu
Julie	julie.perscrutabor@skeeve.com
Martin	martin.codicibus@hotmail.com
Samuel	samuel.lanceolis@shu.edu
Jean-Paul	jeanpaul.campanorum@nyu.edu
```

Thứ tụ in của các cột có thể thay đổi như dưới đây:

```
$ cat mail-list | awk '{print $3 "\t" $1}'
amelia.zodiacusque@gmail.com	Amelia
anthony.asserturo@hotmail.com	Anthony
becky.algebrarum@gmail.com	Becky
bill.drowning@hotmail.com	Bill
broderick.aliquotiens@yahoo.com	Broderick
camilla.infusarum@skynet.be	Camilla
fabius.undevicesimus@ucb.edu	Fabius
julie.perscrutabor@skeeve.com	Julie
martin.codicibus@hotmail.com	Martin
samuel.lanceolis@shu.edu	Samuel
jeanpaul.campanorum@nyu.edu	Jean-Paul
```

## Counting and Printing Matched Pattern

Với file alice_in_wonderland.txt, chúng ta sẽ tìm xem bao nhiêu dòng có chứa pattern ```Alice```,

```
$ cat alice_in_wonderland.txt | awk 'BEGIN {cnt=0} /Alice/ {++cnt} END {print "Count = ", cnt}'
Count =  393
```

Như vậy sẽ có 393 dòng có chứa pattern  ```Alice``` trong file alice_in_wonderland.txt.

### Printing Lines with number of characters 

Chúng ta sẽ tìm xem các dòng có chứa hơn 74 characters trong file alice_in_wonderland.txt: 

```
$cat alice_in_wonderland.txt | awk 'length($0) > 74'
  `You may not have lived much under the sea--' (`I haven't,' said Alice)--
  `Why,' said the Gryphon, `you first form into a line along the sea-shore--'
```
Trong NLP, đôi khi chúng ta cần loại bỏ dữ liệu quá ngắn hoặc quá dài, việc sử dụng câu lệnh như trên giúp chúng ta lọc dữ liệu một cách dễ dàng.
Ví dụ tôi muốn lấy những dòng có nhiều hơn 10 ký tự nhưng ít hơn 20 ký tự.

```
$ cat alice_in_wonderland.txt | awk 'length($0) > 10 && length($0) < 20' | head -5
fell past it.
like a telescope.'
common way.
as he could go.
the name again!'
```

## AWK Standard Options

### -v option

Option này cho phép lưu giá trị vào trong biến khi viết trên command line.

Ví dụ:

```
$ awk -v name=Jerry 'BEGIN{printf "Name = %s\n", name}'
Name = Jerry
```

### -f option

Option này được sử dụng khi chạy file awk.

```
$ awk -f example.awk alice_in_wonderland.txt | head -1
Alice's Adventures in Wonderland
```

## Built-in Variables

AWK cung cấp một số built-in variables, chúng đóng vài trò quan trọng khi chúng ta viết script. Tuy nhiên, ở đây tôi cũng chỉ đề cập đến một số biến tôi thường sử dụng.

### ARGC

ARGC sẽ giúp chúng ta biết số lượng các argument được nhập vào qua command line:

```
awk 'BEGIN {print "Arguments = ", ARGC}' 1 2 3
Arguments =  4
```

Chúng ta nhập 3 số 1 2 3 nhưng số lượng arguments ở đây lại là 4. Sử dụng biến ARGV như dưới đây, chúng ta sẽ biết được những argument nào đã được nhập.

### ARGV

ARGV sẽ lưu toàn bộ arguments từ command line.
Ví dụ:

```
$ awk 'BEGIN {
 for (i = 0; i < ARGC; i++){
   printf "ARGV[%d] = %s \n", i, ARGV[i]
 }
}' 1 2 3
ARGV[0] = awk 
ARGV[1] = 1 
ARGV[2] = 2 
ARGV[3] = 3 

```

Từ kết quả này, chúng ta biết được vì chương trình đếm awk là 1 argument, nên số lượng arguments nhập vào chương trình sẽ bằng 4.

### CONVFMT

Biến này sẽ lưu format của numbers. Giá trị default là ```%.6g```

```
$ awk 'BEGIN { print "Conversion Format =", CONVFMT }'
Conversion Format = %.6g
```

### FS

FS là biến chỉ định ký tự để chia mỗi record ra thành từng field. Chúng ta có thể sử dụng **-F** trên command line. Ví dụ dưới đây, tôi khai báo giá trị ```FS=","``` để chia từng record ra các fields.

```
$ cat addresses.csv | awk 'BEGIN {FS=","} {print $2 " - " $4}'
Doe - Riverside
McGinnis - Phila
Repici - Riverside
Tyler - SomeTown
Blankman - SomeTown
 Anne" - "9th
```

, sử dụng **-F** trên command line,

```
$ cat addresses.csv | awk -F"," '{print $2 " - " $4}'
Doe - Riverside
McGinnis - Phila
Repici - Riverside
Tyler - SomeTown
Blankman - SomeTown
 Anne" - "9th
```

### NF

NF chỉ số lượng field trong record hiện tại. Ví dụ dưới đây, tôi sẽ tìm record nào có nhiều hơn 3 field.

```
$ echo -e "One Two\nOne Two Three\nOne Two Three Four" | awk 'NF > 3'
One Two Three Four
```

### NR

NR chỉ số current record. Ví dụ, chúng ta sẽ in record cho đến khi số current record nhỏ hơn bằng 3:

```
$ cat mail-list | awk 'NR <= 3'
Amelia       555-5553     amelia.zodiacusque@gmail.com    F
Anthony      555-3412     anthony.asserturo@hotmail.com   A
Becky        555-7685     becky.algebrarum@gmail.com      A
```

Tiếp theo chúng ta sẽ in record có số current record bằng 3:

```
$ cat mail-list | awk 'NR == 3'
Becky        555-7685     becky.algebrarum@gmail.com      A
```

### FNR:

FNR tương tự với NR, nhưng sẽ chỉ cho number record với file hiện tại. Ví dụ:

```
$ awk 'NR == 3' mail-list inventory-shipped 
Becky        555-7685     becky.algebrarum@gmail.com      A
$
$ awk 'FNR == 3' mail-list inventory-shipped 
Becky        555-7685     becky.algebrarum@gmail.com      A
Mar  15  24  34 228
```

## Regular Expressions

### Dot

Dot ```.``` sẽ matches với tất cả single character ngoại trừ 'end of line'.

```
$ echo -e "cat\nbat\nfun\nfin\nfan" | awk '/f.n/'
fun
fin
fan
```

### Start of line

Ở ví dụ dưới đây, tôi sẽ in tất cả các dòng bắt đầu bằng ```The```

```
$ echo -e "This\nThat\nThere\nTheir\nthese" | awk '/^The/'
There
Their
```

### End of line

Ở ví dụ dưới đây, tôi sẽ in tất cả các dòng kết thúc bằng ```e```

```
$ echo -e "This\nThat\nThere\nTheir\nthese" | awk '/e$/'
There
these
```

### Match character set

Ở ví dụ dưới đây chúng ta sẽ tìm tất cả dòng **match** với pattern character trong set ```[CT]``` + ```all``` (**Call** và **Tall**):

```
echo -e "Call\nTall\nBall\ncall\ntall" | awk '/[Ct]all/'
Call
tall
```

### Exclusive

Ở ví dụ dưới đây chúng ta sẽ tìm tất cả dòng **không match** với pattern character trong set ```[CT]``` + ```all``` (```Call``` và ```Tall```):

```
$ echo -e "Call\nTall\nBall" | awk '/[^CT]all/'
Ball
```

### Alternation

Logic dưới đây chỉ đơn giản thêm login **or** vào pattern:

```
$ echo -e "Call\nTall\nBall\nSmall\nShall" | awk '/Call|Ball/'
Call
Ball
```

### Zero or One Occurrence

Một character khi thêm ```?``` đằng sau sẽ biến character đó thành optional character:

```
$ echo -e "Colour\nColor" | awk '/Colour/'
Colour
$ echo -e "Colour\nColor" | awk '/Colou?r/'
Colour
Color
```
### Zero or More Occurrence

Ở đây sẽ tìm tất cả các giá trị match với 0 hoặc nhiều character đứng trước ```*```:

```
$ echo -e "ca\ncat\ncatt" | awk '/cat*/'
ca
cat
catt
```

### One or More Occurrence

Ở đây sẽ tìm tất cả các giá trị match với 0 hoặc nhiều character đứng trước ```*```:

```
echo -e "ca\ncat\ncatt" | awk '/cat+/'
cat
catt
```

### Grouping

Chúng ta dùng ```()``` để nhóm các pattern và ```|``` dùng cho alternate:

```
$ echo -e "Apple Juice\nApple Pie\nApple Tart\nApple Cake" | awk  '/Apple (Juice|Cake)/'
Apple Juice
Apple Cake
```



