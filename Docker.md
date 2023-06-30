# Grajenje slike

* `cd server`
* `docker build -t image_name .`

# Zagon slike
* `docker run -p <PORT_NUMBER>:<PORT_NUMBER> image_name`
* Okoljske spremenljivke podatkovne baze morajo biti definirane. En način je z uporabo -e zastavice:
 * docker run -p <PORT_NUMBER>:<PORT_NUMBER> -e PORT=<PORT_NUMBER> -e DB_USERNAME=<DB_USERNAME> -e DB_PASSWORD=<DB_PASSWORD> image_name

Odprt bo na localhost:<PORT_NUMBER>

# Grajenje za Docker Hub:
* `docker build -t <USERNAME>/<REPOSITORY>:image_name .`
* `docker push <USERNAME>/<REPOSITORY>:image`
