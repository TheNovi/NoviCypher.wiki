# All of the basics
_First please remember: this cipher uses "only" two directions `left to right` and `top to down`. This will become important soon._<br>
<br>
## Foundation
Let's get right to the point.<br>
We have a string, which we want to encrypt.
```
Hello, world!
```
Now shuffle it. (By random)
```
l!,owl leorHd
```
And above every character write in which place it was. (Starting with 0)
```
10 12 5 4 7 3 6 2 1 8 9 0 11
l    !   ,   o w l     l  e o  r H d
```
Now for security purposes and because cipher works `left to right`.<br>
We rewrite it so, number `n` is after `n-1` they can have same number `n-1`.<br>
I really don't know how to explain it. So here is our example.
```
8 9 5 4 7  3 5 2 1 7 7   0  8
l  !  ,  o  w  l    l  e  o  r  H  d
```
Now for more complexity let's add another line.<br>
The procedure is exactly the same, with the only difference we don't shuffle 'bottom row' but most upper one. (This is only case when cipher goes `down to top`)
```
4 5 0 2  5 1 3 4 2 5 2  0 3 
1 6 7 4  0 5 5 6 6 7 3  8 2 
l  !  ,  o  w l     l  e  o  r  H d
```
Also, let's convert our chars to ASCII and subtract 32 from every one of them. (Lowest printable ASCII char is ' ' with number 32)
```
4  5 0  2  5  1  3 4  2  5  2  0  3 
1  6 7  4  0  5  5 6  6  7  3  8  2 
76 1 12 79 87 76 0 76 69 79 82 40 68
```
And that it's all from foundation.<br>
Also, keep in mind you can add as many rows as you want.<br>
And don't forget to read the next chapter of this wiki, where the main strength of this cipher is hidden.


## Key
Key is what make this cipher secure.<br>
Key is made from a series of numbers n where `0 <= n < [number of columns]`, which are chosen by the user.
```
16 8 45 3 575 2 156 4 8
```
### Encode
Let's use our cipher from the last chapter.
And we are going to apply key: `4`
```
4  5 0  2  5  1  3 4  2  5  2  0  3 
1  6 7  4  0  5  5 6  6  7  3  8  2 
76 1 12 79 87 76 0 76 69 79 82 40 68
```
First let's give numbers to columns.
```
0  1 2  3  4  5  6 7  8  9  10 11 12

4  5 0  2  5  1  3 4  2  5  2  0  3 
1  6 7  4  0  5  5 6  6  7  3  8  2 
76 1 12 79 87 76 0 76 69 79 82 40 68
```
Now it will be little complicated.<br>
First grab column of digit from our key (`4` in our case)<br>
_Remmeber about second `top to down` direction, now it's time to use it._<br>
Everything before column `4` (including it self) is going to stay same.
But everything after is going to be sorted. So it can be decoded (to it's before state) by 4th column.<br>
Also, keep in mind everything in the row is going to be sort as one.<br>
I know it's very confusing right now. This is how it looks
```
             4th
 4  5  0  2  5  5  5  6  6  7  3  8  2 
 1  6  7  4  0  1  3  4  2  5  2  0  3 
76  1 12 79 87 76  0 76 69 79 82 40 68 
```
Which when we decrypt without knowing the key we get:
```
 dwlor,e!oHll
```
If you still don't know what's going on.<br>
_Here is our cipher for quicker reference_
```
           4th

4  5 0  2  5  1  3 4  2  5  2  0  3 
1  6 7  4  0  5  5 6  6  7  3  8  2 
76 1 12 79 87 76 0 76 69 79 82 40 68
```
First, let's ignore everything before line `4`<br>
```
5  1  3 4  2  5  2  0  3 
0  5  5 6  6  7  3  8  2 
87 76 0 76 69 79 82 40 68
```
Now turn your head 90° clock wise.<br>
You should see something which looks like cipher.<br>
Now find the lowest number on the top row (`5 0 87` so it's `0`)<br>
Now switch left most column (`1 3 4 2 5 2 0 3`) with column under `0` (`5 5 6 6 7 3 8 2`)<br>
Do this for every column.<br>
_Warrning: That head turn messed up with directions. When you turn your head you have to search lowest numbers `right to left`_
### Decode
Decode is the same as decoding cipher. With two differences:
1. You do it Horizontally
2. Moving full row instead of one.
So
```
 4  5  0  2  5  5  5  6  6  7  3  8  2
 1  6  7  4  0  1  3  4  2  5  2  0  3
76  1 12 79 87 76  0 76 69 79 82 40 68
```
Key is `4`
```
           4th
4  5 0  2  5  1  3 4  2  5  2  0  3 
1  6 7  4  0  5  5 6  6  7  3  8  2 
76 1 12 79 87 76 0 76 69 79 82 40 68
```