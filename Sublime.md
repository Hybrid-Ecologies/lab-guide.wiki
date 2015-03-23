### COMMANDLINE SUBLIME

#### SETUP
In MacOS, make a symbolically link your Sublime Application into your bin. 
In Terminal, 
`ln -s /Applications/Sublime\ Text\ 2.app/Contents/SharedSupport/bin/subl /bin/subl`
#### USE
In Terminal, to open a file: 
`subl <filename>`
To open a directory:
`subl <filename>`
To open the current directory <best one>: 
`subl .`

[REF](https://www.sublimetext.com/docs/2/osx_command_line.html)

### LATEX
#### SETUP
1. Install [SublimeText2](http://www.sublimetext.com/2)
2. Install [Skim](https://packagecontrol.io/)
3. In Sublime, ⌘-Shift-P "Package Control: Install Package"
4. Select "LaTeXTools"
5. In Sublime, ⌘-Shift-P "LaTeXTools: Reconfigure and migrate settings"
6. Download and install this PDF Viewer: [Skim](http://skim-app.sourceforge.net/)


### USE
1. In Sublime, go to Tools > Build System > LaTeX
2. Open a .tex file in Sublime
3.  ⌘-B to Build the PDF