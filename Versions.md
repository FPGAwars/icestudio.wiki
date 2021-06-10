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

When cloning blocks, it is important to **change the block information** for describing the new features

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.0/copy-clone.gif)

* **Generic blocks**.  When developing a new Collection, if it very helpfull to use **Generic blocks** as templates. When placing a Generic block from a collection, it acts as a clone, and you can modify it **without** doing a **copy and clone operation**

Generics blocks can be created easily just by adding the prefix **Generic-**

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.0/generic.gif)



TODO

```
            <h2>{{'Labels' |translate}}</h2>
            <p>{{'The use of labels permits clarify larger designs, connecting blocks without wires.'|translate}}</p>
 
            <p style="padding:20px;"><img  style="width:100%;max-width:927px;" src="resources/images/version-notes/0.5.0-dev/labels.gif"></p>
            <h2>{{'Automatic check for new versions' |translate }}</h2>
            <p>{{'Because Icestudio is in actively development it is important to stay your icestudio in the last version. Now we are notifying you!'|translate}}</p>

            <p style="padding:20px;"><img  style="width:100%;max-width:927px;" src="resources/images/version-notes/0.5.0-dev/checkforupdates.gif"></p>
            -->       

```