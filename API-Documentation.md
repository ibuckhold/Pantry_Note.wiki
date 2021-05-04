# `/`
### Home page showing feed of recipes that users create
   * `GET /`

***


***


# `/<username>/pantry`
### This page shows the user's pantry full of the ingredients they own
   * `GET /<username>/pantry`
   * `POST /<username>/pantry/create`
   * `PATCH /<username>/pantry/<id>`
   * `DELETE /<username>/pantry/<id>`

***

# `/<username>/recipebook`
### This page shows the user's recipe's that they have saved/created
   * `GET /<username>/recipebook`
   * `POST /<username>/recipebook/create`
   * `GET /<username>/recipebook/<id>`
   * `PATCH /<username>/recipebook/<id>`
   * `DELETE /<username>/recipebook/<id>`
