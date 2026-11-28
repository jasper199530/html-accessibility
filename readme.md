# HTML Accessibility Assignment

## Introduction

This assignment is about correcting HTML code to make websites easier for everyone to use.

## 1. Original and Repaired Markup

### Example 1: Login

**Original code:**
```html
<div onclick="login()">Login</div>
```

**Problem:** A div is not a button. Keyboard users may not be able to use it easily.

**Repaired code:**
```html
<button type="button">Login</button>
```

**Why is it better?**

A button can be accessed using the keyboard and activated with Enter or Space. Screen readers also recognise it as a button.

### Example 2: Heading

**Original code:**
```html
<div class="heading">About Us</div>
```

**Problem:** A div does not identify the text as a heading.

**Repaired code:**
```html
<h1>About Us</h1>
```

**Why is it better?**

The h1 identifies the main heading and helps screen-reader users understand the page structure.

### Example 3: Image

**Original code:**
```html
<img src="team.jpg">
```

**Problem:** The image has no alternative text.

**Repaired code:**
```html
<img src="team.jpg" alt="Team members working together">
```

**Why is it better?**

The alternative text describes the image for people who cannot see it or use screen readers. Decorative images should use an empty alt attribute (`alt=""`).

### Example 4: Form Label

**Original code:**
```html
<div>
Name
<input type="text">
</div>
```

**Problem:** The name text is not properly connected to the input field.

**Repaired code:**
```html
<label for="name">Name:</label>
<input type="text" id="name" name="name">
```

**Why is it better?**

The label is connected to the input using the matching for and id attributes. Screen readers can identify the field, and users can click the label to focus the input.

### Example 5: Link

**Original code:**
```html
<a href="/services">Click here</a>
```

**Problem:** Click here does not explain where the link takes the user.

**Repaired code:**
```html
<a href="/services">Explore our services</a>
```

**Why is it better?**

The link text explains its destination. This helps screen-reader users and other users understand where the link will take them.

## 2. Document Language

I also added the language attribute to the HTML element:

```html
<html lang="en">
```

This tells browsers and screen readers that the document is written in English.

## 3. Reflection on MDN Exercises

Completing the MDN HTML accessibility exercises taught me several important lessons.

1. I learned that HTML elements should be used according to their purpose. For example, a button should be used for actions instead of a div.
2. I learned that form inputs need properly connected labels using the for and id attributes.
3. I learned that meaningful images need descriptive alternative text, while decorative images should use an empty alt attribute.

I also learned that links should have meaningful text and that native HTML elements make websites easier to navigate using a keyboard.

Overall, I now understand that accessibility is important when building websites because different people use websites in different ways.