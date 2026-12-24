<picture>
  <source media="(max-width: 640px)" srcset="docs/assets/banner-phone.svg">
  <img src="docs/assets/banner.svg" width="100%" alt="Huffman Compressor: a lossless Huffman file compressor with a menu and a command line">
</picture>

<p align="center">
<br>
<a href="https://github.com/Saatwik-V/huffman-file-compressor/actions/workflows/ci.yml"><img src="https://github.com/Saatwik-V/huffman-file-compressor/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
<a href="https://sonarcloud.io/summary/new_code?id=Saatwik-V_Software-Engineering-Jackfruit"><img src="https://sonarcloud.io/api/project_badges/measure?project=Saatwik-V_Software-Engineering-Jackfruit&metric=alert_status" alt="SonarCloud quality gate"></a>
<img src="https://img.shields.io/badge/GoogleTest-131_tests-brightgreen" alt="131 tests">
<br><br>
<b>Team project</b> (4 people) &nbsp;·&nbsp; <b>My part:</b> project lead, architecture and the compressor &nbsp;·&nbsp; <a href="docs/GUIDE.md">Technical guide</a>
</p>

## Watch the walkthrough

https://github.com/user-attachments/assets/2108b4c3-8539-4448-ae69-4a03abd4b5f9

<sub>About 90 seconds: the problem, the approach, how it fits together, then real proof from the team's terminal recording (compress, decompress, verify). The bit-length bars in the animation are illustrative. The full recordings are in [`docs/media/`](docs/media/).</sub>

## What it does

Huffman Compressor (project codename Jackfruit) shrinks a file with Huffman coding and gives back the exact same bytes when you decompress it. The archive carries a checksum, so a damaged or cut-off file is caught instead of silently producing garbage.

<table>
  <tr>
    <td width="25%" valign="top"><h3>Compress</h3>Any file into a small <code>.jack</code> archive.</td>
    <td width="25%" valign="top"><h3>Decompress</h3>Back to the original, byte for byte.</td>
    <td width="25%" valign="top"><h3>Stat</h3>Ratio and bits per symbol, read from the header without unpacking.</td>
    <td width="25%" valign="top"><h3>Validate</h3>CRC-32 check that flags corrupted or truncated archives.</td>
  </tr>
</table>

It runs two ways: a numbered menu for guided use, and `compress`, `decompress`, `stat` and `validate` commands for scripts.

## How it works

<picture>
  <source media="(max-width: 640px)" srcset="docs/assets/flow-phone.svg">
  <img src="docs/assets/flow.svg" width="100%" alt="File to frequency table to Huffman tree to bit stream to .jack archive with CRC-32">
</picture>

Common bytes get short codes and rare bytes get long ones. Ties are broken the same way every time, so the tree rebuilds identically from the stored frequency table. The 18-byte header holds the original size and the CRC-32 of the original file.

## Checked, not assumed

| Check | Result |
|---|---|
| Automated tests | **131** across unit, integration, end-to-end and fuzz suites |
| Sanitizers | Address and undefined-behaviour sanitizer builds run in CI |
| Round trip | Restored files compared with `cmp`, zero differences |
| Speed on a 5 MB file | **132 ms**, about 38 MB/s, with a peak of about 8.4 MB of memory |
| Damaged archive | A truncated archive is reported as a failed integrity check |

Measurements and logs: [performance baseline](docs/validation/performance-baseline.md), [test results](docs/validation/test-results.md), [security review](docs/validation/security-review.md).

## Try it

You need a C++17 compiler and CMake 3.14 or newer.

```bash
git clone https://github.com/Saatwik-V/huffman-file-compressor.git
cd huffman-file-compressor
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel

./build/jackfruit                      # menu
./build/jackfruit compress notes.txt   # writes notes.txt.jack
./build/jackfruit stat notes.txt.jack
./build/jackfruit validate notes.txt.jack
./build/jackfruit decompress notes.txt.jack -o restored.txt
ctest --test-dir build --output-on-failure   # run the 131 tests
```

## The team

Course UE24CS341A, Software Engineering, PES University. Two sprints, with an SRS, an architecture document, a test plan and a traceability report written alongside the code.

| Member | Owned |
|---|---|
| **Saatwik** (lead) | Compress use case: frequency table, Huffman tree, bit writer, encoder and the interactive menu |
| Tanmayi | Decompress use case: bit reader, decoder and the GoogleTest suite |
| Yuvraj | Statistics use case: archive reader and writer, SonarCloud and release packaging |
| Vibhav | Validation use case: CRC-32, integrity checks, sanitizers and the fuzz suite |

<details>
<summary><b>The .jack archive format</b></summary>

<br>

Three sections, all multi-byte numbers big-endian.

| Section | Contents |
|---|---|
| Fixed header, 18 bytes | Magic `JACK`, version, flags, original size (8 bytes), CRC-32 of the original file (4 bytes) |
| Frequency table | Symbol count (2 bytes), then one (symbol, frequency) pair, 9 bytes, for each byte value that appears |
| Payload | Total number of valid bits (8 bytes), then the packed bit stream, most significant bit first |

Full specification: [`docs/design/archive-format.md`](docs/design/archive-format.md).

</details>

<sub>Developed for UE24CS341A at PES University and shared for educational review.</sub>
