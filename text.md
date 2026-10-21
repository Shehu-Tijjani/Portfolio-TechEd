# VIDEO 1 — UNDERSTANDING THE PORTFOLIO PROJECT & ADVANCED HTML FOUNDATIONS

**Target duration:** 15–18 minutes

**Purpose:** Establish the HTML foundation required for the CSS-heavy lessons that follow without wasting time reteaching basic HTML the learners already know.

---

## 0:00–0:50 — INTRODUCTION

**[SCREEN: Open the finished portfolio website in the browser.]**

**INSTRUCTOR:**

Welcome to the first lesson of our HTML and CSS portfolio bootcamp.

Before we write any CSS, I want us to understand exactly what we're building.

This entire bootcamp is going to revolve around **one project**.

We're not going to build a different website every time we learn a new CSS concept.

Instead, we're going to take this portfolio and progressively transform it from a simple HTML document into a polished, responsive website.

And there's an important reason for doing it this way.

CSS becomes much easier to understand when you have a real problem to solve.

Instead of saying:

“Today we're learning Flexbox.”

We'll say:

“Our navigation needs these elements to sit beside each other. How do we do that?”

Then we learn Flexbox.

Instead of saying:

“Today we're learning Grid.”

We'll say:

“Our hobbies section has six cards arranged in an unusual pattern. How do we reproduce that?”

Then we learn Grid.

So throughout this course, we're learning CSS because **the project needs it**.

---

# 0:50–2:10 — LOOKING AT THE FINISHED PROJECT

**[SCREEN: Scroll slowly through the homepage.]**

**INSTRUCTOR:**

Let's look at what we're eventually going to build.

At the top, we have our navigation.

We have the logo.

We have links to Home, Services, Projects and About.

Then we have our hero section.

We have an introduction on the left and an image illustration on the right.

Immediately underneath, we have our metrics.

Then we have the Skills section.

We have a horizontally scrollable collection of skills.

Then we have our proficiency section.

Then our projects.

Then testimonials.

And finally, the footer.

We also have a separate About page.

And that About page contains several things that will be particularly useful for learning CSS:

an image layout,

an experience timeline,

a Grid-based hobbies section,

and a newsletter form.

So this is not a tiny HTML exercise.

It's a fairly complete frontend project.

And that's exactly why it gives us so many opportunities to learn.

---

# 2:10–3:20 — UNDERSTANDING THE PROJECT FILES

**[SCREEN: Open the project in VS Code.]**

**INSTRUCTOR:**

Let's look at the files.

At the root of our project, we have our main:

```text
index.html
```

and:

```text
style.css
```

Then we have our images folder.

Inside it, we have things such as:

```text
my-photo.png
about.jpg
coding.jpg
photography.jpg
travelling.jpg
cooking.jpg
gaming.jpg
reading.jpg
```

We also have SVG assets.

And inside our projects folder are the images used for the project cards.

Then we have a `pages` folder.

Inside that folder is:

```text
about.html
```

and:

```text
about.css
```

This is important because we're not dealing with only one HTML document.

We're dealing with multiple pages that share some styles.

The main stylesheet contains styles that can be used across the website.

The About page then has an additional stylesheet for styles specific to that page.

This is an example of how a real project starts to become organized.

---

# 3:20–4:40 — THE HTML DOCUMENT

**[SCREEN: Open \*\***`index.html`\***\*.]**

**INSTRUCTOR:**

Now let's revisit the structure of our HTML document.

At the top we have:

```html
<!doctype html>
```

This tells the browser that we're using modern HTML.

Then:

```html
<html lang="en"></html>
```

The `html` element is the root of our document.

And notice this:

```html
lang="en"
```

This is an attribute.

This distinction is important.

An HTML element is the thing we're creating.

An attribute provides additional information about that element.

So:

```html
<html></html>
```

is the element.

While:

```html
lang="en"
```

is an attribute.

We're going to encounter attributes constantly in this project.

---

# 4:40–5:50 — THE HEAD

**[SCREEN: Highlight the \*\***`<head>`\***\*.]**

**INSTRUCTOR:**

Inside the head, we have information and resources that the browser needs.

For example:

```html
<meta charset="UTF-8" />
```

This specifies our character encoding.

Then:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

This is extremely important for responsive websites.

It tells the browser how the page should behave on different devices.

We also load external resources.

For example, we're loading the Poppins font from Google Fonts.

We're also loading Material Symbols.

And we're loading Bootstrap Icons.

Then, most importantly for this course, we connect our stylesheet:

```html
<link rel="stylesheet" href="style.css" />
```

That line creates the relationship between our HTML and our CSS.

We'll explore exactly how that relationship works in the next lesson.

---

# 5:50–7:20 — SEMANTIC HTML

**[SCREEN: Highlight \*\***`<header>`\***\*, \*\***`<nav>`\***\*, \*\***`<main>`\***\*, \*\***`<section>`\***\*, \*\***`<footer>`\***\*.]**

