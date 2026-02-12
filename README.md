# Simple Go Server

A lightweight HTTP server built with Go that demonstrates basic web server functionality including static file serving, form handling, and API endpoints.

## Features

- **Static File Serving**: Serves HTML files from the `static/` directory
- **Form Processing**: Handles POST requests with form data
- **API Endpoints**: Simple GET endpoint for testing
- **Error Handling**: Proper HTTP status codes and error responses

## Project Structure

```
simple-go-server/
├── static/
│   ├── index.html      # Main landing page
│   └── form.html       # User information form
├── main.go             # Main server implementation
├── go.mod              # Go module definition
└── README.md           # This file
```

## Getting Started

### Prerequisites

- Go 1.25.5 or later

### Installation

1. Clone or download this repository
2. Navigate to the project directory:
   ```bash
   cd simple-go-server
   ```

### Running the Server

Start the server with:

```bash
go run main.go
```

The server will start on port 8080. You should see:
```
Starting sever at port 8080
```

### Building the Application

To build a binary:

```bash
go build .
```

Then run the binary:

```bash
./simple-go-server
```

## API Endpoints

### Static Files
- `GET /` - Serves the main index page
- `GET /form.html` - Serves the user information form

### API Routes
- `GET /hello` - Returns a simple "Hello!" message
- `POST /form` - Processes form data with name and city fields

### Form Handler

The form handler accepts POST requests with the following fields:
- `name`: User's name
- `city`: User's city

Example response: "Hey John, how is the weather like in New York"

## Usage Examples

1. **View the homepage**: Visit `http://localhost:8080`
2. **Test the hello endpoint**: Visit `http://localhost:8080/hello`
3. **Use the form**: 
   - Visit `http://localhost:8080/form.html`
   - Fill in your name and city
   - Submit the form to see a personalized response

## Development

### Code Style
- Follows standard Go formatting with `go fmt`
- Uses standard library HTTP package
- Implements proper error handling

### Testing the Server

You can test the endpoints using curl:

```bash
# Test hello endpoint
curl http://localhost:8080/hello

# Test form submission
curl -X POST http://localhost:8080/form -d "name=John&city=NewYork"
```

## License

This is a simple educational project demonstrating basic Go web server concepts.