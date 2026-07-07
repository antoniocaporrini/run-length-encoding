# run-length-encoding

A small RLE-based file compressor written in C.

This project is a simple implementation of **Run-Length Encoding**, a basic compression technique that stores repeated consecutive bytes as a pair:

```txt
byte + number of repetitions
```

For example, a sequence like:

```txt
AAAAAA
```

can be represented as:

```txt
A 6
```

The goal of this project is educational: it shows how a very simple compression algorithm works at byte level.

## How it works

The program reads data from **standard input** and writes the result to **standard output**.

It supports two modes:

- `compress`: compresses the input using Run-Length Encoding
- `decompress`: restores a file previously compressed with this program

## Build

Compile the program with:

```bash
gcc rle.c -o rle
```

## Usage

Compress a file:

```bash
./rle compress < yinyang.ppm > yinyang.ppm.rle
```

Decompress it back:

```bash
./rle decompress < yinyang.ppm.rle > yinyang.ppm.decompressed
```

You can compare the original file and the decompressed file with:

```bash
diff yinyang.ppm yinyang.ppm.decompressed
```

If `diff` produces no output, the two files are identical.

## Supported file types

This program can work with any file at byte level, but it is most useful with **uncompressed files** that contain many repeated consecutive bytes.

Good examples are:

- plain text files with repeated characters
- `.ppm` image files
- raw binary files
- generated test files with long repeated sequences

RLE compression works best when the input contains long runs of the same byte.

## File types that are not ideal

This compressor is usually not useful for files that are already compressed or encoded efficiently, such as:

- `.png`
- `.jpg` / `.jpeg`
- `.zip`
- `.gz`
- `.mp3`
- `.mp4`
- `.pdf`

With these files, the compressed output may become larger than the original file.

## Important note

This is not a general-purpose compressor like ZIP or gzip.

It is a small educational project that demonstrates the basic idea behind Run-Length Encoding.

Files compressed with this program should be decompressed using this same program.

## Example

```bash
gcc rle.c -o rle

./rle compress < yinyang.ppm > yinyang.ppm.rle
./rle decompress < yinyang.ppm.rle > yinyang.ppm.decompressed

diff yinyang.ppm yinyang.ppm.decompressed
```

## License

GPL-3.0
