LZ77 Compression Algorithm — Interactive Demo
A step-by-step visual demo of the LZ77 sliding-window compression algorithm, built with Python/tkinter.
Features

Step-by-step encoding — advance one token at a time or run all at once
Animated playback — Play / Pause / Stop with 4 speed settings
Visual strip — colour-coded character view showing Search Window, Lookahead Buffer, cursor, match source/destination, and next literal
Decoding — replay decompression token-by-token after encoding completes
Operation log — verbose per-step explanation of every match/literal decision
Configurable parameters — adjustable Search Window size (max offset u) and Lookahead size (max match length n)

Requirements
Python 3.x — no external dependencies (tkinter is part of the standard library).
Usage - intro_to_comm_LZ77.py

Enter an input string (space-separated symbols or a plain string)
Set Search Window and Lookahead sizes
Press Prepare / Reset, then step through encoding and decoding

Token Format
Each output token is (u, n, s):

u — offset (how far back the match starts)
n — match length (symbols to copy)
s — next literal symbol after the match ((0, 0, s) = pure literal)
