This guide will show you how to use Ooui.Wasm to build a web assembly version of your app.

First we will run the default template project that prints "Hello World!" to the console.

Once that's working, we build a UI using the HTML DOM.

### 1. Create a new app

```bash
mkdir MyApp
cd MyApp
dotnet new console
```

### 2. Reference Ooui.Wasm

`Ooui.Wasm` is a package that references the `Ooui` package and contains a build target to generate the web assembly build.

```bash
dotnet add package Ooui.Wasm
```

### 3. Print hello world

Make sure **Program.cs** looks something like:

```csharp
using System;

namespace MyApp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello World!");
        }
    }
}
```

### 4. Build the app

```bash
dotnet build
```

(The first time you build with Ooui.Wasm will be slow. That's because it's downloading the mono wasm SDK.)

In addition to building your app, this will also generate all the files you need to run your app in a web assembly. Those files are put in the **dist** directory. Let's take a look:

```bash
ls -al bin/Debug/netcoreapp2.0/dist/

drwxr-xr-x  8 fak  staff      256 Mar 14 11:44 .
drwxr-xr-x  8 fak  staff      256 Mar 14 11:44 ..
-rw-r--r--  1 fak  staff      960 Mar 14 11:44 index.html
drwxr-xr-x  4 fak  staff      128 Mar 14 11:44 managed
-rw-r--r--  1 fak  staff   167240 Feb 28 20:39 mono.js
-rw-r--r--  1 fak  staff  1769591 Feb 28 20:39 mono.wasm
-rw-r--r--  1 fak  staff    14304 Mar 14 11:44 ooui.js
-rw-r--r--  1 fak  staff      284 Feb 28 20:39 server.py
```

### 5. Run the web assembly app