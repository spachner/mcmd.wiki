Welcome to the mcmd wiki!

# Installation

## Download Shoes

## Install *shoes*

http://shoesrb.com

**mcmd** is written in Ruby utilizing **Shoes**, which is a GUI extension for Ruby scripts. It is sufficient to install Shoes, the Ruby interpreter is incorporated into Shoes, no need to install Ruby manually.

Although **Shoes** is available to MacOS, Linux and Windows **mcmd** is currently only tested on MacOS.

## Create cshoes

Although **Shoes's** application is able to start **mcmd** it is better to start **mcmd** from a shell prompt which allows you to watch the executed commands output more reliable (see bugs below).

Start the previously installed Shoes application and press the **"Maintain Shoes"** button. 
Press button **"cshoes"** to generate the script. Remember the location. Probably you want to add the location to your PATH. 

**cshoes** is a script which allows to start Ruby/Shoes scripts from within a shell and has to be generated once. Then there is no need anymore to start **Shoes's** application itself.

[[https://github.com/spachner/mcmd/blob/master/docs/shoes.png | height = 400px]][[https://github.com/spachner/mcmd/blob/master/docs/cshoes.png | height = 400px]]

# Start mcmd

`/absolute/path/to/cshoes /absolute/path/to/mcmd.rb [/absolute/path/to/<my-conf-file>.yaml]`

# Screenshots

[[https://github.com/spachner/mcmd/blob/master/docs/mcmd_small.png]]

[[https://github.com/spachner/mcmd/blob/master/docs/mcmd_large.png]]

[[https://github.com/spachner/mcmd/blob/master/docs/mcmd_shelloutput.png]]

# Bugs

Log window is experimental and will hang sometimes on large outputs. Seems to be a bug in shoes. Having unchecked the "Use Log" option let **mcmd** work quite reliable.

Modifications to commands live in **mcmd** by enabling option "Modify" are transient and not (yet) stored back. Please change to source **mcmd.rb** to modify the commands permanently.