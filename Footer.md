
##  Footer html code desktop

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
## Footer mediaquery code desktop

```css
 @media only screen and (min-width: 900px) {
    footer {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 8em;
    }

    .logoimglist {
      display: flex;
      justify-content: space-evenly;
      margin-left: -2em;
    }

    ul {
      line-height: 1.5em;
    }

    .ullinks {
      margin-left: -5em;
    }
  }
```