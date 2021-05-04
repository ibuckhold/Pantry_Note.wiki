# `/`
### Home page showing feed of recipes that users create
   * `GET /api/recipes`


***


# `/<username>/pantry`
### This page shows the user's pantry full of the ingredients they own
   * `GET /api/<username>/pantry`
   * `POST /api/<username>/pantry/create`
   * `PATCH /api/<username>/pantry/<id>`
   * `DELETE /api/<username>/pantry/<id>`

***

# `/<username>/recipebook`
### This page shows the user's recipe's that they have saved/created
   * `GET /api/<username>/recipebook`
   * `POST /api/<username>/recipebook/create`
   * `GET /api/<username>/recipebook/<id>`
   * `PATCH /api/<username>/recipebook/<id>`
   * `DELETE /api/<username>/recipebook/<id>`
