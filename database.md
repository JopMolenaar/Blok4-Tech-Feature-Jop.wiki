# database structuur
De data die naar de database verstuurd en opgehaald wordt, wordt in deze structuur geplaatst. 
```
        data.push({
            country: country,
            city: city,
            adress: adress,
            adressForClass: adressForClass,
            coordinates: req.body ? coordinates : null,
            img: req.file ? req.file.filename : null,
            discription: discription,
            setup: {
                highbar: req.body.highbar,
                mediumbar: req.body.mediumbar,
                lowbar: req.body.lowbar,
                dipbars: req.body.dipbars,
                ladder: req.body.ladder,
                pole: req.body.pole,
            },
        })
```


In de database wordt ook een check gedaan om te zorgen dat geen dubbele locaties in de database komen.
```
        getLocations.forEach((location) => {
            doubleLocationsArray.push(`${location.country}, ${location.city}, ${location.adress}`)
        })

        // other code

        if (doubleLocationsArray.includes(`${data[0].country}, ${data[0].city}, ${data[0].adress}`)) {
            const errorExists = "Location already exists"
            res.render("addLocations", { error: errorExists })
        } else {
            console.log("data", data[0])
            const addLocations = await dbLocations.insertOne(data[0])
            console.log("added:", addLocations)
            res.redirect("/locations")
        }
```
