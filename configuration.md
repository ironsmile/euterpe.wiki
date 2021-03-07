The configuration is stored in a JSON file. Every user on the system has his or her own configuration file. For a Unixy OS it is located in ```$HOME/.httpms/config.json```. For Windows users it is in ```%APPDATA%\httpms\config.json```. The configuration file will be created for you on the first run. The default configuration options can be found in ```config.default.json``` in the project root. Or in github [here](https://github.com/ironsmile/httpms/blob/master/config.default.json).

The JSON can store the following list of directives. Everything else is ignored.

## JSON Directives

* **listen** (_string_) - Address and port on which the server will listen. You will have to point your browser to thsi address to listen to your music. Examples: ":80", "example.com", "127.0.0.1:8080", ":http", "127.0.0.1:443"

* **libraries** (_array with strings_) - Places on the filesystem where your media files are stored. Examples: ["/home/user/Music"], ["C:\Users\user\My Music", "D:\mp3"]

* **ssl** (_boolean_) - If true the server will use the certificate stored in ```ssl_certificate``` in order to server your content over https. Note that you are responsible for setting the right port number in the ```listen``` directive. Examples: true, false.

* **ssl_certificate** (_object_) - Contains the paths to the certificate files. Example: {"crt": "/path/to/crt", "key": "/path/to/key"}.
  * **crt** (_string_) - Path to the certificate file. Use an absolute path.
  * **key** (_string_) - Path to the certificate ket. Use an absolute path.

* **basic_authenticate** (_boolean_) - If true the webserver will require basic authentication on every request. Authentication is in the ```authentication``` directive. Examples: true, false.

* **authentication** (_object_) - Contains the basic authentication user and password. Example: {"user": "test", "password": "testpassword"}.
  * **user** (_string_) - authentication username
  * **password** (_string_) - authentication password

* **download_artwork** (_boolean_) - When true, HTTPMS will search Cover Art Archive for album artworks when none is found locally. Anything found will be saved in the HTTPMS database and later used instead of further calls to the archive. By default it is "false".

You are discouraged to touch any of the following directives. But if you really need want to, read the following carefully.

* **log_file** (_string_) - The name of logfile. HTTPMS will store logs in it. It will be truncated on every start. If the given path is relative it will be relative to the config directory.

* **sqlite_database** (_string_) - Name of the sqlite database in which information for the media files will be stored. If the given path is relative it will be relative to the config directory.

* **gzip** (_boolean_) - If true the HTTP server will gzip its HTTP responses when appropriate.

* **read_timeout** (_integer_) - Maximum number of seconds which the webserver will read the incoming requests. If request takes too long to send its request it will be terminated.

* **write_timeout** (_integer_) - Maximum number of seconds the webserver will be sending the response to the client. Take note of this if you have particularly large media files. Make sure it is more than it takes for your file to download.

* **max_header_bytes** (_integer_) - The maximum size of the request headers in bytes. If a larger reuquest is sent it will be ignored.