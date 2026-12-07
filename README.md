<p align="center">
  <a href="http://sweetalert.js.org">
    <img alt="SweetAlert" src="https://raw.githubusercontent.com/t4t5/sweetalert/e3c2085473a0eb5a6b022e43eb22e746380bb955/assets/logotype.png" width="300">
  </a>
</p>

<p align="center">
  A beautiful replacement for JavaScript's "alert"
</p>

> [!WARNING]
> **SweetAlert is no longer maintained.** It still works, but it won't get bug fixes or new features. For new projects, see [alternatives](#alternatives) below.

<p align="center">
  <a href="https://www.npmjs.com/package/sweetalert"><img src="https://img.shields.io/npm/v/sweetalert.svg" alt="npm version" /></a>
  <a href="https://www.npmjs.com/package/sweetalert"><img src="https://img.shields.io/npm/dm/sweetalert.svg" alt="npm downloads" /></a>
  <a href="https://github.com/t4t5/sweetalert/blob/master/LICENSE.md"><img src="https://img.shields.io/github/license/t4t5/sweetalert.svg" alt="license" /></a>
</p>

<p align="center">
  <img alt="A success modal" src="https://raw.githubusercontent.com/t4t5/sweetalert/e3c2085473a0eb5a6b022e43eb22e746380bb955/assets/swal.gif">
</p>

## Alternatives

When SweetAlert was made, the browser's own `alert()` and `confirm()` were ugly and couldn't be styled, and building an accessible modal by hand was hard. Browsers now have the [`<dialog>` element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog), which handles focus, the Escape key and the backdrop for you, and can be styled like any other element.

### Plain HTML and CSS

This gets you a SweetAlert-style confirmation with no library:

```html
<dialog id="confirm">
  <form method="dialog">
    <h2>Are you sure?</h2>
    <p>Once deleted, you won't be able to recover this file.</p>
    <div class="buttons">
      <button value="cancel">Cancel</button>
      <button value="ok" class="danger">Delete</button>
    </div>
  </form>
</dialog>
```

```css
dialog {
  width: min(90vw, 420px);
  padding: 32px 24px 24px;
  border: none;
  border-radius: 12px;
  box-shadow: 0 20px 60px rgb(0 0 0 / 0.3);
  text-align: center;
  font-family: system-ui, sans-serif;
  color: #333;
  transition: opacity 0.2s, scale 0.2s;
}
@starting-style {
  dialog[open] { opacity: 0; scale: 0.9; }
}
dialog::backdrop {
  background: rgb(0 0 0 / 0.4);
}
dialog h2 { margin: 0 0 8px; font-size: 22px; }
dialog p { margin: 0 0 24px; color: #666; }
dialog .buttons { display: flex; gap: 8px; justify-content: flex-end; }
dialog button {
  padding: 10px 20px;
  border: none;
  border-radius: 6px;
  font: inherit;
  font-weight: 600;
  cursor: pointer;
  background: #efefef;
  color: #555;
}
dialog button.danger { background: #e64942; color: white; }
```

```javascript
function confirmDialog(dialog) {
  dialog.returnValue = "";
  dialog.showModal();
  return new Promise((resolve) => {
    dialog.addEventListener("close", () => resolve(dialog.returnValue === "ok"), { once: true });
  });
}

if (await confirmDialog(document.getElementById("confirm"))) {
  // Delete the file
}
```

[`::backdrop`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::backdrop) styles the overlay behind the dialog, and [`@starting-style`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@starting-style) animates it in.

### Component libraries

If you'd rather use ready-made, well-designed components:

