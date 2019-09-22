> [slide show is here](https://be-hacking-hyf.github.io/HTML-CSS-GitHub/slides/week-2.html)

### Agenda
* [Homework Review](#homework-review)
* [Software Check](#software-check)
* [Organizing Your Code](#organizing-your-code)
* [GitHub Practice](#github-practice)
* [Life Cycle of a Webpage](#life-cycle-of-a-webpage)
* [Splitting User Stories](#splitting-user-stories)
* [Homework Launch](#homework-launch)

---

## Homework Review

Don't be shy! If you had trouble with something, so did at least 5 of your classmates.

[TOP](#agenda)

---

## Organizing Your Code

Before moving on to any more code, let's take a few minutes to organize all the folders of code on your computers.  A very practical and boring (but super important!) skill you'll need to succeed in this class is organizing and managing many many folders of code.  To help you get started we'll take you through a few steps to organize what you worked on over the last week, but it's up to you to keep it organized after today!
1. Go to the ```/Documents``` folder of your computer
1. Create a new folder called ```/hacking-my-future```
1. In that new folder create _another_ folder called ```/module-1```
1. Move everything you've worked on so far into that folder
1. You're done ... for now!  Every time you clone another repository or create a new folder, be sure to put it where it belongs

If you've done this correctly your folder should look something like this like this:
```
/Documents
|- /hacking-my
|  |- /module-1
.     |- /HTML-CSS-GitHub
.     |- /my-first-repo
.     .
```

[TOP](#agenda)

---

## GitHub Practice

* Do some [Pull Requesting](https://github.com/HackYourFutureBelgium/git-github-practice/wiki/Pull-Requesting) 
* Practice [Pushing and Pulling with GitKraken](https://support.gitkraken.com/working-with-repositories/pushing-and-pulling/)
    1. Create a new repository with a README
    1. Clone the repository with GitKraken
    1. Open the new folder in Visual Studio Code
    1. Add a new file called ```index.html```
    1. Commit your changes with GitKraken
    1. Push your changes with GitKraken
    1. Turn on GitHub Pages to host he new file!
* Try some [Basic Collaboration](https://github.com/HackYourFutureBelgium/git-github-practice/wiki/Collaborating-on-one-Repo-%28basic%29)

[TOP](#agenda)

---


## Life Cycle of a Webpage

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
* Editing the DOM from developer tools will change what is rendered on the screen but will not effect the source code HTML & CSS (ie. changes will disappear when you refresh the browser):
    * [how to editing CSS from the dev tools](https://developer.mozilla.org/en-US/docs/Tools/Page_Inspector/How_to/Examine_and_edit_CSS)
    * [how to editing HTML from the dev tools](https://developer.mozilla.org/en-US/docs/Tools/Page_Inspector/How_to/Examine_and_edit_HTML)
    * some practice: [exercise 1](https://hackyourfuture.be/inspecting-the-dom/examples-to-study/css-bugs-1.html), [exercise 2](https://hackyourfuture.be/inspecting-the-dom/examples-to-study/css-bugs-2.html), [exercise 3](https://hackyourfuture.be/inspecting-the-dom/examples-to-study/css-bugs-3.html), [exercise 4](https://hackyourfuture.be/inspecting-the-dom/examples-to-study/css-bugs-4.html) 


[TOP](#agenda)

---

## Splitting User Stories

In last week's project, we gave you a table that told you how to develop your project in little pieces.  This week's project asks you to split it up yourself!  

The first step to mastering the split is to practice asking and answering these questions:
1. __What are the different components on the user interface?__
1. __What interaction does each component enable a user to have with your website?__
1. __How do these stories depend on each other?__
1. __What is a logical order for building these stories?__


Let's see these questions in action with a simple website:
* [tomato timer!](https://tomato-timer.com/)   

Here are some possible answers to these questions based on the Tomato Timer (but not the only answers! there are many ways to split a project):
1. __What are the different components on the user interface?__
    * There is a red button that says "stop"
    * There is a white button that says "reset"
    * There are some numbers
    * There is a green button that says "start"
1. __What interaction does each component enable a user to have with your website?__
    * A user can stop the count-down without resetting the time
    * A user can stop the count-down and set it back to 25:00
    * A user can see how much time is left
    * A user can start (or restart!) the count-down
1. __How do these stories depend on each other?__
    * You can't stop a count-down unless it is started
    * It is not practical to be able to reset the count-down every time you want to stop it
    * You can see how much time is left without being able to start the timer (even if this isn't very useful :)
    * There is no point to have a count-down until there is a time to see
1. __What is a logical order for building these stories?__
    1. A user can see how much time is left
    1. A user can start (or restart!) the count-down
    1. A user can stop the count-down without resetting the time
    1. A user can stop the count-down and set it back to 25:00

__Your Turn!__

Split into groups of 2-3 and build a simple website with these pieces:
* A main body with dummy content
* A footer with the all names of the teammates
* A header with the title
* An aside with the menu

You'll build this project collaboratively using [Pull Requests](https://github.com/HackYourFutureBelgium/git-github-practice/wiki/Pull-Requesting)!  This means that each member of your team will build one of the bullet points above and send a PR to the repository owner to accept their code.  

As you split up the work and watch your site come together, practice asking and answering these questions as a team:
1. __What are the different components on the user interface?__
1. __What interaction does each component enable a user to have with your website?__
1. __How do these stories depend on each other?__
1. __What is a logical order for building these stories?__



> [Here's another worked example to study for inspiration](https://github.com/elewa-student/User-Centered-Development)

[TOP](#agenda)

---


## Software Check

__What is linting and why is it necessary?__

Let's all install: 
* [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode), it makes your code pretty every time you save.
* [LiveServer](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer), it automatically refreshes the browser whenever you change your project.

[TOP](#agenda)

---

## Homework Launch

Are there any questions on how to start this week's project?

[TOP](#agenda)