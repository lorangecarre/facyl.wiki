```html
<label> Votre prénom
    [text* prenom] </label>
<label> Votre nom
    [text* nom] </label>
<label> Votre email
    [email* email] </label>
<label> Votre téléphone
    [tel telephone] </label>
<label for="sujet"> Sujet
    [select sujet "Je souhaite m'offrir un site Facyl" "J'ai des questions sur les offres Facyl" "Autres"] </label>
<label for="message"> Votre message (facultatif)
    [textarea message] </label>
[submit "Envoyer"]
```