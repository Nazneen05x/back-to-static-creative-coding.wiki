


<img width="450" alt="Scherm­afbeelding 2023-12-05 om 22 10 22" src="https://github.com/Nazneen05x/back-to-static-creative-coding/assets/112861261/bc42d337-8fbc-448c-8f94-6ab08b0653b7">





##  Footer html code desktop - oude (probleem) versie.

```html
<footer>
  <section class="footer_info">
  <article>
    <img 
     class="footerimg"
     src="/visual-thinking-logo-footer.svg" 
     alt="footerlogo" 
     />


    <ul>
      <li>Over</li>
      <li>Artikelen</li>
      <li>Tekemethodes</li>
      <li>Kennisclips</li>
    </ul>

    <ul class="ulsocials">
      <h4>Contact</h4>
      <li>
       <img class="logoimg" src="/instagram.svg" alt="instagramlogo" />
      </li>
      <li>
       <img class="logoimg" src="/youtube.svg" alt="youtubelogo" />
      </li>
      <li>
       <img class="logoimg" src="/linkedin.svg" alt="linkedinlogo" />
      </li>
      <h5>© Charley Muhren, 2022</h5>
    </ul>
  </article>
  </section>
</footer>
```
## Footer mediaquery code desktop - oude (probleem) versie.

```css
 @media only screen and (min-width: 900px) {
    footer article {
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
    }

    .ulsocials {
      display: flex;
    }

    .logoimg {
      margin-right: 1em;
    }

  }
```

## Break-down schets