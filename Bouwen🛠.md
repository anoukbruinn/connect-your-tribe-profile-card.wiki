We gaan werken met een API deze sprint. Zelf is dit nog even zoeken hoe dit werkt, maar uiteindelijk is het door deze code gelukt. 

```Js

import express, { response } from 'express'

const url = 'https:/whois.fdnd.nl/api/v1/member/anouk'
const data = await fetch(url).then((response) => response.json())

```

Deze code staat in de index.Js

Ook werken we nu met Ejs. In plaats van dat ik nu mijn design codeer in html, doe ik dit nu als Ejs. Dit is een deel van mijn code.

```ejs

<article>

  <h1> MUGSHOT #07122000</h1>
<section class="frames">

  <img class="frame-1" src="/assets/frameone.png" alt="frame" width="300">
  <img class="frame-2" src="/assets/Frametwo.png" alt="frame-2" width="300">

</section>

```

De styling staat gewoon in een CSS bestand. Dit is een deel van de styling in de CSS.

```css
body {
  width: 100vw;
  height: 100vh;
  font-family: Helvetica, Arial, sans-serif;
  display: flex;
  flex-flow: column nowrap;
  justify-content: center;
  align-items: center;
  
 
}
```