**INSTRUCTOR:**

Now let's look at the body.

One thing I want you to notice is that we're using semantic HTML.

We have:

```html
<header></header>
```

for the introductory part of the page.

We have:

```html
<nav></nav>
```

for navigation.

We have:

```html
<main></main>
```

for the primary content.

And inside the main content we have multiple:

```html
<section></section>
```

elements.

Then we finish with:

```html
<footer></footer>
```

This is much better than using `<div>` for absolutely everything because.

A `<div>` doesn't tell us what the content means, however.

A `<nav>` tells us:

“This contains navigation.”

A `<header>` tells us:

“This is introductory or this is our header content.”

A `<footer>` tells us:

“This is our footer content.”

Semantic HTML is useful for humans reading our code, but it is also important for accessibility and for technologies such as screen readers.

So don't think of semantic HTML just as decoration because actually. It is part of writing good HTML.

---

# 7:20–8:50 — IDS AND CLASSES

**[SCREEN: Highlight \*\***`id="home"`\***\*, \*\***`id="services"`\***\*, \*\***`class="container"`\***\*.]**

**INSTRUCTOR:**

Now we arrive at one of the most important concepts for this course:

IDs and classes.

Look at our header:

```html
<header id="home"></header>
```

We have given the header an ID called `home`.

Then we have:

```html
<section id="services"></section>
```

and:

```html
<section id="projects"></section>
```

These IDs serve several purposes.

One of them is navigation.

For example:

```html
<a href="#services">Services</a>
```

When the user clicks that link, the browser looks for the element whose ID is `services`.

So:

```html
<section id="services"></section>
```

and:

```html
<a href="#services"></a>
```

work together.

IDs are also extremely useful for CSS.

Apart from this, Later we'll have:

```css
#services {
    ...
}
```

The `#` tells CSS that we're targeting an ID.

---

# 8:50–10:15 — CLASSES AND REUSABILITY

**[SCREEN: Highlight multiple \*\***`class="container"`\***\* and \*\***`class="btn"`\***\*.]**

**INSTRUCTOR:**

Now look at something else.

You'll see:

```html
<div class="container"></div>
```

over and over again.

And you'll also see:

```html
<a class="btn"></a>
```

multiple times.

That's what makes classes powerful.

Instead of creating a completely different CSS rule for every individual element, we can give several elements the same class.

So instead of telling every student individually what to wear in a football match, the School says everyone selected for Team A wears the uniform in Class A, and Team A automatically follows that rule, therefore assigning several team members to the same class. However the title "capton of the match" can be a very good example of an id, since there can only be one captain in a Team. 

Then we can write one CSS rule:

```css
.container {
  max-width: 1500px;
  margin: auto;
}
```

Every element with the `container` class can use those styles.

The same thing happens with:

```css
.btn {
    ...
}
```

We can create a reusable button style.

The dot (.) tells CSS that we're targeting a Class element.

So remember:

**IDs are generally used to identify a particular element.**

**While Classes are generally used for reusable styling and grouping.**

You will see this distinction constantly throughout the project.

---

# 10:15–11:30 — LINKS AND RELATIVE PATHS

**[SCREEN: Highlight navigation links.]**

**INSTRUCTOR:**

Now let's look at our links.

For example:

```html
<a href="#home">Home</a>
```

This points to an element on the same page.

But our About link is different:

```html
<a href="pages/about.html">About</a>
```

we've got the href value reading "pages forward-slash" about.html

So, We're navigating from our index.html file to another HTML file which is about.html.

Now Because, `about.html` is inside the `pages` folder, we need to tell the browser where it is.

That's what the relative path does, so its like wanting to go to the about page, so you go to its house so the pages house, you knock on the door which is the forward slash and you're let in to see the about.html page. right?!.

Then, inside `about.html`, you'll see:

```html
<a href="../index.html">Home</a>
```

Why did we suddenly get `../`?

Because we're now inside the `pages` directory.

`..` means:

“Go up one directory.”

So from:

```text
pages/about.html
```

we go up to the project root folder which is the "Portfolio-TechEd" and find:

```text
index.html
```

Now you might have noticed something, we only specify the name of the folder when we seek to go into a folder, but we just do this ".." and without specifying a name, we are already at the doorof the parent folder of the folder we just got out of and that tells you that ".." is a folder itself, its just one you have to figure out by looking at the parent folder of the folder you just got out of, and that is why we can just have "../" so, parent folder and the door into it.

Understanding paths is essential when you're working with multiple pages and external files, that is why im reitterating it in tjis section. So please pay attention to its application whenever we use it.

---

# 11:30–12:40 — IMAGES AND ALT TEXT

**[SCREEN: Highlight the hero image.]**

**INSTRUCTOR:**

Now let's look at images.

We have:

```html
<img src="images/my-photo.png" alt="An image of me" />
```

The `src` tells the browser where the image is.

The `alt` attribute provides alternative text.

