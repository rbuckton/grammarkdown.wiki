# Scanner Class

## Syntax
```ts
export declare class Scanner {
  constructor(filename: string, text: string, diagnostics: DiagnosticMessages);

  public getPos(): number;
  public getLen(): number;
  public getStartPos(): number;
  public getTokenPos(): number;
  public getToken(): SyntaxKind;
  public getTokenValue(): string;
  public getDiagnostics(): DiagnosticMessages;
  public scan(): SyntaxKind;
  public speculate<T>(callback: () => T, isLookahead: boolean): T;  
}
```

## Usage
```ts
import { Scanner } from "grammarkdown";

let scanner = new Scanner(filename, source, diagnostics);
```

## Constructor
<dl>
  <dt>new Scanner(String, String, DiagnosticMessages)</dt>
  <dd>Creates a new instance of the Scanner class</dd>
</dl>

## Methods
<dl>
  <dt>getPos()</dt>
  <dd>Gets the current position in the source text.</dd>

  <dt>getLen()</dt>
  <dd>Gets the length of the source text.</dd>

  <dt>getStartPos()</dt>
  <dd>Gets the starting position of the current scan.</dd>

  <dt>getTokenPos()</dt>
  <dd>Gets the starting position of the current token.</dd>

  <dt>getToken()</dt>
  <dd>Gets the current token.</dd>

  <dt>getTokenValue()</dt>
  <dd>Gets the current token value.</dd>

  <dt>getDiagnostics()</dt>
  <dd>Gets the diagnostics for the scanner.</dd>

  <dt>scan()</dt>
  <dd>Scans the next token.</dd>

  <dt>speculate(Function, Boolean)</dt>
  <dd>Speculatively scans one or more tokens.</dd>
</dl>

## Requirements
* **Supported Platforms**: nodejs, iojs
* **Module**: grammarkdown