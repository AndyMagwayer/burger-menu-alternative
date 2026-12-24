# Burger Menu Alternative

This is a simple demonstration of a burger menu alternative using HTML, CSS, and JavaScript.

## Features

- Clicking on the burger icon toggles the visibility of a side menu.
- The side menu slides in from the left side of the screen.
- The side menu contains a list of menu items.
- Clicking on a menu item can trigger some action, such as navigating to a different page.

## Usage

To use the burger menu alternative, follow these steps:

1. Include the `style.css` and `script.js` files in your HTML file.
2. Copy the HTML code for the burger menu from the provided `index.html` file.
3. Modify the menu items as per your requirements.
4. Customize the CSS styles to match your website's design.

## Example

<div class="burger-menu">
   <div class="burger-icon" onclick="toggleMenu()">☰</div>
   <div class="side-menu" id="sidebar">
      <ul>
         <li>Home</li>
         <li>About</li>
         <li>Contact</li>
      </ul>
   </div>
</div>

<script>
   function toggleMenu() {
      var sidebar = document.getElementById("sidebar");
      sidebar.classList.toggle("close");
   }
</script>


## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file fo
mine

## Offscreen panel is positioned relative to its opener

The inline `.burger-menu` rule in [index.html](index.html) uses `position: relative; display: inline-block`, while `.side-menu` is absolutely positioned with `top: 0`. This means the panel follows the opener's origin, not the viewport. If relocating the burger control to a header, check that the panel starts where expected and remains visible; a viewport-anchored drawer requires different positioning.
