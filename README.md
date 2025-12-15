# Arithmatic Expression Lab

A .NET console application that parses and evaluates arithmetic expressions using Expression Trees. This project demonstrates recursive descent parsing and runtime code compilation using System.Linq.Expressions.

## Features

- Interactive REPL (Read-Eval-Print Loop) for evaluating arithmetic expressions
- Recursive expression parsing with regex-based tokenization
- Support for addition (`+`) and subtraction (`-`) operations
- Expression Tree compilation for runtime evaluation
- Comprehensive error handling with custom exceptions
- Full unit test coverage using xUnit and FluentAssertions

## Project Structure

```
ArithmaticExpressionLab/
├── ArithmaticExpressionLab/              # Console application (.NET 5.0)
│   └── Program.cs                         # Main entry point with REPL
├── ArithmaticExpressionLab.Business/     # Business logic library (.NET Standard 2.0)
│   ├── ArithmaticExpressionParser.cs     # Expression parser
│   └── ArithmaticExpressionException.cs  # Custom exception types
└── ArithmaticExpressionLab.Business.UnitTests/  # Unit tests (.NET 5.0)
    └── ArithmaticExpressionParserTests.cs       # Parser test suite
```

## Prerequisites

- .NET 5.0 SDK or later

## Installation

Clone the repository and restore dependencies:

```bash
git clone <repository-url>
cd ArithmaticExpressionLab
dotnet restore
```

## Usage

Run the console application:

```bash
dotnet run -p ArithmaticExpressionLab
```

Enter arithmetic expressions at the prompt. The application will parse, compile, and evaluate them:

```
Please enter an arithmatic expression:
1 + 1
Result: 2

Please enter an arithmatic expression:
10 - 5 + 3
Result: 8

Please enter an arithmatic expression:
100 - 25 - 25
Result: 50
```

Press `Ctrl + C` to exit.

## Running Tests

Execute the unit test suite:

```bash
dotnet test
```

## Technical Details

### Expression Parsing

The parser uses a recursive descent approach with regex pattern matching:
- Pattern: `(?<leftExpression>.+)(?<operator>[\+\-]{1})(?<rightOperand>.+)`
- Recursively processes left-hand expressions for chained operations
- Validates operands are valid integers
- Builds .NET Expression Trees from parsed tokens

### Expression Evaluation

Parsed expressions are converted to executable code:
1. Text input → Expression Tree (via `ArithmaticExpressionParser.Parse()`)
2. Expression Tree → Compiled delegate (via `Expression.Lambda<Func<int>>().Compile()`)
3. Execute delegate to get result

## Current Limitations

- Only supports addition and subtraction operations
- No multiplication, division, or modulo support
- No parentheses for grouping or precedence control
- Integer values only (no floating-point numbers)
- Left-to-right evaluation only (no operator precedence)

## Error Handling

The application provides detailed error messages for:
- Invalid expression format
- Non-numeric operands
- Malformed expressions

Errors are displayed in red in the console.

## Future Enhancements

Potential improvements could include:
- Support for multiplication and division operators
- Parentheses for expression grouping
- Operator precedence handling
- Floating-point number support
- Variable support
- Function calls (e.g., `max(1, 2)`, `sqrt(16)`)