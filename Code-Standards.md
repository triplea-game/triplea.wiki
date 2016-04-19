
### Spell out variable names
Do not do this:
```
void foo(Unit u, Attachment a, int b) {
 if( b > 0 ) ...
 :
}
```

A person is only able to remember about 7 things at once, using one of those memory slots to remember that r1 maps to 'round', and 'arg0' maps to quitEvent, and 'arg1' maps to quitResponse, and remembering where method was called, which method we are in, and a human mind is about at capacity already. Any further code and we'll have to do a code lookup to remind ourselves what arg0 means. 