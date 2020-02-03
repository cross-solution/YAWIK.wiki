To release a yawik version, the following actions needs to be taken:

* All features/commits must be merged in the master branch.
* The version constant in `module/Core/src/Module.php` must be adjusted.
* The subsplit command from the release tools must be run   
   `bin/console subsplit --heads=master`
* The release command must be run   
   `bin/console release <tag> --message=<release-mesage>`


