
# Introduction to ASCII
ASCII (American Standard Code for Information Interchange) is a 7-bit character encoding standard used in computers, communication systems, and text-based data processing. Each ASCII character is represented by a 7-bit binary number (values 0 to 127), allowing for a total of 128 distinct characters.

### Purpose and History
ASCII was developed in 1963 by the American National Standards Institute (ANSI) and the American Standards Association (ASA) to create a universal encoding system for text and control characters. It was derived from telegraph codes and designed for interoperability between different hardware and software systems.

The ASCII standard became widely adopted in computing, replacing earlier proprietary character sets. It was integrated into early operating systems such as UNIX and MS-DOS and remains foundational in modern character encoding.

### Technical Characteristics
7-bit encoding (values 0–127)
Character set categories:
Control characters (0-31, 127) – Non-printable commands (e.g., line feed, carriage return)
Printable characters (32-126) – Letters, numbers, punctuation, and symbols
Standard byte representation: Stored as one byte with the most significant bit (MSB) set to 0 in 8-bit systems
Compatible with modern encodings (UTF-8, Unicode)

### Role in Computing
ASCII serves as the basis for text representation in:

Programming (source code storage)
Networking protocols (HTTP, SMTP, FTP headers)
Command-line interfaces (Linux, Windows shells)
Data transmission (ASCII-based file formats like .txt and .csv)
ASCII remains fundamental in computing despite the evolution of Unicode, ensuring backward compatibility and efficient text representation in legacy systems.

# ASCII Character Encoding
### Encoding Structure
ASCII uses a 7-bit encoding scheme, assigning a unique binary value (0000000 to 1111111) to each character. It supports 128 distinct characters (0-127) and is stored in a single byte (8-bit systems) with the most significant bit (MSB) set to 0.

### Bit Representation
Each ASCII character is represented as:
```
b6  b5  b4  b3  b2  b1  b0  (7-bit ASCII)
```
Where `b6` is the most significant bit (MSB), and `b0` is the least significant bit (LSB).

### Encoding Ranges
```
| Decimal | Binary          | Hex  | Category         | Example Characters |
|---------|----------------|------|-----------------|--------------------|
| 0–31    | 0000000–0011111 | 0x00–0x1F | Control Characters | NULL, LF, CR, ESC |
| 32–47   | 0100000–0101111 | 0x20–0x2F | Punctuation        | Space, `!`, `"`, `#`, `$` |
| 48–57   | 0110000–0111001 | 0x30–0x39 | Digits (0-9)       | `0`, `1`, `2` ... `9` |
| 58–64   | 0111010–1000000 | 0x3A–0x40 | Special Symbols    | `:`, `;`, `<`, `=`, `>` |
| 65–90   | 1000001–1011010 | 0x41–0x5A | Uppercase Letters  | `A` - `Z` |
| 91–96   | 1011011–1100000 | 0x5B–0x60 | Special Symbols    | `[`, `\`, `]`, `^`, `_` |
| 97–122  | 1100001–1111010 | 0x61–0x7A | Lowercase Letters  | `a` - `z` |
| 123–126 | 1111011–1111110 | 0x7B–0x7E | Special Symbols    | `{`, `|`, `}`, `~` |
| 127     | 1111111 | 0x7F | Control Character | DEL |
```

### Control Characters (0–31, 127)
Control characters are non-printable and used for text formatting, device control, and communication.
```
| ASCII Code | Binary  | Name | Function |
|------------|--------|------|----------|
| 0 (0x00)  | 0000000 | NULL | Terminates strings in C |
| 7 (0x07)  | 0000111 | BEL  | Triggers system beep |
| 8 (0x08)  | 0001000 | BS   | Backspace |
| 9 (0x09)  | 0001001 | TAB  | Horizontal tab |
| 10 (0x0A) | 0001010 | LF   | Line feed (Newline) |
| 13 (0x0D) | 0001101 | CR   | Carriage return |
| 27 (0x1B) | 0011011 | ESC  | Escape sequence starter |
| 127 (0x7F) | 1111111 | DEL | Delete character |
```

### Printable Characters (32–126)
Includes letters, digits, punctuation, and special symbols. These are directly visible in text representation.
```
| Decimal | Binary  | Hex  | Character |
|---------|--------|------|-----------|
| 32      | 0100000 | 0x20 | (Space)   |
| 33      | 0100001 | 0x21 | !         |
| 34      | 0100010 | 0x22 | "         |
| 35      | 0100011 | 0x23 | #         |
| 36      | 0100100 | 0x24 | $         |
| ...     | ...     | ...  | ...       |
| 65      | 1000001 | 0x41 | A         |
| 66      | 1000010 | 0x42 | B         |
| 67      | 1000011 | 0x43 | C         |
| ...     | ...     | ...  | ...       |
| 97      | 1100001 | 0x61 | a         |
| 98      | 1100010 | 0x62 | b         |
| 99      | 1100011 | 0x63 | c         |
| ...     | ...     | ...  | ...       |
| 122     | 1111010 | 0x7A | z         |
| 123     | 1111011 | 0x7B | {         |
| 124     | 1111100 | 0x7C | |         |
| 125     | 1111101 | 0x7D | }         |
| 126     | 1111110 | 0x7E | ~         |
```

### Storage in Memory
- Stored as 7-bit values in legacy systems.
- In 8-bit systems, ASCII characters are stored with the 8th bit (MSB) set to 0.
- In modern Unicode (UTF-8), ASCII values remain unchanged for backward compatibility.

### Example in Python
```
# Convert character to ASCII value
print(ord('A'))  # Output: 65

# Convert ASCII value to character
print(chr(65))  # Output: 'A'
```