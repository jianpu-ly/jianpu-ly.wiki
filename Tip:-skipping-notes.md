### Skipping notes

use the Lilypond `\skip` command:

`L: aa { \skip 1 } bb`

### How to make the lyrics to skip the intro

Q: Normally the lyrics would show up in the intro section without any controls, i.e., the leading part that involves only instrument, not songs. How to skip the intro?

A: To make the lyrics skipping the intro, and show up under the verse instead, 

#### Method 1

Use the Lilypond `\skip` command which you can just write into an L: line:

```
1 2 3 4 5 6 5 - 5 4 3 2 1 - - -
L: \repeat unfold 7 { \skip 1 } And here are the words.
```

#### Method 2

Use the parentheses:

`[( 1 2\ 3\ )] c4 - |`

------

- [Credit 1](https://github.com/ssb22/jianpu-ly/issues/21)
- [Credit 2](https://github.com/ssb22/jianpu-ly/issues/89)