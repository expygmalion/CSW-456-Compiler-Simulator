# Compiler Construction Educational Demo

![Project Demo](gitAssets/Example.png)

A single-page interactive web application designed to visualize and explain key concepts of compiler design, with a specific focus on Semantic Analysis and Optimization. This project bridges the gap between the theoretical "Dragon Book" principles and practical compiler implementation.

## Features

### 1. Semantic Analysis Playground
An interactive code editor where users can input C/C++ snippets to test a mock semantic analyzer.
- **Error Detection:** Catches missing semicolons, type mismatches (e.g., `int` vs `string`), and undeclared identifiers.
- **Scope Awareness:** Detects variable shadowing in loops and nested blocks.
- **Presets:** Includes pre-loaded examples for type errors, scope shadowing, and valid code.

### 2. The Compiler Pipeline
A visual breakdown of the compiler's architecture, distinguishing between:
- **Analysis (Front End):** Lexical, Syntax, and Semantic Analysis.
- **Synthesis (Back End):** Code Optimization and Generation.
- **Symbol Table:** The central interface connecting all phases.

### 3. Scope, Tokens & Symbol Tables
A dual-view section exploring the lexical and semantic views of code:
- **Token Analysis:** Breaks down a line of code into lexemes and tokens (e.g., `T_Identifier`, `T_Operator`).
- **Scope Analysis:** Demonstrates how variables are resolved across Global, Outer Function, and Inner Block scopes.

### 4. Source → Binary Flow
A step-by-step walkthrough following a single statement (`position = initial + rate * 60;`) as it transforms through:
1.  Source Code
2.  Lexical/Syntax Analysis (AST Construction)
3.  Semantic Analysis (Type Annotation)
4.  Intermediate Code (Three-Address Code)
5.  Code Optimization (Constant Folding)
6.  Binary Machine Code

### 5. UI/UX
- **Responsive Design:** Optimized for various screen sizes.
- **Dark/Light Mode:** Toggleable themes for comfortable viewing.
- **Smooth Navigation:** Quick links to jump between different learning modules.

## Usage

Simply open `forum_old.html` in any modern web browser. No build steps or dependencies are required.

## Technologies

- **HTML5**
- **CSS3** (Custom styling, Flexbox/Grid, CSS Variables)
- **JavaScript** (Vanilla JS for logic and interactivity)

## Course Information

**Course:** CSW 456 · Compiler Construction

**Team Members:**
- Ola
- Eman
- Omar
- Maram
- Khalid
- Taj
