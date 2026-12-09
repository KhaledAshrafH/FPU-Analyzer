<div align="center">

<img src="FPU-Analyzer-cover-rounded.png" alt="FPU Analyzer cover" width="100%" />

# FPU Analyzer

**32-bit x86 assembly in AT&T syntax that sums and averages n double-precision numbers on the x87 FPU, calling the C runtime's scanf and printf directly.**

<p>
  <img src="https://img.shields.io/badge/Assembly_%28AT%26T%29-6E4C13?style=for-the-badge&logo=gnu&logoColor=white" alt="Assembly (AT&T)" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/fpu-analyzer"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/FPU-Analyzer/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**FPU Analyzer** is a hand-written **32-bit x86 assembly** program in AT&T syntax. It reads a count *n*, then *n* double-precision numbers, and computes their **sum** and **average** on the **x87 floating-point unit**. There is no C source: `main` itself is written in assembly and calls the C library's `scanf` and `printf` directly, following the **cdecl** calling convention.

## ✨ Highlights

- **x87 arithmetic with memory operands**: every FPU instruction (`fldl`, `faddl`, `fdivl`, `fstpl`) works directly on a 64-bit double in the `.data` section, with no data moved through general-purpose registers.
- **Balanced FPU register stack**: each `fldl` is matched by an `fstpl`, so the eight-register x87 stack is empty again after every step and never overflows, whatever the value of *n*.
- **Count kept as a double**: the element counter is accumulated as `1.0 + 1.0 + …`, so the average is a single `fdivl counter`, with no integer-to-float conversion.
- **Doubles passed through the stack by hand**: a 64-bit `double` is pushed to `printf` as two 32-bit words, high word first, so it lands in memory in little-endian order (see the stack layout below).
- **One source, two platforms**: the file builds unchanged as a 32-bit Windows executable with MinGW, and as a Linux ELF after renaming three symbols.

## 🧠 How It Works

```mermaid
flowchart LR
    A["scanf %d → n"] --> B["scanf %lf → num"]
    B --> C["sum = sum + num<br/>fldl · faddl · fstpl"]
    C --> D["counter = counter + 1.0<br/>n = n − 1"]
    D --> E{"n > 0 ?"}
    E -- yes --> B
    E -- no --> F["average = sum / counter<br/>fldl · fdivl · fstpl"]
    F --> G["printf sum, avg"]
```

### x87 instructions used

| Instruction | Operand | Effect on the register stack |
|---|---|---|
| `fldl` | `m64` | Pushes a double from memory onto the stack, so it becomes **ST(0)** |
| `faddl` | `m64` | ST(0) = ST(0) + the double in memory |
| `fdivl` | `m64` | ST(0) = ST(0) / the double in memory |
| `fstpl` | `m64` | Rounds ST(0) to a 64-bit double, stores it in memory, then pops the stack |

The `l` suffix selects the 64-bit (double) form of each instruction. ST(0) is an 80-bit extended-precision register; every partial result is rounded back to an IEEE 754 double when `fstpl` stores it. The only general-purpose registers involved are `%esp` (argument passing) and `%eax` (the `scanf` format address).

### Data section

| Label | Directive | Role |
|---|---|---|
| `numOfElementsInput` | `.asciz "%d\0"` | `scanf` format for *n* |
| `numOfElements` | `.int 0` | *n*, decremented once per iteration |
| `numInput` | `.asciz "%lf\0"` | `scanf` format for each number |
| `num` | `.double 0.0` | the number just read |
| `sum`, `average` | `.double 0.0` | results |
| `counter` | `.double 0.0` | number of elements, as a double |
| `one` | `.double 1.0` | constant added to `counter` |
| `outSum`, `outAverage` | `.asciz "sum=%lf "`, `"avg=%lf"` | `printf` formats |

### Passing a double to `printf` (cdecl)

```asm
pushl sum+4        # high 32 bits
pushl sum          # low 32 bits
pushl $outSum      # format string
call  _printf
```

Arguments are pushed right to left, and the caller removes them afterwards (`add $24, %esp` for both calls). At the moment of the call, the stack holds:

| Address | Value | For `sum = 12.0` (traced in GDB) |
|---|---|---|
| `0(%esp)` | address of `outSum` | `0x0804c029` |
| `4(%esp)` | low 32 bits of `sum` | `0x00000000` |
| `8(%esp)` | high 32 bits of `sum` | `0x40280000` |

Together the two words form `0x4028000000000000`, the IEEE 754 encoding of 12.0.

## 🔬 FPU Trace

ST(0) read with GDB after every `faddl num` and after `fdivl counter` (Linux build, input `4`, `1.5 2.5 3 5`):

```text
after faddl num : ST0 = 1.5
after faddl num : ST0 = 4
after faddl num : ST0 = 7
after faddl num : ST0 = 12
after fdivl counter : ST0 = 3
sum=12.000000 avg=3.000000
```

## 💬 Example Runs

The program prints no prompts: it reads *n*, then *n* numbers separated by spaces or newlines.

| Input | Output |
|---|---|
| `4` / `1.5 2.5 3 5` | `sum=12.000000 avg=3.000000` |
| `3` / `-1.25 4.75 1e-3` | `sum=3.501000 avg=1.167000` |
| `6` / `2.5 3.5 4 10 -6 0.25` | `sum=14.250000 avg=2.375000` |
| `1` / `42` | `sum=42.000000 avg=42.000000` |

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | x86 (IA-32) assembly, AT&T syntax (GNU as) |
| **Floating point** | x87 FPU: fldl, faddl, fdivl, fstpl, IEEE 754 double precision |
| **Runtime** | C library scanf / printf (msvcrt on Windows, glibc on Linux) |
| **Toolchain** | GCC: 32-bit MinGW on Windows, gcc -m32 on Linux |
| **Concepts** | cdecl calling convention, x87 register stack, Stack frame layout |

## 📁 Project Structure

```text
FPU-Analyzer
├── FPU-Analyzer.s      # the program: .data variables + main (Windows symbol names _main, _scanf, _printf)
├── FPU-Analyzer.exe    # 32-bit Windows build (MinGW GCC 6.3.0)
└── LICENSE.md
```

## 🚀 Getting Started

> [!NOTE]
> Inside the loop, the `scanf` arguments are written to `(%esp)` and `4(%esp)` without reserving stack space. This overwrites `main`'s return address, so `ret` jumps into the `.data` section instead of back to the C runtime; on Linux that is a segmentation fault, and the buffered output is lost with it. Add these two lines before building (the runs above were made with them):
>
> ```asm
>    add $8, %esp
>    subl $8, %esp      # new: room for the scanf arguments in the loop
> loop1:
>    ...
>    ja loop1
>    addl $8, %esp      # new: release it after the loop
> ```

**Windows** (32-bit MinGW toolchain, for example MinGW GCC or MSYS2's `mingw32` environment):

```bash
git clone https://github.com/KhaledAshrafH/FPU-Analyzer.git
cd FPU-Analyzer
gcc -o FPU-Analyzer.exe FPU-Analyzer.s
FPU-Analyzer.exe
```

**Linux** (needs `gcc-multilib`). 32-bit Linux C symbols have no leading underscore, so rename them first:

```bash
sed 's/_main/main/g; s/call _/call /g' FPU-Analyzer.s > fpu_linux.s
gcc -m32 -no-pie fpu_linux.s -o fpu
printf '4\n1.5 2.5 3 5\n' | ./fpu
```

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
