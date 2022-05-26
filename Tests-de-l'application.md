
pour notre projet nous avons decidé de mettre en place 3 types de test

* les test unitaires pour toutes nos fonctions utilitaires coté backend en coté frontend. et pour cela nous avons décidé d'utiliser le Framework JEST.JS  pour sa documentation assez fournie, de plus il est rapide et sur et facilite la mise en place des simulations
* les test intégrations: nous allons simplement nous assurer que l'orchestration fournie par les contrôleurs fonctionne avec les appels d'API individuels vers les différents ENDPOINTS. également JEST.JS
* les test END TO END : ici nous testera le comportement globale de l'application notamment le rendu coté frontend. nous utiliserons pour ca le l Framework CYPRESS car  Il est simple d'utilisation car il possède une très bonne documentation., il est fiable et est totalement écrit en javascript


## Tests unitaires : Bilan

[A indiquer : 

## Tests d'intégration : Bilan 

[Idem]


## Tests end-to-end : Bilan 
- le nombre de test: 7
- la méthodologie pour le choix des valeurs d'input : ici comme valeur d'entrée nous avons choisi les différentes routes de notre API
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés. 
![bilan des test ](https://github.com/bricekouetcheu/Dev-Web-2022/blob/test/frontend/src/assets/test%20coverage.png) 
- Le lien vers le code des tests en question:
[lien vers les test](https://github.com/bricekouetcheu/Dev-Web-2022/blob/test/Backend/_test_/Controllers.test.js)
]


[Idem] 

## Bilan général des tests

Afin de créer nos tests, nous avons mis en place un environnement de test et par consequent une base de données de test. Notre application n'ayant pas beaucoup de petits bouts de code, nous nous sommes atteler a écrire des tests d'intégration sur les différentes routes de l'API

![bilan des test ](https://github.com/bricekouetcheu/Dev-Web-2022/blob/test/frontend/src/assets/test%20coverage.png)

# Tests individuels

## brice kouetcheu

[Bilan personnel de la réalisation des tests de l'US implémentée. ]

Ma userstory étant la fonctionnalité d'ajout de commentaires, j'ai donc mis en place  des test sur les routes correspondantes(POST COMMENTS et GET comments). 
[lien vers les test écrits par l'étudiant](https://github.com/bricekouetcheu/Dev-Web-2022/blob/test/Backend/_test_/Controllers.test.js)

```
 describe("GET comments / ", () => {
    test("It should respond with an array of comments", async () => {
      const response = await request(app).get("/api/books/single/71nDBQAAQBAJ/comments");
     expect(response.body.length).toEqual(comments.length);
      expect(response.status).toBe(200);
    });
  });
```
![](https://github.com/bricekouetcheu/Dev-Web-2022/blob/main/getcomments.png)




```
 describe("Post Endpoints", () => {
    it("should create a new comment", async () => {
      const res = await request(app)
        .post("/api/books/single/cdsedsd/comment")
        .send({
          description: "super livre",
          authors: "brice",
        })
      expect(res.statusCode).toEqual(200)
     
    })
  })

```

![](https://github.com/bricekouetcheu/Dev-Web-2022/blob/main/nouveau%20commentaire.png)



```
  describe("Post Endpoints", () => {
    it("should not create a new comment", async () => {
      jest.setTimeout(30000);
      const res = await request(app)
        .post("/api/books/single/comment")
        .send({
          
          
        })
      expect(res.status).toEqual(404)
     
    })
  })

```

![](https://github.com/bricekouetcheu/Dev-Web-2022/blob/main/pas%20de%20post.png)


