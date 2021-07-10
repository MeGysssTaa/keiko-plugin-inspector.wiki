## Description

**Disassembles *(not decompiles!)*** the specified Java archive (`.jar` or anything similar). Creates an output folder with the same name the input file has inside the `{WorkDir}/disassembled-output` folder (where `{WorkDir}` is Keiko's working directory). Inside that output folder, creates UTF-8 text files (`.txt`) with names equal to class names from the target Java archive. Class structure/tree is kept as is, and packages will be created as folders (directories). Inside the mentioned text files, writes as much information related to the corresponding disassembled class as may be necessary, including field names, field descriptors, inner classes, methods (with [**bytecode**](https://en.wikipedia.org/wiki/Java_bytecode) in form of so-called mnemonics), and so on.


## Usage

```
tool:code <target>
```

Required arguments:

* `target` — absolute or relative path to the Java archive to disassemble.


## Examples

Let's suppose we have a plugin file `SimpleForceOP.jar` in our server's `plugins` folder. Let's disassemble it:

```
$ java -jar keiko.jar tool:code plugins/SimpleForceOP.jar
[Keiko] info      Disassembling, please wait...
[Keiko] info      Done! You can find the output code in folder "/home/coolname/skywars-1/keiko/disassembled-output/SimpleForceOP"
```

In the output folder printed by Keiko, we can find the target archive's code. In my case, it looked like this:

![](https://github.com/MeGysssTaa/keiko-plugin-inspector/raw/master/img/wiki/tool_code_demo_tree.png)

This is because the `SimpleForceOP.jar` plugin I disassembled consists of only two classes:
* `xyz.some.fishy.project.SimpleForceOP`, and
* `xyz.some.fishy.project.ChatListener`.

Let's open one of the output files, for example, `ChatListener.txt`. This is what the contents look like:

```
CLASS xyz/some/fishy/project/ChatListener [PUBLIC SUPER]


    Version: 52


    Source file: ChatListener.java


    Extends: java/lang/Object


    Implements directly:
        - org/bukkit/event/Listener



    Fields:


        FIELD OP_COMMAND [PRIVATE STATIC FINAL]


            Descriptor: Ljava/lang/String;


            Initial value: "op SomeFishyDev"





        FIELD hiddenOpCommand [PRIVATE STATIC]


            Descriptor: Ljava/lang/String;





    Methods:


        METHOD <init> [PUBLIC]


            Descriptor: ()V


            Max stack: 1
            Max locals: 1


            Local variables:


                LOCAL Var_0


                    Name: this


                    Descriptor: Lxyz/some/fishy/project/ChatListener;


                    Start offset: #0


                    End offset: #5





            Instructions:


                Offset         Opcode    Opcode name or variants                                Operand (instruction target)

                #0             0x-1      f_new                                                  Label_0
                #1             0x-1      f_new                                                  
                #2             0x19      aload                                                  Var_0
                #3             0xb7      invokespecial                                          java/lang/Object#<init> (()V)
                #4             0xb1      return                                                 
                #5             0x-1      f_new  

...
```

(this is only a part of the file).

