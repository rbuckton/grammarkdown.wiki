# Grammar Class
A container for a syntactic grammar.

## Syntax
```ts
export declare class Grammar {
    constructor(
      rootNames: string[], 
      options?: CompilerOptions, 
      readFile?: (file: string) => string);

    public get rootFiles(): SourceFile[];
    public get sourceFiles(): SourceFile[];
    public get options(): CompilerOptions;
    public get diagnostics(): DiagnosticMessages;

    protected get parser(): Parser;
    protected get binder(): Binder;
    protected get checker(): Checker;
    protected get emitter(): Emitter;

    public getSourceFile(file: string): SourceFile;
    public bind(sourceFile?: SourceFile): void;
    public check(sourceFile?: SourceFile): void;
    public emit(
      sourceFile?: SourceFile, 
      writeFile?: (file: string, output: string) => void): void;

    protected createParser(options: CompilerOptions): Parser;
    protected createBinder(
      options: CompilerOptions, 
      bindings: BindingTable): Binder;
    protected createChecker(
      options: CompilerOptions, 
      bindings: BindingTable): Checker;
    protected createEmitter(
      options: CompilerOptions, 
      resolver: Resolver): Emitter;
    protected readFile(file: string): string;
}
```

## Usage
```ts
import { Grammar, EmitFormat } from "grammarkdown";

let g = new Grammar(["input.grammar"], { format: EmitFormat.markdown, out: "output.md" });
g.emit();
```

## Constructors
<dl>
  <dt>new Grammar(Array, CompilerOptions?, Function?)</dt>
  <dd>Creates a new instance of the Grammar class</dd>
</dl>

## Properties
<dl>
  <dt>rootFiles</dt>
  <dd>The root source files for the grammar.</dd>

  <dt>sourceFiles</dt>
  <dd>All source files for the grammar, including imports.</dd>

  <dt>options</dt>
  <dd>The options to pass to each phase of the compiler.</dd>

  <dt>diagnostics</dt>
  <dd>The diagnostic messages reported by the compiler.</dd>

  <dt>protected parser</dt>
  <dd>The Parser for the grammar. <em>(This property is intended to be used by subclasses only)</em></dd>

  <dt>protected binder</dt>
  <dd>The Binder for the grammar. <em>(This property is intended to be used by subclasses only)</em></dd>

  <dt>protected checker</dt>
  <dd>The Checker for the grammar. <em>(This property is intended to be used by subclasses only)</em></dd>

  <dt>protected emitter</dt>
  <dd>The Emitter for the grammar. <em>(This property is intended to be used by subclasses only)</em></dd>
</dl>

## Methods
<dl>
  <dt>getSourceFile(String)</dt>
  <dd>Gets the parsed SourceFile for the provided file name.</dd>

  <dt>bind(SourceFile?)</dt>
  <dd>Binds a SourceFile, if provided; otherwise, binds all source files.</dd>

  <dt>check(SourceFile?)</dt>
  <dd>Checks a SourceFile, if provided; otherwise, checks all source files.</dd>

  <dt>emit(SourceFile?, Function?)</dt>
  <dd>Binds a SourceFile, if provided; otherwise, emits all root files.</dd>

  <dt>protected createParser(CompilerOptions)</dt>
  <dd>Creates a Parser instance for this grammar. <em>(This property is intended to be used by subclasses only)</em></dd>

  <dt>protected createBinder(CompilerOptions, BindingTable)</dt>
  <dd>Creates a Binder instance for this grammar. <em>(This property is intended to be used by subclasses only)</em></dd>

  <dt>protected createChecker(CompilerOptions, BindingTable)</dt>
  <dd>Creates a Checker instance for this grammar. <em>(This property is intended to be used by subclasses only)</em></dd>

  <dt>protected createEmitter(CompilerOptions, Resolver)</dt>
  <dd>Creates an Emitter instance for this grammar. <em>(This property is intended to be used by subclasses only)</em></dd>

  <dt>protected readFile(String)</dt>
  <dd>Reads a file using the callback supplied to the constructor. <em>(This property is intended to be used by subclasses only)</em></dd>
</dl>

## Requirements
* **Supported Platforms**: nodejs, iojs
* **Module**: grammarkdown