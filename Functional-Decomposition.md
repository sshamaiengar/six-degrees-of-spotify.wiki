### Return a path of connected artists between any two artists
* Fetch initial artists
  * Find ID if given name
    * Access Spotify Search endpoint
  * __Return initial artist IDs__
* Find path
  * Bidirectional breadth-first search (in each direction)
    * Pop current artist ID from queue
    * Fetch current's related artists and add to queue
      * Return cached value or return `/<artist-id>/related-artists/` response
      * Mark parent of each queued artist as current
    * Add current to `visited` set
    * Stop if reach intersection 
      * Check if current is in other direction's visited
    * Trace path
      * Follow `parents` backwards from intersection
    * Combine forward and backward paths
    * Return path
  * __Returns list of artist IDs in path__
