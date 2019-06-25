# Purpose

Find connections between artists on Spotify using the Related Artists endpoint of the API. Satisfy curiosity and encourage music discovery.

# Architecture

* Backend
  * REST API powered by Flask
  * Identify connections between two artists specified in a `GET` request
    * Request contains artists A and B specified by Spotify ID
    * Connect to Spotify API through Python wrapper
    * Use bidirectional breadth-first search to find a shortest path faster
      * Assume a _connection_ between two artists is symmetrical
    * Use Redis to cache Related Artist data and improve performance
    * (?) Use Redis to cache found paths
  * Return identified connections in the form of JSON response
    * Response includes:
      * list of artist data in the connected path (including names, ids, links to Spotify pages, top songs, photos, etc.)
      * Number of artists searched
      * Number of times path has been found

* Frontend
  * Single-page application using React/Vue.js
  * Minimalist design, focusing on searching for two artists and then presenting information from response
    * Two autocomplete text inputs for searching for artists
      * Data from Spotify's Search endpoint
    * Start button
    * Loading animation, possibly indicating progress of search (number of artists searched over time)
    * Final path displayed as carousel of artist profiles
      * Artist image, name, link to Spotify, and possibly player for top songs
