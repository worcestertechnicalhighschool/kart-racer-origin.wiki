# Overview

This page serves to teach you how to write documentation on Github Wikis for any Skyline Drivers features you have recently implemented and merged. After reading this page, you should be able to write documentation of your own.

# Why Write Documentation?

Documentation is a necessary step for every project. Documentation allows for ease in introduction to and learning about how a script or process works. It is also effective in teaching common or required practices for the project, like documentation practices.

# How to Write Documentation

## Markdown

Documentation is not a difficult process. When documenting in Github Wikis, we use a simple language called Markdown. Markdown is similar to HTML, however instead of using tags, it uses variable amounts of keyboard symbols consecutively, such as asterisks (\*) and hyphens (\-). For an in depth guide on Markdown, please refer to either [Github Docs](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) or [MD Guide](https://www.markdownguide.org/basic-syntax/). On this page, we will be covering the most important and used Markdown commands, so if you do not wish to, you do not need to read into the nitty gritty commands.

Before going into some of the specific Markdown commands, please understand Github Wikis limits Markdown and HTML capabilities significantly. You likely will not be able to make many stylized features on your Github Wiki page that you may have been able to make using Markdown and HTML in a file stored on your local device.

### Important Commands

<a name="display"></a>

| Syntax | Description | Example |
| :--- | :----: | ---: |
| `#` [Heading] | Creates a heading. | <h1>Heading</h1> |
| `##` [Heading] | Creates a tier 2 heading. | <h2>Heading</h2> |
| `###...` [Heading] | Creates a tier `n` heading, where n represents the amount of `#`s. | <h3>Heading</h3> <br> <h4>Heading</h4> <br> <h5>Heading</h5> <br> <h6>Heading</h6> |
| `*` [Text] `*` or `_` [Text] `_` | Italicizes text. | *Text* |
| `**` [Text] `**` or `__` [Text] `__` | Bolds text. | **Text** |
| <code>\`</code> [Code] <code>\`</code> | "Highlights" code. | `Code` |
| <code>\`\`\`</code> [Code] <code>\`\`\`</code> | Creates a code block. | Cannot effectively be shown in a table. |
| `[[Link title]]([Link url])` | Creates a link. | [Link title](#display) |
| `![[Image alt]]([Image url])` | Creates an image. | ![Image alt](https://github.com/user-attachments/assets/e61984ae-8fb5-4c86-b761-4a283d524c1e) |
| `*` [Item] or `-` [Item] or `+` [Item] | Creates an unordered list. | Can not effectively be shown in a table. |
| `[2 spaces preceding]` `*` [Item] or `-` [Item] or `+` [Item] | Creates an indented unordered list. | Can not effectively be shown in a table. |
| `1.` or `2.` or `3.` or ... [Item] | Creates an ordered list. | Follows same rules as unordered lists' parent. |

For the Markdown commands that were not effectively shown in the table, they have been listed below:

```
This is an example of a code block.
You would normally put code in here.
```

## HTML

Instead of, or with, Markdown, you can also use HTML in order to write documentation. The reason this wasn't mentioned earlier is that writing documentation in HTML is not recommended as it is slow and impractical in comparison to writing the same documentation in Markdown. Additionally, most of the Kart Racer has already been written in Markdown, so in order to maintain consistency, we must encourage and ask you to use Markdown instead of HTML. What you use, however, doesn't really matter, as no matter what language you use, you will end up with the same results, however if you use Markdown in a page, do not also use HTML in that page. While language doesn't matter, consistency, at least in each separate page, does matter. There are a couple cases in which you are required to use HTML instead of Markdown, but they are few, though they are important to know regardless. 

### Markdown Exceptions

As stated previously, in Markdown you cannot achieve your full aesthetic potential, and thus you need to use HTML. These cases are stated under.

| Syntax | Description | Example |
| :--- | :----: | ---: |
| `<sub>` [Text] `</sub>` | Creates a subscript. | <sub> Text </sub> |
| `<sup>` [Text] `</sup>` | Creates a superscript. | <sup> Text </sup> |
| `<ins>` [Text] `</ins>` | Creates a superscript. | <ins> Text </ins> |
| `<img src="[Image url]" alt="[Image alt]" width="[px width]" height="[px height]">` | Creates uniquely scaled image. | <img src="https://github.com/user-attachments/assets/e61984ae-8fb5-4c86-b761-4a283d524c1e" alt="Image alt" width="200px" height="100px"> |
| `<a name="[Anchor name]">` [Anchor title (optional)] `</a>` | Creates a custom anchor. | <a name="anchor"> Anchor title </a> |

# Page Dissection

Now that we know generally how to use Markdown and/or HTML, we need to learn how to actually create a Kart Racer Wiki Page properly. Creating a Kart Racer Wiki Page isn't as simple as just explaining briefly the node hierarchy of your object and it's code. Documentation must go much deeper than a brief summary, otherwise code designs may be hard to read or understand to people other than the person who wrote the code, or even to the person who wrote the code some time after they wrote the code.

## Script Page

For the script page, let's dissect the Boost Pad Script page.

>> ![image](https://github.com/user-attachments/assets/708b19e4-6c0c-4f7a-a53b-ce48c8e06080)

First of all, a script page starts off with an "Overview" heading. This heading gives the user a 2-3 sentence summary of the object and what its script does.

>> ![image](https://github.com/user-attachments/assets/0958573b-3910-42e9-941a-2ed0721c197f)

Next, is the "Physical Body" heading. This heading shows the user an image of the object's node hierarchy and briefly covers the purpose each node serves.

>> ![image](https://github.com/user-attachments/assets/73c69b9a-9674-4bd7-a2ca-2a49a07736fd)

Finally, is the "In Depth Analysis of Logic" heading. This heading, as one can infer, delves deep into the code. In this section, the code will be thoroughly analyzed and broken down into digestible sections in order to maximize user comprehension. Additionally, this section will be broken up into multiple smaller subsections to ensure good organization for user convenience and satisfaction.

>> ![image](https://github.com/user-attachments/assets/fe62d5da-d108-4158-98a5-e16289d92aeb)

# Links & Sources

## Links

[MD Guide](https://www.markdownguide.org/basic-syntax/)

[Github Docs](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

## Sources

[MD Guide](https://www.markdownguide.org/basic-syntax/)

[Github Docs](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)