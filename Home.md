# Welcome to the CitySchema-Bos3d-RepositoryCatalog wiki!
We're just getting started here, folks.  Lets see what happens.  

The first thing I want to put down here is a To-Do list that may give people ideas for what may be coming down the trail, or things that people can work on. 

1. [Open Archive Initiative Protocol for Metadata Harvesting](https://www.openarchives.org/OAI/openarchivesprotocol.html#harvester)... 
This would be a simple way to implement a Publish/Subscribe/Update pattern for our models.  Organizations like Digital Commonwealth are capable of making use of such workflows.
2. Clip/Zip/Ship .. is a nice pattern that allows people to download models according to their area of interest.  This would fairly easy to implement this for building models with some serverside help from php or node to search the city-wide index, retireve and zip the models.  Might also be possible to do with Terrain, if a ThreeJS delaunay triangulation could be done on the server. Draping a groundplane on a random-rectangular piece of terrain would be another necessity here.  I happen to like ready-made standard tile modules, myself!