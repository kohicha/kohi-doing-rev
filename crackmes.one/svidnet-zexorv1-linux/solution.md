2 solutions

# Getting the valid key

```
strings ZEXORv1_wayland

<SNIP>
AEXORRBSHA36325S33
<span foreground='green' size='large'>
 NICE! You cracked it!</span>
Congrats! You actually did it!
<span foreground='red' size='large'>YOU FAILED</span>
Wrong key dude. Keep trying!(no cheating .)
<SNIP>
```
!(alt text)[1.png]

# Patching the binary

Open the binary in binary ninja and find the `btn_clicked()` function

!(alt text)[2.png]

Change the view to disassambly, then flip the je to jne

!(alt text)[3.png]

!(alt text)[4.png]

save the file, then run the binary again and input any key.

!(alt text)[5.png]
