# modmask
Build a minimal X11 application to display special keys (Ctrl, ALT, Shift) key codes


## Motivation
In October 2026 I started exploring the Emacs editor, which makes heavy use of the ALT key.
However, some Emacs keybindings are overridden by my window manager ([dwm](dwm.suckless.org)),
my plan is to modify the wm to use another key.

dwm is an X11 based application and special keys are associated to a numerical code, see this table

| key    | code      | value  |
| ------ | --------- | ------ |
| Shift  | ShiftMask | (1<<0) |
| Ctrl   | CtrlMask  | (1<<2) |
| Alt    | ?         |    ?   |
| Alt-GR | ?         |    ?   |

I don't know the code for the ALT key or the Windows key, so I'll develop an application to give this information.
No google searches allowed :)


## Specification
> build an X11 application that on key presses displays the key code of the modifier key pressed


## How I decomposed the problem
### Modify an existing program
I decided to modify the [st](st.suckless.org) terminal source code to support my requirements.
The original goal was to strip every unused terminal feature down to a window and an event loop.
The task was carried out incrementally, but the end result had still too much terminal related code.

*BONUS:* I developed an LLVM based tool to detect unreachable functions and print their source locations.
This improved the experience of removing almost 3000 LOC.

### Simplest X11 application
I found a [minimal X11 example](rosettacode.org/wiki/Window_creation/X11#C) from Rosetta code.

```c
#include <X11/Xlib.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
	Display *d;
	Window w;
	XEvent e;
	const char *msg = "Press any key, `q` to quit";
	int s;

	d = XOpenDisplay(NULL);
	if (d == NULL) {
		fprintf(stderr, "Cannot open display\n");
		exit(1);
	}

	s = DefaultScreen(d);
	w = XCreateSimpleWindow(
		d, RootWindow(d,s),
		10, 10,
		100, 100,
		1,
		BlackPixel(d,s),
		WhitePixel(d,s)
	);

	XSelectInput(d, w, ExposureMask | KeyPressMask);
	XMapWindow(d, w);

	while (1) {
		XNextEvent(d, &e);
		if (e.type == Expose) {
			XFillRectangle(d, w, DefaultGC(d,s), 20, 20, 10, 10);
			XDrawString(d, w, DefaultGC(d,s), 10, 50, msg, strlen(msg));
		} else if (e.type == KeyPress) {
            break;
		}
	}

	return 0;
}

```

### Minimal modifications of `st`
(13/12/26) I had the intuition of using the terminal functionality if `st` to print my results instead of stdout.
This solution keeps most of the terminal functionality but never opens the shell.
Print statements are substituted with calls to `twrite(const char*, int, int)` which puts the characters to the screen.

I consider this solution a good trade-off between implementing the specification and touching as little as possible the original code.

