# `Start-PythonWebserver`
This cmdlet lets you to host a simple web server using Python's built-in HTTP server.
Naturally, it's using Python and it's required to be installed for this cmdlet to function properly.

## Arguments
- `-Port`: This argument sets the port and accepts a 16bit integer as a parameter.
  It's an optional argument, and defaults to `8080`.
- `-Path`: This argument specifies the directory to serve, takes the path as a parameter.
  It's an optional argument, defaults to current working directory.

## Usage example
```
PS > Start-PythonWebserver -Port 8000 -Path path\to\serving\dir
```
