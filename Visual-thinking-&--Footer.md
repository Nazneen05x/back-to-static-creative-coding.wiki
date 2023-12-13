


<img width="450" alt="Scherm­afbeelding 2023-12-05 om 22 10 22" src="https://github.com/Nazneen05x/back-to-static-creative-coding/assets/112861261/bc42d337-8fbc-448c-8f94-6ab08b0653b7">

## Break-down schetsen - footer desktop

### Roelie break-down schetsen

<img width="200" alt="Scherm­afbeelding 2023-12-05 om 22 10 22" src="https://github.com/Nazneen05x/back-to-static-creative-coding/assets/112861261/a6f0324e-fc34-489e-8ba8-c7f65adcc270">

<img width="200" alt="Scherm­afbeelding 2023-12-05 om 22 10 22" src="https://github.com/Nazneen05x/back-to-static-creative-coding/assets/112861261/a35af3e6-07d5-4544-8405-f99badcd7dfe">


<img width="200" alt="Scherm­afbeelding 2023-12-05 om 22 10 22" src="https://github.com/Nazneen05x/back-to-static-creative-coding/assets/112861261/07f7595b-75bc-49e6-8546-ba553733fbdd">

### Nazneen (mijn) break-down schets 

<img width="400" alt="Scherm­afbeelding 2023-12-05 om 22 10 22" src="https://github.com/Nazneen05x/back-to-static-creative-coding/assets/112861261/eb28bcac-092a-4ee5-87e1-137fcbe65122">

# Code footer

### Probleem code - footer desktop
###  Html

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
### CSS @media query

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


***


### Oplossing code - footer desktop

###  Html

```html
<footer>
  <img
    class="footerimg"
    src="/visual-thinking-logo-footer.svg"
    alt="footerlogo"
  />


  <ul class="ullinks">
    <li>Over</li>
    <li>Artikelen</li>
    <li>Tekenmethodes</li>
    <li>Kennisclips</li>
  </ul>


  <section>
    <h4>Contact</h4>


    <ul class="logoimglist">
      <li>
        <img class="logoimg" src="/instagram.svg" alt="instagramlogo" />
      </li>
      <li>
        <img class="logoimg" src="/youtube.svg" alt="youtubelogo" />
      </li>
      <li>
        <img class="logoimg" src="/linkedin.svg" alt="linkedinlogo" />
      </li>
    </ul>


    <h5>© Charley Muhren, 2022</h5>
  </section>
</footer>
```

### CSS @media query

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

## Eindresultaat

<img width="600" alt="Scherm­afbeelding 2023-12-07 om 15 06 25" src="https://github.com/Nazneen05x/back-to-static-creative-coding/assets/112861261/0ae61628-4110-48de-836c-9f9a270d4e07">
