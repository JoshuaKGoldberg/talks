---
theme: none
title: Introduction to Debugging
info: Josh Goldberg's hands-on workshop at HackBeanpot 2027 on debugging with console logs, error stacks, and observability tools.
author: Josh Goldberg
colorSchema: dark
transition: fade
highlighter: shiki
lineNumbers: false
twoslash: false
contextMenu: dev
download: false
drawings:
  persist: false
  presenterOnly: true
fonts:
  sans: League Spartan Variable
  mono: ui-monospace
  provider: none
layout: cover
---

# Introduction to Debugging

<div class="cover-footer">
  <img alt="QR code linking to hi.joshuakgoldberg.com" src="/images/qr-hi-joshuakgoldberg.png" />
  <div>
    <div class="cover-name">Josh Goldberg</div>
    <div class="cover-handle">@ JoshuaKGoldberg .com</div>
  </div>
  <img alt="QR code linking to hi.joshuakgoldberg.com" src="/images/qr-hi-joshuakgoldberg.png" />
</div>

<style>
.cover-footer {
  align-items: end;
  bottom: 2.5rem;
  display: flex;
  justify-content: space-between;
  left: 4rem;
  position: absolute;
  right: 4rem;
}

.cover-footer img {
  width: 8.5rem;
}

.cover-name {
  color: var(--jg-fg-strong);
  font-size: var(--jg-size-large);
  font-weight: var(--jg-weight-bold);
}

.cover-handle {
  color: var(--jg-link);
  font-size: var(--jg-size-medium);
  font-weight: var(--jg-weight-medium);
  margin-top: 0.75rem;
}
</style>

<!--
Good morning, HackBeanpot! It's 9am on a Saturday and you came to a workshop about bugs. I respect that a lot.

If you have a laptop, get it out. You'll be fixing some very broken code today.
-->

---
layout: default
---

<div class="intro">
  <div>
    <h1>👋</h1>
    <h2>Frontend @ Sentry</h2>
    <div class="projects-area">
      <ul class="projects">
        <li><img alt="" src="/images/bingo.png" />Bingo</li>
        <li><img alt="" src="/images/create-typescript-app.png" />create-typescript-app</li>
        <li><img alt="" src="/images/emoji-blast.png" />emoji-blast</li>
        <li><img alt="" src="/images/eslint.png" />ESLint</li>
        <li><img alt="" src="/images/mocha.png" />Mocha</li>
        <li><img alt="" src="/images/octoguide.png" />OctoGuide</li>
        <li><img alt="" src="/images/typescript-eslint.png" />typescript-eslint</li>
      </ul>
      <div class="intro-cats" v-click="3">
        <img alt="A tuxedo cat in a Halloween bow tie, perched on a dresser" src="/images/cat-bow-tie.jpg" />
        <img alt="A black cat sitting on a table, sticking out its tongue" src="/images/cat-tongue.jpg" />
      </div>
    </div>
  </div>
  <div class="intro-images">
    <img alt="Josh Goldberg" class="intro-photo" src="/images/josh.png" />
    <img alt="Learning TypeScript book cover" class="intro-book" src="/images/learning-typescript.png" v-click />
    <img alt="SquiggleConf, the devtools conference: May 7th, 2027 in Boston, Massachusetts" class="intro-squiggleconf" src="/images/squiggleconf.jpg" v-click />
  </div>
</div>

<style>
.intro {
  display: grid;
  gap: 2rem;
  grid-template-columns: 1fr 1fr;
  height: 100%;
}

.intro h1 {
  font-size: var(--jg-size-title);
}

.intro h2 {
  margin: 0.75rem 0 1.5rem;
}

.projects {
  gap: 0.6rem;
  list-style: none;
  padding: 0;
}

.projects li {
  align-items: center;
  display: flex;
  font-weight: var(--jg-weight-medium);
  gap: 1rem;
}

.projects img {
  height: 2rem;
  object-fit: contain;
  width: 2rem;
}

.intro-images {
  display: grid;
  gap: 1.25rem;
  grid-template-areas: "book photo" "squiggle squiggle";
  grid-template-columns: 1fr 1fr;
  place-items: center;
}

.intro-photo {
  border-radius: 100%;
  box-shadow: 0 0 2rem var(--jg-subtle);
  grid-area: photo;
  width: 11rem;
}

.intro-book {
  grid-area: book;
  width: 9rem;
}

.intro-squiggleconf {
  grid-area: squiggle;
  width: 26.5rem;
}

.intro-images .slidev-vclick-target {
  transition: none;
}

.projects-area {
  position: relative;
}

.intro-cats {
  background: var(--jg-bg-top);
  display: flex;
  gap: 0.75rem;
  inset: 0 auto 0 0;
  position: absolute;
}

.intro-cats.slidev-vclick-target {
  transition: none;
}

.intro-cats img {
  height: 100%;
  object-fit: cover;
  width: 12rem;
}
</style>

<!--
I'm Josh. I'm a senior frontend developer at Sentry, which makes tools that tell developers when and why their apps break. So debugging is pretty much my whole job. I also work on open source dev tools for JavaScript and TypeScript.

[click] I wrote the O'Reilly Learning TypeScript book

[click] and I co-organize SquiggleConf, a conference about excellent dev tooling, here in Boston in May.

[click] And, most importantly, I have cats.

https://learningtypescript.com
-->

---
layout: default
---

## The Plan

<div class="recap plan">
  <strong>1. What is Debugging?</strong>
  <span>~5 minutes</span>
  <strong>2. Console Log Debugging</strong>
  <span>~5 minutes + 5 minute lab 🧑‍💻</span>
  <strong>3. Understanding Error Stacks</strong>
  <span>~5 minutes + 5 minute lab 🧑‍💻</span>
  <strong>4. Using Observability & Telemetry Tools</strong>
  <span>~5 minutes + 5 minute lab 🧑‍💻</span>
  <strong>Recap and Q&A</strong>
  <span>~5 minutes</span>
