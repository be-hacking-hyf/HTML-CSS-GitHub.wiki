> [slide show is here](https://be-hacking-hyf.github.io/HTML-CSS-GitHub/slides/week-3.html)

### Agenda
* [Homework Review](#homework-review)
* [GitHub Practice](#github-practice)
* [Developing with Branches](#developing-with-branches)
* [Life-Cycle of a Web Page](#life-cycle-of-a-web-page)
* [Homework Launch](#homework-launch)

---

## Homework Review

Don't be shy, questions don't answer themselves!

[TOP](#agenda)

---

## GitHub Practice

* Do some [Pull Requesting](https://github.com/HackYourFutureBelgium/git-github-practice/wiki/Pull-Requesting) 
* And some [Basic Collaboration](https://github.com/HackYourFutureBelgium/git-github-practice/wiki/Collaborating-on-one-Repo-%28basic%29)
* Then try [Collaborating with Branches](https://github.com/HackYourFutureBelgium/git-github-practice/wiki/Collaborating-with-Branches-(basic,-GitHub))

[TOP](#agenda)

---

## Developing with Branches

Finally, it all comes together!

> __Q__: What do _Incremental Development_ and _Git Branches_ have in common?  
> __A__: They're both part of well-structured software development!

__Split into groups of 2-3 and study [Built with Branches](https://github.com/HackYourFutureBelgium/built-with-branches)__

Study it on GitHub:
* How many branches do you see, what do you see when you open each one?
* Does changing branches change what you see on GitHub Pages?
* Take a look at the [Network view](https://github.com/HackYourFutureBelgium/built-with-branches/network), what are you looking at?
* Now everyone fork this repository and refresh the Network view.  
    * What's changed?  
    * What is a fork?
    * What is a branch?

Clone it and study it on your computer with GitKraken:
* Open the cloned folder in VSC
* Open the ```index.html``` in your broswer
* [Check out a different branch](https://support.gitkraken.com/working-with-repositories/branching-and-merging/) from GitKraken
    * Has anything changed in VSC?
    * What happens when you refresh your browser?
* What happens in GitKraken if you make a commit from ```master``` branch?
* What happens in GitKraken if you make a commit from ```aside-info``` branch?

Practice fixing an issue with a new branch:
* [Read this issue](https://github.com/HackYourFutureBelgium/built-with-branches/issues/1) from the ```built-with-branches``` repository
* [Create & check out a new branch](https://support.gitkraken.com/working-with-repositories/branching-and-merging/) called ```adding-ids``` in GitKraken
* Add meaningful id's to the different elements in the index.html file (using VSC)
* Commit your changes with a helpful commit message
* Push the ```adding-ids``` branch to your fork on GitHub
* Merge ```adding-ids``` into ```master``` on your computer
* Push ```master``` to GitHub

This is just a taster of what's to come. There's lots of opportunity to practice this next module: you'll be expected to complete each week's project and the module exercises on separate branches!


[TOP](#agenda)

---


## Life Cycle of a Web Page

How does your HTML & CSS become a live web page?  In 3 steps!
1. __Source Code__: this is what you write in your code editor
1. __The DOM__: This is what you inspect with the DevTools
1. __Rendered Website__: This is what you see on your screen when you visit a web site

Lets take another look at [Inspecting the DOM](http://hackyourfuture.be/inspecting-the-dom/) to see this in action:
* These 3 examples are very helpful for understanding the web page life cycle and that the DOM is not always a perfect copy of what you write in your HTML: 
    * [Basic without CSS](https://hackyourfuture.be/inspecting-the-dom/examples-to-study/without-css.html)
    * [Basic with CSS](https://hackyourfuture.be/inspecting-the-dom/examples-to-study/with-css.html)
    * [Tables](https://hackyourfuture.be/inspecting-the-dom/examples-to-study/tables.html)
    * the HTML Bugs: [no ```<tr>```](https://hackyourfuture.be/inspecting-the-dom/examples-to-study/html-bugs-no-tr.html), [unclosed tags](https://hackyourfuture.be/inspecting-the-dom/examples-to-study/html-bugs-unclosed-tags.html), 
    * (Be sure to click on the "see it all side-by-side" button!)
* Different ways of including CSS
    * [inline css](https://hackyourfuture.be/inspecting-the-dom/examples-to-study/inline-css.html)
    * [internal css](https://hackyourfuture.be/inspecting-the-dom/examples-to-study/internal-css.html)
    * [external css](https://hackyourfuture.be/inspecting-the-dom/examples-to-study/external-css.html)
* Editing the DOM from developer tools will change what is rendered on the screen but will not effect the source code HTML & CSS (ie. changes will disappear when you refresh the browser):
    * [how to editing CSS from the dev tools](https://developer.mozilla.org/en-US/docs/Tools/Page_Inspector/How_to/Examine_and_edit_CSS)
    * [how to editing HTML from the dev tools](https://developer.mozilla.org/en-US/docs/Tools/Page_Inspector/How_to/Examine_and_edit_HTML)
    * some practice: [exercise 1](https://hackyourfuture.be/inspecting-the-dom/examples-to-study/css-bugs-1.html), [exercise 2](https://hackyourfuture.be/inspecting-the-dom/examples-to-study/css-bugs-2.html), [exercise 3](https://hackyourfuture.be/inspecting-the-dom/examples-to-study/css-bugs-3.html), [exercise 4](https://hackyourfuture.be/inspecting-the-dom/examples-to-study/css-bugs-4.html) 


[TOP](#agenda)

---

## Homework Launch

This week's project is to replicate [DuckDuckGo](https://duckduckgo.com/). Let's get a start by practicing three key skills:
1. [Finding which colors a website uses](https://developer.mozilla.org/en-US/docs/Tools/Page_Inspector/How_to/Inspect_and_select_colors)
1. [Which fonts a website uses](https://wpshout.com/quick-guides/how-to-see-what-fonts-a-website-is-using/)
1. [Which images a website uses](https://www.lifewire.com/copy-image-web-address-url-1174175)

With these skills under your belt, the rest of the project is just a lot of tinkering!


[TOP](#agenda)