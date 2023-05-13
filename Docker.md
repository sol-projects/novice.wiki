# Building an image

* `cd server`
* `docker build -t image_name .`

# Running the image
* `docker run -p <PORT_NUMBER>:<PORT_NUMBER> image_name`
* note that you have to specify DB environmental variables. One way to do this would be to pass them with -e for example:
 * docker run -p <PORT_NUMBER>:<PORT_NUMBER> -e PORT=<PORT_NUMBER> -e DB_USERNAME=<DB_USERNAME> -e DB_PASSWORD=<DB_PASSWORD> image_name

then navigate to localhost:<PORT_NUMBER> if running locally

# Building for Docker Hub
* `docker build -t <USERNAME>/<REPOSITORY>:image_name .`
* `docker push <USERNAME>/<REPOSITORY>:image`