</div>

<style>
.slidev-layout .plan {
  column-gap: 2rem;
}
</style>

<!--
Here's the plan. Part one is a quick primer. Then there are three ways to debug, and each one has a lab where you'll fix a real bug.

The labs are short on purpose. If you don't finish one, that's fine: each one has its solution written down, and the code is yours to keep.

Ask questions any time.

(Timing for a 9:00-9:45 slot: start part 2 by 9:08, part 3 by 9:19, part 4 by 9:30, and the recap by 9:41. If it's running late, do the part 4 lab together on the projector.)
-->

---
layout: default
---

## Get the Labs

<p class="big accent">github.com/JoshuaKGoldberg/<wbr />introduction-to-debugging</p>

<p class="todo">TODO WILL CREATE REPO</p>

<ol class="steps">
  <li>Clone it, or click <strong>Code</strong> > <strong>Download ZIP</strong> and unzip it</li>
  <li>Open the folder in your editor</li>
  <li>Open <code>2-console-logging/index.html</code> in your browser</li>
</ol>

<p class="muted">Nothing to install! No laptop? Pair up with a neighbor.</p>

<style>
.slidev-layout .steps {
  margin: 1.75rem 0;
}
</style>

<!--
Please grab this now, while I'm talking, so the Wi-Fi has time to think about it.

There's nothing to install. All you need is a browser and an editor.

If you don't have a laptop, or it's still asleep, make friends with the person next to you. Debugging in pairs is better anyway.

The labs are in JavaScript, because every laptop here already runs it. If you use Python or Java or something else, the ideas are all the same.

Links:

- https://github.com/JoshuaKGoldberg/introduction-to-debugging
-->

---
layout: center
---

<img alt="SpongeBob excitedly saying: I'm ready!" class="spongebob" src="/images/spongebob.gif" />

<style>
.spongebob {
  width: 30rem;
}
</style>

<!--
Are we ready to fix some bugs?!

“I’m Ready”: https://giphy.com/gifs/spongebob-season-4-spongebob-squarepants-l1Aswx03WbLDf9kYw
-->

---
layout: section
---

<div class="eyebrow">1/4</div>

# What is Debugging?

<p class="muted">And who put the bugs there?</p>

<!--
Part one of four: what is debugging?
-->

---
layout: default
---

## September 9, 1947

<div class="logbook">
  <p>"First actual case of bug being found."</p>
  <p class="logbook-moth" v-click>🦋</p>
</div>

<p class="muted" v-click>Harvard Mark II computer, about three miles from here</p>

<style>
.logbook {
  align-items: center;
  background: #f3ecd8;
  border-radius: var(--jg-card-radius);
  display: flex;
  gap: 2rem;
  justify-content: space-between;
  margin-bottom: 1.5rem;
  min-height: 12rem;
  padding: 1.5rem 2.5rem;
  transform: rotate(-1deg);
}

.slidev-layout .logbook p {
  color: #2b2a33;
  font-size: 2.5rem;
  font-weight: var(--jg-weight-medium);
  line-height: 1.2;
  margin: 0;
}

.slidev-layout .logbook .logbook-moth {
  font-size: 5rem;
}
</style>

<!--
In 1947, the team running the Harvard Mark II computer was working out why it was misbehaving. They looked inside and wrote this in their logbook: "First actual case of bug being found."

[click] It was a moth. An actual moth, stuck in a relay. They taped it into the logbook. (There's no moth emoji. Please accept this butterfly.)

[click] This was in Cambridge, just across the river.

The joke only works because engineers already called problems "bugs". Thomas Edison did in the 1800s. Grace Hopper was on the team, and telling this story for years is what made it famous.

Links:

- https://www.computerhistory.org/tdih/september/9/
- Photo of the real logbook: https://commons.wikimedia.org/wiki/File:First_Computer_Bug,_1947.jpg
-->

---
layout: statement
---

# A bug is when code does something you didn't expect.

<p v-click><strong>Debugging</strong> is finding out why.</p>

<!--
Most of our bugs aren't moths. A bug is when your code does something you didn't expect.

[click] Debugging is finding out why.

Notice that I didn't say "fixing it". Fixing is usually the quick part. Most of debugging is detective work.
-->

---
layout: statement
---

# The computer is doing exactly what you told it to.

<p v-click>Something you believe about your code isn't true.</p>

<!--
Here's the annoying part. The computer is doing exactly what you told it to.

[click] So if you're surprised, something you believe about your code isn't true. "This is a number." "This function runs first." "This list is never empty."

Debugging is checking those beliefs, one at a time, until you find the one that's wrong.
-->

---
layout: default
clicks: 5
---

## The Debugging Loop

<DebuggingLoop />

<!--
Whatever the bug is, the steps are about the same.

[click] Reproduce: make it happen on purpose. If you can't make it happen, you can't tell whether you fixed it.

[click] Narrow: find where it goes wrong. Which page, which function, which line?

[click] Understand: know why it goes wrong. This is the step people skip.

[click] Fix: change one thing.

[click] Verify: do what you did in step one again. Is the bug gone? If not, go around again.

Keep this loop in mind for everything we do today. You'll go around it in every lab.
-->

---
layout: default
---

## Protip: Change One Thing at a Time

<p class="big">Change five things and the bug goes away?</p>

<p class="big" v-click>Now you have <strong>four mystery changes</strong>.</p>

<!--
When you're tired and it's 3am at a hackathon, it's really tempting to change five things at once and see what happens.

[click] If that works, you don't know which one did it. You've got one fix and four mystery changes, and some of those might be new bugs.

Change one thing. Check. If it didn't help, undo it before trying the next thing.
-->

---
layout: default
---

## Protip: Talk to a Duck <span class="emoji">🦆</span>

<p class="big">Explain your code out loud, one line at a time.</p>

<p class="big" v-click>You'll often hear the bug before the duck does.</p>

<!--
This one is called rubber duck debugging, and yes, it's real.

Explain your code to a rubber duck, out loud, one line at a time. What each line does, and what you expect each value to be.

[click] Very often you'll stop halfway through a sentence and say "...oh no." That's you finding the belief that isn't true.

Teammates work too. Ask before you use them as a duck.
-->

---
layout: center
clicks: 2
---

<WordMorph :steps="[
  'Do I still need to learn debugging if I have AI?',
  '*YES,* I still need to learn debugging if I have AI.',
  'Debugging is *more useful than ever* with AI.',
]" />

<!--
Some of you are thinking: can't I just ask Claude?

[click] You can, and you should use it! And you still need to know how to debug.

[click] In fact it's more useful than ever. AI can write a lot of code quickly, and that code has bugs too. When it gets stuck, it needs the same things you do: steps to reproduce the bug, what you expected, what actually happened, the logs, and the whole error.

"It's broken, fix it" gets you a guess. Evidence gets you a fix. The rest of today is about getting evidence.
-->

---
layout: section
---

<div class="eyebrow">2/4</div>

# Console Log Debugging

<p class="muted">Ask your code what it's thinking</p>

<!--
Part two: console log debugging. Probably the most used debugging tool in the world.
-->

---
layout: default
---

## What Does This Code Do?

````md magic-move {duration: 700, at: 2}
```js
function getTopScore(scores) {
	scores.sort();

	return scores.at(-1);
}

getTopScore([9, 10, 1]);
```

```js
function getTopScore(scores) {
	scores.sort();
	console.log({ scores });

	return scores.at(-1);
}

getTopScore([9, 10, 1]);
```

```js
function getTopScore(scores) {
	scores.sort((a, b) => a - b);
	console.log({ scores });

	return scores.at(-1);
}

getTopScore([9, 10, 1]);
```
````

<div class="answers">
  <p v-click="[1, 2]" class="big">It returns <strong>9</strong>. 🤨</p>
  <p v-click="[2, 3]" class="big"><code>{ scores: [1, 10, 9] }</code></p>
  <p v-click="3" class="big"><code>{ scores: [1, 9, 10] }</code> 🎉</p>
</div>

<style>
.answers {
  display: grid;
  min-height: 4rem;
}

.answers > * {
  grid-area: 1 / 1;
}
</style>

<!--
Let's play one of my favorite programming games: what does this code actually do?

Say we're picking a hackathon winner. We've got scores of 9, 10, and 1. We sort them, then take the last one. Who wins? (Pause for the room.)

[click] Nine! The team with ten points would like a word with you.

There's no error here. The code ran perfectly. So how do we find out what went wrong?

[click] We ask. console.log prints out whatever you give it. Let's print the scores after we sort them. And there it is: 1, 10, 9. That's alphabetical order! JavaScript's sort turns everything into text by default, and the text "10" comes before the text "9". We believed that sort sorts numbers. That belief wasn't true.

[click] So we tell sort how to compare numbers, and look at our log again to verify. 1, 9, 10. Ten wins!

Links:

- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort
-->

---
layout: default
---

## Protip: Log Objects, Not Values

<div class="compare">
<div>

```js
console.log(count);
```

<p class="muted">Console</p>

```txt
12
```

<p v-click="1">Which 12? Is that a number?</p>

</div>
<div v-click="2">

```js
console.log({ count });
```

<p class="muted">Console</p>

```txt
{ count: "12" }
```

<p v-click="3"><strong>Oh no.</strong></p>

</div>
</div>

<style>
.compare {
  display: grid;
  gap: 2.5rem;
  grid-template-columns: 1fr 1fr;
}
</style>

<!--
If you learn one thing about console.log today, make it this one.

When you log a value by itself, you get just that value.

[click] If you've got five logs, which one is this? And is it the number 12, or the text "12"? The console prints both of those the same way. The only difference is the color.

[click] If you put curly braces around it, you're logging an object. Now you get its name for free.

[click] And you get quotes around text. That "12" is a string.

Remember this one. You might want it very soon.
-->

---
layout: default
---

## Protip: Cut the Problem in Half

<div class="cards principles">
  <div v-click>
    <h3>1. Log in the middle</h3>
    <p>Pick a spot about halfway between the start and the wrong answer.</p>
  </div>
  <div v-click>
    <h3>2. Is it already wrong?</h3>
    <p>If so, the bug is before your log. If not, it's after.</p>
  </div>
  <div v-click>
    <h3>3. Repeat</h3>
    <p>Each log rules out half of what's left.</p>
  </div>
</div>

<!--
Where should you put your logs? You could log every line. I have done this. It's a lot of scrolling.

[click] Instead, start in the middle.

[click] Is the value already wrong there? Then the bug is earlier. Still right? Then it's later.

[click] Then do it again with the half that's left. If you've taken an algorithms class: yes, it's binary search. A thousand lines only takes about ten logs.
-->

---
layout: default
---

## More Than <code>console.log</code>

<div class="cards methods">
  <div>
    <h3><code>console.table()</code></h3>
    <p>Lists of objects, as a table</p>
  </div>
  <div>
    <h3><code>console.trace()</code></h3>
    <p>How did we get here?</p>
  </div>
  <div>
    <h3><code>console.count()</code></h3>
    <p>How many times did this run?</p>
  </div>
  <div>
    <h3><code>debugger;</code></h3>
    <p>Pause here and look around</p>
  </div>
</div>

<style>
.methods {
  display: grid;
  gap: 1.25rem;
  grid-template-columns: 1fr 1fr;
}

.slidev-layout .methods h3 {
  color: var(--jg-squiggle);
  margin-bottom: 0.25rem;
}
</style>

<!--
A few more to know about.

console.table shows a list of objects as a table. It's great for API responses.

console.trace prints how your code got to this line. More on that in part three.

console.count tells you how many times a line ran. It's great for "why is my React component rendering 400 times".

And `debugger` isn't a log at all. If your developer tools are open, your code pauses on that line, and you can look at every variable and step through one line at a time. Python has the same thing: it's a function called breakpoint().

Links:

- https://developer.chrome.com/docs/devtools/console/api
- https://developer.chrome.com/docs/devtools/javascript
- https://docs.python.org/3/library/pdb.html
-->

---
layout: default
---

<div class="eyebrow">🧑‍💻 Lab: 5 minutes</div>

## The Accidental Discount

<p class="muted"><code>2-console-logging/</code></p>

<ol class="lab-steps">
  <li>Open <code>index.html</code> and click <strong>Get total</strong></li>
  <li>3 cans at $2 each should be $6. What do you get?</li>
  <li>Add logs to <code>script.js</code> to find the first wrong value</li>
  <li>Fix it, then verify: 3 cans is $6, and 10 cans is $10</li>
</ol>

<p class="muted">Stuck? There are hints in the <code>README.md</code>.</p>

<!--
Your turn! Welcome to the bean shop.

If you buy 10 or more cans, you get half off. But somehow people who only buy three cans are getting the discount too. We're losing so much bean money.

Open the index.html in the 2-console-logging folder in your browser. Open your developer tools to the Console tab: Command Option J on a Mac, Control Shift J on Windows or Linux, if you're in Chrome.

Then add some logs to script.js, save, and refresh. Don't just stare at the code until you spot it. Practice logging!

You've got five minutes. I'll walk around.

(Give a one minute warning. Early finishers have extra questions in the README.)
-->

---
layout: default
---

## What Happened?

````md magic-move {duration: 700, at: 3}
```js
function getQuantities() {
	const inputs = document.querySelectorAll("input");

	return Array.from(inputs, (input) => input.value);
}
```

```js
function getQuantities() {
	const inputs = document.querySelectorAll("input");

	return Array.from(inputs, (input) => Number(input.value));
}
```
````

<div class="happened">
  <p v-click="1"><code>console.log({ cans })</code> shows <code>{ cans: "0111" }</code></p>
  <p v-click="2"><code>0 + "1" + "1" + "1"</code> is <code>"0111"</code>: one hundred and eleven cans!</p>
  <p v-click="3"><strong>Fix it where the bad value comes in.</strong></p>
</div>

<style>
.happened {
  margin-top: 1.5rem;
}
</style>

<!--
Who found it? What was the first wrong value? (Let someone answer.)

[click] The number of cans was "0111", with quotes. That's text.

[click] The value of an input is always text, even when the input's type is number. And plus with text glues it together. So three cans became one hundred and eleven cans, which is quite a lot more than ten.

[click] The fix is to turn each value into a number. You could do that where the cans get added up. But if you fix it where the value first comes in, nothing else can trip on it later.

Links:

- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Addition
-->

---
layout: default
---

<div class="eyebrow">2/4 Console Log Debugging</div>

## Recap: What Is My Code Thinking?

<div class="recap">
  <strong>Use it when</strong>
  <span>the code runs, but the answer is wrong</span>
  <strong>Log objects</strong>
  <span>to see names and types</span>
  <strong>Cut it in half</strong>
  <span>until you find the first wrong value</span>
  <strong>Clean up</strong>
  <span>your logs before you commit</span>
</div>

<!--
To recap: logging is for when your code runs, but gives you the wrong answer. Log objects. Cut the problem in half.

And clean up after yourself. Ask me how many times I've shipped a console.log that said "here". Linters can catch those for you.
-->

---
layout: section
---

<div class="eyebrow">3/4</div>

# Understanding Error Stacks

<p class="muted">That wall of red text is trying to help you</p>

<!--
Part three: error stacks. The big scary wall of red text.
-->

---
layout: statement
---

# Errors are your friends.

<p v-click>They tell you <strong>what</strong> went wrong, and <strong>where</strong>.</p>

<!--
I know it doesn't feel like it, but errors are your friends.

[click] Our last bug quietly gave away free beans until somebody noticed. An error stops right away and tells you what went wrong, and where.

The trick is knowing how to read them.
-->

---
layout: default
---

## Anatomy of an Error

```txt
TypeError: Cannot read properties of undefined (reading 'name')
    at getGreeting (greeting.js:2:22)
    at renderHeader (header.js:7:17)
    at main (index.js:12:3)
```

<div class="cards anatomy">
  <div v-click>
    <h3>Type</h3>
    <p><code>TypeError</code></p>
    <p>The kind of problem</p>
  </div>
  <div v-click>
    <h3>Message</h3>
    <p><code>Cannot read…</code></p>
    <p>What went wrong</p>
  </div>
  <div v-click>
    <h3>Stack</h3>
    <p><code>at … (file:line:column)</code></p>
    <p>How the code got there</p>
  </div>
</div>

<style>
.anatomy {
  display: grid;
  gap: 1.25rem;
  grid-template-columns: 1fr 1fr 1.4fr;
}

.slidev-layout .anatomy h3 {
  color: var(--jg-squiggle);
  margin-bottom: 0.25rem;
}

.slidev-layout .anatomy p {
  font-size: var(--jg-size-small);
  margin: 0.2rem 0;
}
</style>

<!--
An error has three parts.

[click] The type: what kind of problem it is. A TypeError means a value wasn't the type of thing the code needed.

[click] The message: what went wrong. Read this part! Slowly! I've watched a lot of people, including me, close the error without reading it.

[click] And the stack: how the code got there. Each line is a function, with its file, line number, and column number.
-->

---
layout: default
---

## Read It Top to Bottom

```txt {all|2|3|4|all}
TypeError: Cannot read properties of undefined (reading 'name')
    at getGreeting (greeting.js:2:22)
    at renderHeader (header.js:7:17)
    at main (index.js:12:3)
```

<div class="reading">
  <p v-click="1"><strong>getGreeting</strong> is where it blew up,</p>
  <p v-click="2">because <strong>renderHeader</strong> called it,</p>
  <p v-click="3">because <strong>main</strong> called that.</p>
  <p v-click="4" class="accent">Where it blew up isn't always where the bug is.</p>
</div>

<style>
.reading {
  margin-top: 1.5rem;
}
</style>

<!--
In JavaScript, you read a stack from top to bottom.

[click] The top line is where it blew up: getGreeting, in greeting.js, on line 2.

[click] How did we get there? renderHeader called it, from line 7 of header.js.

[click] And main called renderHeader. It's a trail of breadcrumbs back to the start.

[click] Now here's the most important thing about stacks. Where it blew up isn't always where the bug is. getGreeting might be perfectly good code that somebody gave a bad value to. If the top line looks fine, go down one. Ask: what did this function give to the one above it?
-->

---
layout: default
---

## Protip: Find the First Line That's Yours

```txt {all|5}
Error: Objects are not valid as a React child
    at throwOnInvalidObjectType (node_modules/react-dom/…)
    at reconcileChildFibers (node_modules/react-dom/…)
    at renderWithHooks (node_modules/react-dom/…)
    at TeamList (src/TeamList.jsx:14:10)
    at beginWork (node_modules/react-dom/…)
```

<p class="big" v-click="1">React probably isn't broken. Start with <strong>your</strong> code.</p>

<!--
Real stacks can be really long, and a lot of it is code you didn't write. Here's one from a React app. (I've shortened it.)

[click] Skip down to the first line that's in your own files. Here, that's TeamList, line 14.

It's possible that you've found a bug in React. It's much more likely that you gave React something it didn't expect. Start with your code.
-->

---
layout: default
---

## Hackathon Bingo

<div class="recap translations">
  <span class="muted">The error says</span>
  <span class="muted">It probably means</span>
  <code>Cannot read properties of undefined (reading 'x')</code>
  <span v-click="1">The thing <strong>before</strong> <code>.x</code> is missing</span>
  <code>x is not a function</code>
  <span v-click="2">Typo, or <code>x</code> isn't what you think it is</span>
  <code>x is not defined</code>
  <span v-click="3">Typo, or you forgot to import <code>x</code></span>
  <code>Unexpected token '&lt;', "&lt;!DOCTYPE "... is not valid JSON</code>
  <span v-click="4">You got a <strong>web page</strong>, not data. Check the URL!</span>
</div>

<style>
.slidev-layout .translations {
  column-gap: 2rem;
  font-size: 1.35rem;
  grid-template-columns: 1.1fr 1fr;
  row-gap: 1.1rem;
}
</style>

<!--
I bet everybody here sees at least two of these this weekend.

[click] Cannot read properties of undefined, reading x. People go looking for what's wrong with x. x is fine. It's the thing before the dot that's missing.

[click] x is not a function. You're calling something that isn't a function. Often it's a typo.

[click] x is not defined. Either a typo, or you forgot to import it.

[click] And this one's my favorite. You asked an API for JSON, and what came back starts with a less-than sign. That's HTML! You got a web page, probably a 404 or a login page. Check your URL in the Network tab.
-->

---
layout: default
---

## It's Not Just JavaScript

```txt
Traceback (most recent call last):
  File "main.py", line 12, in <module>
    render_header(user)
  File "header.py", line 7, in render_header
    greeting = get_greeting(user)
  File "greeting.py", line 2, in get_greeting
    return "Hi, " + user["name"]
TypeError: 'NoneType' object is not subscriptable
```

<p class="big" v-click>Same idea, but Python's are <strong>upside down</strong>: start at the bottom. 🙃</p>

<!--
Nearly every language has these. Here's about the same error in Python, which calls it a traceback.

[click] Python's go the other way around. "Most recent call last" means that the bottom is where it blew up. So in Python, start at the bottom and read up.
-->

---
layout: default
---

## Protip: Don't Hide Your Errors

<div class="compare">
<div>

<p class="muted">Please no</p>

```js
try {
	await saveTeam(team);
} catch {
	// TODO
}
```

</div>
<div v-click>

<p class="muted">Yes please</p>

```js
try {
	await saveTeam(team);
} catch (error) {
	console.error(error);
	showMessage("Couldn't save!");
}
```

</div>
</div>

<style>
.compare {
  display: grid;
  gap: 2rem;
  grid-template-columns: 1fr 1.2fr;
}
</style>

<!--
One way to make errors go away is to catch them and do nothing. Now the team doesn't save, nobody knows, and there's no stack to help you. AI models love doing this, by the way. Watch for it.

[click] If you catch an error, do something with it. At the very least, log the whole error, not just its message, so you keep the stack. And tell your user that something went wrong.
-->

---
layout: default
---

<div class="eyebrow">🧑‍💻 Lab: 5 minutes</div>

## The Broken Checkout

<p class="muted"><code>3-error-stacks/</code></p>

<ol class="lab-steps">
  <li>Open <code>index.html</code> and click <strong>Check out</strong></li>
  <li>Read the error in the console. What was <code>undefined</code>?</li>
  <li>Follow the stack: where did the bad value <strong>come from</strong>?</li>
  <li>Fix it there, then verify: you should get a free gift 🎁</li>
</ol>

<p class="muted">Stuck? There are hints in the <code>README.md</code>.</p>

<!--
Back to the bean shop. We launched free gifts with every order! And now nobody can check out. Great launch, everybody.

This time there is an error. Read its message, then follow its stack. You can click on the file names in the console to jump right to the line.

It's five small files. Try not to read all of them. Let the stack tell you which ones to look at.

And remember: where it blew up isn't always where the bug is. You might want a log or two from part two.

Five minutes!

(Give a one minute warning.)
-->

---
layout: default
---

## What Happened?

```txt {all|2|3|5-6|all}
TypeError: Cannot read properties of undefined (reading 'toUpperCase')
    at shout (format.js:2:17)
    at createLine (receipt.js:2:15)
    at Array.map (<anonymous>)
    at createReceipt (receipt.js:8:22)
    at HTMLButtonElement.onCheckout (main.js:8:18)
```

<div class="happened">
  <p v-click="1"><code>shout</code> is fine. It was given <code>undefined</code>.</p>
  <p v-click="2"><code>createLine</code> is fine. One <code>item</code> doesn't have a <code>name</code>…</p>
  <p v-click="3">…and <code>onCheckout</code> got that item from <code>addGift</code>:</p>
</div>

<div v-click="4">

```diff
- return [...items, { title: "Bean sticker", quantity: 1 }];
+ return [...items, { name: "Bean sticker", quantity: 1 }];
```

</div>

<style>
.slidev-layout .happened {
  font-size: 1.35rem;
  margin: 1rem 0;
}

.slidev-layout .happened p {
  margin: 0.25rem 0;
}
</style>

<!--
Where did it blow up? (Let someone answer.)

[click] In shout. It's one line long, and there's nothing wrong with it. It was given undefined.

[click] By createLine, which gave it item.name. If you log the items there, the first two are good, and the third one doesn't have a name. It has a title.

[click] So where did that item come from? Keep going down. onCheckout got its items from addGift.

[click] And there's our bug. addGift says title, when everything else says name.

Two things to notice. First: addGift isn't in the stack! A stack only has functions that are still running, and addGift had already finished. The stack gets you close, and then you do the last bit of detective work.

Second: you could have "fixed" this in shout with a question mark dot. The error would go away, and customers would get a free UNDEFINED with every order. Understand, then fix.

A type checker would have caught this one before it ran. I know a good book about that.
-->

---
layout: default
---

<div class="eyebrow">3/4 Understanding Error Stacks</div>

## Recap: Where Did It Blow Up?

<div class="recap">
  <strong>Use it when</strong>
  <span>your code crashes</span>
  <strong>Read the message</strong>
  <span>slowly, and all of it</span>
  <strong>Follow the stack</strong>
  <span>to the first line that's yours, then keep going</span>
  <strong>Paste the whole thing</strong>
  <span>when you ask a person or an AI for help</span>
</div>

<!--
To recap: when your code crashes, read the message, then follow the stack to the first line that's yours. If that line looks fine, keep going.

And when you ask for help, from a mentor or from an AI, paste the whole error as text. Not just the message. Not a photo of your screen taken with your phone.
-->

---
layout: section
---

<div class="eyebrow">4/4</div>

# Using Observability & Telemetry Tools

<p class="muted">Two big words for "what's going on over there?"</p>

<!--
Part four: observability and telemetry. Those are two very big words for "what's going on over there?"
-->

---
layout: statement
---

# "It works on my machine."

<p v-click>Your users aren't on your machine.</p>

<!--
Logs and stacks are great when the bug happens right in front of you. But has anybody here ever said this? "It works on my machine."

[click] Unfortunately, your users aren't on your machine. They've got other browsers, other phones, other languages, worse Wi-Fi. You can't see their console. So how do you debug something that you can't see?
-->

---
layout: default
---

## Two Big Words

<div class="cards principles">
  <div>
    <h3>Telemetry</h3>
    <p>Data that your app sends you about what it's doing.</p>
  </div>
  <div v-click>
    <h3>Observability</h3>
    <p>Being able to work out what's happening in your app from that data.</p>
  </div>
</div>

<p class="big" v-click>It's <code>console.log</code>, for everybody else's computer.</p>

<!--
Telemetry is data that your app sends you about what it's doing. Like a Mars rover phoning home.

[click] Observability is whether you can use that data to work out what's happening, without being there.

[click] If that still sounds fancy: it's console.log, for everybody else's computer.

Links:

- https://opentelemetry.io/docs/concepts/observability-primer/
-->

---
layout: default
---

## What Your App Can Tell You

<div class="cards signals">
  <div v-click>
    <h3>Errors</h3>
    <p>What broke, and who hit it?</p>
  </div>
  <div v-click>
    <h3>Logs</h3>
    <p>What happened before that?</p>
  </div>
  <div v-click>
    <h3>Traces</h3>
    <p>Where did the time go?</p>
  </div>
  <div v-click>
    <h3>Metrics</h3>
    <p>How often? How many?</p>
  </div>
</div>

<style>
.signals {
  display: grid;
  gap: 1.25rem;
  grid-template-columns: 1fr 1fr;
}

.slidev-layout .signals h3 {
  color: var(--jg-squiggle);
  margin-bottom: 0.25rem;
}
</style>

<!--
There are four main kinds of telemetry you'll see.

[click] Errors: what broke, and who hit it? These come with the stacks you just learned to read.

[click] Logs: what happened before that? Same idea as console.log, but sent somewhere you can search them.

[click] Traces: where did the time go? I'll show you one of those in a second.

[click] Metrics: numbers over time. How many orders per minute? How many sign-ups?
-->

---
layout: default
---

## Example: Adding Error Monitoring

```js
import * as Sentry from "@sentry/browser";

Sentry.init({
	dsn: "...",
	release: "bean-shop@1.4.0",
});
```

<p class="big" v-click>Now crashes on <strong>anybody's</strong> machine get reported to you.</p>

<p class="source" v-click>I work at Sentry, so I'm biased! See also: Datadog, Grafana, Honeycomb, OpenTelemetry, …</p>

<!--
Here's what adding it looks like with Sentry, in a browser app. You make a project, and it gives you a DSN, which is the address to send data to. You tell it which release of your app this is.

[click] And that's enough for errors that nobody catches to get reported, with their stack, browser, and more.

[click] I work at Sentry, so I'm very biased. There are lots of other good tools, and OpenTelemetry is an open standard that many of them support. The ideas are the same in all of them.

If you want to try this on your hackathon project, come find me after!

Links:

- https://docs.sentry.io/platforms/javascript/
- https://opentelemetry.io
-->

---
layout: default
---

## Look for What's Different

<div class="recap different">
  <span></span>
  <span class="muted">This error</span>
  <span class="muted">All visits</span>
  <span>Chrome</span>
  <span>64%</span>
  <span>66%</span>
  <span>On a phone</span>
  <span>42%</span>
  <span>45%</span>
  <span :class="{ accent: $clicks > 0 }">Signed out</span>
  <span :class="{ accent: $clicks > 0 }">100%</span>
  <span :class="{ accent: $clicks > 0 }">12%</span>
</div>

<p class="big" v-click="1">Most crashes are in Chrome because most <strong>people</strong> are in Chrome.</p>

<style>
.slidev-layout .different {
  font-size: var(--jg-size-subtitle);
  grid-template-columns: 1.4fr 1fr 1fr;
  margin-bottom: 1.75rem;
}
</style>

<!--
Once you've got data from a lot of people, the question to ask is: what do the people with the bug have in common?

Say that 64% of these crashes are in Chrome. Is Chrome the problem? (Pause for the room.)

[click] No! 66% of everybody is in Chrome. That's just what normal looks like. But every single crash is from somebody who's signed out, and only 12% of visits are signed out. That's a clue.

Always compare to what's normal. Look for what's different.
-->

---
layout: default
---

## Reading a Trace

<TraceWaterfall :spans="[
  { name: 'Load team page', start: 0, duration: 950 },
  { name: 'GET /team', start: 20, duration: 130 },
  { name: 'GET /user/1', start: 150, duration: 260 },
  { name: 'GET /user/2', start: 410, duration: 270 },
  { name: 'GET /user/3', start: 680, duration: 260 },
]" />

<p class="big" v-click>Why is each request waiting for the last one?</p>

<!--
Not every bug is a crash. Sometimes the bug is "it's slow".

This is a trace. Time goes from left to right, and each bar is something that your app did. The top bar is the whole page load.

[click] See the staircase? Each user gets loaded only after the last one is done. If those three requests went out at the same time, this page would load in less than half the time.

You already have one of these! It's the Network tab in your browser's developer tools. A tracing tool does the same thing, for your real users and your servers.
-->

---
layout: default
---

## Protip: Only Collect What You Need

<p class="big"><strong>Useful:</strong> browser, release, language, which button</p>

<p class="big" v-click><strong>Not yours to keep:</strong> passwords, payment details, private messages</p>

<!--
One warning, because this is data about real people.

Things like the browser, release, and language are really useful for debugging.

[click] Passwords, payment details, and private messages shouldn't ever end up in your telemetry. Most tools have settings to filter those out. Check what yours collects by default.

And never paste a secret key into your logs. Or your hackathon repo. People have bots looking for those.
-->

---
layout: default
---

<div class="eyebrow">🧑‍💻 Lab: 5 minutes</div>

## It Works on My Machine

<p class="muted"><code>4-observability/</code></p>

<ol class="lab-steps">
  <li>Open <code>index.html</code> and click <strong>Check out</strong>. It works!</li>
  <li>Open <code>dashboard.html</code>. What's <strong>different</strong> about who it breaks for?</li>
  <li>Use what you found to reproduce the error yourself</li>
  <li>Fix it in <code>shop.js</code>, then verify</li>
</ol>

<p class="muted">Stuck? There are hints in the <code>README.md</code>.</p>

<!--
Last trip to the bean shop. We launched tips for our bean-tenders! Support keeps getting messages that checkout is broken. But when you try it, it works.

Luckily, this time we've got telemetry. dashboard.html is a pretend version of the kind of page that a real tool gives you. Use it to work out who's having problems, and why. Then make it happen on your own machine.

If you finish early, there's a slow trace at the bottom of the dashboard. What would you do about it?

Five minutes!

(If it's past 9:35, do this one together on the projector instead.)
-->

---
layout: default
---

## What Happened?

<div class="happened">
  <p v-click="1">81% of visits are in English, but <strong>0% of the errors</strong> are.</p>
  <p v-click="2">German writes 1.50 as <code>"1,50"</code>, and so does our shop…</p>
  <p v-click="3">…but <code>Number("1,50")</code> is <code>NaN</code>: "not a number".</p>
</div>

<div v-click="4">

```diff
- return Number(text);
+ const parts = new Intl.NumberFormat(language).formatToParts(1.5);
+ const decimal = parts.find((part) => part.type === "decimal").value;
+
+ return Number(text.replace(decimal, "."));
```

</div>

<style>
.slidev-layout .happened {
  font-size: var(--jg-size-subtitle);
  margin-bottom: 1.5rem;
}
</style>

<!--
What was different about these customers? (Let someone answer.)

[click] Their language. Browsers and devices looked normal. But none of the errors were in English, and most of our visits are.

[click] The latest event had a tip of one comma five zero. Lots of languages use a comma where English uses a period. Our shop knows that! It uses JavaScript's built-in Intl to write the suggested tip the right way for each language.

[click] But then it reads the tip back with Number, which only understands periods. So we get NaN, "not a number". And anything plus NaN is NaN.

[click] Intl can write numbers for any language, but it can't read them back. What it can do is tell us which decimal separator a language uses. formatToParts splits a number into its pieces, we find the one called "decimal", and we swap it for the period that Number wants.

(If somebody asks "why not just replace the comma?": it'd work for these languages, but it's a guess about how everybody writes numbers, and Intl already knows. If somebody asks about thousands: you'd remove the "group" separators the same way, or use a number input and its valueAsNumber.)

You'd probably never have found this one by testing on your own laptop. And after you ship the fix, you'd go back to the dashboard and watch the errors stop.

Links:

- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat/formatToParts
-->

---
layout: default
---

<div class="eyebrow">4/4 Using Observability & Telemetry Tools</div>

## Recap: What's Going on Over There?

<div class="recap">
  <strong>Use it when</strong>
  <span>you want to know how production is doing</span>
  <strong>Look for what's different</strong>
  <span>compared to what's normal</span>
  <strong>Reproduce it</strong>
  <span>with the details from a real event</span>
  <strong>Watch your fix</strong>
  <span>after you ship it</span>
</div>

<!--
To recap: telemetry is how you see what production is doing. What's breaking, what's slow, and what's going just fine. When something does go wrong, look for what's different, use it to reproduce the bug yourself, and then watch your fix after it ships.
-->

---
layout: center
---

<img alt="Spongebob happily slapping his hands together as if a job is done" class="reaction" src="/images/spongebob-done.gif" />

<!--
And that's all the bugs! The bean shop is saved. Let's put it all together.
-->

---
layout: default
---

## Which Tool When?

<div class="recap which">
  <span class="muted">When…</span>
  <span class="muted">Start with</span>
  <span>The answer is wrong</span>
  <strong>Console logs</strong>
  <span>It crashes</span>
  <strong>The error's stack</strong>
  <span>You want to see how production is doing</span>
  <strong>Telemetry</strong>
  <span>You have no idea</span>
  <strong>The duck 🦆</strong>
</div>

<style>
.slidev-layout .which {
  font-size: var(--jg-size-subtitle);
  grid-template-columns: 1.7fr 1fr;
}
</style>

<!--
So which one do you use?

If the answer is wrong, start with logs. If it crashes, start with the stack. If you want to see how production is doing, look at your telemetry, and not only when somebody tells you it's broken. And if you have no idea, talk to the duck.

In real life you'll use them together. Telemetry gets you the stack, the stack gets you to the right file, and a log shows you the bad value.
-->

---
layout: default
---

## Protips <span class="emoji">📸</span>

<div class="protips">
  <p>Reproduce, narrow, understand, fix, verify.</p>
  <p>Change one thing at a time.</p>
  <p>Talk to a duck.</p>
  <p>Log objects, not values.</p>
  <p>Cut the problem in half.</p>
  <p>Clean up your logs.</p>
  <p>Read the whole error message.</p>
  <p>Find the first line that's yours.</p>
  <p>Don't hide your errors.</p>
  <p>Fix the bug where the bad value comes from.</p>
  <p>Look for what's different.</p>
  <p>Only collect what you need.</p>
  <p><strong>The computer is doing exactly what you told it to.</strong></p>
</div>

<style>
.protips {
  column-gap: 3rem;
  columns: 2;
  margin-top: 1.5rem;
}

.slidev-layout .protips p {
  break-inside: avoid;
  line-height: 1.3;
  margin: 0 0 0.7rem;
}
</style>

<!--
This is the slide to take a photo of. All the protips from today, in one place.
-->

---
layout: default
---

## 🔗

<div class="cards links">
  <div>
    <h3>Today</h3>
    <p><a href="https://github.com/JoshuaKGoldberg/introduction-to-debugging">github.com/<wbr />JoshuaKGoldberg/<wbr />introduction-to-debugging</a></p>
    <p class="todo">TODO WILL CREATE REPO</p>
    <p><a href="https://joshuakgoldberg.com/speaking">joshuakgoldberg.com/<wbr />speaking</a></p>
  </div>
  <div>
    <h3>Browser Tools</h3>
    <p><a href="https://developer.chrome.com/docs/devtools">developer.chrome.com/<wbr />docs/<wbr />devtools</a></p>
    <p><a href="https://developer.mozilla.org">developer.mozilla.org</a></p>
  </div>
  <div>
    <h3>Observability</h3>
    <p><a href="https://docs.sentry.io">docs.sentry.io</a></p>
    <p><a href="https://opentelemetry.io">opentelemetry.io</a></p>
  </div>
</div>

<style>
.links {
  display: grid;
  gap: 1.5rem;
  grid-template-columns: 1.3fr 1.1fr 1fr;
  margin-top: 2rem;
}

.slidev-layout .links h3 {
  color: var(--jg-squiggle);
  margin-bottom: 1rem;
}

.slidev-layout .links p {
  font-size: var(--jg-size-small);
  line-height: 1.3;
  margin-bottom: 0.75rem;
}
</style>

<!--
Here are the labs, these slides, and places to learn more. The solutions are in the labs repo too.
-->

---
layout: cover
---

# Thank you! <span class="emoji">💖</span>

<p class="thanks-handle">@ JoshuaKGoldberg .com</p>

<img alt="QR code linking to hi.joshuakgoldberg.com" class="thanks-qr" src="/images/qr-hi-joshuakgoldberg.png" />

<style>
.thanks-handle {
  color: var(--jg-link);
  font-size: var(--jg-size-large);
  margin-top: 2rem;
}

.thanks-qr {
  margin: 2rem auto 0;
  width: 8.5rem;
}
</style>

<!--
Thank you all so much for coming, and thank you to the HackBeanpot organizers for having me!

Any questions? (If there aren't any: what's the worst bug you've ever had?)

I'll be around for a bit afterward. If your project has a bug, come show me. I'm a pretty good duck.

Good luck this weekend, and happy debugging!
-->
