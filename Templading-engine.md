Tijdens de lessen backend ben ik bekend geworden met templading engines. Dit is een manier om templates te gebruiken i.p.v. een index.html. In je repositorie moet je alsnog een map hebben met statische informatie (/static/public) hierin zet je de style.css en images folder. In een apart map in je repo maak je een map views aan (/views). In die map komen je handelbars van je pagina die je wilt laden. Daarnaast heb  je nog een map nodige, de map layouts (/views/layouts). In deze map stop je de layout van je webpagina die je altijd wil renderen, bijvoorbeeld je main, header, head & footer.

Om de pagina te renderen moet je in het bestand index.js een aantal stukken code toevoegen 

`const exphbs = require('express-handlebars');`

`app.engine('handlebars', exphbs());`
`app.set('view engine', 'handlebars');`

om de package handelbars te gebruiken

`app.get('/movies', (req, res) => {`
    `res.render('listOfMovies', {title: "lijst van films", movies})`
`});`

om de handelbar 'listofmovies' te renderen op route /movies.

In de handelbars kun je normale html code neerzetten en deze kun je stylen met css
