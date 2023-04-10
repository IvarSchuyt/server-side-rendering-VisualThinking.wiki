# Analyseren
Ik zit weer bij de zelfde opdrachtgever als vorige sprints: Visual Thinking. We kregen de eerste dag uitleg over de drie user-stories die we konden gaan maken. Ik koos voor precies dezelfde die ik voorheen had gemaakt, dus ik gebruik veel van dezelfde ontwerpbeslissingen en ook de oude debriefing.

# Ontwerpen
Ik heb tijdens het bouwen de living styleguide en mijn oude website gebruikt als voorbeeld om na te bouwen.
(schetsen voor interactie)
(prototype figma)

https://www.figma.com/proto/BcmZb4clafkTX1UM1GN3F2/Prototype-v3-Visual-Thinking-in-het-HBO?node-id=21-995&starting-point-node-id=21%3A995&scaling=scale-down

(oude website)

https://ivarschuyt.github.io/fix-the-flow-interactive-website/

(living styleguide)

https://sg.vt.student.fdnd.nl/html/headings.html


## Schetsen progressive enhancing
![IMG_9919](https://user-images.githubusercontent.com/112855849/227917685-4cdfaa77-0e97-4017-b9f4-603a0c213e25.jpg)
![IMG_9918](https://user-images.githubusercontent.com/112855849/227917696-c9260ea5-39dc-4c9b-b0aa-36b3b50286b7.jpg)



# Bouwen
[s://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Text/Wrapping_Text](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Text/Wrapping_Text)

```css
.method-title {
  inline-size: 25rem;
  overflow-wrap: break-word;
  hyphens: auto;
  text-align: center;
  font-family: var(--header-font);
  font-size: 1.777rem;
  font-weight: 800;
}
```

![image](https://user-images.githubusercontent.com/112855849/225748482-aa3da899-c289-4f1f-bbf9-57443b3d2a72.png)

## Overzicht inladen

``` js

server.get("/", (request, response) => {
  let methodsUrl = url + "/methods?first=1000";
  fetchJson(methodsUrl).then((data) => {
    response.render("index", data);
  });
});

```

``` ejs

 <% methods.forEach(method => { %>
      <section id="section-main">
       <a href="/method/<%= method.slug %>?id=<%= method.id %>" class="link-detail-page">
       <p class="method-title"><%= method.title %></p>
       <img src="<%= method.template?.url %>" onerror="this.src='assets/logo.svg';" class="image-template" alt="foto van <%= method.title %>" />
        <% method.categories.forEach(category => { %>
         <span class="categories-hidden"> <%= category.title %> </span>
        <% }) %> 
      </a>
      </section>
      <% }) %> 

```

## Detailpage inladen

```js

server.get("/method/:slug", (request, response) => {
  let detailPageUrl = url + "method/" + request.params.slug;
  const id = request.query.id;

  fetchJson(detailPageUrl).then((data) => {
    response.render("method", data);
  });
});

```
https://github.com/IvarSchuyt/server-side-rendering-VisualThinking/blob/main/views/description.ejs

# Integreren
Ik heb de site gepubliceerd met cyclic.sh.

# Testen
(Lighthouse)

![image](https://user-images.githubusercontent.com/112855849/225868321-e4be96fa-caa7-4b4c-8b4c-aca62dbffe18.png)

Issues
Responsive
