# Custom Logo Ticker

A lightweight WordPress plugin to manage and display a smooth, infinite-scrolling logo ticker. Logos are managed through a dedicated admin interface and rendered anywhere on the site using a shortcode.

## Features

* Custom Post Type for managing logos
* Upload logos using the WordPress Featured Image system
* Add a destination link for each logo
* Drag-and-order support via the `menu_order` field
* Smooth infinite marquee animation
* Adjustable ticker speed from settings
* Configurable logo width and height
* Responsive design with mobile optimization
* Lazy-loaded images for better performance
* Shortcode support for easy placement

## Installation

1. Copy the plugin folder to:

   ```
   /wp-content/plugins/custom-logo-ticker
   ```

2. Activate the plugin in **WordPress Admin → Plugins**.

## Usage

### Add Logos

Navigate to:

```
Logos → Add New
```

For each logo:

* Enter a logo name
* Upload a **Featured Image**
* Add the **Logo Link**
* Publish the logo

### Configure Settings

Go to:

```
Logos → Ticker Settings
```

Available options:

* **Ticker Speed** (seconds)
* **Logo Max Width**
* **Logo Max Height**

### Display the Ticker

Use the shortcode anywhere in your content:

```
[logo_ticker]
```

This will render a smooth, continuously scrolling logo ticker.

## Notes

* Logos automatically duplicate internally to create a seamless infinite scroll effect.
* Images are lazy loaded to improve page performance.
* The ticker animation uses GPU-accelerated transforms for smooth rendering.

## License

GPL v2 or later
