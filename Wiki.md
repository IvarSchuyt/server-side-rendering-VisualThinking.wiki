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


# Integreren
Ik heb de site gepubliceerd met cyclic.sh.

# Testen
(Lighthouse)

![image](https://user-images.githubusercontent.com/112855849/225868321-e4be96fa-caa7-4b4c-8b4c-aca62dbffe18.png)

Issues
Responsive
