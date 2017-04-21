Welcome to the mcmd wiki!

# Installation

## Download Shoes

## Install *shoes*

http://shoesrb.com

**mcmd** is written in Ruby utilizing **Shoes**, which is a GUI extension for Ruby scripts. It is sufficient to install Shoes, the Ruby interpreter is incorporated into Shoes, no need to install Ruby manually.

Although **Shoes** is available to MacOS, Linux and Windows **mcmd** is currently only tested on MacOS and Linux.

Versions tested:

* Shoes:  3.3.2
* MacOS: 10.12.13

### Linux

`chmod +x shoes-3.3.2-gtk3-x86_64.install && ./shoes-3.3.2-gtk3-x86_64.install`

### MacOS Create cshoes

Although **Shoes's** application is able to start **mcmd** it is better to start **mcmd** from a shell prompt which allows you to watch the executed commands output more reliable (see bugs below).

MacOS

Start the previously installed Shoes application and press the **"Maintain Shoes"** button. 
Press button **"cshoes"** to generate the script. Remember the location. Probably you want to add the location to your PATH. 

**cshoes** is a script which allows to start Ruby/Shoes scripts from within a shell and has to be generated once. Then there is no need anymore to start **Shoes's** application itself.

[[https://github.com/spachner/mcmd/blob/master/docs/shoes.png | height = 400px]][[https://github.com/spachner/mcmd/blob/master/docs/cshoes.png | height = 400px]]

# Start mcmd

MacOS

`/absolute/path/to/cshoes /absolute/path/to/mcmd.rb [/absolute/path/to/<my-conf-file>.yaml]`

Linux

`~/.shoes/walkabout/shoes /absolute/path/to/mcmd.rb [/absolute/path/to/<my-conf-file>.yaml]`

# Example config file

This is the easy to understand configuration file according to next screen shot. This file is automaticall generated on first start of _mcmd_ and should be modified to your needs. 

The GUI buttons and commands are generated dynamically without any need to write Ruby code.

## Variable substitution

Variable substitution take place by simply replacing any command string "$(aButtonText)" by any matching button text. In the example below "$(lscmd) $(lsarg)" will be substituted to finally "ls -la". Variable substitution cab be done even recursively.

<pre>
---
version: 1
baseDir: "/Users/spachner/Documents/dev/spr/mcmd"
commands:
- - ls -1
  - ls -1
- - ls -l
  - ls -l
- - ls var arg
  - "$(lscmd) $(lsarg)"
- - stdout err test
  - "./testcmd.bash"
- - pwd
  - pwd
- - cat large
  - cat /var/log/monthly.out
- - edit mcmd.rb
  - atom /Users/spachner/Documents/dev/spr/mcmd/mcmd.rb
- - lscmd
  - ls
- - lsarg
  - "-la"
</pre>

# Screenshots

[[https://github.com/spachner/mcmd/blob/master/docs/mcmd_small.png]]

[[https://github.com/spachner/mcmd/blob/master/docs/mcmd_large.png]]

[[https://github.com/spachner/mcmd/blob/master/docs/mcmd_shelloutput.png]]

# Bugs

Log window is experimental and will hang sometimes on large outputs. Seems to be a bug in shoes. 
Having option "Use Log" unchecked let **mcmd** work quite reliable.
