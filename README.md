# SEBİT Homepage Clone

This is a static clone of the [SEBİT](https://www.sebit.com.tr/) education technology homepage, built with plain HTML and CSS. I made it during the first week of my Frontend & Multimedia Application Development internship at Sebit, as a practice task to recreate a real, fairly complex production page from scratch.

Disclaimer: this is a learning project, not an official or commercial product. It's not affiliated with SEBİT in any way beyond the fact that I'm interning there. All trademarks, logos and brand names belong to their respective owners.

## About the project

The page recreates the SEBİT homepage layout pretty closely: top utility bar, sticky navigation, hero banner, brand/product showcases, stats section, partner logos, awards, testimonials and footer. Built with semantic HTML and custom CSS — no framework, no CSS library. See [Credits](#credits--acknowledgments) below for how it was put together.

## Tech used

- HTML5
- CSS3 (Flexbox, Grid, CSS variables for theming, media queries for responsiveness)
- Font Awesome 6 for icons (loaded via CDN)

There's no JavaScript yet, so the sliders, tabs and dots you see are visual only for now — they don't actually switch content. That's next on the list.

## Sections

| Section          | What it has                                                                     |
| ---------------- | ------------------------------------------------------------------------------- |
| Top bar          | Brand quick-links (Sebit, Raunt, Vitamin, VCloud) + account links               |
| Navbar           | Logo, main menu, search/cart/account icons, sticky on scroll, popular-links row |
| Hero             | Full-width banner with CTA button, arrows and dots                              |
| Brand showcase   | Card slider for Raunt, Vitamin, VCloud                                          |
| Products         | Tabbed product grid with pricing and installment info                           |
| About            | Company text, photo grid, stats (students, schools, experts, years of R&D)      |
| Partner schools  | Logo strip                                                                      |
| Awards           | Award grid (CODiE, Learning Technologies Awards, etc.)                          |
| Student reviews  | Testimonial cards, tabs, pagination dots                                        |
| Learning journey | Feature highlights + CTA                                                        |
| Video banner     | YouTube-linked promo block                                                      |
| Blog / news      | News cards with date and view count                                             |
| Promo banner     | Secondary CTA banner                                                            |
| Footer           | Sitemap columns, contact form, social links, legal links                        |

## Project structure

```
sebit-homepage-clone/
├── index.html
├── css/
│   └── style.css
└── images/
    ├── raunt.jpg, vitamin.jpg, vcloud.jpg
    ├── bestepe.png, ted.png, sonuc.png, doga.png, oguzkaan.png
    ├── codie2025.png, codie-winner.png, lt2024.png, lt2025.png
    ├── desmerden.jpg, projisfest.jpg
    └── ... (other local assets)
```

Most images and logos were sourced directly from SEBİT's actual website. Some (like the main logo and a few banners) are hotlinked straight from SEBİT's CDN (`cdnpub.sebit.com.tr`) and load live over the internet; the rest were downloaded and saved locally in `images/`.

## Running it locally

1. Clone the repo:
   ```bash
   git clone https://github.com/hcerenluleci/sebit-homepage-clone.git
   ```
2. Open `index.html` in your browser, or
3. Use the Live Server extension in VS Code and hit "Go Live" — this is how I built and tested it.

No build step, no dependencies.

## Responsive breakpoints

- 900px — grid columns reduce (brand cards, stats, awards, reviews, footer)
- 768px — navbar wraps, hero arrows hidden
- 600px — single-column layout for cards, journey features, blog, footer
- 480px — top bar stacks vertically

## Still to do

- Add JS so the sliders/tabs actually work
- Mobile hamburger menu for the navbar
- Lazy-load images
- Accessibility pass (focus states, ARIA roles)

## Credits & Acknowledgments

- **Design & content source:** the original [sebit.com.tr](https://www.sebit.com.tr/) homepage — this project recreates its layout, copy, and visuals for practice purposes.
- **Images & logos:** sourced from SEBİT's own website — most downloaded and stored locally in `images/`, a few hotlinked live from their CDN (see [Project structure](#project-structure)).
- **Icons:** [Font Awesome 6](https://fontawesome.com/), loaded via CDN.
- **AI assistance:** I used an AI assistant (Claude) throughout this project — for writing and refining parts of the HTML/CSS, debugging, and for putting together this README and the git workflow. The overall structure, content decisions, and final result are mine, but AI was a real part of how this got built.

## Author

Hilal Ceren Lüleci
Frontend & Multimedia Application Development Intern at SEBİT
