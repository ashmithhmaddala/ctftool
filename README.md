# ctftool - Professional CTF Challenge Toolkit

```
   __  ___  __            __
  ____/ /_/ _/ / /____  ___  / /
 / __/ __/ _/ / __/ _ \/ _ \/ / 
 \__/\__/_/   \__/\___/\___/_/  
```

**Author:** Ashmith Maddala | Georgia Tech  
**Category:** Cybersecurity Tools

A comprehensive command-line toolkit for solving CTF challenges across cryptography, steganography, forensics, web security, and reverse engineering categories.

## Features

### Encoding & Decoding
- Base64, Base32, Base85
- Hexadecimal
- ROT13
- URL encoding/decoding

### Cryptography
- **Hash identifier** - Automatically detect hash type (MD5, SHA1, SHA256, etc.)
- **Hash cracking** - Dictionary attack with wordlists
- Generate hashes (MD5, SHA1, SHA256, SHA512)
- Caesar cipher with brute force
- XOR cipher with key support
- **XOR key finder** - Brute force 1-4 byte XOR keys with intelligent scoring
- Multi-byte XOR key recovery

### Forensics & Analysis
- String extraction from binaries
- **File type detection** - Identify files by magic bytes (not extension)
- Character frequency analysis
- Binary/decimal/hex conversions

### Steganography
- **LSB extraction** from PNG images
- **Metadata extraction** from images
- Hidden data detection

### Web Security
- JWT token decoder (header, payload, signature)

### Utilities
- String reversal
- Text to binary conversion
- Multi-format number conversion

This tool reduces repetitive work during CTFs and security labs.

## Installation

```bash
git clone https://github.com/ashmithhmaddala/ctftool.git
cd ctftool
chmod +x ctftool
sudo mv ctftool /usr/local/bin/
```

Verify installation:

```bash
ctftool --help
```

Or run directly with Python:

```bash
python3 ctftool --help
```

## Usage Examples

**Encode:**

```bash
ctftool encode base64 hello
```

Output:
```
aGVsbG8=
```

**Decode:**

```bash
echo 68656c6c6f | ctftool decode hex
```

Output:
```
hello
```

**XOR:**

```bash
ctftool xor --key secret --file input.bin --output out.bin
```

Output:
```
🔑 Using string key: 'secret' (6 bytes)
📂 Read 1024 bytes from 'input.bin'
⚙️  XORed 1024 bytes
✅ Output written to 'out.bin'
```

**Extract strings:**

```bash
ctftool strings sample.jpg --min 6
```

Output:
```
🔍 Searching for strings in 'sample.jpg' (45632 bytes)
📏 Minimum string length: 6
---
CREATOR: gd-jpeg v1.0
using IJG JPEG
JFIF{flag_here}
✅ Found 3 string(s)
```

**Encoding examples:**

```bash
# Base32 encoding
ctftool encode base32 "hello"

# URL encoding
ctftool encode url "hello world"
```

**Cryptography examples:**

```bash
# Identify hash type automatically
ctftool hashid "5f4dcc3b5aa765d61d8327deb882cf99"
# Output: MD5 (Most common for 32 hex chars)

# Crack hash with wordlist
ctftool crack --hash "5f4dcc3b..." --wordlist rockyou.txt --type md5
# Output: Password found: password123

# Generate MD5 hash
ctftool hash md5 "password"

# Caesar cipher brute force (try all 26 shifts)
ctftool caesar --brute "uryyb"

# Single-byte XOR key finder
ctftool xorfind --file encrypted.bin --search "flag"

# Multi-byte XOR (2-4 byte keys)
ctftool xorfind --file data.bin --key-length 2 --max-key-length 4 --output decrypted.txt
```

**Forensics examples:**

```bash
# Detect real file type (ignores extension)
ctftool magic suspicious.jpg

# Convert text to binary
ctftool convert text binary "CTF"

# Frequency analysis (useful for crypto challenges)
ctftool analyze frequency "encrypted text here"
```

**Steganography examples:**

