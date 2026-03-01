# MiniCompiler

MiniCompiler is a simple C-based compiler built using Flex and Bison.  
It performs lexical analysis, parsing, semantic analysis, and generates MIPS assembly code.

## Features

- Lexical analysis using Flex
- Parsing using Bison
- Abstract Syntax Tree (AST) generation
- Symbol table management
- Semantic analysis
- Three Address Code (TAC) generation
- MIPS assembly output

## Project Structure

- `scanner.l` – Lexical analyzer (Flex)
- `parser.y` – Parser (Bison)
- `ast.c / ast.h` – AST implementation
- `symtab.c / symtab.h` – Symbol table
- `semantic.c / semantic.h` – Semantic analysis
- `codegen.c / codegen.h` – Code generation
- `tac.c / tac.h` – Three Address Code
- `main.c` – Entry point
- `Makefile` – Build system

## Requirements

- gcc
- make
- flex
- bison

Install dependencies on Ubuntu:

```bash
sudo apt update
sudo apt install build-essential flex bison
