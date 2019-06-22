## Building an Image of Cashier

I asume, that you've already checked-out the project...

* build the project with `mvn clean install`

#### OSx/Linux:

* run the `build-img-on-osx.sh` and you'll get the image!

#### Windows:

1. Copy the *.jar from target to the `docker`-folder and rename it to `cashier.jar`
2. run `docker build -t menschomat/cashier:latest .`
3. delete `cashier.jar`