This becomes important when an image can't be displayed and, more importantly, for accessibility.

Notice that we don't simply write:

```html
<img src="images/my-photo.png" />
```

and forget everything else.

Thats because, Good HTML provides meaningful information.

You'll also notice that some decorative images in the project have an empty alt attribute:

```html
alt=""
```

That's intentional when the image doesn't contribute meaningful content and is primarily decorative.

We'll revisit accessibility properly near the end of the course.

---

# 12:40–13:50 — FIGURE, LISTS AND STRUCTURE

**[SCREEN: Jump to the projects section.]**

**INSTRUCTOR:**

Now let's look at our project cards.

We're using:

```html
<figure></figure>
```

for each project.

Inside each figure we have an image and a description.

That's a nice example of choosing an HTML element based on what the content represents.

We also use lists in our navigation:

```html
<ul>
  <li>
    <a href="#home">Home</a>
  </li>
</ul>
```

A `ul` represents an unordered list.

Each `li` represents an item in that list.

This is important because beginners sometimes use random `<div>` elements for navigation.

But navigation is naturally a list of links.

So HTML gives us elements that already describe these relationships.

---

# 13:50–15:00 — FORMS, LABELS AND THE CHECKBOX

**[SCREEN: Show the navigation checkbox and then the footer form.]**

**INSTRUCTOR:**

Now we're going to see two pieces of HTML that might look strange at first.

First, the navigation contains:

```html
<input type="checkbox" name="toggle" id="toggle" />
```

And then:

```html
<label for="toggle" id="hamburger-icon"></label>
```

At this point, don't worry about why we're doing this.Just know that although this where elements taught to you in the Form lesson of your HTML section, howver this ahs nothing to do with forms.

We're going to use this checkbox later as an improvision or a "wise move" to create our mobile hamburger navigation, using CSS.

But notice the relationship.

The input has:

```html
id="toggle"
```

and the label has:

```html
for="toggle"
```

That ofcourse connects the label to the checkbox as you already learnt and that is the special recipe we need.

So, We'll come back to this when we learn pseudo-classes and `:checked`.

---

# 15:00–16:00 — SVG

**[SCREEN: Highlight the SVG inside the navigation.]**

**INSTRUCTOR:**

We also use SVG in this project.

For example:

```html
<svg id="open">
  <use href="images/open.svg" />
</svg>
```

you have the svg here as the label's content, which is usually where you have the title for your input field in your form.

SVG stands for Scalable Vector Graphics.

Unlike a normal image, SVG graphics are based on vectors and can scale without becoming pixelated or blurry. Its kind of like zooming in on an image verses zooming in on a text on your browser, now the image start to become blurry, but the text just becomes bigger and clearer.

So, We're using SVG for some of our icons.

Again, don't worry if this looks unfamiliar.

You don't need to become an SVG expert for this course.

You simply need to understand what we're doing:

Now, HTML is giving us the graphical element.

CSS will later control its size, positioning, visibility and interaction.

---

# 16:00–17:00 — HTML IS STRUCTURE, CSS WILL DO THE HEAVY LIFTING

**[SCREEN: Split the screen between HTML and the browser.]**

**INSTRUCTOR:**

Now here's the most important thing I want you to take away from this lesson.

Look at our HTML.
An image of me
At this stage, it doesn't look particularly impressive.

We have headings.

Paragraphs.

Images.

Links.

Lists.

Sections.

Forms.

Containers.

But when we open the finished website, it looks completely different.

That's because HTML is primarily responsible for the **structure and meaning**.

CSS is responsible for much of the visual presentation.

CSS will determine:

where things sit,

how wide they are,

how much space they have,

how they respond to different screens,

what colors they use,

how images are cropped,

how elements animate,

and how the entire page is laid out.

So don't be discouraged if your HTML looks very plain.

That's exactly what we want.

We're about to start teaching the language that transforms this structure into the finished interface.

---

# 17:00–17:45 — QUICK RECAP

**[SCREEN: Display a short list.]**

**INSTRUCTOR:**

Let's quickly recap.

Today we revisited the parts of HTML that we're going to need for this project.

We looked at:

HTML document structure.

Semantic elements.

Attributes.

IDs.

Classes.

Links and relative paths.

Images and alt text.

Lists.

Figures.

Forms.

Labels.

Checkboxes.

SVG.

And multiple HTML pages.

You already know the basic HTML syntax, so we're not going to spend an hour relearning headings and paragraphs.

Instead, we've focused on the HTML features that become important when we're building a real CSS-heavy project.

---

# 17:45–18:00 — OUTRO

**INSTRUCTOR:**

In the next lesson, we're finally going to start CSS.

And we're going to answer a very basic but extremely important question:

**How does CSS actually find the HTML element we want to style?**

We'll connect our stylesheet, write our first rules, understand selectors, introduce the cascade, and start creating the foundation of the portfolio's design system.

I'll see you in the next lesson.
