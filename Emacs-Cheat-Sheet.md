##### Keys
```sh
Ctrl - Control  
M - Esc
```
***
##### Managing files
```sh
Ctrl+x | Ctrl+f : Opens a file, if it cannot find the file, 
                  create the file.  
Ctrl+x | Ctrl+s : Saves the file without a prompt  
Ctrl+x | s      : Save all files with a prompt  
```
Everytime you save a file, Emacs creates another file with the name "filename~". This tilde(~) file is the previous version of the file. It will be in the same dir. Also, Emacs auto-saves everything you type to a file with the name "#filename#". If you quit Emacs without saving, you can see this auto-save file. Let's do that.  
***
##### Miscs

```sh
C+x | C+c          : Quits Emacs  
M-x | recover-file : recovers the auto-saved file. ( M = Escape key)  
```
***
##### Copy/Cut/Paste Commands:  
```sh 
C+k     : Kill/deletes the whole line, puts it into the clipboard.  
C+y     : Pastes whatever is in the clipboard at the cursor.  
C+space : starts marking/highlighting a region.  
M+w     : Copies this region into the clipboard.  
C+w     : Cuts this region into the clipboard (deletes the region  
          and copies it to clipboard)  
 
# Saving a region involves hitting C-space to start selecting, and then  
# hitting M-w or C-w to copy or cut it into the clipboard, and then  
# hitting C-y to paste it. If you dont like the region you are selecting,  
# hit C-g.  
C+g     : Always quits your command.  
```
***
##### Cursor Commands: 
```sh  
C+a     : Beginning of the line  
C+e     : End of line  
M+>     : End of line/buffer  
M+<     : Beginning of line/buffer.  
 
C+/     : Undo, revert changes
C+g C+/ : Redo  
```
***
##### Buffer Management Commands:  
```sh  
C-x b   : Switches buffers, asks you which buffer to switch to  
C-x C-b : Switches buffers, but show you list of buffers in a new window  

# Hit C-x o (other window) to go to other window and hit <enter> on the 
# buffer you want to switch to.  

C-x 0   : Will close that window  
C-x 1   : Will leave olny one window  
C-x 2   : Will make a horizontal cut and show a secondary window  
C-x 3   : Will make a vertical cut and show a secundary window  
```
***
##### Search commands:  
```sh 
C-s       : searches forward as you type. Beware \n is not newline, it is C-j.  
# When you are within a search, C-s will find the next occurrance. You can 
# always hit C-g to quit the search and return where you were.
 
M-C-s     : search a regexp  
# Again, hitting C-s while you are in regexp search will find the next 
# occurance. C-g will quit and go back to where your cursors was.
 
M-%       : searches and replaces.  
 
M-s o     : searches and show all the occurrence in an *Occur* buffer. 
            You can click on the lines to jump to those lines.  
 
M-x grep  : greps a pattern in the files you specify and shows the result in 
            a *Grep* buffer. It is similar to 'occur' as you can click/enter 
            on the lines to go to that file.  
M-x rgrep : will recursively grep in a directory (all the files and 
           subdirectories)  
```
***
  
##### Lisp:
```sh
# Emacs understands elisp. It is a dialect of lisp.
M-x command-name : Will execute the command.
M-x pwd   : Prints the working directory

  int a = 3;
      int b= 5; 
```
***
##### Emacs configuration files
```sh
# This is the location on a mac
~/.emacs.d/init.el
# The path on other systems might be:
~/.emacs

```
***
##### Go support in Emacs
```sh
# To install go-mode manually, create and navigate to ~/.dofiles/emacs.  
mkdir ~/.dofiles/emacs && cd ~/.dofiles/emacs

# Clone dir
git clone git@github.com:dominikh/go-mode.el.git /tmp/go-mode.el.repo/

# Copy the Emac Lisp files into ~/.dofiles/emacs
cp /tmp/go-mode.el.repo/*.el  ~/.dofiles/emacs
````
Now add the directory to the load path of Emacs, open emacs:  
```sh
(add-to-list 'load-path "~/.dofiles/emacs")
(require 'go-mode-autoloads)
```
[How to install go support](http://tleyden.github.io/blog/2014/05/22/configure-emacs-as-a-go-editor-from-scratch/)  
***
##### Install the general auto completion plugin
```sh

# Clone source 
git clone git@github.com:auto-complete/auto-complete.git /tmp/auto-complete

# Open emacs and execute [M-x load-file] and load this file:
/tmp/auto-complete-1.2/etc/install.el
```

Add this line to the end of `~/.emacs.d/init.el`
```sh
(add-to-list 'load-path "~/.dotfiles/emacs")
(require 'auto-complete-config)
(ac-config-default)
```
***
##### Install gocode auto completion plugin
```sh
# Install the go library manually
go get github.com/nsf/gocode

# or update
go get -u github.com/nsf/gocode

# Clone gocode
git clone git@github.com:nsf/gocode.git /tmp/gocode

# Copy the emacs lisp files to your to a directory which is in your 'load-path' in emacs. 
cp /tmp/gocode/emacs/go-autocomplete.el ~/.dotfiles/emacs
```
Add this line to the end of `~/.emacs.d/init.el`
```sh
(require 'go-autocomplete)
(require 'auto-complete-config)
```
***
##### 

[Go Fast and easy](https://github.com/dominikh/go-mode.el)  
[Installing autocomplete](https://github.com/nsf/gocode)