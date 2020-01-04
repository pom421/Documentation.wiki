JWT (JSON Web Token) est un moyen de s'assurer qu'une demande à une API est valide.

## Cookies & Local storage

Les cookies sont un système de stockage sur le browser.
Ils permettent de tenir une information de type clé-valeur et sont visibles dans les dev tools, dans l'onglet Application (ou stockage).

Ils servent à beaucoup de choses: stockage temporaire de données du site (utilisateur, panier, etc..), tracing marketing, publicité, etc.

Les cookies peuvent être modifiées, ajoutées, supprimées par l'utilisateur.

Ils ont un nom, une valeur et des options. Les options sont:
- la date de péremption (`Expires/Max age`): à la fin de cette date, le cookie est supprimé par le browser
- le domaine: quand le cookie est créé à l'initiative d'une requête HTTP serveur, ce domaine représente le domaine (URL) de ce serveur
- le chemin (`Path`): comme précédemment, dans le cas où le cookie est créé par une requête HTTP serveur, c'est la suite de l'URI de ce script serveur qui est utilisé
- HttpOnly: le cookie n'est pas manipulable via l'API JS `Document.cookie` du navigateur (donc pas modifiable par React et autre SPA)
- Secure: transmet le cookie uniquement si le flux est en HTTPS
- Same-Site

Dans le cas traditionnel, le cookie est créé à l'initiative du serveur web, qui renvoie un flux HTTP avec un header `Set-Cookie` suivi du contenu du cookie. 

`Set-Cookie: <nom-du-cookie>=<valeur-du-cookie>`

Exemple: 

```
HTTP/1.0 200 OK
Content-type: text/html
Set-Cookie: yummy_cookie=choco
Set-Cookie: tasty_cookie=strawberry

[contenu de la page]
```

Ensuite, à chaque requête, le browser renverra tous les cookies avec le header `Cookie`.

```
GET /sample_page.html HTTP/1.1
Host: www.example.org
Cookie: yummy_cookie=choco; tasty_cookie=strawberry
```

Les cookies ainsi créés sont des `cookies de session`: ils sont supprimés quand le navigateur est fermé, puisqu'on n'a pas spécifié de directive `Expires` ou `Max-Age`.

À l'inverse, les cookies sont dits permanents. Les cookies expirent à une date spécifique (`Expires`) ou après un certain temps (`Max-Age`).

`Set-Cookie: id=a3fWa; Expires=Wed, 21 Oct 2015 07:28:00 GMT;`

#### Cookies Secure et HttpOnly

Pour empêcher les attaques de cross-site scripting (XSS), on peut utiliser les cookies HttpOnly, qui sont inaccessibles à l'API JavaScript Document.cookie; ils sont uniquement envoyés au serveur. Par exemple, les cookies qui persistent la session côté serveur n'ont pas besoin d'être accessibles via JavaScript, et l'option HttpOnly doit être définie.

`Set-Cookie: id=a3fWa; Expires=Wed, 21 Oct 2015 07:28:00 GMT; Secure; HttpOnly`

#### Portée des cookies

Les directives `Domain` et `Path` définissent la portée d'un cookie: sur quelles URLs les cookies doivent être envoyés.

Si le domaine n'est pas spécifié, il prendra par défaut le domamine actuel du document (le serveur web qui sert ce document) en excluant les sous-domaines. Si `Domain` est spécifié, alors les sous-domaines sont toujours inclus.

`Path` indique pour quel chemins on doit envoyer l'entête `Cookie`. Les sous-répertoires seront pris en compte pour l'envoi de l'entête.



