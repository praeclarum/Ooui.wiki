This guide will show you how to use Ooui.Wasm to build a web assembly version of your app.

First we will run the default template project that prints "Hello World!" to the console.

Once that's working, we will build a UI using the HTML DOM.

All of these steps are written using the command line, but you can instead use Visual Studio to accomplish the same thing!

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

* **index.html** is a static web page that is custom generated for your projects and lists all of its dependencies and its entry point.
* **mono.js** is a bridge between the browser's javascript world and mono running in the web assembly. You can blissfully ignore its banality.
* **mono.wasm** this is it - the big enchilada - mono running in a web assembly.
* **ooui.js** is the standard Ooui JS library that makes working with the DOM easy.
* **server.py** is a terrible hack. Sorry. So you would think you can just load **index.html** and see your app run. That would make sense. But that won't work. :-( Problem is, wasm is new and browsers refuse to load it from your local disk. To work around this, we need a dumb static content web server. This is it. [Sorry it's in Python, let's fix that...](https://github.com/praeclarum/Ooui/issues/88)

### 5. Run the web assembly app