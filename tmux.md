Nguồn tham khảo: [tmux](https://github.com/tmux/tmux/wiki)

Trong khoảng thời gian work from home, việc sử dụng ssh để kết nối từ xa trở nên thường xuyên hơn. Lúc này tôi gặp một vấn đề, việc training một model deep learning tốn khá nhiều thời gian, mà khi kết nối ssh không ổn định, việc train sẽ bị dừng lại. Điều này lấy rất nhiều thời gian của tôi. Vì lý do này, tôi phải dùng tmux để tạo một screen ở remote terminal. Việc này có thể giúp các process vẫn tiếp tục thực hiện ngay cả khi tôi ngắt kết nối ssh.
 
# tmux là gì?

Ở trang wiki của tmux có ghi rất cụ thể và dễ hiểu nên tôi sẽ copy lại ở đây:


tmux is a program which runs in a terminal and allows multiple other terminal programs to be run inside it. Each program inside tmux gets its own terminal managed by tmux, which can be accessed from the single terminal where tmux is running - this called multiplexing and tmux is a terminal multiplexer.

The main uses of tmux are to:

- Protect running programs on a remote server from connection drops by running them inside tmux.

- Allow programs running on a remote server to be accessed from multiple different local computers.

- Work with multiple programs and shells together in one terminal, a bit like a window manager.

For example:

- A user connects to a remote server using ssh(1) from an xterm(1) on their work computer and run several programs. perhaps an editor, a compiler and a few shells.

- They work with these programs interactively, perhaps start compiling, then close the xterm(1) with tmux and go home for the day.

- They are then able to connect to the same remote server from home, attach to tmux, and continue from where they were previously.

## Manual page

Manual page có thể đọc trực tiếp từ command line qua lệnh dưới đây

```
$ man 1 tmux
```

# Basics

## Creating sessions

Chúng ta tạo tmux session như dưới đây:

```
$ tmux new
```

Vì đây là session đầu tiên, nên tmux server sẽ được khởi động. Session mới này sẽ có mở ra 1 window có index 0. Tên default của từng session là index của session
. Chúng ta có thể đặt tên cho session như sau:

```
$ tmux new -ssession_name_1
```

Tên của session sẽ được nhập đằng sau ```-s```, ở đây là session_name_1.

Các session đã được tạo có thể được list ra bằng lệnh sau:

```
$ tmux ls
0: 1 windows (created Fri Feb 11 16:16:14 2022) (attached)
session_name_1: 1 windows (created Fri Feb 11 16:18:13 2022) (attached)
```

Có thể thấy, 2 session đã được tạo, tên session đầu tiên là ```0```, và tên session tiếp theo được tạo là ```session_name_1```. Các session này sẽ được tự động attach. Để detach session, chúng ta dùng câu lệnh sau:

```
$ tmux detach
```

## Splitting the window:

Ở session mới chúng ta có thể chia màn hình bằng cách sử dụng ```splitw```:

```
$ tmux spliw -h
```

![](https://github.com/btt46/Tech-Wiki/blob/main/data/imgs/tmux_split.png)


```splitw``` có một số flags như dưới đây:

- ```-h```: chia theo chiều ngang

- ```-v```: chia theo chiều dọc.

- ```-f```: tạo ra một pane mới 

- ```-b```: dùng để di chuyển panel left-right, up-down

![](https://github.com/btt46/Tech-Wiki/blob/main/data/imgs/tmux_split_f.png)

