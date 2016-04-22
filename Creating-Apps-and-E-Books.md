StoryQuest aims to create books for as many platforms as possible from a single project. Also, StoryQuest is build to support individual features of the target platform, adding "augmenting" to books and creating a new kind of interactive storytelling that goes beyond words and sentences.

With apps, the StoryQuest books can utilize advanced capabilities like audio, video, scripted interactivity and other features. But exporting to an e-book format for Kindle, Kobo and others require a different approach. Most of the current e-book readers are based on HTML rendering engines (as the epub format itself is based on HTML), but don't offer any JavaScript execution. This means all scripting features of StoryQuest will not work on e-book readers. This might change in the future by the introduction of the epub v3 standard or beyond, but the current generation readers just can't execute JavaScript reliably.

As StoryQuest offers an epub export, the created books are stripped of any scripting code. Authors looking to create both apps and e-books from the same project are supported by a few features of StoryQuest that offers seamless integration of alternative content for the platforms.

# What works on e-book formats?

In general, all features that require reading and/or writing of variables or flags will not work. Links (standalone or embedded) will work and will use an e-book style that fits nice on current readers. Boxes, images and other "static" markup will work. Everything can by styled with the `ebook CSS` that is customizable on the `Layout` tab in the editor. 

When creating an e-book, a title page is added to the book. The layout and content of the title can be also changed in the `Layout` tab. The default displays the static splash image uploadable in the `Projects Dashboard`.

# How tio distinguish targets?

The key mechanism for creating seamless content is the `when` command. It can take special expressions `isApp` or `isEbook` that are true on the respective platforms. For example, to create alternative text for the platforms, add the following text:

```
{when(isApp):
The eternal voice rumbles „{heroname}, come, it is safe here...“. 
}

{when(isEbook):
The eternal voice rumbles „Come here, stranger, it is safe here...“. 
}
```

This displays the text with the embedded variable value `heroname` on platforms that support scripting and the alternative text for platforms that does not offer scripting support.

# Creating Books for Amazon's KDP

Whan you are creating books for Amazon KDP program, you can upload the created epub files directly to the KDP system. **Caution:** make sure you only include image and other resources uploaded in the `Media` tab that are actually used in the book. Any resources that are packaged along with the epub (basically anything that is uploaded on the `Media` tab) that are *not* used will **result in a KDP rejection**.

Therefore, the epub building will not add any images or media resources from the system (the app build will add some resources for backgrounds, fonts etc.).

Also, e-readers do not support various CSS styles. Make sure you check the visual appearance on an actual reader device prior to publishing. 

For professional publishing, it might be feasible to flight check the created epubs in tools like Sigil. The Amazon provided tools can also be used to properly convert from epub to KDP format (or mobi) before uploading to KDP.

Some boilerplate CSS styles for e-readers can be found [here](http://bbebooksthailand.com/bb-CSS-boilerplate.html). Some hints for creating CSS for Kindle devices can be found [here](http://help.atavist.com/ebook:css) and [here](http://www.perun.net/2012/12/28/amazon-kindle-die-css-faehigkeiten-des-neuen-dateiformats/).

# Creating for other ePub Platforms

It is rather difficult to create ePubs that are "suitable" for all known e-book shops. The current implementation generates ePubs that are suitable and well styled for Amazon's KDP platform. The same ePubs may have problem getting accepted at stores like Kobo, Tolino or others.

To get the ePubs accepted, you *may* have to slightly postprocess them using a tool like Sigil. For Kobo and Tolino, it is (currently) enough to open the ePub and save it, as Sigil adds some corrections automatically on saving a file.

# Creating "traditional" e-Books

StoryQuest can also be used to create "traditional", linear e-books. The process is equal to creating nonlinear books, but don't involve link buttons. In the list editor frontend, the order of chapters can be changed by using drag-and-drop on the chapter entries. When generating an e-book, the sequence of chapters will be reflected in the book. When a reader proceeds beyond the end of a chapter, the next chapter in sequence will be displayed. This makes the StoryQuest system a powerful platform to create standard e-books. 