- **React:** [shadcn/ui](https://ui.shadcn.com) has an [Alert Dialog](https://ui.shadcn.com/docs/components/alert-dialog) for confirmations and [Sonner](https://ui.shadcn.com/docs/components/sonner) for toast notifications.
- **Vue:** [shadcn-vue](https://www.shadcn-vue.com/docs/components/alert-dialog)
- **Svelte:** [shadcn-svelte](https://www.shadcn-svelte.com/docs/components/alert-dialog)
- **Angular:** [Spartan](https://spartan.ng/components/alert-dialog)
- **Any framework, or none:** [Web Awesome](https://webawesome.com/docs/components/dialog) has a `<wa-dialog>` web component, and [Pico CSS](https://picocss.com/docs/modal) styles plain `<dialog>` elements with no classes needed.

## Installation

```bash
$ npm install --save sweetalert
```

## Usage

```javascript
import swal from 'sweetalert';

swal("Hello world!");
```

## Upgrading from 1.X

Many improvements and breaking changes have been introduced in the 2.0 release. Make sure you read the [upgrade guide](https://sweetalert.js.org/guides/#upgrading-from-1x) to avoid nasty surprises!

## Guides

- [Installation](https://sweetalert.js.org/guides/#installation)
- [Getting started](https://sweetalert.js.org/guides/#getting-started)
- [Advanced examples](https://sweetalert.js.org/guides/#advanced-examples)
- [Using with libraries](https://sweetalert.js.org/guides/#using-with-libraries)
- [Upgrading from 1.X](https://sweetalert.js.org/guides/#upgrading-from-1x)

## Documentation

- [Configuration](https://sweetalert.js.org/docs/#configuration)
- [Methods](https://sweetalert.js.org/docs/#methods)
- [Theming](https://sweetalert.js.org/docs/#theming)

## Examples

### An error message:
```javascript
swal("Oops!", "Something went wrong!", "error");
```

### A warning message, with a function attached to the confirm message:
  - Using promises:
  ```javascript
  swal({
    title: "Are you sure?",
    text: "Are you sure that you want to leave this page?",
    icon: "warning",
    dangerMode: true,
  })
  .then(willDelete => {
    if (willDelete) {
      swal("Deleted!", "Your imaginary file has been deleted!", "success");
    }
  });
  ```
  - Using async/await:
  ```javascript
  const willDelete = await swal({
    title: "Are you sure?",
    text: "Are you sure that you want to delete this file?",
    icon: "warning",
    dangerMode: true,
  });

  if (willDelete) {
    swal("Deleted!", "Your imaginary file has been deleted!", "success");
  }
  ```
  
### A prompt modal, where the user's input is logged:
  - Using promises:
  ```javascript
  swal("Type something:", {
    content: "input",
  })
  .then((value) => {
    swal(`You typed: ${value}`);
  });
  ```
  - Using async/await:
  ```javascript
  const value = await swal("Type something:", {
    content: "input",
  });

  swal(`You typed: ${value}`);
  ```

### In combination with Fetch:
  - Using promises:
  ```javascript
  swal({
    text: "Wanna log some information about Bulbasaur?",
    button: {
      text: "Search!",
      closeModal: false,
    },
  })
  .then(willSearch => {
    if (willSearch) {
      return fetch("http://pokeapi.co/api/v2/pokemon/1");
    }
  })
  .then(result => result.json())
  .then(json => console.log(json))
  .catch(err => {
    swal("Oops!", "Seems like we couldn't fetch the info", "error");
  });
  ```
  - Using async/await:
  ```javascript
  const willSearch = await swal({
    text: "Wanna log some information about Bulbasaur?",
    button: {
      text: "Search!",
      closeModal: false,
    },
  });
  
  if (willSearch) {
    try {
      const result = await fetch("http://pokeapi.co/api/v2/pokemon/1");
      const json = await result.json();
      console.log(json);
    } catch (err) {
      swal("Oops!", "Seems like we couldn't fetch the info", "error");
    }
  }
  ```

## Using with React

SweetAlert has tools for [integrating with your favourite rendering library.](https://sweetalert.js.org/guides/#using-with-libraries).

If you're using React, you can install [SweetAlert with React](https://www.npmjs.com/package/@sweetalert/with-react) in addition to the main library, and easily add React components to your alerts like this:

```javascript
import React from 'react'
import swal from '@sweetalert/with-react'

swal(
  <div>
    <h1>Hello world!</h1>
    <p>
      This is now rendered with JSX!
    </p>
  </div>
)
```

[Read more about integrating with React](https://sweetalert.js.org/guides/#using-react)

## Contributors

Thanks to [everyone who contributed](https://github.com/t4t5/sweetalert/graphs/contributors) to SweetAlert.
