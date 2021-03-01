Creating a paste is very very simple. We are going to use a basic command as an example.
```vb
command /paste:
    trigger:
        create a new paste with the id "%player%'s paste"                                  #creates a new paste with that id
        set {_paste} to the paste with the id "%player%'s paste"                           #makes it easier to write the other syntax
        set {_paste} to expire in 1 hour                                                   #by default, pastes will never expire, so you can specify here
        set the title of {_paste} to "%player%'s Pastebin!"                                #sets the title of the paste
        set the text of {_paste} to "Hello! This is a test pastebin made with SkJade!"     #sets the text of the paste
        make {_paste} be public                                                            #by default they are public, however they can be unlisted or private
        build {_paste} with the dev key {@devKey}                                          #your developer key is individual to you
        wait 1 tick                                                                        #we wait a tick to make sure the pastebin is created, and that the last built paste is set!
        send the link of the last built paste                                              #sends the pastebin link of the paste that you just built
```
It's very simple yuhyuh i don't know how to properly explain stuff but hopefully that made at least a little bit of sense

Reading pastes is even simpler!

```vb
command /read:
	trigger:
		send the paste response from "bpgexBcS" with the dev key {@devKey}          #the key is the last letters on a pastebin link. for example, bpgexBcS comes from pastebin.com/bpgexBcS```