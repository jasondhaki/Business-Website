# Amar Shokh

The front end for Amar Shokh, an online marketplace idea for small makers in Bengal, such as jewellery artists, home bakers and beauty experts.

## Pages

- **Home:** banner slider, products and a seller spotlight
- **About:** the story behind the marketplace

## Tech stack

HTML, CSS, Bootstrap 4, Swiper and Font Awesome.

## Run it

There is nothing to install.

```bash
git clone https://github.com/jasondhaki/Business-Website.git
cd Business-Website
python -m http.server 8000
```

Open `http://localhost:8000`.

## Status

An early design. Search, cart and sign-in are visual only, with no back end behind them.

**To fix:** the pages look for images in an `Images/` folder, and the home page links to `Other Pages/about.html`, but every file sits in the main folder. Until the files or links are moved, images and the About link won't work.
