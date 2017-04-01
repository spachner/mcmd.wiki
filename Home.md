Welcome to the mcmd wiki!

## Installation

### Download Shoes

Install *shoes*

http://shoesrb.com

*mcmd* is written in Ruby utilizing Shoes, which is a GUI extension for Ruby scripts. It is sufficient to install Shoes, the Ruby interpreter is incorporated into Shoes, no need to install Ruby manually.

### Create cshoes

Although the Shoes's application is able to start *mcmd* it is better to start *mcmd* by a shell command which allows you to watch the executed commands output easily.

Start the previously installed Shows and press the "Maintain Shoes" button

[[https://github.com/spachner/mcmd/blob/master/docs/shoes.png]]

cshoes is a script which allows to start Ruby/Shoes scripts from a command line and has to be generated once from the 

[[https://github.com/spachner/mcmd/blob/master/docs/cshoes.png]]

Press the "cshoes" button to generate the script. Remember the location. Probably you want to add the location to your PATH.

### Start mcmd

`cd /path/to/mcmd`

`/path/to/cshoes mcmd.rb`

## Screenshots

[[https://github.com/spachner/mcmd/blob/master/docs/mcmd_small.png]]

[[https://github.com/spachner/mcmd/blob/master/docs/mcmd_large.png]]

[[https://github.com/spachner/mcmd/blob/master/docs/mcmd_shelloutput.png]]

### Bugs

Log window is experimental and will hang sometimes on large outputs. Seems to be a bug in shoes. Having unchecked the "Use Log" option let *mcmd* work quite reliable.

Modifying commands live in *mcmd* by enabling option "Modify" are transient and not (yet) stored back. Please change to source mcmd.rb to modify the commands permanently.