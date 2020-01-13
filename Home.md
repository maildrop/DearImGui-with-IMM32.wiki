Welcome to the DearImGui-with-IMM32 wiki!
# What is IME?
For historical reasons, Japanese input was created as a character device driver. This character device was a virtual Japanese typewriter.
In the days of MS-DOS, it was called a front-end processor (FEP). Today, it is called input method editor（IME).

![JapaneseTypeWriter](https://upload.wikimedia.org/wikipedia/commons/6/6d/Japanese_typewriter_SH-280.jpg)
This image is an old Japanese typewriter.
an user has picked up character from the board.
[Japanese typewriter SH-280.jpg](https://commons.wikimedia.org/wiki/File:Japanese_typewriter_SH-280.jpg)

Today, users do not use keyboards with such a large number of keys, but from the application's point of view, they appear to be using such a keyboard. In windows, that is the character you receive using WM_CHAR.

This mechanism worked very well, keeping application changes to a minimum.

Therefore, IME support is essential for today's Far East Asian character input.

# IME terminology

![overlay](https://raw.githubusercontent.com/maildrop/DearImGui-with-IMM32/master/doc/window-layer.png)
