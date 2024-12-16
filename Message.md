# Client-to-server protocol

After the client gets connected to the server via [accept](https://github.com/ArminKuburas/ft_irc/wiki/Functions#accept), they send a stream of bytes to each other. This stream contains messages separated by **Carriage Return** (CR, `\r`, or `0x0D`) and a new line (`\n`, or `0x0A`). These messages may be sent at any time from either side, and may generate zero or more reply messages.

Software should use UTF-8 character encoding. 

## Message format

An IRC message is a single line, delimited by a pair of `\r` and `\n` characters (Linux and Windows).

- When reading messages from a stream, read the incoming data into a buffer. Only parse and process a message once you encounter the `\r\n` at the end of it. If you encounter an empty message, silently ignore it.
- When sending messages, ensure that a pair of `\r\n` characters follows every single message your software sends out.

Messages have this format:

```
  message         ::= ['@' <tags> SPACE] [':' <source> SPACE] <command> <parameters> <crlf>
  SPACE           ::=  %x20 *( %x20 )   ; space character(s)
  crlf            ::=  %x0D %x0A        ; "carriage return" "linefeed"
```

The specific parts of an IRC message are:

- **tags**: Optional metadata on a message, starting with `('@', 0x40)`.
- **source**: Optional note of where the message came from, starting with `(':', 0x3A)`.
- **command**: The specific command this message represents.
- **parameters**: If it exists, data relevant to this specific command.

Most IRC servers limit messages to 512 bytes in length, including the trailing `CR-LF` characters.

[source](https://modern.ircdocs.horse/#architectural)