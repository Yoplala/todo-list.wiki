
Audit comparé réalisé avec l'outil Lighthouse de Google Chrome.

* [Résultats globaux](https://github.com/Yoplala/todo-list/wiki/Audit-de-performances#r%C3%A9sultats-globaux)
* [Performance](https://github.com/Yoplala/todo-list/wiki/Audit-de-performances#performance)
* [Accessibilité](https://github.com/Yoplala/todo-list/wiki/Audit-de-performances#accessibilit%C3%A9)
* [Bonnes pratiques](https://github.com/Yoplala/todo-list/wiki/Audit-de-performances#bonnes-pratiques)
* [Référencement](https://github.com/Yoplala/todo-list/wiki/Audit-de-performances#r%C3%A9f%C3%A9rencement)
* [Conclusion](https://github.com/Yoplala/todo-list/wiki/Audit-de-performances#conclusion)

## Résultats globaux

Résultats pour [TodoListMe](todolistme.net/) :

![Audit Todolistme](https://i.ibb.co/J7d0Y5K/Audit-Todolistme.png)

Résultats pour [Todos](https://yoplala.github.io/todo-list/) :

![Audit Todos](https://i.ibb.co/4dk8K8r/Audit-Todos.png)

Nos résultats pour les **performances** et les **bonnes pratiques** sont déjà très bons. Mais il apparaît clairement que, même si nos résultats sont meilleurs que ceux de notre concurrent, nous devons améliorer notre application en ce qui concerne l'**accessibilité** et le **référencement**. 


***

## Performance

![Performance Todolistme](https://i.ibb.co/ZzxFgdW/Audit-Todolistme-Performance.png)

Concernant la performance, notre concurrent devrait améliorer et corriger les points suivants : 
* Utilisation de formats d'image optimisés ;
* Utilisation du protocole HTTP/2 ;
* Suppression du code Javascript non utilisé ;
* Éviter l'utilisation de `document.write()` ;
* Définir une largeur et une hauteur explicites pour les images ;
* Augmenter la durée de vie du cache.

![Performance Todos](https://i.ibb.co/RY1zv7y/Audit-Todos-Performance.png)

Ces points ne nous concernent pas pour le moment mais sont à garder en tête si on changeait l'hébergement de l'application ou si on ajoutait des images.



## Accessibilité

![Accessibilité Todolistme](https://i.ibb.co/yPKdqtX/Audit-Todolistme-Accessibilit.png)

En terme d'accessibilité, notre concurrent a de nombreux axes d'amélioration dont il devrait tenir compte : 
* Le contraste de l'application est trop faible, ce qui nuit à la lisibilité.
* La sémantique des contrôles de l'application est capitale pour les technologies d'assistance. Or il manque un titre aux `<iframe>`, des attributs `[alt]` aux images et des labels aux éléments de formulaire.
* Améliorer la navigation au clavier en évitant de sauter un niveau de titre (H3) pour les technologies d'assistance.
* Signaler la langue de l'application avec un attribut `[lang]` adapté.

![Accessibilité Todos](https://i.ibb.co/gJqbCPG/Audit-Todos-Accessibilit.png)

De notre côté, nous devons surtout ajouter un label à un élément de formulaire (`input.new-todo`). De manière globale, nous essayerons de garder en têtes les normes de la [Web Accessibility Initiative (WAI)](https://www.w3.org/WAI/) du W3C.


## Bonnes pratiques

![Bonnes pratiques Todolistme](https://i.ibb.co/VgHx04m/Audit-Todolistme-Practices.png)
![Bonnes pratiques Todos](https://i.ibb.co/g37wZqn/Audit-Todos-Practices.png)

## Référencement

![SEO Todolistme](https://i.ibb.co/3yVMB92/Audit-Todolistme-SEO.png)
![SEO Todos](https://i.ibb.co/5MhhS77/Audit-Todos-SEO.png)

## Conclusion