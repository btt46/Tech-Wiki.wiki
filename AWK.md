## AWK Language

AWK là một ngôn ngữ lập trình chuyên dùng để tìm kiếm dữ liệu text. Tuy đây là một ngôn ngữ cũ nhưng so với ngôn ngữ khác nó giúp người dùng tìm kiếm dữ liệu trên file text một cách dễ dàng. Đặc biệt các câu lệnh của AWK có thể thực hiện ngay trên command line.

Về cấu trúc, một câu lệnh của AWK được sẽ gồm có 2 thành phần là _pattern_ và _action_, các câu lệnh sẽ được viết trên từng dòng như dưới đây:

```
pattern { action }
pattern { action }
...
```

Một chương trình AWK có thể được chạy bằng nhiều cách khác nhau. Với những chương trình có ít câu lệnh thì thường được chạy ngay trên command line cùng các câu lệnh khác. Khi chạy trên command line, chúng ta sẽ sử dụng cấu trúc như dưới đây, trong đó chương trình (program) được viết trong dấu '' :

```
awk 'program' input_file_1 input_file_2 ...
```

Ví dụ, tôi muốn tìm dòng đâu tiên trong file alice_in_wonderland.txt có chứa từ "Alice":

```
$ awk '/Alice/ {print}' alice_in_wonderland.txt | head -1
Alice's Adventures in Wonderland
```


