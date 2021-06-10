Information about different icestudio Releases

## Index

| Version number            | Comments           |
| --------------------------|--------------------|
| [0.5.0](#version-050)     | **Fast & Furious** |

TODO

## Version 0.5.0

Wellcome to **Fast & Furious**, Icestudio version, focused on upgrading its core components, fix bugs, and optimizacion. There are a number of updates in this version that we hope you will like, some of the key highlights include:

* **Submodule edition**. This version improve the edition capatabilities, including the possibility of editing block contents

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.0/block-edition.gif)

* **Copy & Paste OR Copy & Clone blocks**. Submodule edition affects all blocks of the same types. For example if you have in you design six AND blocks and you edit one, all of them will be changed. This is a very powerfull feature, very useful for maintaing large designs

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.0/copy-paste.gif)

But, if you **copy** and **clone** a block, it will be independent from the original block. Later modifications will only affect to this block (not the others)

When clonning blocks, it is very important than you **change the block information** to identify the new features

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.0/copy-clone.gif)

TODO

```
            <h2>{{'Generic blocks' |translate}}</h2>
            <p>{{'If you are developing a collection, you can make Generic blocks that works as templates. When you insert a generic block from a collection, acts as a clone for rapidly modifications without do a copy and clone operation.'|translate}}</p>
            <p>{{'To do it, only is necessary that prefix the block identifier with Generic-' |translate}}</p>

            <p style="padding:20px;"><img  style="width:100%;max-width:927px;" src="resources/images/version-notes/0.5.0-dev/generic.gif"></p>
            <h2>{{'Labels' |translate}}</h2>
            <p>{{'The use of labels permits clarify larger designs, connecting blocks without wires.'|translate}}</p>
 
            <p style="padding:20px;"><img  style="width:100%;max-width:927px;" src="resources/images/version-notes/0.5.0-dev/labels.gif"></p>
            <h2>{{'Automatic check for new versions' |translate }}</h2>
            <p>{{'Because Icestudio is in actively development it is important to stay your icestudio in the last version. Now we are notifying you!'|translate}}</p>

            <p style="padding:20px;"><img  style="width:100%;max-width:927px;" src="resources/images/version-notes/0.5.0-dev/checkforupdates.gif"></p>
            -->       

```