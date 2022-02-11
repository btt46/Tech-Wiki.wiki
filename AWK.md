Nguồn tham khảo: [AWK User's Guide](https://www.gnu.org/software/gawk/manual/gawk.html#Getting-Started)

[Data](https://github.com/btt46/Tech-Wiki/tree/main/data/awk) sử dụng:

- alice_in_wonderland.txt

- inventory-shipped

- mail-list

## AWK Language

AWK là một ngôn ngữ lập trình chuyên dùng để tìm kiếm dữ liệu text. Tuy đây là một ngôn ngữ cũ nhưng so với ngôn ngữ khác nó giúp người dùng tìm kiếm dữ liệu trên file text một cách dễ dàng hơn. Đặc biệt các câu lệnh của AWK có thể thực hiện ngay trên command line.

Về cấu trúc, một câu lệnh của AWK được sẽ gồm có 2 thành phần là _pattern_ và _action_, các câu lệnh sẽ được viết trên từng dòng như dưới đây:

```
pattern { action }
pattern { action }
...
```

### Run AWK's file
Một chương trình AWK có thể được chạy bằng nhiều cách khác nhau. Với những chương trình có ít câu lệnh thì thường được chạy ngay trên command line cùng các câu lệnh khác. Khi chạy trên command line, chúng ta sẽ sử dụng cấu trúc như dưới đây, trong đó chương trình (program) được viết trong dấu '' :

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

Cá nhân tôi thường sử dụng cách thứ nhất và viết trong shell script. Ngoài ra có một số cách khác để chạy chương trình AWK, có thể tham khảo ở trang [AWK User's Guide](https://www.gnu.org/software/gawk/manual/gawk.html#Getting-Started)

### Vấn đề về Quoting

Dưới đây có 2 cách để chạy lệnh AWK trên command line:

```
$ awk 'BEGIN { print "Don\47t Panic!"}'
```
và,

```
$ awk "BEGIN { print \"Don't Panic!`\"}"ß
```

Ở ví dụ thứ nhất, trong luật về dấu quote của shell, do chúng ta sử dụng '' để viết câu lệnh nên dấu ```'``` của từ ```Don't``` sẽ được thay bằng ```\47```.

Với ví dụ thứ hai, chúng ta dùng double quote "" để viết câu lệnh, nên cần thêm backslash ```\``` trước dấu double quote của string → ```\"...\"```

Việc sử dụng dấu single-quote và double-quote trong AWK khá dễ nhầm, nên chú ý khi sử dụng.