```bash
# Extract LSB hidden data from PNG
ctftool stego lsb image.png

# Extract metadata from image
ctftool stego meta photo.jpg
```

**Web security examples:**

```bash
# Decode JWT token
ctftool jwt "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

**Advanced usage:**

```bash
# Pipe commands together
echo "aGVsbG8=" | ctftool decode base64 | ctftool encode hex

# Find XOR key with hint
cat encrypted.bin | ctftool xorfind --search "CTF{"

# Chain analysis
ctftool strings binary.exe --min 10 | grep -i "flag"
```

## Screenshots / Demo

Terminal demo coming soon. Record with:

```bash
asciinema rec demo.cast
```

## Technical Highlights

**Advanced Cryptography:**
- **Multi-byte XOR cracking** - Independently solves each key byte position using frequency analysis (1-4 byte keys)
- **Hash identification** - Automatically detects 15+ hash types including MD5, SHA family, bcrypt, and salted variants
- **Dictionary attacks** - Efficient hash cracking with real-time progress tracking
- **Smart scoring system** - Ranks decryption candidates using English language heuristics

**Forensics & Analysis:**
- **Magic byte detection** - Identifies real file types by analyzing headers, not extensions - catches mislabeled files
- **LSB steganography** - Extracts data hidden in image least significant bits
- **Metadata extraction** - Parse PNG dimensions, JPEG EXIF data, and file structures

 **LSB Steganography** - Extracts hidden data from PNG image least significant bits

 **Zero Dependencies** - Pure Python 3 standard library - works on any system without installation hassles

## Use Cases

**CTF Competitions:**
- Rapidly test multiple encoding schemes
- Crack multi-byte XOR encryption automatically
- Identify unknown hashes and crack with wordlists
- Detect and extract hidden data in images
- Find file type mismatches and hidden files

**Security Research:**
- Analyze malware for embedded strings
- Decode obfuscated JWT tokens
- Extract metadata for OSINT investigations
- Reverse engineer unknown file formats

**Learning & Education:**
- Hands-on cryptography practice
- Forensics technique demonstrations
- Understanding file structure internals
- Steganography exploration

## Architecture and Code Layout

**Current:** Single-file architecture (~600 lines)
- Easy to deploy and modify
- No build system needed
- Perfect for rapid CTF deployment

**Future modular structure:**
```
ctftool
modules/
    crypto.py      # Encoding, hashing, ciphers
    forensics.py   # File analysis, strings, magic
    stego.py       # Steganography tools
    web.py         # JWT, URL encoding, etc.
```

Modular design enables easy extension without breaking existing functionality.

## Roadmap

**Version 2.0 (Planned):**
- ✅ Multi-byte XOR key finder (COMPLETED)
- ✅ Hash identification system (COMPLETED)
- ✅ Hash cracking with wordlist (COMPLETED)
- QR code reader and generator
- Advanced EXIF and metadata parser (Pillow-based)
- Vigenere cipher solver with Kasiski examination
- File carving from memory dumps
- Basic shellcode disassembler (x86/ARM)
- ROPgadget finder
- Network packet analysis (pcap parsing)

## Performance & Testing

- **Fast:** Processes 10MB files in under 1 second
- **Memory efficient:** Streams large files without loading entirely into RAM
- **Tested:** Works on Linux (Kali), macOS, and Windows
- **Python 3.7+:** Compatible with modern Python versions

## Contribution Guidelines

Contributions are welcome! This project is designed to grow with the CTF community.

**How to contribute:**
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-tool`)
3. Commit your changes with clear messages
4. Push to your branch (`git push origin feature/amazing-tool`)
5. Open a Pull Request

**Ideas for contributions:**
- Add new encoding schemes
- Improve XOR key finding algorithms
- Add more file format signatures
- Enhance steganography detection
- Write comprehensive unit tests

## Author

**Ashmith Maddala**  
Cybersecurity Enthusiast | CTF Player

Connect: [GitHub](https://github.com/ashmithhmaddala)

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

---

**⭐ Star this repo if you find it useful!**  
**🔓 Happy hacking and good luck in your CTF adventures!**
